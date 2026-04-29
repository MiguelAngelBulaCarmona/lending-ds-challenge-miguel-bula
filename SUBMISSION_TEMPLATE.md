# Submission Checklist

Please complete this file before submitting. It takes ~5 minutes and helps reviewers quickly orient to your work.

---

## Candidate Info

- **Name:** Miguel Bula
- **Submission date:** 2026-04-28
- **Repository link:** https://github.com/MiguelAngelBulaCarmona/lending-ds-challenge-miguel-bula

---

## AI Tools Disclosure

- Used ChatGPT as a support tool to organize the notebook structure, improve markdown explanations, clarify credit risk and business interpretation concepts, and polish the final presentation language.
- Used ChatGPT to review metric interpretation, threshold explanation, and business-oriented storytelling.
- All code was executed, validated, reviewed, and adapted by me. I can explain and defend every part of the final submission.

---

## Reproducibility

- [x] All code runs end-to-end without errors from a clean environment
- [x] Random seeds are set (default: `RANDOM_SEED = 42`)
- [x] Dependencies are listed in `requirements.txt` or `environment.yml`
- [x] Dataset is present at `data/default_of_credit_card_clients.csv`

**Python version used:**  
Python 3.11.x

**How to run:**

```bash
pip install -r requirements.txt
jupyter notebook notebooks/starter.ipynb
```

Alternatively, the notebook can be opened and executed directly from VSCode or JupyterLab by running all cells from top to bottom.

---

## Exercises Completed

- [x] A1 — Exploratory Data Analysis
- [x] A2 — Feature Engineering & Selection
- [x] A3 — Model Training & Evaluation
- [x] A4 — Model Interpretation & Business Recommendations
- [x] A5 — Model Fairness & Bias Analysis *(bonus)*
- [x] A6 — Monitoring & Drift Strategy *(bonus)*
- [x] A7 — Rejection Inference *(bonus)*
- [x] A8 — Business Simulation *(bonus)*
- [x] Part B — Results Presentation

---

## Summary (for the reviewer)

**Best model and key metric:**  

The selected model is **Gradient Boosting**.

It achieved the strongest overall performance on the hold-out test set:

- **AUC-ROC:** 0.7805
- **Gini:** 0.5610
- **KS:** 0.4305
- **Average Precision:** 0.5663
- **F1-score at selected threshold:** 0.5507
- **Balanced Accuracy at selected threshold:** 0.7136
- **MCC at selected threshold:** 0.4188
- **Lift in top 10% riskiest customers:** 3.1650
- **Default capture in top 10% riskiest customers:** 31.65%
- **AUC overfit gap:** 0.0251

Gradient Boosting was selected because it had the best overall balance between ranking power, classification performance, business usefulness, and generalization. It ranked customers better than the other tested models, while keeping the overfitting gap relatively low.

In a credit risk context, this is valuable because the model does not need to be perfect to be useful. The most important goal is to rank customers by risk in a way that helps the business make better approval, rejection, manual review, pricing, or credit limit decisions.

**Recommended decision threshold and rationale:**  

The recommended threshold for a balanced risk policy is approximately **0.283**.

In this context, the threshold is the probability cutoff used to classify a customer as high-risk or low-risk. For example, if the model predicts that a customer has a default probability above the threshold, the customer can be flagged for rejection, manual review, lower credit limit, or stricter pricing.

At the selected threshold, the Gradient Boosting model achieved:

- **Precision:** 53.56%
- **Recall:** 56.67%
- **F1-score:** 55.07%
- **Balanced Accuracy:** 71.36%
- **MCC:** 0.4188

This threshold provides a reasonable trade-off between detecting risky customers and avoiding excessive false positives. It is especially useful when the business wants a balanced credit policy instead of an overly aggressive or overly conservative one.

The model also achieved a **3.165x lift in the top 10% riskiest customers**, meaning that the highest-risk segment identified by the model contains more than three times the default concentration expected from random selection. This is one of the most important business results because it shows that the model can effectively separate riskier customers from safer ones.

A more profit-oriented threshold can also be considered depending on the business objective. If the company wants to maximize expected financial value, the final cutoff should be selected based on expected profit, loss given default, approval rate, operational capacity, and risk appetite.

**Top 3 drivers of default:**

1. **Recent repayment behavior**  
   Customers with recent payment delays tend to have higher default risk. Recent delinquency is usually one of the strongest early warning signals in credit risk.

2. **Historical payment status across previous months**  
   Consistent or repeated delays across multiple months indicate a stronger pattern of repayment difficulty, making the customer more likely to default.

3. **Credit and payment behavior variables**  
   Bill amounts, previous payment amounts, and utilization-related patterns help explain whether the customer is managing debt responsibly or accumulating financial pressure.

**One thing you'd do differently with more time:**  

With more time, I would improve the business validation layer of the project. Specifically, I would perform deeper probability calibration, test additional cost-sensitive thresholds, and design a more realistic profit simulation using actual approval revenue, loss given default, recovery assumptions, and operational review costs.

I would also expand the rejection inference analysis, because real lending datasets often only contain observed outcomes for previously approved applicants. This can create selection bias, and addressing it would make the model more reliable for real-world deployment.

---

## Notes for Reviewers

The final model was not selected based on a single metric. I selected Gradient Boosting because it performed strongly across multiple dimensions:

- It had the highest AUC-ROC, meaning it ranked risky and non-risky customers better than the other models.
- It had the highest Gini, which is commonly used in credit scoring to measure discriminatory power.
- It had the highest KS, showing strong separation between default and non-default customers.
- It had the highest Average Precision, which is useful because the target is imbalanced.
- It achieved the best F1-score at the selected threshold.
- It captured 31.65% of defaults in the top 10% riskiest customers.
- It maintained a relatively low overfitting gap.

Although some models performed competitively in specific metrics, Gradient Boosting offered the best overall trade-off between statistical performance and business applicability.

The project also includes analysis beyond pure modeling, including EDA, feature engineering, model comparison, threshold analysis, interpretability, fairness considerations, monitoring and drift strategy, rejection inference discussion, business simulation, and a final business presentation.

Known limitations:

- The dataset is historical and comes from a specific credit card population in Taiwan.
- The available features do not include income, employment status, credit bureau score, macroeconomic conditions, or real approval/rejection decisions.
- The business simulation uses assumptions and should be replaced with real financial inputs before production use.
- The selected threshold should be validated with stakeholders based on risk appetite and business constraints.
