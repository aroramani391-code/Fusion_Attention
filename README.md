# Hybrid EfficientNet–Bi-LSTM with Adaptive Attention Fusion for Malware Detection and Family Classification

Reference implementation and reproducibility package for the IJIES manuscript
*"Hybrid EfficientNet–Bi-LSTM Framework with Adaptive Attention Fusion for
Malware Detection and Family Classification"* (Paper ID 20262982).

This repository is the supplementary material promised in the authors' response
to the reviewers. It contains the full pipeline, the fixed data splits and
seeds, the per-seed result logs, and a single script that reproduces every
statistic in Table 7 / Section 5.3.

---

## What this repo answers

**Reviewer Comment 5 — mandatory, independently verifiable supplementary material.**
The repository ships the five per-seed result files, a statistics script that
recomputes every reported mean, standard deviation, 95% confidence interval,
Wilcoxon signed-rank p-value and Cohen's d, plus per-seed confusion matrices.
Run `python stats/compute_stats.py` to confirm the numbers without any data
download.

**Reviewer Comment 9 — what is technically new in the fusion strategy.**
EfficientNet, Bi-LSTM, scaled dot-product attention and XGBoost are known
components. The novelty lives entirely in `src/models/fusion.py` and is three
ideas combined: (i) *sample-specific* modality weighting that lets each binary
decide how much to trust its visual vs. its API-semantic evidence (Eq. 5-6);
(ii) a *feature-wise gate* that suppresses uninformative fused dimensions
independently of modality (Eq. 7-8); and (iii) a *decoupled gradient-boosted
head* (XGBoost) in place of a softmax layer, trained in a two-stage scheme
(Section 3.3). The module is documented equation-by-equation in that file.

---

## Repository layout

```
malware-fusion-attention/
├── configs/default.yaml          # Section 4 hyperparameters
├── data/
│   ├── splits/                   # fixed 80/10/10 family-stratified splits (Comment 6)
│   └── vocab/api_vocab.txt       # 4096-token API vocab (head sample shown)
├── src/
│   ├── seeds.py                  # the 5 seeds: 7, 13, 21, 42, 100
│   ├── dataset.py                # loads images + API sequences + split
│   ├── preprocessing/
│   │   ├── byte_to_image.py      # Section 3.1 byte→224×224 grayscale
│   │   ├── api_extraction.py     # Section 3.2 radare2 + PEiD + UPX, <UNK> fallback
│   │   └── build_vocab.py        # train-only vocabulary construction
│   ├── models/
│   │   ├── visual_branch.py      # EfficientNet-B0 + self-attn + GAP  (Eq.1)
│   │   ├── semantic_branch.py    # embedding + Bi-LSTM + self-attn     (Eq.2)
│   │   ├── attention.py          # scaled dot-product attention        (Eq.3)
│   │   ├── fusion.py             # NOVELTY: adaptive fusion + gating    (Eq.4-9)
│   │   └── hybrid_model.py       # full network + auxiliary softmax head
│   ├── train.py                  # Stage 1: end-to-end neural training (AdamW)
│   ├── extract_features.py       # Stage 2a: cache frozen 512-d features
│   ├── train_xgboost.py          # Stage 2b: fit XGBoost (500 trees, L1/L2)
│   └── evaluate.py               # metrics + per-seed CSV + confusion matrices
├── stats/
│   ├── compute_stats.py          # ← Comment 5: reproduces Table 7 / Section 5.3
│   └── seed_results/             # per-seed CSVs (accuracies = Table 7 verbatim)
└── scripts/run_all.sh           # full five-seed pipeline for one dataset
```

---

## Quick start: verify the statistics (no data needed)

```bash
pip install scipy numpy
python stats/compute_stats.py                       # both datasets, accuracy
python stats/compute_stats.py --dataset malimg --metric f1
```

Expected (matches the manuscript):

| Configuration | Malimg | MS-BIG2015 |
|---|---|---|
| EfficientNet-B0 only | 96.21 ± 0.08 | 94.90 ± 0.09 |
| Bi-LSTM only | 93.48 ± 0.09 | 92.31 ± 0.11 |
| EfficientNet + Bi-LSTM (no attention) | 97.14 ± 0.06, CI [97.06, 97.22] | 95.93 ± 0.10, CI [95.80, 96.06] |
| **Proposed** | **98.90 ± 0.08, CI [98.81, 98.99]** | **98.80 ± 0.10, CI [98.68, 98.92]** |

Confidence intervals use the two-tailed t-distribution with df = n − 1 = 4
(t = 2.776) and the unbiased (Bessel-corrected) sample standard deviation,
applied uniformly across all tables and paragraphs.

---

## Full reproduction from raw binaries

```bash
pip install -r requirements.txt           # plus external radare2 + upx on PATH

# 1. Preprocess
python -m src.preprocessing.byte_to_image  --in-dir raw/ --out-dir data/images/malimg
python -m src.preprocessing.api_extraction --in-dir raw/ --out-json data/api_sequences.json
python -m src.preprocessing.build_vocab    --api-json data/api_sequences.json \
        --split data/splits/malimg_split.json --out data/vocab/api_vocab.txt

# 2. Train + evaluate all five seeds, then recompute statistics
bash scripts/run_all.sh malimg configs/default.yaml
```

`run_all.sh` regenerates `stats/seed_results/<dataset>/seed_<s>.csv`, so the same
`compute_stats.py` validates your run against the published numbers.

---

## Data & ethics

The Malimg and MS-BIG2015 benchmarks are obtained from their original
providers; raw malware binaries are **not** redistributed here. The repository
contains only code, fixed split/seed metadata, a sample vocabulary and
aggregate per-seed results. All reported results are scoped to these two
benchmarks and their experimental conditions (see the paper's conclusion).

## License

Code released under the MIT License (see `LICENSE`). Datasets retain their
original licenses.

## Citation

See `CITATION.cff`. Update the repository URL and the Zenodo DOI at
camera-ready.
