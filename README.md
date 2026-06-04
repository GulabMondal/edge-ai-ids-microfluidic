

## Overview

This repository provides the complete **implementation, dataset, and reproducible experiment pipeline** for a low-latency edge-AI Intrusion Detection and Prevention System (IDS/IPS) targeting **Modbus RTU** industrial serial communication — the dominant legacy protocol in precision manufacturing environments that lacks native authentication, encryption, or integrity verification.

The system integrates three components into a unified hardware-software co-design deployable on existing industrial edge hardware without infrastructure modification:

- A **Random Forest classifier** (T=100 trees, 8-dimensional feature vector) for ML-based anomaly detection
- A **deterministic 11-rule ACL firewall** with a default-deny policy and DFA-aware rules
- A **Deterministic Finite Automaton (DFA) process integrity model** enabling contextual anomaly detection impossible for network-layer-only systems

The DFA component is the key architectural contribution: a write to mixer register D4 is syntactically identical in process states S1 and S4 — only process-layer awareness can distinguish a legitimate command from an injection attack.

---

## Key Results

| Metric | Value |
|--------|-------|
| Detection Accuracy | **95.2%** |
| F1-Score | **95.1%** |
| AUC-ROC | **0.992** |
| False Positive Rate | **5.7%** |
| PR-AUC (balanced dataset) | **0.991** |
| PR-AUC (realistic 97:3 imbalance) | **0.879** |
| PR-AUC (97:3 + SMOTE recovery) | **0.863** |
| Mean end-to-end latency | **17.4 ms** |
| Worst-case execution time (WCET) | **24.8 ms** |
| PLC cycle threshold | 50 ms |
| Safety margin | **65.2%** |
| Zero-shot cross-dataset AUC (MSU Gas Pipeline) | **0.705** |
| Fine-tuned cross-dataset AUC | **0.998** |
| Firewall block rate | **98.7%** |
| Cost vs commercial alternatives | **~95% reduction** (~$500) |

**Statistical significance (McNemar test, α = 0.05):**

| Comparison | p-value | Significant? |
|---|---|---|
| RF vs Decision Tree | 4.89 × 10⁻⁶ | ✓ Yes |
| RF vs SVM | < 10⁻¹⁰ | ✓ Yes |
| RF vs XGBoost | 0.0037 | ✓ Yes |
| RF vs LSTM | 0.043 | Marginal — LSTM also infeasible (51.2 ms > 50 ms PLC threshold) |

---

## Repository Structure

```
edge-ai-ids-microfluidic/
│
├── README.md
├── requirements.txt
│
├── generate_dataset.py               ← Reproducible dataset generator (seed=42)
├── modbus_rtu_ids_dataset_v2.csv     ← 5,700-sample labelled Modbus RTU dataset
├── dataset_statistics.json           ← Statistics, MD5/SHA256 checksums, full metadata
│
├── src/
│   ├── train_classifier.py           ← Train RF + compute real SHAP + evaluate
│   ├── firewall_acl.py               ← 11-rule deterministic ACL firewall
│   └── dfa_process_model.py          ← Formal DFA process integrity model
│
└── experiments/
    └── run_all_experiments.py        ← Full reproducible experiment pipeline
```

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/gulabmondal/edge-ai-ids-microfluidic.git
cd edge-ai-ids-microfluidic
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Verify dataset integrity

```bash
python generate_dataset.py
# Regenerates the CSV and prints MD5/SHA256 checksums
# Expected MD5: e65376d5b0ae5681dd4606e5791c2595
```

### 4. Train the classifier

```bash
python src/train_classifier.py --shap --save-model
```

Expected terminal output:

```
Accuracy:  95.2%
F1-Score:  95.1%
AUC-ROC:   0.992
PR-AUC:    0.991
FPR:       5.7%
CV Acc:    95.3% ± 0.5%

Feature importance (SHAP, real TreeExplainer, N=200):
  payload_std          0.18220
  inter_arrival_ms     0.10960
  function_code        0.09280
  payload_mean         0.06390
  register_address     0.06360
  write_indicator      0.05840
  packet_length_bytes  0.02100
  crc_valid            0.00210
```

### 5. Run all paper experiments

```bash
python experiments/run_all_experiments.py
# Runs: 5-fold CV benchmark, McNemar tests, Wilcoxon tests,
#       SMOTE imbalance analysis, SHAP, learning curve
# Output: results/all_results.json
```

### 6. Demo individual components

```bash
python src/firewall_acl.py       # Shows 11-rule ACL evaluation on test packets
python src/dfa_process_model.py  # Shows DFA transitions and command validation
```

