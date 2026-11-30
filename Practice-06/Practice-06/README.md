# Practice 06 — Variant C: Russian Text Classification

## Goal
Build a corpus of at least 500 Russian documents and train two sentiment classifiers.

## Source
[RuSentiTweet](https://github.com/sismetanin/rusentitweet), by Smetanin and Komarov, contains Russian tweets with human-annotated sentiment labels. The notebook downloads `rusentitweet_train.csv` from the public repository. Raw data is not redistributed in this submission.

## Labels
The source data was annotated by the dataset creators, not by this student. We use three existing labels: `positive`, `negative`, and `neutral`; other labels (`speech`, `skip`) are excluded to focus on sentiment classification. The notebook removes missing and duplicate texts and verifies that at least 500 documents remain.

## Method
1. Download data and examine label counts.
2. Clean links, usernames, punctuation, and non-Cyrillic symbols while preserving Russian `ё`.
3. Use a basic Russian stop-word list and word/bigram TF-IDF features.
4. Make an 80/20 stratified train/test split.
5. Train Multinomial Naive Bayes and Logistic Regression in separate scikit-learn Pipelines.
6. Compare accuracy, macro F1, training time and a confusion matrix.

## Files
- `notebooks/Practice_06_Variant_C.ipynb`: all code, plots and English explanations
- `requirements.txt`: library dependencies

## Run
Open the notebook in Google Colab and select **Runtime → Run all**. Internet is needed to load the source CSV.

## Limitations
The data is short informal social-media text. This is a three-class subset of a larger labeled corpus. Simple text cleaning removes emoji and may lose sentiment cues. The notebook reports test performance, and larger projects should use a validation set for model selection before a final held-out test.

## Results
Run the notebook and use the printed Macro F1 and Accuracy table as the actual results. Do not insert invented scores.
