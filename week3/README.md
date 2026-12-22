# Week 3: Who Will Be Readmitted to Hospital?

🚧 **In progress:** data cleaning and the patient split are done. Modeling is next.

A classifier that predicts which diabetes patients will return to hospital within 30 days, built on messy, real-world data.

**Notebook:** [Week3_Hospital_Readmissions.ipynb](Week3_Hospital_Readmissions.ipynb)

## 🎯 Goal and success criteria

💼 **Business goal:** help a hospital spot high-risk patients *before* they go home, so staff can focus follow-up care where it matters most.

🤖 **ML goal:** predict readmission within 30 days, and choose the model and threshold by recall, precision and ROC AUC, not accuracy.

📋 These targets are set before the final evaluation on the test set:

| Criterion | Target | Result |
|---|---|---|
| Beats the baseline | Catches patients that "nobody comes back" misses (88% accuracy, **0** caught) | Pending |
| Recall | ≥ **60%** of 30-day readmissions caught | Pending |
| Precision | ≥ **1.5x** the overall readmission rate | Pending |
| ROC AUC | ≥ **0.65** | Pending |
| No data leakage | No patient in more than one set | ✅ Met |
| Explainable | Top drivers make medical sense (SHAP) | Pending |
| Fairness | Recall compared across racial groups | Pending |

## The data

101,766 hospital stays from 130 US hospitals, 1999-2008. **11.2%** led to a readmission within 30 days.

## Key decisions so far

| Problem | Decision |
|---|---|
| 2,423 stays ended in death or hospice | Removed, leaving 99,343 stays. Hospice is a judgment call. |
| `weight` is 97% missing | Dropped |
| `A1Cresult` is 83% missing | Kept. A blank most likely means "not tested", and that group returns more often (11.4% vs about 10%). |
| `readmitted` contains the answer | Dropped to prevent target leakage |
| More than 700 codes in each diagnosis column | Grouped into body systems |
| 16,773 patients have more than one stay | Split by patient (60/20/20), so nobody is in two sets |
| Race could introduce bias | Kept out of the features, saved for a fairness check |

## Tools

Python · Pandas · scikit-learn · XGBoost · SHAP · Google Colab · GitHub

**Data:** [Diabetes 130-US Hospitals, 1999-2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (UCI Machine Learning Repository).
