# Practice 02 — Variant C: EDA on a Dirty Dataset

This project explores a **synthetically dirtied** copy of the public Breast Cancer Wisconsin (Diagnostic) dataset. The original UCI data is not described as dirty; missing entries, eight duplicate rows, and three extreme values are added in the notebook for this exercise.

## Data source

[UCI Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic). Original data: 569 samples, 30 numeric features, binary diagnosis (`0` malignant, `1` benign in scikit-learn).

## What I did

1. Inspected missing values, duplicates, class balance, and summary statistics.
2. Cleaned deliberately added data problems.
3. Drew boxplots of features across diagnosis groups.
4. Tested three hypotheses using the Mann–Whitney U test with Bonferroni correction.
5. Ranked possible predictors with Spearman correlation.
6. Discussed data leakage risks before future model training.

## How to run

1. Open `notebooks/Practice_02_Variant_C.ipynb` in Google Colab.
2. Run cells in order, or select **Runtime → Restart session and run all**.
3. If libraries are missing, install the versions from `requirements.txt` using `%pip install -r requirements.txt` after uploading the file, or install the required packages directly.

## Main results

The notebook prints all computed test statistics and shows plots. A low p-value shows evidence of group differences, not causation. The feature ranking is exploratory and should be confirmed with evaluation on held-out data.

## Important limitations

The dirty dataset is simulated. Removing duplicates and correcting intentionally added outliers are valid here because their origin is known; these rules should not be applied blindly to real data. This analysis is educational, not medical advice.
