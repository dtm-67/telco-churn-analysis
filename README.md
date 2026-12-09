# Telco Customer Churn Analysis

Analysis of 7,043 telecom customers to find **who cancels their subscription, why, and what the company can do about it**. Built with Python (pandas, matplotlib, seaborn, scikit-learn).

![Churn by segment](images/02_churn_by_segment.png)

## Business question
A telecom company is losing about 1 in 4 customers. Which customers are at risk, and where should the retention team focus?

## Key findings
| Finding | Number |
|---|---|
| Overall churn rate | **26.5%** of customers, **30.5%** of monthly revenue |
| Month-to-month vs two-year contract churn | **42.7%** vs **2.8%** |
| Churn in first 6 months of tenure | **52.9%** (falls to 9.5% after 4 years) |
| Electronic check payers | **45.3%** churn vs ~15-17% on auto-pay |
| Internet customers without Online Security | **41.8%** churn vs 14.6% with it |
| Highest-risk group (month-to-month + fiber + e-check) | **1,307 customers, 60.4% churn** |
| Logistic regression model | **ROC AUC 0.85**, catches **~80%** of churners |

![Churn by tenure](images/03_churn_by_tenure.png)

## Recommendations
1. **Contract upgrades:** offer an incentive to move month-to-month customers onto 1-year plans.
2. **Early-life onboarding:** run check-ins and welcome offers in the first 6 months, when churn is highest.
3. **Auto-pay push:** give a small discount for switching from electronic check to automatic payment.
4. **Bundle protection add-ons:** offer Online Security and Tech Support free for new fiber customers.
5. **Weekly at-risk list:** use the model's churn probability to prioritise calls by the retention team.

## Project structure
```
telco-churn-analysis/
├── data/Telco-Customer-Churn.csv     # raw dataset
├── notebooks/churn_analysis.ipynb    # full analysis with outputs
├── images/                           # charts used in this README
└── requirements.txt
```

## Steps
1. **Cleaning:** converted `TotalCharges` from text to a number; the 11 blank values were brand-new customers (tenure 0), so they were filled with 0.
2. **Exploratory analysis:** churn rate by contract, payment method, internet service, tenure group, monthly charges and add-on services.
3. **Segmentation:** found the highest-risk combinations of contract, internet service and payment method.
4. **Modelling:** one-hot encoded the categories, scaled the features and trained a logistic regression with balanced class weights; evaluated with precision/recall, a confusion matrix and ROC AUC.

## How to run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook churn_analysis.ipynb
```

## Tools
Python · pandas · NumPy · matplotlib · seaborn · scikit-learn · Jupyter

## Data source
[IBM Telco Customer Churn sample dataset](https://github.com/IBM/telco-customer-churn-on-icp4d) (also on Kaggle as "Telco Customer Churn").
