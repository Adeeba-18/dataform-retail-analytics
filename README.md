# Retail Analytics Pipeline (Dataform + BigQuery)

A small SQL pipeline I built in Dataform on BigQuery, using Google's public thelook_ecommerce dataset.

## What it does
- Reads raw orders and order items from the public dataset
- Cleans them into staging tables
- Builds a daily sales table with order counts and revenue by status

## Tables
- staging.stg_orders
- staging.stg_order_items
- marts.daily_sales

## Data quality checks
Dataform assertions check for duplicate IDs (orders, order items) and null values in key columns. All 5 checks passed on the last run.

## Tools
BigQuery, Dataform, SQL, GitHub

## Screenshots

**Dependency graph**
![Compiled graph](compiled-graph.png)

**Successful run: 3 tables, 5 assertions**
![Run success](run-success.png)

**Output: daily_sales preview**
![daily_sales preview](daily-sales-preview.png)

**Orders and revenue by status**
![Status summary](status-summary.png)