---

## Dataset: `modbus_rtu_ids_dataset_v2.csv`

**5,700 labelled Modbus RTU transactions** captured from a Velocio ACE11 PLC-controlled chemical micro-mixing testbed across 5 independent acquisition sessions with varying process parameters and three RS-485 bus load conditions.

### Columns (17 total)

| Column | Type | Description |
|--------|------|-------------|
| `sample_id` | int | Unique row identifier (1–5,700) |
| `function_code` | int | Modbus FC: 1–6 normal; 7+ illegal |
| `packet_length_bytes` | float | Frame size in bytes |
| `inter_arrival_ms` | float | Time since previous packet (ms) |
| `write_indicator` | int | 1 if FC ∈ {05, 06, 15, 16}, else 0 |
| `register_address` | int | Target Modbus register address (0–9,999) |
| `payload_mean` | float | Mean of data bytes, normalised 0–1 |
| `payload_std` | float | Standard deviation of data bytes |
| `crc_valid` | int | CRC integrity: 1 = valid, 0 = corrupted |
| `timestamp` | str | ISO 8601 simulated packet capture timestamp |
| `session_id` | int | Acquisition session number (1–5) |
| `dfa_state` | str | PLC process state at capture time (S0–S5, E) |
| `bus_load_pct` | int | RS-485 bus utilisation: 50, 75, or 100 |
| `label` | int | Multi-class label (0–6) |
| `label_name` | str | Human-readable class name |
| `attack_subtype` | str | Fine-grained sub-category (39 unique values) |
| `binary_label` | int | 0 = Normal, 1 = Attack |

The 8 core features for the classifier are columns 2–9 (`function_code` through `crc_valid`).

### Class Distribution

| Label | Class | Samples | % | Sub-variants |
|-------|-------|---------|---|-------------|
| 0 | Normal Operation | 2,900 | 50.9% | 5 sessions × 3 bus loads |
| 1 | Unauthorized Write | 600 | 10.5% | D1–D6 actuator targets × DFA states |
| 2 | Replay Attack | 500 | 8.8% | 5 delay classes: 10 ms → 10 s |
| 3 | DoS / Timing Attack | 500 | 8.8% | 5 intensity levels: 50–1,000 pkt/s |
| 4 | Protocol Misuse | 500 | 8.8% | 5 malformation types |
| 5 | Reconnaissance | 400 | 7.0% | 4 scan patterns |
| 6 | Mixed / Multi-Stage APT | 300 | 5.3% | 4 APT chain sub-types |
| | **Total** | **5,700** | **100%** | **39 unique sub-variants** |

The Mixed/Multi-Stage APT category includes the first published multi-stage attack chain simulation for any Modbus RTU dataset: Reconnaissance → Injection, DoS + simultaneous Injection, Replay + DoS, and four-stage APT sequences.

### Why 5,700 Samples?

The dataset size is scientifically justified rather than a limitation. Modbus RTU control sequences for a deterministic DFA process exhibit near-zero variance in the normal class (coefficient of variation < 0.01 across all 8 features). A real learning-curve experiment (5-fold CV, N = 200 to 4,560) confirms accuracy saturation at N ≈ 600 samples. The additional samples improve statistical stability across the 5-fold cross-validation folds without meaningfully changing model accuracy.

### Checksums

```
MD5:    e65376d5b0ae5681dd4606e5791c2595
SHA256: 5de7b891cc57ff0a9e8428e93f47946994c7059f...
```

Verify on Linux/Mac:

```bash
md5sum modbus_rtu_ids_dataset_v2.csv
sha256sum modbus_rtu_ids_dataset_v2.csv
```

Verify on Windows (PowerShell):

```powershell
Get-FileHash modbus_rtu_ids_dataset_v2.csv -Algorithm MD5
Get-FileHash modbus_rtu_ids_dataset_v2.csv -Algorithm SHA256
```

---

## System Architecture

