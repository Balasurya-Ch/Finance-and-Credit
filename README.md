<div align="center">

# Credit Risk Intervention & Treatment Effect Analysis
### Fleetcor Account Management · Financial Analytics · Causal Inference

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)](https://public.tableau.com/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)]()

**Domain:** Financial Risk Analytics · Customer Analytics · Causal Inference
**Tools:** Python, Tableau, scikit-learn, Pandas
**Role:** Data Analyst (End-to-End)

</div>

---

## Executive Summary

This project quantifies the financial and behavioral impact of proactive credit treatments applied to high-risk commercial accounts at Fleetcor. Using predictive modeling and causal inference, the analysis answers three core business questions: how much financial loss was prevented, whether credit interventions accelerate customer churn, and which treatment strategies deliver the highest return with the lowest disengagement risk.

**Bottom line: proactive treatment of high-risk accounts prevented approximately $70M in write-offs while maintaining the majority of treated customers as active, revenue-generating accounts.**

---

## Challenge

Fleetcor's account management team faced a recurring problem: high-risk commercial accounts were accumulating exposure that only became visible at write-off — too late to intervene. The core analytical challenge was two-part.

First, isolating the actual financial impact of interventions was difficult because treated and untreated accounts were not randomly assigned. Selection bias meant that simply comparing write-off rates would produce misleading conclusions about whether treatment caused the improvement or merely correlated with lower-risk profiles.

Second, there was a legitimate business concern that aggressive credit interventions — account restrictions, unlocks, limit changes — might accelerate customer attrition even when they reduced financial exposure. The business needed evidence, not assumptions, to scale any treatment program.

---

## Action

**Data Preparation**
Account-level transaction history, treatment records, write-off amounts, and customer activity flags were consolidated and cleaned using Pandas. Features were engineered to represent spend velocity, payment behavior, and account age.

**Causal Modeling: Propensity Score Matching (PSM)**
To address selection bias, Propensity Score Matching was applied to construct a statistically comparable control group — untreated accounts that resembled treated accounts across all observable characteristics. This allowed treatment effect estimation to approximate what would have been observed under randomized assignment.

**Predictive Modeling: Churn Classification**
A Random Forest Classifier was trained to predict post-treatment customer attrition. Features included pre-treatment spend patterns, account segment, and treatment type. Model performance was evaluated using precision-recall to account for class imbalance in the attrition label.

**Regression: Treatment Effect Quantification**
Ridge Regression was used to estimate the average treatment effect (ATE) on financial outcomes, controlling for account-level covariates. The regularized regression approach prevented overfitting on a moderately sized dataset with correlated features.

**Dashboard: Tableau**
A Tableau dashboard was built to visualize write-off savings by treatment type, attrition rates by segment, and the spend/fuel volume trajectory of treated versus untreated accounts.

---

## Result

| Metric | Value |
|---|---|
| Total write-off savings identified | ~$70.0M |
| Average Treatment Effect (ATE) | -$785 per treated account |
| Churn prediction model accuracy | 89% |
| Overall post-treatment attrition rate | ~35% |
| Spend/fuel volume decline (treated vs. untreated high-risk) | 5-7% vs. significantly higher |

**Key finding:** Unlocked accounts generated the highest absolute savings while retaining the largest share of active customers. Early intervention preserved customer value rather than simply closing accounts — a critical distinction for scaling the program.

**Business recommendation:** Embed ML-based risk scoring into CRM workflows to trigger proactive treatment earlier, before accounts reach the high-risk threshold. The marginal cost of early intervention is substantially lower than the write-off exposure it prevents.

---

## Technical Architecture

```
Raw Account Data
        |
        v
Data Cleaning & Feature Engineering (Pandas)
        |
        v
Propensity Score Matching -- Balanced Treatment/Control Groups
        |
        |---> Ridge Regression -- Average Treatment Effect (ATE)
        |
        +---> Random Forest Classifier -- Churn Probability Score
                        |
                        v
              Tableau Dashboard (Write-Off Savings, Attrition, Spend Trends)
```

**Folder structure:**
```
Finance-and-Credit/
├── notebooks/
│   └── credit_treatment_analysis.ipynb
├── visuals/
│   └── dashboard_screenshot.png
└── README.md
```

---

## Key Insights

Proactive treatment consistently reduced actual losses versus expected retro losses across all treatment types — confirming that the intervention, not the account profile, drove the financial improvement. The 5-7% decline in treated customer spend was substantially lower than the comparable metric for high-risk untreated accounts, indicating that well-timed intervention preserves rather than destroys customer relationships. The concentration of churn in specific high-risk segments (not the general treated population) suggests that segment-specific treatment strategies would further improve retention outcomes.

---

## Methods Reference

| Method | Purpose |
|---|---|
| Propensity Score Matching | Causal inference — control group construction |
| Ridge Regression | Treatment effect estimation with regularization |
| Random Forest Classifier | Churn probability prediction |
| Feature Engineering | Spend velocity, payment behavior, segment flags |
| Tableau | Executive dashboard and stakeholder reporting |

---

<div align="center">
<sub>Balasurya Chandana · Business & Data Analyst · <a href="https://linkedin.com/in/balasurya-chandana">LinkedIn</a></sub>
</div>
