# Customer Retention and Delivery Analysis (Olist E-commerce)

## Business questions
1. How well does the store keep customers after their first order, and which regions and customer segments drive revenue and order value? (Part 1, SQL)
2. Do late deliveries lead to bad reviews, and how big is the effect? (Part 2, Python)
   
## Dataset
- Olist Brazilian E-Commerce Public Dataset (Kaggle): https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- About 100,000 anonymized orders; delivered orders in this analysis run from late 2016 to late 2018
- Only delivered orders are analyzed. Customers are identified by `customer_unique_id` (`customer_id` changes with every order in this dataset).
- Source: Olist (provided via Kaggle). The license is listed on the Kaggle page (I believe CC BY-NC-SA 4.0, non-commercial), so confirm it there and keep this project for portfolio use.

## Approach
Tools: BigQuery (SQL), Python (pandas, SciPy, matplotlib), Tableau Public.

| File | What it does |
|---|---|
| `sql/01_sanity_check.sql` | Counts customers, orders and orders per customer before the analysis |
| `sql/02_retention_table.sql` | Monthly cohort retention (share of each cohort ordering again in later months) |
| `sql/03_ltv.sql` | Customer lifetime value (delivered-order revenue per customer) |
| `sql/04_rfm.sql` | Recency, Frequency and Monetary scores per customer |
| `python/olist_delivery_reviews.ipynb` | Part 2: data cleaning log, delivery delay vs review score, chi-square test |

SQL techniques: CTEs, window functions (`FIRST_VALUE`, `NTILE`), date functions, and aggregating order items per order before joining to avoid inflating revenue. Recency is measured from a fixed dataset end date, not today's date.

## Part 1 key findings (SQL)
1. **Mostly one-time buyers.** 93,358 customers placed 96,478 delivered orders, which is 1.03 orders per customer.
2. **Very low repeat ordering.** In cohorts with at least 500 customers, only about 0.2% to 0.7% of a cohort orders again in the month after the first order. Later months are mostly lower.
3. **Order value is higher in smaller states.** Among states with at least 500 customers, SP (the largest state) has the lowest average order value (about 143 BRL), while states such as PB and PA are the highest (above 200 BRL). Order value includes freight, so shipping cost is a possible explanation. This has not been tested yet.
4. **Revenue is concentrated in a few states.** SP generates the most revenue by a wide margin, about 5.77M BRL, followed by RJ (about 2.06M BRL) and MG (about 1.82M BRL). Revenue here is delivered-order revenue (item price plus freight).
5. **RFM scores computed.** Customers are scored 1 to 5 on recency, frequency and monetary value. By design each recency score has roughly the same number of customers (about 18,700).

## Part 2: Do late deliveries cause bad reviews? (Python)
**Method:** Cleaned the orders and reviews tables in pandas (99,441 orders → 95,824 rows, every step logged), calculated days late against the estimated delivery date, compared bad-review rates (1–2 stars) across delay groups, and tested the difference with a chi-square test.

**Findings**
1. Only 6.7% of delivered orders arrived late, but 62.4% of them got a 1–2 star review, compared with 9.3% of on-time orders (p < 0.001).
2. Late orders are 6.7% of orders but 32% of all bad reviews.
3. Even 1–3 days late triples the bad-review rate (32.1%), which rises to about 80% at 8+ days late.
4. Arriving well ahead of the estimate barely helps (9.0% vs 10.8%), so avoiding lateness matters more than speed.

<img src="https://github.com/Sreeyamanne/customer-cohort-retention-analysis./blob/main/python/delivery_delay_chart.png" />

## Recommendations
These are hypotheses to test, not proven conclusions.
1. Because repeat ordering is the main weakness, test a re-engagement message or offer in the weeks after a first purchase, and measure it with an A/B test.
2. Prevent late deliveries rather than chasing faster ones: flag orders at risk of missing their estimated date and contact customers proactively (updated date, small voucher). Test this with an A/B test.
3. Compare freight cost per order by state to see whether shipping explains the higher order values outside SP.
4. Focus retention and marketing effort first on the states that generate most of the revenue (SP, RJ, MG).

## Limitations
- Retention here means "placed a delivered order in that month". It does not capture customers who return after a longer gap.
- Cohorts with fewer than 500 customers and states with fewer than 500 customers are excluded from the charts to avoid noisy results.
- Individual heatmap cells are small, so the overall pattern is more reliable than any single cell.
- The dataset covers a limited period, so later cohorts have fewer months to observe.
- Part 2 shows a strong association between late delivery and bad reviews, not proof of cause. Late orders may differ by region, product size or seller.

## Dashboard
Live dashboard: https://public.tableau.com/app/profile/sreeya.manne/viz/E-CommerceCustomerInsightsDashboard/Dashboard1

<img width="2058" height="1784" alt="image" src="https://github.com/user-attachments/assets/8c16b645-b51c-4a58-8545-e17395d81976" />

## How to reproduce
1. Load the Olist tables into BigQuery.
2. Run the SQL files in `sql/` in numerical order.
3. The result tables are exported to `data/` (`retention_by_cohort.csv`, `ltv_by_customer.csv`, `rfm_scores.csv`) and are the data source for the Tableau dashboard.
4. For Part 2, open `python/olist_delivery_reviews.ipynb` in Google Colab, upload the Kaggle `archive.zip`, and run the cells from top to bottom.
