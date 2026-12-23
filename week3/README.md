# Week 3: Who Will Be Readmitted to Hospital?

A classifier that predicts which diabetes patients will return to hospital within 30 days, built on messy, real-world data.

🔗 **[Interactive dashboard](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week3/)** · 📓 [Open the notebook](Week3_Hospital_Readmissions.ipynb)

## 👀 Week 3 at a glance

[![Week 3 overview](week3_overview.png)](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week3/)

## 🎯 Goal and success criteria

💼 **Business goal:** help a hospital spot high-risk patients *before* they go home, so staff can focus follow-up care where it matters most.

🤖 **ML goal:** predict readmission within 30 days, and choose the model and threshold by recall, precision and ROC AUC, not accuracy.

📋 I set these targets **before** scoring the test set. Results are from the test set unless noted:

| Criterion | Target | Result |
|---|---|---|
| Beats the baseline | Catches patients that "nobody comes back" misses (88% accuracy, **0** caught) | ✅ **1,412** of 2,334 caught |
| Recall | ≥ **60%** of 30-day readmissions caught | ✅ **60.5%** |
| Precision | ≥ **1.5x** the overall readmission rate (17.6% here) | ✅ **18.0%** |
| ROC AUC | ≥ **0.65** | ✅ **0.667** |
| No data leakage | No patient in more than one set | ✅ 0 patients shared |
| Explainable | Top drivers make medical sense (SHAP) | ✅ Past hospital stays matter most |
| Fairness | Recall compared across racial groups | ⚠️ Checked on validation. Smaller groups had too few patients to judge. |

## The data

101,766 hospital stays from 130 US hospitals, 1999-2008. **11.2%** led to a readmission within 30 days.

## How it works

![Week 3 pipeline](week3_pipeline.png)

```mermaid
flowchart LR
    A["1. Raw data<br/>101,766 stays<br/><i>Pandas</i>"] --> B["2. Clean<br/>99,343 stays<br/><i>Pandas</i>"]
    B --> C["3. Features<br/>147 columns<br/><i>get_dummies</i>"]
    C --> D["4. Split by patient<br/>60 / 20 / 20<br/><i>scikit-learn</i>"]
    D --> E["5. Train<br/>LogReg + XGBoost"]
    E --> F["6. Threshold<br/>0.48, on validation"]
    F --> G["7. Explain and check<br/>SHAP, fairness"]
    G --> H["8. Final test<br/>used once"]
```

[![Week 3 dashboard](week3_dashboard.png)](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week3/)

## Key findings
- **The model helps, within limits.** On new patients it caught **1,412 of 2,334** returns (**60.5%**), about **50% more** than flagging the same number at random.
- **Past hospital stays are the strongest signal.** **37%** of stays by patients with 5 or more stays in the past year led to a quick return, against **9%** for patients with none.
- **Data matters more than the model.** XGBoost beat Logistic Regression only slightly, so better data would probably help more than a more complex model.
- **Fairness is only partly answered.** Recall was close for the two largest racial groups, but the others had too few returns to judge.

## Results

**Comparing models** (validation set, threshold 0.5):

| Model | Accuracy | Precision | Recall | ROC AUC |
|---|---|---|---|---|
| Logistic Regression | 0.662 | 0.190 | 0.556 | 0.670 |
| **XGBoost** | 0.657 | **0.194** | **0.589** | **0.679** |

**Final model:** XGBoost at threshold **0.48**. I chose it on the validation set, where it met both the recall and precision targets with some room.

| Test set | Recall | Precision | ROC AUC | Caught | Flagged |
|---|---|---|---|---|---|
| XGBoost at 0.48 | **0.605** | **0.180** | **0.667** | 1,412 of 2,334 | 7,860 of 19,904 |

It finds about **50% more** returning stays than flagging the same number at random. About 4 in 5 flags are false alarms, so it suits a low-cost follow-up, such as a phone call.

## What drives the predictions

![SHAP chart of the top features](shap_summary.png)

Each dot is one hospital stay. Red means a high value and blue means a low value. More hospital stays in the past year push the risk score up the most. SHAP explains what the model used, not what causes a return.

## What I did
| Step | Work |
|---|---|
| Profile | Missing values, repeat patients, and how often patients return |
| Clean | Removed death and hospice stays, labelled blanks, dropped columns that were mostly empty or gave away the answer |
| Features | Grouped diagnosis codes into body systems, turned text into 147 number columns |
| Split | 60/20/20 by patient, so nobody is in two sets |
| Train | Logistic Regression as a simple first model, then XGBoost, both giving quick returns more weight |
| Decide | Compared 9 thresholds on the validation set and chose 0.48 |
| Explain | SHAP for the top drivers, recall by race for fairness |
| Test | Scored the test set once, after every choice was locked |

## Limits

- Recall and precision met their targets only narrowly.
- Recall was 0.635 for Caucasian and 0.610 for African American patients. Other groups had only 17 to 44 returns each, too few to judge fairness.
- The data is from 1999-2008 and has no information on support at home or whether patients take their medicine.
- This is a learning project, not a tool for real medical decisions.

## Key decisions

| Problem | Decision |
|---|---|
| 2,423 stays ended in death or hospice | Removed, leaving 99,343 stays. Hospice is a judgment call. |
| `weight` is 97% missing | Dropped |
| `A1Cresult` is 83% missing | Kept. A blank most likely means "not tested", and that group returns more often (11.4% vs about 10%). |
| `readmitted` contains the answer | Dropped to prevent target leakage |
| More than 700 codes in each diagnosis column | Grouped into body systems |
| 16,773 patients have more than one stay | Split by patient (60/20/20), so nobody is in two sets |
| Race could introduce bias | Kept out of the features, used only for a fairness check |
| Only 1 stay in 9 leads to a quick return | Gave those stays more weight in training |

## Tools

Python · Pandas · scikit-learn · XGBoost · SHAP · Plotly · Google Colab · GitHub

**Data:** [Diabetes 130-US Hospitals, 1999-2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (UCI Machine Learning Repository).
