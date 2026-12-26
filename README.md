# Customer Churn Analysis in Power BI

A three-page Power BI dashboard showing which telecom customers leave, and why.

**Tools:** Power BI

**Data:** 6,687 customers, of whom 1,796 churned (26.9%)

## Key findings

**1. Contract type makes the biggest difference among plan options.**

| Contract | Customers | Churn rate |
|---|---:|---:|
| Month-to-month | 3,411 | 46.3% |
| One year | 1,479 | 11.3% |
| Two years | 1,797 | 2.8% |

**2. Competitors are the main reason customers leave.** They account for about 45% of churn, mostly through better offers and better devices. The attitude of support staff is the third most common reason.

**3. New customers are the most at risk.** Churn is 48% in the first 12 months, and 10% after four years.

**4. Repeated support calls are a warning sign.** Customers with three or more service calls churned at 96%, against 16% for the rest.

**5. Customers in group plans stay.** Their churn rate is 6.5%, against 32.8% for customers outside a group.

**6. Older customers leave more often.** Churn is 38.5% among seniors, against 24.2% for everyone else.

These are patterns in the data. They don't prove that changing a customer's contract or plan would stop them leaving.

## Recommendations

- Offer month-to-month customers a reason to move to a yearly contract, especially in their first year.
- Follow up with customers by their second support call, before the risk rises sharply.
- Compare offers and devices with competitors, and review support quality.

## Dashboard

![Churn overview and reasons](1.png)
![Churn by contract, payment method and account length](2.png)
![Churn by age and group plan](3.png)

## Files

- `Dashboard.pbix`: the Power BI report
- `Databel - Data.csv`: the dataset
- `PROJECT.docx`: description of every column
- `1.png`, `2.png`, `3.png`: dashboard pages

## Data source

Databel, a fictional telecom company dataset, used for educational purposes.
