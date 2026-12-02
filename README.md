# Olist E-commerce: Sales & Customer Retention Analysis

**Tools:** MySQL · Python (pandas, SciPy, seaborn) · Excel (PivotTables) · Power BI (DAX) · Tableau Public

**Live Tableau dashboard:** https://public.tableau.com/app/profile/krishnananda.s/viz/olist_tableau_17961887945220/Dashboard1

![Power BI dashboard](dashboard.png)

## Business question

Where is revenue coming from, which customers are most valuable, and why did growth stall in 2018?

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle): about 100K orders across 8 related tables (orders, items, customers, products, reviews, payments, sellers, category translation). Raw CSVs are not included in this repo; download them from Kaggle.

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Revenue grew about 7.5x, then plateaued | Jan 2017: 111,798 → Aug 2018: 838,577. Flat at roughly 830K–980K a month through 2018 |
| 2 | Black Friday drove the peak | Nov 2017 was the best month (987,765), +52.4% on October, then -26.5% in December |
| 3 | Retention is very low | Only 2,801 of 93,358 customers (3.0%) ordered more than once |
| 4 | High-spenders carry the revenue | High-spending customers are 37.5% of customers but 71.1% of revenue |
| 5 | Dormant high-spenders are the win-back target | 20,546 customers (22.0%) hold 41.8% of revenue, average 336 days since last order |
| 6 | Late deliveries hurt satisfaction | Late orders average 2.57 stars vs 4.29 on time; 8% of delivered orders are late |
| 7 | Late first delivery slightly lowers repeat rate | 2.52% vs 3.04% (chi-square p = 0.012): statistically significant, practically small |
| 8 | Delays are concentrated in the Northeast | Alagoas 23.4% and Maranhão 19.1% late, vs about 8% nationally |

**Interpretation:** delivery problems hurt reviews and slightly reduce repeat purchases, but even customers with a perfect first delivery come back only 3% of the time. Retention is a bigger problem than logistics alone.

**Recommendations:** (1) run win-back campaigns for dormant high-spenders; (2) investigate carrier performance in Alagoas and Maranhão; (3) add retention touchpoints (email, loyalty offers) for first-time buyers.

## Workflow

1. **SQL (MySQL):** loaded 8 tables; queried monthly revenue, month-over-month growth (`LAG`), top categories (`RANK`), repeat-customer rate, delivery vs review score, and late-first-order effect using CTEs and window functions.
2. **Python:** cleaned data (kept delivered orders; documented each decision), built RFM segments, and ran a chi-square test. Frequency used fixed buckets because 97% of customers ordered once.
3. **Excel:** PivotTable on the RFM output reconciled to the Python summary.
4. **Power BI:** star-style model, DAX measures (revenue, orders, customers, repeat rate), monthly trend, top 10 categories, RFM segment chart, slicers.
5. **Tableau Public:** late-delivery rate by state (map and ranking).

**Validation:** totals reconcile across SQL, Python, Excel and Power BI (93,358 customers; 13,221,498.11 revenue).

## Repository contents

| File | Description |
|---|---|
| `Olist_mysqi_analysis.sql` | SQL queries |
| `olist_python_analysis.ipynb` | Cleaning, RFM, chi-square test |
| `rfm_validation.xlsx` | Excel PivotTable validation |
| `olist_dashboard.pbix` | Power BI dashboard |
| `delivery_by_state_geo.csv` | Data behind the Tableau map |
| `dashboard.png`, `rfm_segments.png` | Screenshots |

## How to reproduce

1. Download the dataset from Kaggle and create a MySQL database named `olist`.
2. Create the tables and load the CSVs (`LOAD DATA LOCAL INFILE`).
3. Run `01_revenue_analysis.sql`.
4. In `02_python_analysis.ipynb`, set your own MySQL credentials and run all cells (`pip install pandas sqlalchemy pymysql matplotlib seaborn scipy`).

## Limitations

- The data ends in 2018, so "dormant" means no purchase in the last months of the data, not proof of churn.
- Results show association, not causation (for example, late delivery and repeat purchase).
- Revenue is item price only (excludes freight), for delivered orders.
