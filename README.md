# Payment Fraud EDA

Exploratory data analysis of 284,807 real European credit card transactions investigating how fraudulent transactions differ from legitimate ones.

## Tools
Python, Pandas, Matplotlib, Seaborn

## Dataset
Credit Card Fraud Detection - ULB Machine Learning Group (Kaggle)

## Key Findings
- Fraud median amount is €9.25 vs €22.00 for legitimate — card testing behaviour confirmed
- Fraud occurs 24/7 unlike legitimate transactions which peak during business hours
- 69 high-value outliers average €625 — the real financial risk
- Features V14 and V17 are strongest fraud predictors — amount alone is insufficient

## How to Run
```bash
pip install pandas matplotlib seaborn
jupyter notebook payment_eda.ipynb
```

## Author
Dikshita Nandanwar
[LinkedIn](https://www.linkedin.com/in/dikshita-nandanwar)