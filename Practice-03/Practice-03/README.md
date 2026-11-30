# Practice 03 — Variant C

## Topic
Custom transformer compatible with scikit-learn Pipeline.

## Dataset
Breast Cancer Wisconsin (Diagnostic), loaded from scikit-learn (original source: UCI Machine Learning Repository).

## What I did
1. Created a `RadiusRatioTransformer` using `BaseEstimator` and `TransformerMixin`.
2. Added the transformer to a pipeline with missing-value handling, scaling, and Logistic Regression.
3. Wrote two tests to check correct behavior on new data.
4. Tested processing speed on larger datasets by repeating training rows.

## Run
Open `notebooks/Practice_03_Variant_C.ipynb` in Google Colab and select **Runtime → Run all**.

The new `radius_ratio` feature is calculated as `worst radius / mean radius` and clipped using the training-set 95th percentile. The learned limit is not recalculated on test data.

## Notes
The larger datasets are simulated by repeating rows. They are for performance testing, not for evaluating statistical generalization.
