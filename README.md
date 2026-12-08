# Predicting Agile Story Points with Multimodal Transformers

**Comparing DistilBERT and Recurrent Neural Networks**

This repository contains the code, extracted dataset, saved model predictions, and analysis notebook for the Master's thesis *"Predicting Agile Story Points with Multimodal Transformers: Comparing DistilBERT and Recurrent Neural Networks"* (Tilburg University, Data Science & Society).

## Overview

The study evaluates whether fusing Jira issue text with structured metadata available at ticket creation (`Issue Type` and `Priority`) improves story point estimation compared to text-only and sequential baselines on **63,011 issues across 39 open-source projects** from the **TAWOS (v1.1)** dataset (per-project chronological 80/20 split; **12,588** holdout test issues; **5 random seeds**: `0`–`4`).

### Headline Results (Test Set, $n = 12,588$)

| Model | Test MAE (Mean ± SD) | Standardized Accuracy (SA) |
| :--- | :---: | :---: |
| **Multimodal DistilBERT** (Text + Metadata) | **1.894 ± 0.041** | **44.9%** |
| Text-only DistilBERT | 2.012 ± 0.028 | 41.5% |
| LSTM Baseline (Deep-SE) | 2.107 ± 0.028 | 38.7% |

---

## Repository Structure

```text
.
├── notebook.ipynb          # Main training, ablation, and statistical analysis notebook
├── requirements.txt            # Python dependencies
├── README.md
├── data/
│   └── tawos_extracted_data.csv # Pre-extracted TAWOS issue dataset (or .csv.gz)
├── results/                    # Saved test labels (y_test.npy), seed predictions, and logs
└── analysis_out/               # Generated CSV tables and figures
```

## Setup

1. Clone the repository:

   ```bash
   git clone [GitHub Repo URL]
   cd [repo-folder]
   ```

2. Install dependencies (Python 3.10+):

   ```bash
   pip install -r requirements.txt
   ```

---

## Reproducing Results

Open `notebook.ipynb` and check the configuration cell at the top:

* **Reproduce tables, statistical tests, and figures (CPU-friendly, fast):**
  Set `RUN_TRAINING = False` (default) and run all cells. This loads the saved predictions from `results/` and regenerates all evaluation metrics, bootstrap intervals, Wilcoxon tests, and plots into `analysis_out/`.

* **Retrain all models from scratch (CUDA GPU required):**
  Set `RUN_TRAINING = True` and run all cells to train the LSTM baseline, text-only DistilBERT, and multimodal DistilBERT across seeds `0`–`4` on `data/tawos_extracted_data.csv`.

---

## Acknowledgments & Data Source

This project uses the [TAWOS dataset (v1.1)](https://github.com/SOLAR-group/TAWOS), and the LSTM baseline architecture is adapted from Deep-SE.

**Author:** [Your Name] — MSc Data Science & Society, Tilburg University (2026).

### References

Choetkiertikul, M., Dam, H. K., Tran, T., Pham, T., Ghose, A., & Menzies, T. (2019). A deep learning model for estimating story points. *IEEE Transactions on Software Engineering, 45*(7), 637–656. https://doi.org/10.1109/TSE.2018.2792473

Tawosi, V., Al-Subaihin, A., Moussa, R., & Sarro, F. (2022). A versatile dataset of agile open source software projects. In *Proceedings of the 19th International Conference on Mining Software Repositories (MSR '22)* (pp. 707–711). ACM. https://doi.org/10.1145/3524842.3528029

### BibTeX

```bibtex
@article{choetkiertikul2019deep,
  title     = {A Deep Learning Model for Estimating Story Points},
  author    = {Choetkiertikul, Morakot and Dam, Hoa Khanh and Tran, Truyen and Pham, Trang and Ghose, Aditya and Menzies, Tim},
  journal   = {IEEE Transactions on Software Engineering},
  volume    = {45},
  number    = {7},
  pages     = {637--656},
  year      = {2019},
  doi       = {10.1109/TSE.2018.2792473}
}

@INPROCEEDINGS{9796320,
  author={Tawosi, Vali and Al-Subaihin, Afnan and Moussa, Rebecca and Sarro, Federica},
  booktitle={2022 IEEE/ACM 19th International Conference on Mining Software Repositories (MSR)}, 
  title={A Versatile Dataset of Agile Open Source Software Projects}, 
  year={2022},
  pages={707-711},
  doi={10.1145/3524842.3528029}}
```
