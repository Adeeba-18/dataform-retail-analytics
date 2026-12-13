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
