\# Credit Card Fraud Detection — Imbalanced Classification



A classification project detecting fraudulent transactions in a highly imbalanced dataset (0.17% fraud rate).



\## Dataset

Uses the Credit Card Fraud Detection dataset from Kaggle:

https://www.kaggle.com/mlg-ulb/creditcardfraud



Download `creditcard.csv` and place it in the project root before running the notebook.

(Not included in this repo — file exceeds GitHub's 100MB limit.)



\## Approach

\- Established why accuracy is misleading on imbalanced data (a "predict nothing" baseline scores 99.8%)

\- Compared class weighting vs. SMOTE oversampling to handle the 0.17% fraud rate

\- Compared Logistic Regression vs. Random Forest

\- Tuned decision threshold to balance precision vs. recall based on business tradeoffs



\## Results

| Approach | Precision | Recall | PR-AUC |

|---|---|---|---|

| Logistic Regression | 0.82 | 0.55 | - |

| Class-weighted LR | 0.05 | 0.93 | - |

| SMOTE + Logistic Regression | 0.13 | 0.91 | - |

| \*\*SMOTE + Random Forest\*\* | \*\*0.62\*\* | \*\*0.89\*\* | \*\*0.84\*\* |



Final model: Random Forest trained on SMOTE-balanced data, achieving strong recall (catching 89% of fraud)

while keeping false alarms manageable (54 out of \~57,000 legitimate transactions).



\## Tools

Python, pandas, scikit-learn, imbalanced-learn (SMOTE), matplotlib

