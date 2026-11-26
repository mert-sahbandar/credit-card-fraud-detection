# Credit Card Fraud Detection

Mini Project 2 for **Special Topics in Artificial Intelligence** (Assoc. Prof. Dr. Seda Karateke), by Mert Sahbandar.

**Research question:** Using only information available when a transaction occurs, how well does class-weighted logistic regression identify fraud in a later time period, compared with a baseline that always predicts "legitimate"?

## Results on the test period

| Method | AP | Precision | Recall | F1 | Frauds caught | False alerts | Missed frauds |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always-legitimate dummy | 0.0013 | 0.000 | 0.000 | 0.000 | 0 | 0 | 75 |
| Class-weighted logistic regression | **0.747** | 0.961 | 0.653 | 0.778 | 49 | 2 | 26 |

- **Primary metric:** average precision (AP), because fraud is very rare. A model that always says "legitimate" is over 99% accurate but catches no fraud.
- **95% bootstrap interval for AP:** 0.643 to 0.853. It is wide because the test period contains only 75 frauds.

![Precision-recall curve on the test period](pr_curve.png)

## Method

- **Data:** 284,807 card transactions from two days in September 2013, including 492 frauds (0.173%).
- **Inputs:** `V1`–`V28` (anonymized PCA features) and `log(1 + Amount)`. `Time` is used only to order and split the data.
- **Split:** ordered by `Time` into 60% training, 20% validation and 20% test. One boundary moved forward by 4 rows so that identical `Time` values stay in one block.
- **Reference method:** `DummyClassifier(strategy="most_frequent")`.
- **Fitted method:** `LogisticRegression` with `class_weight="balanced"` and `StandardScaler`, fitted on training data only. `C = 10` was selected by validation AP.
- **Threshold:** chosen on validation data by maximizing F1, then fixed before the test evaluation.

## Files

| File | Contents |
|---|---|
| `fraud_detection_project.ipynb` | Code with visible outputs, run in Google Colab |
| `fraud_detection_report.pdf` | 2-page report |
| `Credit_Card_Fraud_Detection_Slides.pptx` | Presentation slides |
| `pr_curve.png` | Precision-recall curve from the notebook |
| `requirements.txt` | Library versions used |

## How to run

1. Open `fraud_detection_project.ipynb` in [Google Colab](https://colab.research.google.com) or Jupyter.
2. Choose **Runtime → Run all**. The notebook downloads the dataset automatically and checks its contents.
3. The run takes a few minutes and needs about 100 MB of disk space.

Versions used: Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, Matplotlib 3.10.0. Seed 42 is used for the bootstrap interval.

## Dataset

[Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), collected by Worldline and the Machine Learning Group of Université Libre de Bruxelles (ULB). The data file is not included in this repository; the notebook downloads it.

## Limitations

The data covers only two days in 2013, the test period contains only 75 frauds, and the PCA features cannot be verified or interpreted. The results hold for this benchmark and do not establish performance on current fraud patterns.

## Use of AI tools

The notebook code was written with Claude Opus 5.5 (Anthropic). Claude was also used to draft the report and correct its English. I ran the notebook in Google Colab, checked that its outputs match the report, and studied the methods and results.
