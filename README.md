# Credit-card complaints at US banks: what predicts monetary relief?

**In 2025, the type of complaint and the card issuer explained most of the difference in whether consumers got money back. Fee and disputed-purchase complaints were refunded 28–31% of the time, against about 2% or less for card applications and credit-report issues. Relief rates ranged from 7.5% to 37.4% across the ten largest issuers.**

## Business question
A bank's complaints / customer-experience team wants to know which credit-card complaints most often end with the bank paying money back, so it can fix root causes and route cases better.

## Data
- Source: [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) (US government, public)
- Filters: Product = Credit card; Date received 2025-01-01 to 2025-12-31; downloaded on 13 Dec 2026
- Rows: 89,978 raw → 68,772 after cleaning (card issuers only, final outcome known)
- Target: complaint "Closed with monetary relief" (yes/no)
- The raw file is not stored in this repo; see `data/README.md` to download it.

## Approach
1. Cleaning and feature creation – `notebooks/01_cleaning.ipynb`
2. Exploration – `notebooks/02_eda.ipynb`
3. Statistical tests (chi-square, Cramér's V, two-proportion tests with Bonferroni correction) – `notebooks/03_statistics.ipynb`
4. Logistic regression with odds ratios, ROC-AUC and a gain chart – `notebooks/04_model.ipynb`
5. The key results again in SQL (GROUP BY, CASE, JOIN, CTE, window functions RANK and LAG), checked against pandas – `notebooks/05_sql.ipynb`

## Key findings
| # | Finding | Recommended action |
|---|---|---|
| 1 | **21,205 of 89,977 "credit card" complaints (24%) were filed against the three credit bureaus, and none ended in monetary relief.** Including them would understate the issuer relief rate (12.7% vs 16.5%). | Report bureau complaints separately from card-issuer complaints in any complaint dashboard. |
| 2 | **Issue type is the strongest factor** (Cramér's V 0.29; removing it costs the model 0.10 AUC). *Fees or interest* 31.2% and *purchase on statement* 27.5% vs 2.2% for *getting a credit card*. For all 11 issuer groups, the issue with the highest relief rate is one of these two money issues. | Target root-cause reviews at fee practices and the purchase-dispute process; these are where money is actually being returned. |
| 3 | **Issuers differ five-fold:** 37.4% (Bank of America) to 7.5% (Discover). The gap remains after controlling for issue mix (odds ratio 5.8 vs 0.77 against smaller issuers). | Benchmark against peers by issue type and investigate why policies differ before drawing conclusions; a high rate can mean generous resolution *or* more errors. |
| 4 | **Older Americans get relief more often:** 22.0% vs 16.0% (+6.0 pts, 95% CI +5.0 to +7.0), still OR 1.13 after controls. Servicemembers, channel and month show no practical difference. | Check whether older customers' complaints point to fixable problems (for example confusing fees) that could be caught earlier. |
| 5 | **A simple model ranks complaints well (test AUC 0.78):** the top 20% by score contain 49% of all relief cases. | Use the score to prioritise review queues so likely-refund cases are resolved faster. |

![Relief by issue](images/02_relief_by_issue.png)
![Relief by issuer](images/01_relief_by_company.png)
![Model evaluation](images/07_roc_gain.png)

## Methods explained (for beginners)
- **Chi-square test:** checks whether the relief rate differs across groups (for example the 12 issue types) more than chance would allow.
- **p-value:** how surprising the data would be if there were truly no difference. With 68,772 rows almost everything is "significant", so I also report effect sizes.
- **Cramér's V (effect size):** strength of the link from 0 (none) to 1. Issue type scored 0.29 and submission channel only 0.01.
- **Odds ratio:** an OR of 2 means twice the odds of relief compared with the reference group, holding other factors constant.
- **ROC-AUC:** how well the model ranks relief cases above non-relief cases (0.5 = random, 1 = perfect).

## Limitations
- Relief is reported by the company, not verified, and the dollar amount is not published.
- Complaints are not a random sample of all card customers; larger issuers also have more customers.
- Complaint narratives are not available, so the analysis uses structured fields only.
- Results show association, not causation.
- CFPB updates the database over time, so a new download may differ slightly.

## How to run
```
pip install -r requirements.txt
```
Download the data (see `data/README.md`) into `data/raw/`, then run the notebooks in order 01 → 05. In Google Colab, see the note at the top of each notebook.

## Tools
SQL (SQLite), Python, pandas, matplotlib, SciPy, statsmodels, scikit-learn, Jupyter.

## Note on AI assistance
Built with AI assistance (Claude) for coding; analysis questions, review and conclusions are my own.

## Author
Sai Divya Alla – [GitHub](https://github.com/saidivya-alla) · LinkedIn: https://www.linkedin.com/in/asaidivya
