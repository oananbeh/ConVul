# ConVul: Contrastive Vulnerability–Patch Learning for Calibrated Detection and Localization-Guided Repair

## Overview

State-of-the-art neural vulnerability detectors that score **68.26% F1 on Big-Vul collapse to below 4% F1** on the rigorously de-duplicated PrimeVul benchmark — a 22-fold drop that points to a *training-signal flaw*, not a capacity flaw: existing encoders never see what a patch looks like.

**ConVul** is a three-stage framework built on the claim that the minimal semantic delta between a vulnerable function and its patch *is the vulnerability itself*.

| Stage | Description |
|-------|-------------|
| **Stage 1** | CWE-aware InfoNCE contrastive pre-training on ~180k vulnerable–patched function pairs, using CWE-1000 taxonomy tree distance to schedule hard negatives |
| **Stage 2** | Joint multi-task fine-tuning: binary detection head, 25-class CWE-type head, and token-level localization head over a shared CodeBERT encoder |
| **Stage 3** | Localization-guided repair: CodeT5+-base generator conditioned on the Stage 2 localization head's `[VUL]`/`[OK]` token annotations plus a CWE-type prefix |

![ConVul Framework](figures/overview.png)

---

## Key Results

### Detection (PrimeVul chronological test split)

| Model | VD-Score ↓ | F1 ↑ | MCC ↑ |
|-------|-----------|------|-------|
| R2VUL | 0.901 | 0.172 | 0.083 |
| MCL-VD | 0.918 | 0.158 | 0.071 |
| SCL-CVD | 0.923 | 0.143 | 0.064 |
| CodeBERT-FT | 0.941 | 0.121 | 0.052 |
| LineVul | 0.948 | 0.112 | 0.045 |
| **ConVul (ours)** | 0.949 | **0.1285** | **0.1141** |
| ReGVD | 0.962 | 0.094 | 0.038 |

ConVul achieves the **highest MCC** (0.1141 vs. 0.083 for the next-best baseline R2VUL — a **37.5% relative improvement**).

### Repair (Verified Repair Rate, two-oracle: compile + security)

| Benchmark | n | VRR ↑ | Compile% ↑ | Security% ↑ |
|-----------|---|-------|-----------|------------|
| PrimeVul | 549 | **0.197** | 0.326 | 0.625 |
| VUL4C | 211 | **0.209** | 0.493 | 0.422 |
| VUL4J | 109 | **0.183** | 0.541 | 0.284 |

ConVul outperforms SecureFixAgent (VRR 0.147), LLM4CVE (0.119), and unconditioned CodeT5+ (0.082) on PrimeVul.

### pass@k

| Benchmark | pass@1 | pass@2 | pass@3 | pass@5 |
|-----------|--------|--------|--------|--------|
| PrimeVul | 0.039 | 0.079 | 0.118 | 0.197 |
| VUL4C | 0.045 | 0.088 | 0.128 | 0.209 |
| VUL4J | 0.037 | 0.073 | 0.110 | 0.183 |

---

## Repository Structure

```
ConVul/
├── 00_data_pipeline.ipynb          # Dataset download, deduplication, patch-pair extraction
├── 01_stage1_pretrain.ipynb        # Stage 1: CWE-aware contrastive pre-training
├── 02_stage2_multitask.ipynb       # Stage 2: Joint multi-task fine-tuning
├── 03_stage3_repair.ipynb          # Stage 3: Localization-guided repair + oracle validation
├── 04_evaluation.ipynb             # Main evaluation (Tables III–IX, Figs. 9, 13–15)
├── 05_ablation_training.ipynb      # Five ablation variants (RQ1–RQ3)
├── 06_evaluation_ablation_training.ipynb  # Ablation evaluation (Tables IV, VI, VII)
├── 07_Supplementary.ipynb          # Reviewer-response figures and statistical tests
│                                   # (Tables X–XII, Figs. 3–6, bootstrap CIs, McNemar)
└── requirements.txt                # Pinned dependencies
```

> **Results** are written to `results/` subdirectories referenced throughout the notebooks  
> (e.g., `results/eval/rq5_per_cwe.csv`, `results/stage3/repair_benchmark_summary.csv`,  
> `results/reviewer_response/s6_bootstrap_ci.csv`).

---

## Installation

### Requirements

- Python ≥ 3.9
- CUDA-capable GPU (experiments run on 4× NVIDIA Tesla V100 16 GB)
- ~350 GB disk space for datasets and checkpoints

### Setup

```bash
git clone https://github.com/oananbeh/ConVul.git
cd ConVul
python -m venv convul-venv
source convul-venv/bin/activate       # Windows: convul-venv\Scripts\activate
pip install -r requirements.txt
```

---

## Datasets

