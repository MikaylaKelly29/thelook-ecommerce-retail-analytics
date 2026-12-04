[readme (1).md](https://github.com/user-attachments/files/35884418/readme.1.md)
# TheLook E-Commerce: Margin Leakage, Returns & Fulfillment Analysis

An end-to-end retail and supply-chain analytics case study examining **181,404 order items** (`26,451` monthly category-warehouse records, `2019–2026`) from Google BigQuery's `thelook_ecommerce` dataset to pinpoint revenue leakage, warehouse fulfillment bottlenecks, and department margin differences.

## Tech Stack
* **Cloud SQL & Data Engineering:** Google BigQuery (`bigquery-public-data.thelook_ecommerce` — 5-table join across `order_items`, `orders`, `products`, `distribution_centers`, and `users` with CTEs, `LAG()`, and `RANK()`)
* **Statistical Analysis & EDA:** Python (`pandas`, `scipy.stats`, `seaborn`, `matplotlib`), Jupyter Notebook
* **BI & Dashboarding:** Power BI Desktop (DAX Quick Measures, KPI cards, interactive slicers, and Top-N filtering)

## Business Questions
1. **Margin & Return Leakage:** How much gross revenue is lost to returns and cancellations, and which product categories drive the largest dollar leakage?
2. **Fulfillment Bottlenecks:** Do distribution centers differ in fulfillment lead times and return rates—and does slower shipping actually drive higher returns?
3. **Department Profitability:** Is there a statistically significant gross margin difference between Men's and Women's apparel?

## Key Findings
* **Nearly 1 in 4 Items Fails to Complete:** Alongside **$2.76M** in completed revenue (**$1.43M** gross profit), **$2.69M** was lost to returns (**9.98%**) and cancellations (**15.01%**).
* **Category Concentration:** `Outerwear & Coats` and `Jeans` lead both completed revenue and dollar leakage, while `Tops & Tees` (**10.93%**) and `Maternity` (**10.69%**) record the highest return rates.
* **Warehouse Variance Without Shipping Causality:** Return rates vary significantly across the 10 distribution centers (`Kruskal-Wallis H = 88.97, p = 2.62e-15`), led by **Mobile AL** (`10.20%` return rate, `3.12 days` avg fulfillment) vs. **Savannah GA** (`2.93 days`). However, fulfillment lead time has no meaningful correlation with return rate (`Spearman r = 0.0073, p = 0.304`), proving returns stem from product fit and category mix rather than transit speed.
* **Department Margin Advantage:** Women's apparel achieves a significantly higher median gross margin than Men's (`52.28%` vs. `51.30%`, `Mann-Whitney p = 2.96e-08`).

## Repository Files
* [thelook\_ecommerce\_retail\_analysis.sql](https://www.google.com/search?q=thelook_ecommerce_retail_analysis.sql) — BigQuery SQL pipeline joining 5 retail tables and computing weighted margins, leakage, and fulfillment lead times.
* [thelook\_ecommerce\_eda.ipynb](https://www.google.com/search?q=thelook_ecommerce_eda.ipynb) — Jupyter Notebook auditing nulls/outliers, running `scipy.stats` tests, and scoring the dataset.
* [thelook\_powerbi\_scored.csv](https://www.google.com/search?q=thelook_powerbi_scored.csv) — Cleaned 26,451-row dataset powering Power BI.
* [e-commerce visuals PDF.pdf](https://www.google.com/search?q=e-commerce%2520visuals%2520PDF.pdf) — Exported Power BI Desktop executive dashboard.
* [thelook\_ecommerce\_case\_study.pdf](https://www.google.com/search?q=thelook_ecommerce_case_study.pdf) — 7-slide visual presentation deck.

## Data Scope
* **Source:** [TheLook Ecommerce BigQuery Public Dataset](https://mastheadata.com/bigquery/public-datasets/thelook-ecommerce) (synthetic retail schema maintained by Google for analytics benchmarking).
