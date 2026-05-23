<div align="center">

# Credit Risk Intervention & Treatment Effect Analysis

### Fleetcor Account Management · Financial Analytics · Causal Inference

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)](https://public.tableau.com/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)]()

| | |
|---|---|
| **Domain** | Financial Risk Analytics · Customer Analytics · Causal Inference |
| **Tools** | Python, Tableau, scikit-learn, Pandas |
| **Methods** | Propensity Score Matching, Ridge Regression, Random Forest |
| **Role** | Data Analyst (End-to-End) |

</div>

---

## The Business Problem

Fleetcor manages millions of commercial fuel and fleet accounts. High-risk accounts accumulate credit exposure silently — the loss only becomes visible at write-off, by which point intervention is irrelevant. The credit team was applying proactive treatments (account restrictions, limit changes, unlocks) but had no rigorous evidence for whether those interventions were actually preventing losses or merely coinciding with accounts that would have recovered anyway.

**The ask:** Quantify the true causal impact of credit treatments on write-off savings and customer retention. Make the case for scale — or kill the program if the data doesn't support it.

---

## Challenge

**Selection bias was the core analytical obstacle.** Treated and untreated accounts were not randomly assigned — the team had applied interventions based on judgment, which meant treated accounts were systematically different from untreated ones. A naive comparison of write-off rates between the two groups would have overestimated the treatment effect and produced a misleading business case.

Second, there was a genuine strategic question about whether credit interventions accelerated churn even when they reduced financial exposure. Tightening account limits saves money in the short term but risks destroying the customer relationship. The business needed evidence on both dimensions simultaneously.

---

## Action

**Propensity Score Matching (PSM) — Correcting for Selection Bias**
PSM was used to construct a statistically comparable control group: untreated accounts matched to treated accounts on all observable covariates (spend history, account segment, payment behavior, account age). This made the comparison causally defensible — approximating what would have been observed in a randomized experiment.

**Ridge Regression — Average Treatment Effect**
After matching, Ridge Regression estimated the Average Treatment Effect (ATE) on financial outcomes, controlling for remaining covariate differences. Regularization prevented overfitting on the moderately sized, correlated feature set. ATE: **-$785 per treated account** — meaning the intervention reduced expected loss by $785 per account on average, net of selection effects.

**Random Forest Classifier — Churn Prediction**
A Random Forest Classifier was trained to predict which treated customers would disengage post-intervention. Model performance was evaluated on precision-recall (not accuracy alone) to account for class imbalance in the attrition label. Result: **89% accuracy** on held-out data.

**Tableau Dashboard — Stakeholder Reporting**
An executive Tableau dashboard visualized write-off savings by treatment type, attrition by segment, and the spend/fuel volume trajectory of treated versus untreated high-risk accounts over time — enabling the account management team to monitor results without re-running analysis.

---

## Result

| Metric | Value |
|---|---|
| Total write-off savings identified | **~$70.0M** |
| Average Treatment Effect (ATE) | **-$785 per treated account** |
| Churn prediction accuracy | **89%** |
| Post-treatment attrition rate | **~35%** (concentrated in specific high-risk segments) |
| Spend decline: treated vs. untreated high-risk | **5-7% vs. significantly higher** |

**The finding that mattered most:** Treated customers showed only a 5-7% decline in spend and fuel volume — substantially lower than comparable untreated high-risk accounts. Early intervention *preserved* customer value rather than forcing account closures. That distinction is what justified scaling the program.

**Strategic recommendation delivered:** Embed ML-based risk scoring into CRM workflows to trigger treatment before accounts reach the high-risk threshold. The marginal cost of early intervention is a fraction of the write-off exposure it prevents.

---

## Technical Architecture

```
Account Transaction History + Treatment Records + Write-Off Data
                    |
                    v
    Feature Engineering (Pandas)
    Spend velocity | Payment behavior | Account age | Segment flags
                    |
                    v
    Propensity Score Matching
    Balanced treatment/control groups on all observable covariates
                    |
          __________|__________
         |                     |
         v                     v
    Ridge Regression      Random Forest Classifier
    ATE: -$785/account    Churn probability: 89% accuracy
         |                     |
         |_____________________|
                    |
                    v
    Tableau Dashboard
    Write-off savings | Attrition by segment | Spend trajectory
```

**Repository structure:**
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

Proactive treatment consistently reduced actual losses versus expected retro losses across all treatment types — confirming that the intervention, not the account risk profile, drove the financial improvement. The PSM framework was critical: without it, the naive comparison would have overstated the ATE by attributing pre-existing differences in account quality to the treatment.

The concentration of churn in specific high-risk segments (not the broad treated population) is a direct pointer for the next optimization: segment-specific treatment strategies would improve retention outcomes without materially reducing write-off savings.

Unlocked accounts generated the highest absolute savings while retaining the largest share of active customers — the dominant treatment strategy on both dimensions, which has direct implications for how the program should be prioritized at scale.

---

## Methods Reference

| Method | Role in Analysis |
|---|---|
| Propensity Score Matching | Causal identification — construct a valid counterfactual |
| Ridge Regression | ATE estimation with regularization for correlated features |
| Random Forest Classifier | Churn probability scoring with precision-recall optimization |
| Feature Engineering | Spend velocity, payment patterns, account lifecycle features |
| Tableau | Executive dashboard for ongoing program monitoring |

---

<div align="center">

**[Balasurya Chandana](https://linkedin.com/in/balasurya-chandana)** · Business & Data Analyst · [linkedin.com/in/balasurya-chandana](https://linkedin.com/in/balasurya-chandana)

</div>