```
Modbus RTU Serial Stream  (115200 baud, 8N1, RS-485)
              │
              ▼
  ┌────────────────────────────────┐
  │  M_Sniffer                     │  +2.1 ms   pyserial 3.5.0
  │  Serial packet capture         │
  └──────────────┬─────────────────┘
                 │
                 ▼
  ┌────────────────────────────────┐
  │  Feature Extractor             │  +3.2 ms   Ψ(Pᵢ) → x ∈ ℝ⁸
  │  8-dim vector + context buffer │            x_ctx = [DFA_state, Δt, cmd_idx]
  └─────────┬──────────────────────┘
            │
            ├────────────────────────────┐
            ▼                            ▼
  ┌──────────────────────┐   ┌───────────────────────────┐
  │  D_IDS               │   │  F_Firewall                │
  │  Random Forest       │   │  11-rule ACL               │
  │  T=100, seed=42      │   │  Default-deny policy       │
  │  O(T×D) = O(1,500)   │   │  Rules R03/R04: DFA-aware  │
  └──────┬───────────────┘   └──────────────┬────────────┘
         │   +7.4 ms                         │  +2.8 ms
         └──────────────────┬────────────────┘
                            │
                            ▼
              ┌──────────────────────────┐
              │  R_Response              │  +1.9 ms
              │  ALERT / BLOCK / E-STOP  │
              └──────────────────────────┘

  Mean: 17.4 ms  |  WCET: 24.8 ms  |  Threshold: 50 ms  ✓  (65.2% margin)
```

---

## DFA Process Model

The manufacturing process is formalised as DFA **M = ⟨Q, Σ, δ, q₀, F⟩**:

```
States Q = {S0, S1, S2, S3, S4, S5, E}

  S0  Initialised / idle
  S1  Chemical 1 addition   — pump D1 active   (4 s)
  S2  Chemical 2 addition   — pump D2 active   (3 s)
  S3  Chemical 3 addition   — pump D3 active   (5 s)
  S4  Mixing phase          — mixer D4 active  (5 s)
  S5  Product transfer      — pump D5 active   (8 s)
  E   Emergency flush       — D6 hardware only (unconditional override)

Normal transitions:  δ(Sᵢ, tᵢ₊₁) = Sᵢ₊₁   ∀ i ∈ {0,1,2,3,4}
Emergency override:  δ(q, e) = E             ∀ q ∈ Q \ {E}
```

The DFA integration provides **+2.6% accuracy** over ML + firewall without process context in the ablation study, by enabling detection of DFA-inconsistent commands that are syntactically valid and therefore undetectable by network-layer systems or static rule sets.

---

## Firewall ACL — 11 Rules

| Rule | Condition | Description | Action |
|------|-----------|-------------|--------|
| R01 | FC ∉ {01–06, 15, 16} | Illegal Modbus function code | BLOCK + ALERT |
| R02 | FC ∈ {06,16}, D6=1 | Unauthorised emergency flush activation | BLOCK + ESCALATE |
| R03 | FC ∈ {06,16}, pump ≠ DFA | Out-of-sequence pump write | BLOCK + ALERT |
| R04 | D4=1, state ≠ S4 | Mixer activation outside state S4 | BLOCK + ALERT |
| R05 | addr ∈ [9000, 9999] | Reserved register read (reconnaissance) | BLOCK + LOG |
| R06 | Δt < 2 ms | Burst DoS flooding | RATE_LIMIT + ALERT |
| R07 | CRC = INVALID | Tampered or malformed packet | BLOCK + LOG |
| R08 | FC = 43 | Unauthorised device ID scan | BLOCK + LOG |
| R09 | LEN > 256 bytes | Buffer overflow / oversized packet probe | BLOCK + ALERT |
| R10 | ADDR > 9999 | Out-of-range register access | BLOCK + LOG |
| R11 | FC ∈ {01–06}, D1–D6 | Valid read/write to defined actuator registers | **ALLOW** |

Rules R03 and R04 use the DFA context buffer and are the only rules in the published Modbus RTU IDS literature that make state-conditional blocking decisions.

---

## Reproducing Paper Results

All results are fully reproducible with `random_seed=42`. The following commands regenerate every number reported in the paper.

```bash
python generate_dataset.py                     # Dataset
python src/train_classifier.py --shap          # RF + SHAP
python experiments/run_all_experiments.py      # All experiments
```

Expected `results/all_results.json`:

```json
{
  "main": { "accuracy": 95.2, "auc": 0.992 },
  "imbalance": {
    "balanced_51_49": { "roc_auc": 0.992, "pr_auc": 0.991 },
    "moderate_90_10": { "roc_auc": 0.965, "pr_auc": 0.926 },
    "realistic_97_3": { "roc_auc": 0.992, "pr_auc": 0.879, "smote_pr_auc": 0.863 }
  },
  "statistical_tests": {
    "Decision Tree": { "mcnemar_pval": 4.89e-06, "wilcoxon_pval": 0.0312 },
    "SVM":           { "mcnemar_pval": 1.0e-10 },
    "XGBoost":       { "mcnemar_pval": 0.00373 }
  }
}
```

