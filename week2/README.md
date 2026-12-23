# Week 2: Will This Loan Default?

My first machine learning project: a classifier that predicts which bank loans will default. I chose the model and decision threshold by business cost, not accuracy alone.

🔗 **[Interactive dashboard](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week2/)** · 📓 [Open the notebook](Week2_Loan_Default_ML.ipynb)

## 👀 Week 2 at a glance

[![Week 2 overview](week2_overview.png)](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week2/)

## 🎯 Goal and success criteria

💼 **Business goal:** help a bank flag risky loans *before* approval, so it loses less money to defaults without turning away too many good customers.

🤖 **ML goal:** predict whether a loan will default, and choose the model and threshold by business cost, not accuracy alone.

📋 I set these criteria **before** evaluating the models:

| Criterion | Target | Result | Met? |
|---|---|---|---|
| Beats the baseline | Better than "approve everyone" (70% accuracy, **0** defaults caught) | **0.736** accuracy, **58** defaults caught | ✅ |
| Recall | ≥ **70%** of defaults caught | **77.3%** (58 of 75) | ✅ |
| Precision | ≥ **50%** of flagged loans are real defaults | **54.2%** | ✅ |
| ROC AUC | ≥ **0.75** | **0.80** | ✅ |
| Explainable | Top drivers make business sense | Coefficient and importance charts | ✅ |
| Responsible AI | No sensitive features | Dropped `personal_status` and `foreign_worker` | ✅ |
| Threshold documented | Chosen by business cost | **0.5** chosen. **0.4** is cost-optimal (**133** vs **134**) but drops precision to **49%**. | ✅ |

## How it works

![Week 2 pipeline](week2_pipeline.png)

```mermaid
flowchart LR
    A["1. Raw data<br/>1,000 loans<br/><i>Pandas</i>"] --> B["2. Prepare<br/>44 features<br/><i>get_dummies</i>"]
    B --> C["3. Split<br/>750 / 250 stratified<br/><i>scikit-learn</i>"]
    C --> D["4. Scale<br/>fit on train only<br/><i>StandardScaler</i>"]
    D --> E["5. Train<br/>LogReg + Random Forest<br/><i>scikit-learn</i>"]
    E --> F["6. Evaluate<br/>recall, ROC AUC<br/><i>sklearn metrics</i>"]
    F --> G["7. Decide<br/>threshold by cost<br/><i>NumPy, Pandas</i>"]
    G --> H["8. Explain<br/>top drivers<br/><i>Matplotlib</i>"]
```

[![Week 2 dashboard](week2_dashboard.png)](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week2/)

## Key findings
- **The simpler model won.** Logistic Regression caught **58 of 75** defaults, against 49 for Random Forest, with the same accuracy.
- **Checking balance matters most.** **49%** of loans with a balance below 0 defaulted, against **12%** with no known checking account.
- **Bigger and longer loans are riskier.** **52%** of loans over 36 months defaulted, against **21%** of loans up to 12 months.
- **The threshold is a tradeoff.** Lowering it from 0.5 to 0.4 catches 3 more defaults but flags 14 more good customers.

## Results

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | 0.736 | 0.542 | **0.773** | 0.637 | **0.802** |
| Random Forest | 0.736 | 0.551 | 0.653 | 0.598 | 0.787 |

A model that approves every loan scores **70%** accuracy and catches **0** defaults, so I set success criteria first and used recall and ROC AUC to judge the models.

**Decision:** ship Logistic Regression at threshold **0.5**. It catches **58 of 75** defaults and meets all **7** success criteria. With a missed default costing **5x** a false alarm, threshold 0.4 is slightly cheaper (**133** vs **134**), but it drops precision below 50%.

## What I did
| Step | Work |
|---|---|
| Explore | Measured the 30% default rate, then compared purposes and loan lengths |
| Prepare | Dropped 2 sensitive columns, one-hot encoded text into 44 features |
| Split | 750 training and 250 test loans, with the same default rate in both |
| Train | Logistic Regression and Random Forest, both with balanced weights |
| Evaluate | Confusion matrix, precision, recall, F1 and ROC AUC |
| Decide | Compared thresholds with a cost model, where a missed default costs 5x a false alarm |
| Explain | Charted what pushes risk up or down in each model |

⚠️ **Caveat:** I compared thresholds on the test set, so real results may be a little lower. In Week 3 I used a separate validation set to avoid this.

## What I learned

- **Accuracy can mislead** on imbalanced data. Recall shows how many defaults the model catches.
- **`class_weight="balanced"`** raised caught defaults from **40** to **58**.
- **The threshold is a business decision.** I chose it by modeling the cost of each type of error.
- **Explainability matters.** Both models agree on the top drivers: checking balance, loan amount, and duration.
- **Responsible AI:** I removed `personal_status` and `foreign_worker` before training.

## Tools

Python · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Plotly · Google Colab · GitHub

**Data:** German Credit dataset (UCI), 1,000 loans, 21 columns.