| Dataset | Functions | Vuln % | Use |
|---------|-----------|--------|-----|
| [PrimeVul](https://github.com/DiverseVul/PrimeVul) | 6,968 (test split) | 28.6% | Primary detection & repair evaluation |
| [Big-Vul](https://github.com/ZeoVan/MSR_20_Code_vulnerability_CSVData) | ~265k | ~5.7% | Stage 1 pre-training corpus source |
| [DiverseVul](https://github.com/wagner-group/diversevul) | ~330k | — | Stage 1 pre-training corpus source |
| [VUL4C](https://github.com/iSEngLab/VUL4C) | 211 | 100% | C/C++ repair benchmark |
| [VUL4J](https://github.com/bui-thanh-lam/VUL4J) | 109 | 100% | Java repair benchmark |

The pre-training corpus (~180k patch pairs with NVD CWE annotations) is mined from Big-Vul and DiverseVul source projects following the procedure in `00_data_pipeline.ipynb`.

---

## Running the Pipeline

Run the notebooks in order. Each notebook saves its outputs to `results/` so the next stage can load them.

### 1. Data Pipeline
```bash
jupyter nbconvert --to notebook --execute 00_data_pipeline.ipynb
```
Downloads datasets, applies function-level deduplication, extracts vulnerable–patched pairs, and builds the NVD→CWE-1000 mapping.

### 2. Stage 1 — Contrastive Pre-training (~14 h on 4× V100)
```bash
jupyter nbconvert --to notebook --execute 01_stage1_pretrain.ipynb
```
Pre-trains a 125M-parameter CodeBERT encoder via CWE-aware InfoNCE. Saves checkpoint to `checkpoints/stage1/`.

### 3. Stage 2 — Multi-Task Fine-Tuning (~6 h)
```bash
jupyter nbconvert --to notebook --execute 02_stage2_multitask.ipynb
```
Jointly fine-tunes three heads (detection λ₁=1.0, CWE λ₂=0.5, localization λ₃=0.8) over the Stage 1 encoder. Saves checkpoint to `checkpoints/stage2/`.

### 4. Stage 3 — Repair + Oracle Validation (~9 h)
```bash
jupyter nbconvert --to notebook --execute 03_stage3_repair.ipynb
```
Fine-tunes a 220M-parameter CodeT5+-base generator conditioned on `[VUL]`/`[OK]` token annotations. Validates k=5 beam-search candidates through compile + security oracles.

### 5. Evaluation
```bash
jupyter nbconvert --to notebook --execute 04_evaluation.ipynb
```
Reproduces Tables III–IX and Figs. 9, 13–15.

### 6. Ablations
```bash
jupyter nbconvert --to notebook --execute 05_ablation_training.ipynb
jupyter nbconvert --to notebook --execute 06_evaluation_ablation_training.ipynb
```
Trains and evaluates five ablation variants: `w/o Stage 1`, `w/o CWE-neg`, `det-only`, `cwe-only`, `loc-only`.

### 7. Supplementary / Reviewer Response
```bash
jupyter nbconvert --to notebook --execute 07_Supplementary.ipynb
```
Produces bootstrap 95% CIs (Table X), McNemar tests (Table XI), PR/ROC curves (Figs. 3–4), reliability diagram (Fig. 5), and threshold-swept MCC/F1 (Fig. 6).

---

## Method Details

### Stage 1: CWE-Aware Contrastive Pre-training

For each vulnerable function *v*, the NVD patch commit yields the patched function *p*. The pair (*v*, *p*) serves as the InfoNCE anchor–positive pair. Hard negatives are vulnerable functions whose mapped CWE satisfies tree distance *d* ≤ 2 in the CWE-1000 DAG:

$$\mathcal{L}_\text{con} = -\log \frac{\exp(\text{sim}(v,p)/\tau)}{\exp(\text{sim}(v,p)/\tau) + \sum_{k=1}^{K}\exp(\text{sim}(v,n_k)/\tau)}$$

A sigmoid curriculum starts with easy/medium negatives and ramps hard negatives from epoch 3. ~30% of tokens are randomly masked during encoding to prevent surface-form memorisation.

### Stage 2: Joint Multi-Task Fine-Tuning

$$\mathcal{L}_\text{ft} = \lambda_1 \mathcal{L}_\text{det} + \lambda_2 \mathcal{L}_\text{cwe} + \lambda_3 \mathcal{L}_\text{loc}$$

Token-level vulnerability labels are derived automatically from LCS-aligned patch diffs — no manual annotation required.

### Stage 3: Localization-Guided Repair

Each token in the vulnerable function is prefixed with `[VUL]` or `[OK]` according to the Stage 2 binary mask (threshold 0.5), concatenated with a CWE prefix string (e.g. `"Repair this CWE-120 buffer overflow vulnerability:"`), and fed to the CodeT5+ generator.

---

## Ablation Summary

| Variant | VD-Score ↓ | F1 ↑ | MCC ↑ | CWE-F1 ↑ |
|---------|-----------|------|-------|----------|
| ConVul-Full | 0.949 | **0.1285** | **0.1141** | 0.022 |
| w/o Stage 1 | 0.871 | 0.0897 | 0.153* | 1.000† |
| w/o CWE-neg | 0.965 | 0.0484 | 0.0553 | 0.024 |
| det-only | 0.969 | 0.060 | 0.062 | — |
| cwe-only | 0.971 | 0.040 | 0.046 | 0.034 |
| loc-only | 0.964 | 0.038 | 0.047 | — |

*†w/o Stage 1 CWE-F1 = 1.000 is a degenerate single-class prediction (sklearn `zero_division=1`), not better classification.

---

## Citation

```bibtex

```

---

---

## License

This project is licensed under the **MIT License** 

