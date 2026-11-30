# Practice 05 — Variant C

## Class Imbalance

This practice compares three ways to classify data when one class is much smaller than the other.

- Baseline Logistic Regression
- Logistic Regression with balanced class weights
- Logistic Regression with random oversampling

## Dataset

The public [Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) dataset is included with scikit-learn. We keep 357 benign samples and 25 randomly selected malignant samples to create an educational class imbalance of about 1:14. **The original dataset has a different class distribution.**

## Methods

The notebook uses five stratified train/test splits and compares precision, recall, F1, PR-AUC and balanced accuracy. Oversampling is applied only to training data. Results are displayed for every split and as mean and standard deviation.

## Files

- `notebooks/Practice_05_Variant_C.ipynb` — complete experiment and written explanation
- `requirements.txt` — dependency versions for a Colab-compatible environment

## Run

Open the notebook in Google Colab and choose **Runtime → Restart session and run all**.

## Conclusion

Use the output table to choose the correction method with the best balance of minority recall, F1 and precision. Using the same splits for each method makes the comparison fairer, but the small minority sample can make scores unstable.
