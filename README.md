# Credit-card complaints at US banks: what predicts monetary relief?

*Work in progress.*

## Business question
A bank's complaints / customer-experience team wants to know which credit-card complaints most often end with the bank paying money back, so it can fix root causes and route cases better.

## Data
- Source: [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) (US government, public)
- Filters: Product = Credit card; Date received 2025-01-01 to 2025-12-31
- Target: complaint "Closed with monetary relief" (yes/no)
- The raw file is not stored in this repo; see `data/README.md` to download it.

## Plan
1. Cleaning and feature creation
2. Exploratory analysis
3. Statistical tests
4. Logistic regression model

## Tools
Python, pandas, matplotlib, SciPy, statsmodels, scikit-learn, Jupyter.