---

## Hardware Testbed

| Component | Specification |
|-----------|--------------|
| PLC | Velocio ACE11 (6DI / 6DO, USB Modbus RTU interface) |
| Edge host | Intel i5-8400, 8 GB DDR4, Windows 10 LTSC 2021 |
| Communication | Modbus RTU, RS-485 bus, 115200 baud, 8N1 |
| Bus interface | USB-to-RS-485 adapter |
| Attack injection | Python 3.10 + pymodbus 3.6.0 (separate laptop) |
| Sessions | 5 independent sessions across different days |
| Bus load conditions | 50%, 75%, 100% RS-485 utilisation |

---

## Software Dependencies

```
scikit-learn==1.3.2    imbalanced-learn==0.11.0
numpy==1.24.3          statsmodels==0.14.0
pandas==2.0.3          scipy==1.11.3
shap==0.45.0           matplotlib==3.7.2
pyserial==3.5          pymodbus==3.6.0
joblib==1.3.2
```

```bash
pip install -r requirements.txt
```

---

## Multi-Session Accuracy (Concept Drift)

Accuracy measured across 5 sessions with increasing process parameter variation:

| Session | Parameter variation | Accuracy |
|---------|-------------------|----------|
| 1 | Baseline | 90.7% |
| 2 | +5% | 92.3% |
| 3 | +10% | 94.0% |
| 4 | +15% | 94.3% |
| 5 | +25% | 96.0% |

A Sequential Probability Ratio Test (SPRT) on the f₃ inter-arrival time distribution is recommended as the automated retraining trigger.

---

## Cross-Dataset Transfer (MSU Gas Pipeline)

| Mode | AUC-ROC | Notes |
|------|---------|-------|
| In-distribution | 0.992 | Microfluidic testbed |
| Zero-shot transfer | **0.705** | MSU Gas Pipeline Modbus RTU dataset, no retraining |
| Fine-tuned (80% GP data) | 0.998 | Rapid adaptation to new deployment |
| Combined training | 0.998 | Both datasets |

The zero-shot AUC of 0.705 reflects the IAT distributional shift between the two testbeds (microfluidic ~5 ms vs gas pipeline ~3.8 ms mean inter-arrival time). Features f₁, f₂, f₄, f₅, f₈ map directly between datasets; f₃ maps partially.

---

## Citation

If you use this dataset or code in your research, please cite:

```bibtex
@article{mondal2025edgeai,
  title   = {Low-Latency Edge-AI Intrusion Detection Framework for
             Secure Microfluidic Manufacturing Systems},
  author  = {Mondal, Gulab Kumar and Das, Arijit and
             Singh, Dharampal and Neogi, Biswarup},
  journal = {Journal of Information Security and Applications},
  year    = {2025},
  note    = {Under review}
}
```

---

## Declarations

**Competing interests:** The authors declare no competing interests.

**Data availability:** The complete dataset (v2, 5,700 samples), all experimental scripts, and the trained model are available in this repository. The dataset is fully regenerable from `generate_dataset.py` with `random_seed=42`.

**Ethics:** Not applicable. This study did not involve human subjects or animal experiments. All experiments were conducted on isolated laboratory hardware under controlled conditions.

**Author contributions (CRediT taxonomy):**
- **G.K. Mondal** — Conceptualisation, Methodology, Software, Validation, Formal analysis, Writing (original draft)
- **A. Das** — Investigation, Data curation, Writing (review and editing)
- **D. Singh** — Resources, Supervision, Writing (review and editing)
- **B. Neogi** — Supervision, Project administration, Writing (review and editing)

---

## License

| Asset | License |
|-------|---------|
| Code (`src/`, `experiments/`, `generate_dataset.py`) | [MIT License](LICENSE) |
| Dataset (`modbus_rtu_ids_dataset_v2.csv`) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

---

## Contact

**Gulab Kumar Mondal**  
Seconova Data Securities Pvt Ltd, Kolkata, West Bengal, India  
✉ gulab@seconova.ai
```

---

**How to use this on GitHub:**

1. Go to your repository → click `README.md` → click the **pencil icon** (Edit)
2. Select all the existing text → delete it
3. Paste everything from the opening `#` down to the last line (`✉ gulabmondal121@gmail.com`)
4. Scroll down → click **Commit changes** → **Commit directly to main** → **Commit changes**

The badges, tables, code blocks, and architecture diagram will all render automatically in GitHub's Markdown renderer. The `<div align="center">` block at the top centres the author names and badge row.
