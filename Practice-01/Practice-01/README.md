# Practice 01 — Variant C: Reproducible Environment and Exploratory Data Analysis

## Objective
Create a reproducible Python environment, choose an open dataset, explore its structure, and document every feature. **Only Variant C is covered.**

## Dataset and why I chose it
**Breast Cancer Wisconsin (Diagnostic)** from the **UCI Machine Learning Repository**. It contains **569 samples**, **30 numeric features**, and a binary diagnosis label (**0 = malignant, 1 = benign**). Measurements describe cell nuclei extracted from digitized breast-mass images. This is a good learning dataset for a **possible future classification project**: it has well-documented features, is small enough for Colab, and can later be used to compare classifiers and feature-selection methods. This is a *proposed* future project direction, not a confirmed project topic.

- Official source: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- Dataset DOI: https://doi.org/10.24432/C5DW2B
- UCI license: CC BY 4.0 (cite/attribute the source)
- Data access: `sklearn.datasets.load_breast_cancer` (bundled copy of the UCI dataset; no download or CSV upload needed)
- **Educational use only:** this project is not a clinical diagnostic tool.

## Project structure
```
Practice-01/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Practice_01_Variant_C.ipynb
└── data/
    └── data_dictionary.csv
```

## Reproducible setup
Recommended: Python 3.11–3.13. Exact direct dependency versions are pinned in `requirements.txt` and were tested in a Python 3.13 environment. Subdependencies may vary by platform; a fully frozen environment would require a platform-specific lock file.

**On local machine:**
```bash
python -m venv .venv
source .venv/bin/activate      # macOS/Linux
python -m pip install -r requirements.txt
jupyter notebook              # or open the notebook in VS Code
```
**On Google Colab:** upload the notebook and run its first cell. It installs the pinned requirements. Restart the runtime if prompted, then use **Runtime → Restart session and run all**. The notebook prints actual installed versions.

## What the notebook shows
1. Dataset shape and types
2. First five rows, missing values, duplicate rows
3. Class distribution
4. Summary statistics and simple graphs
5. A complete data dictionary (30 features + target)
6. Conclusions about dataset readiness and next steps

## Results / conclusion
The dataset has 569 rows, 30 numeric predictors and two target classes. Its bundled copy contains no missing feature values. The notebook shows class balance, summary statistics and visualizations; some features have very different numeric scales, so scaling will be useful in distance-sensitive models. A later classification project should use a held-out test set and fit preprocessing on training data only. **Practice 1 is exploratory; no model is trained here.**

## Data dictionary
See [`data/data_dictionary.csv`](data/data_dictionary.csv) for all 30 attributes and the target. The original dataset defines ten base measurements; each appears as a mean, standard error, and worst measurement.

## Semester reuse
- Keep future practices in separate folders (`Practice-02`, `Practice-03`, etc.).
- Record experiment results and conclusions in their notebooks.
- Update dependencies deliberately when adding new libraries.

## Attribution
Wolberg, W. H., Street, W. N., and Mangasarian, O. L. **Breast Cancer Wisconsin (Diagnostic)** [Dataset]. UCI Machine Learning Repository. DOI: 10.24432/C5DW2B.
