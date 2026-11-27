# Bank Marketing Campaign Analysis

Which customers should a bank's telemarketing team call first, how, and how many times? This project analyzes 41,176 calls from a term-deposit campaign to answer that, using descriptive statistics, hypothesis testing and a Tableau dashboard.

This was Milestone 2 (Phase 1) of the Hacktiv8 Comprehensive Data Analytics (CODA) program.

**Tableau dashboards:** [Visualization](https://public.tableau.com/app/profile/aldi.zulkarnaen/viz/DashboardBankMarketingCampaign/Visualisasi) · [Statistical Analysis](https://public.tableau.com/app/profile/aldi.zulkarnaen/viz/DashboardBankMarketingCampaign/StatisticalAnalysis)

## Problem

Only about 1 in 9 customers contacted opened a term deposit. Agents spent most of their time on customers who were unlikely to say yes, because there was no clear rule on who to call first, which channel to use, or when to stop calling.

**Goal (SMART):** raise the campaign conversion rate from 11.3% to 13% within 6 months by prioritizing high-potential customer segments and improving how they are contacted.

**Audience:** Head of Marketing / Head of Telemarketing

## Data

- **Source:** [Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing), UCI Machine Learning Repository (Moro, Rita & Cortez, 2014)
- Campaigns of a Portuguese retail bank, May 2008 to November 2010
- 41,188 rows and 21 columns. Each row is one contacted customer, and the target `y` is whether they opened a deposit.

**Cleaning:** removed 12 duplicate rows (41,176 left). There were no nulls, but 6 columns use `unknown` for answers the customer did not give. These were kept as their own category instead of being dropped or filled. Helper columns were added for the analysis: `y_numeric`, `age_group` and `campaign_group`.

## Key findings

Overall conversion rate: **11.27%** (4,639 of 41,176). With 95% confidence, the true rate is between **10.96% and 11.57%**, so the 13% target would be a real improvement, not random variation.

### 1. Students, retirees, and customers under 25 or over 65 convert best

![Conversion rate by age group](images/cr_by_age.png)

- Customers aged **65+ convert at 47.3%** and those **under 25 at 24.0%**, yet together they make up only 4.2% of contacts.
- Ages 35 to 54 convert at only about 8.7%, but they receive **53.9% of all calls**.
- By job, students (31.4%) and retirees (25.3%) convert 2 to 3 times the average. Blue-collar workers convert at 6.9% but are the second most contacted group (22.5% of calls).

### 2. Every extra call to the same customer works less

![Conversion rate by number of contacts](images/cr_by_contact_count.png)

- Conversion drops from 13.0% on the first contact to 10.8% on the third and 8.7% on the fourth and fifth.
- Customers called more than 3 times used **48% of all calls but brought in only 12% of deposits**.

### 3. Mobile phones beat landlines almost 3 to 1

![Conversion rate by contact channel](images/cr_by_contact_media.png)

- Calls to mobile phones converted at **14.7%**, calls to landlines at **5.2%**. Landlines still made up 36.5% of contacts.

### 4. Statistical tests

| Question | Test | Result |
|---|---|---|
| Do calls that convert last longer? | Levene + Welch's t-test, Mann-Whitney U | Yes: 553 vs 221 seconds on average (t = 55.50, p < 0.001). Duration is a result of interest, not a cause, so it cannot be used as a rule for agents. |
| Are older customers on the phone longer? | Pearson and Spearman correlation | No evidence: r = -0.0008 (p = 0.87) |
| Is job related to the decision? | Chi-square test of independence | Yes, but weakly: χ² = 961.74, p < 0.001, Cramér's V = 0.15. Job should be combined with other factors, not used alone. |

## Recommendations

1. **Prioritize** students, younger customers, retirees and customers aged 65+ when assigning call quotas.
2. **Cap calls at 3** per customer in one campaign period. After the third call, the chance of success falls sharply.
3. **Call mobile numbers first** instead of landlines.
4. **Test before rolling out.** Apply the changes to part of the agent team first, compare conversion rates each month, then roll out to everyone if it works.

The main problem is not too few calls but calls that miss the target. The bank can raise its conversion rate without making more calls.

## Files

| File | What it is |
|---|---|
| `bank_marketing_campaign_analysis.ipynb` | Full analysis (in Indonesian) |
| `bank-additional-full.csv` | Original dataset from UCI (semicolon-separated) |
| `clean-bank-additional-full.csv` | Cleaned data with helper columns, used for the Tableau dashboard |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook bank_marketing_campaign_analysis.ipynb
```

## Tools

Python, pandas, NumPy, SciPy, Matplotlib, Seaborn, Tableau

## Author

**Aldi Zulkarnaen Alamsyah**
[LinkedIn](https://www.linkedin.com/in/aldi-zulkarnaen/) · [GitHub](https://github.com/AldiZA)
