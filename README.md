<div align="center">

# PTAC

**Protein Thermal Adaptation Classifier (PTAC)**

*A dual-backbone fusion model for classifying proteins into mesophiles, thermophiles, and psychrophiles.*

</div>

---

<details open>
<summary><b>Contents</b></summary>

- [Overview](#overview)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Performance](#performance)
- [Project Structure](#project-structure)
- [Usage](#usage)
  - [Download Backbone Models](#1-download-backbone-models-required)
  - [Train](#2-train)
  - [Test](#3-test)
  - [Predict](#4-predict)
- [Released Weights](#released-weights)
- [Notes](#notes)

</details>

---

## Overview
### Dataset

PTAC uses 2,400 protein records split into [1,920 training records](data/train.csv) and [480 test records](data/test.csv). Each CSV has three columns, `id` (record identifier), `seq` (amino acid sequence), and `label` (integer class).

| Label | Class | Training | Test | Total |
|:-----:|:------|---------:|-----:|------:|
| `0` | Mesophile (嗜温) | 637 | 156 | 793 |
| `1` | Thermophile (嗜热) | 746 | 170 | 916 |
| `2` | Psychrophile (嗜冷) | 537 | 154 | 691 |
| | **Total** | **1,920** | **480** | **2,400** |

**Data correction.** The [previous training file](https://github.com/sjc88661/PTAC/blob/65d9ac3023e5aff32ee5c9d2377465d6f3161f79/data/train.csv) ended partway through record 1,496 (`sp_Q47Z40_236|2`). We restored the full sequence and label for that record and the 424 subsequent records from an archived copy. All 425 affected records belong to class `2`. The first 1,495 records and the test file are unchanged. If you downloaded the earlier version, replace `data/train.csv` before training or evaluating the model.

**Source and split.** The combined data match the [sequence collection published by Huang et al.](https://github.com/ailanhuang/A-machine-learning-model-for-psychrophilic-proteins/blob/717977b8ef20df4b8fe679f66d918b5230b19f2c/Protein%20sequences) by original identifier, sequence, class, and multiplicity. The source file groups records by class. PTAC's split follows the archived PTAC files, whose IDs and labels match the archived prediction tables in order. No input checksum from the final manuscript run is available to verify that exact file version.

The counts above include repeated sequences from the source. Training contains 1,918 distinct sequences and testing contains 479. No identical sequence occurs in both splits. Two pairs of identical sequences have conflicting class labels in the source. We retained the original labels. The classes describe temperature adaptation using source annotations. Approximate growth ranges are 20–45 °C for mesophiles, 45–80 °C for thermophiles, and −15–20 °C for psychrophiles. Individual protein melting temperatures are not supplied.

Huang A, Lu F, Liu F. Discrimination of psychrophilic enzymes using machine learning algorithms with amino acid composition descriptor. *Frontiers in Microbiology*. 2023;14:1130594. [DOI 10.3389/fmicb.2023.1130594](https://doi.org/10.3389/fmicb.2023.1130594).

**File integrity.** Compare the SHA-256 checksums below with the raw CSV downloads (UTF-8, LF line endings). Converting line endings changes the checksums.

```text
13ee13a14e4126b7c9600f16d47e002c4c75b6768905491794f0f65bee03ea4e  data/train.csv
f8e3e54da1f088f6b93190a1b6c47d311411dd2310b70e3143c8ecbada0d6ada  data/test.csv
```

### Architecture

PTAC combines **two frozen protein language models** with a **trainable BiGRU fusion head**:

| Component | Model | Hidden Dim |
|:----------|:------|:----------:|
| Backbone 1 | [`ProtT5-XL-UniRef50`](https://huggingface.co/Rostlab/prot_t5_xl_uniref50) | 1024 |
| Backbone 2 | [`ProPrime_650M_OGT_Prediction`](https://huggingface.co/AI4Protein/ProPrime_650M_OGT_Prediction) | 1280 |
| Fusion Head | BiGRU → Attention Pooling → MLP | 512 |

> **Why two models?** ProtT5 provides general-purpose protein representations, while ProPrime is specifically pre-trained for optimal growth temperature (OGT) prediction. Their token-level hidden states are fused via BiGRU to capture complementary signals.

---

## Installation

### Requirements

- **Python** ≥ 3.9
- **CUDA-capable GPU** recommended (CPU supported but slow)
- **Disk** ~8 GB for backbone models

```bash
git clone https://github.com/sjc88661/PTAC.git
cd PTAC

# Install dependencies
pip install -r requirements.txt

# Download backbone models (~7.5 GB)
# (If you're in a region with limited Hugging Face access, use the mirror:)
#   Windows:  set HF_ENDPOINT=https://hf-mirror.com && python scripts/download_backbones.py
#   Linux:    HF_ENDPOINT=https://hf-mirror.com python scripts/download_backbones.py
python scripts/download_backbones.py
```

---

## Quick Start

Predict thermal classes for your own sequences in 3 steps:

```bash
# 1. Prepare input (CSV with columns: id,seq)
#    Linux: head examples/example_test.csv
#    Windows: Get-Content examples/example_test.csv -Head 5

# 2. Run prediction
python predict/predict.py \
  --input_path examples/example_test.csv \
  --input_type csv \
  --ckpt_dir train/fusion_out \
  --out_dir my_predictions

# 3. View results
#    Linux: cat my_predictions/predictions_ensemble.csv
#    Windows: Get-Content my_predictions/predictions_ensemble.csv
```

> Supports **CSV** and **FASTA** input. See [Predict](#4-predict) for full options.

---

## Performance

### Manuscript-reported independent-test results

The values below reproduce the manuscript's Table 1 and Supplementary Table S1 at their reported precision. The manuscript's ACC, macro F1 and MCC match the rounded averages in a candidate summary of five models; those averages should not be interpreted as metrics from probability-averaged ensemble predictions. The link between the manuscript run, the candidate result files, and the released checkpoints is still being verified.

| Metric (Table 1) | Manuscript value |
|:---|---:|
| Accuracy (ACC) | 94.9% |
| Macro F1 | 94.8% |
| MCC | 92.5% |
| Specificity (SP) | 95.0% |
| Precision (PRE) | 94.8% |
| AUROC | 99.2% |
| AUPRC | 98.0% |

| Class (Supplementary Table S1) | F1 |
|:---|---:|
| Mesophilic (嗜温) | 92.2% |
| Thermophilic (嗜热) | 98.9% |
| Psychrophilic (嗜冷) | 93.3% |

### Repository summary and unresolved differences

The existing [`results/test_metrics_summary.csv`](results/test_metrics_summary.csv) records the following means. It is retained as an existing result file, not rewritten to match the manuscript. The manuscript's Table 1 reports SP as 95.0% and PRE as 94.8%, whereas this summary reports macro SP as 97.4962% and macro PRE as 94.9824%. The manuscript's Supplementary Table S1 reports PRE as 95.0%. These differences and the exact experiment/checkpoint provenance require verification before choosing a single value.

| Metric | Repository summary mean |
|:---|---:|
| ACC | 0.949167 |
| MCC | 0.924808 |
| Macro sensitivity | 0.948245 |
| Macro specificity | 0.974962 |
| Macro precision | 0.949824 |
| Macro F1 | 0.947853 |
| Macro AUROC | 0.991738 |
| Micro AUROC | 0.993130 |
| Macro AUPRC | 0.980289 |
| Micro AUPRC | 0.987346 |

The previously displayed per-class F1 values 95.88%, 94.31%, and 94.18% did not have a traceable source in the records inspected and have been replaced above by the manuscript-reported values. Visual artifacts are available in [`results/`](results/); their connection to the manuscript run remains to be confirmed.

---

## Project Structure

```text
PTAC/
├── data/                         # Training and independent test datasets
├── examples/                     # Example input and prediction output
├── predict/
│   └── predict.py                # Predict thermal adaptation classes
├── results/                      # Evaluation results and case studies
├── scripts/
│   └── download_backbones.py     # Download the two backbone models
├── test/
│   └── test.py                   # Evaluate the trained models
├── train/
│   ├── train.py                  # Train the fusion head
│   └── fusion_out/               # Released fusion head checkpoints
├── requirements.txt
└── README.md
```

---

## Usage

### 1. Download Backbone Models (Required)

```bash
python scripts/download_backbones.py
```

This creates two local directories:

| Directory | Source | Size |
|:---|:---|---:|
| `prot_t5_xl_uniref50/` | `Rostlab/prot_t5_xl_uniref50` | ~5 GB |
| `ProPrime_650M_OGT_Prediction/` | `AI4Protein/ProPrime_650M_OGT_Prediction` | ~2.5 GB |

> ⚠️ These directories are **not** included in the repository due to size limits.

### 2. Train

Train the fusion head with 5-fold cross-validation:

```bash
python train/train.py \
  --train_csv data/train.csv \
  --prott5_model_path prot_t5_xl_uniref50 \
  --proprime_model_path ProPrime_650M_OGT_Prediction \
  --mode bigru-fusion \
  --out_dir train/fusion_out
```

<details>
<summary><b>Key training options</b></summary>

| Flag | Default | Description |
|:---|:---|:---|
| `--epochs` | 20 | Max training epochs |
| `--patience` | 7 | Early stopping patience |
| `--lr` | 1e-4 | Learning rate |
| `--batch_size` | 8 | Batch size per GPU |
| `--k_folds` | 5 | Number of CV folds |
| `--fp16` | — | Enable AMP mixed precision |
| `--use_cache` | — | Cache backbone embeddings to disk |
| `--tensorboard` | — | Log to TensorBoard |

</details>

### 3. Test

Evaluate all 5 folds on the test set:

```bash
python test/test.py \
  --test_csv data/test.csv \
  --train_csv data/train.csv \
  --prott5_model_path prot_t5_xl_uniref50 \
  --proprime_model_path ProPrime_650M_OGT_Prediction \
  --mode bigru-fusion \
  --ckpt_dir train/fusion_out \
  --out_dir results/test_out
```

Output includes per-fold and ensemble metrics, ROC/PR curves, confusion matrices, and t-SNE/UMAP visualizations.

### 4. Predict

```bash
# From CSV
python predict/predict.py \
  --input_path your_sequences.csv \
  --input_type csv \
  --ckpt_dir train/fusion_out \
  --prott5_model_path prot_t5_xl_uniref50 \
  --proprime_model_path ProPrime_650M_OGT_Prediction \
  --mode bigru-fusion \
  --out_dir pred_output

# From FASTA
python predict/predict.py \
  --input_path your_sequences.fasta \
  --input_type fasta \
  --ckpt_dir train/fusion_out \
  --out_dir pred_output
```

**Output files:**

| File | Description |
|:---|:---|
| `predictions_per_fold.csv` | Per-fold probabilities and predictions |
| `predictions_ensemble.csv` | **Mean-ensemble** probabilities and final prediction |

---

## Released Weights

The repository includes 5 pre-trained fusion head checkpoints:

```
train/fusion_out/
├── best_head_fold_1.pt    (13.5 MB)
├── best_head_fold_2.pt    (13.5 MB)
├── best_head_fold_3.pt    (13.5 MB)
├── best_head_fold_4.pt    (13.5 MB)
└── best_head_fold_5.pt    (13.5 MB)
```

Each checkpoint contains both the model `state_dict` and training `args` for reproducibility.

---

## Notes

- The two backbone models (`ProtT5` / `ProPrime`) are **not included** — download them via `scripts/download_backbones.py`.
- `results/` contains curated summary artifacts; full raw evaluation outputs are generated by `test/test.py`.
- Input can be **CSV** (`id,seq`) or **FASTA** format.
- For large-scale prediction, enable `--use_cache` and `--fp16` to reduce memory usage and speed up repeated runs.

---

