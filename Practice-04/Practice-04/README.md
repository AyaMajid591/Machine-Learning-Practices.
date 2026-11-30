# Practice 04 — Variant C

## Gradient Descent for Linear Regression

This practice implements MSE, its gradient, and gradient descent using NumPy. It compares the model with scikit-learn LinearRegression and explores three learning rates.

## Dataset

Synthetic regression data generated with `make_regression` (300 samples, 3 features, `random_state=42`). We use an 80/20 train/test split and scale features using training data only.

## Files

- `notebooks/Practice_04_Variant_C.ipynb`: full experiment and graphs
- `requirements.txt`: library versions

## How to run

1. Open the notebook in Google Colab.
2. Run all cells from top to bottom.
3. Check the coefficient table, metric table, and two loss graphs.
4. Use **Runtime → Restart session and run all** before submission.

## What I learned

I wrote linear regression training using NumPy instead of using a training function. I calculated MSE and gradients, updated coefficients in a loop, and compared my model with scikit-learn. The models give close results. Higher learning rates may converge faster, but rates that are too high can become unstable.
