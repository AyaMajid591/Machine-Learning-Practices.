# Practice 1 — Machine Learning

**Student:** Aya Majid

**Variant:** C

## Objective

Set up a reproducible Python environment and perform
exploratory data analysis on an open-source dataset.

## Dataset

Dataset: Breast Cancer Wisconsin (Diagnostic)

Source: UCI Machine Learning Repository

Link: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

The dataset contains 569 samples, 30 numerical features,
and one target column.

## Why I Chose This Dataset

I chose this dataset because it is suitable for learning
machine learning classification.

For my future project, I want to explore how different
machine learning algorithms classify tabular data.

This project is for educational purposes only.

## Environment

I used Google Colab because it provides a Python environment
with Jupyter notebooks and allows me to run Python code online.

The installed dependency versions are saved in requirements.txt.

## Data Analysis

I performed the following tasks:

1. Loaded the dataset.
2. Displayed the first five rows.
3. Checked data types and missing values.
4. Calculated descriptive statistics.
5. Created two graphs.
6. Documented the dataset features.

## Observations

1. The diagnosis classes are not perfectly balanced.
2. The numerical features have different distributions.
3. Feature scaling may be useful for future ML models.

## Data Dictionary

| Feature | Type | Description |
|---|---|---|
| mean radius | Numeric | Distance from center to perimeter |
| mean texture | Numeric | Variation in grayscale values |
| mean perimeter | Numeric | Boundary length of the nucleus |
| mean area | Numeric | Area of the nucleus |
| mean smoothness | Numeric | Variation in radius lengths |
| mean compactness | Numeric | Shape compactness |
| mean concavity | Numeric | Severity of concave sections |
| mean concave points | Numeric | Number of concave portions |
| mean symmetry | Numeric | Symmetry of the nucleus |
| mean fractal dimension | Numeric | Complexity of nucleus boundary |
| radius error | Numeric | Distance from center to perimeter |
| texture error | Numeric | Variation in grayscale values |
| perimeter error | Numeric | Boundary length of the nucleus |
| area error | Numeric | Area of the nucleus |
| smoothness error | Numeric | Variation in radius lengths |
| compactness error | Numeric | Shape compactness |
| concavity error | Numeric | Severity of concave sections |
| concave points error | Numeric | Number of concave portions |
| symmetry error | Numeric | Symmetry of the nucleus |
| fractal dimension error | Numeric | Complexity of nucleus boundary |
| worst radius | Numeric | Distance from center to perimeter |
| worst texture | Numeric | Variation in grayscale values |
| worst perimeter | Numeric | Boundary length of the nucleus |
| worst area | Numeric | Area of the nucleus |
| worst smoothness | Numeric | Variation in radius lengths |
| worst compactness | Numeric | Shape compactness |
| worst concavity | Numeric | Severity of concave sections |
| worst concave points | Numeric | Number of concave portions |
| worst symmetry | Numeric | Symmetry of the nucleus |
| worst fractal dimension | Numeric | Complexity of nucleus boundary |
| target | Categorical | Diagnosis: 0 = malignant, 1 = benign |

## How to Run

1. Install Python 3.11 or newer.
2. Create a virtual environment:

   python -m venv .venv

3. Activate the environment and install dependencies:

   pip install -r requirements.txt

4. Open the notebook in Jupyter or Google Colab.
5. Run all cells.

## Conclusion

This practice helped me understand how to prepare
a Python environment, explore data, visualize features,
and organize a machine learning project.
