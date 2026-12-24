# Olist E-Commerce Performance & Delivery Analytics

An end-to-end cloud data warehouse and BI project analyzing **99,441 real-world Brazilian marketplace orders** (~R$ 16.0M in payment value) using **Google BigQuery** and **Data Studio (Looker Studio)**.

## Live Dashboard
* **Interactive Report:** [Olist E-Commerce Performance & Delivery Analytics](https://datastudio.google.com/reporting/ca36c84d-1afd-4d8f-924b-013b882410d6/page/Ri1FG)

## Architecture
* **Raw Layer (`ecommerce_raw`):** 7 core Olist CSV tables ingested into BigQuery Sandbox (`orders`, `order_items`, `order_payments`, `order_reviews`, `products`, `customers`, `category_translation`).
* **Analytics Layer (`ecommerce_analytics`):** `vw_order_performance` SQL view pre-aggregating items, payments, and reviews to the **order grain** before joining.
* **BI Layer (Data Studio):** Executive KPI scorecards, monthly revenue trend, delivery status vs. review score breakdown, and interactive `order_status` / `customer_state` filters.

## Key Engineering Challenge: Preventing Revenue Fan-Out
In Olist, a single order can have multiple line items *and* multiple payment records. Joining `orders`, `order_items`, and `order_payments` directly causes row duplication and silently inflates `SUM(payment_value)`.  
**Solution:** Pre-aggregated `order_items`, `order_payments`, and `order_reviews` inside CTEs (`GROUP BY order_id`) before performing `LEFT JOIN`s to `orders`, preserving a clean 1-row-per-order grain (`99,441` rows).

## Key Findings
* **Total Orders:** 99,441
* **Total Payment Value:** 16,008,872.12
* **Average Order Value (AOV):** 160.99
* **Average Review Score:** 4.09 / 5.00
* **Delivery Impact:** Late and undelivered orders show a sharp drop in average review scores compared to on-time deliveries.

## Tools Used
* Google BigQuery (Sandbox)
* SQL (CTEs, Aggregations, Date/Timestamp Functions)
* Google Data Studio / Looker Studio
