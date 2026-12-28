# e-commerce-sales-performance
to understand revenue trends, product category contributions, and customer purchasing behavior, supporting data-driven business decisions
1. Introduction
Business case: TheLook is a simulated online fashion store. Management aims to evaluate sales performance, understand the factors influencing revenue, and identify issues within the order processing workflow.

Data source: https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce?hl=en&project=causal-flame-283208
Analysis Platform: SQL on Google BigQuery, Python (Google Colab), Power BI.

ER Diagram


7 Tables & Columns
Table Name	Columns
users	id, first_name, last_name, email, age, gender, state, street_address, postal_code, city, country, latitude, longitude, traffic_source, created_at
order_items	id, order_id, user_id, product_id, inventory_item_id, status, created_at, shipped_at, delivered_at, returned_at, sale_price
distribution_centers	id, name, latitude, longitude
inventory_items	id, product_id, created_at, sold_at, cost, product_category, product_name, product_brand, product_retail_price, product_department, product_sku, product_distribution_center_id
products	id, cost, category, name, brand, retail_price, department, sku, distribution_center_id
orders	order_id, user_id, status, gender, created_at, returned_at, shipped_at, delivered_at, num_of_item
events	id, user_id, sequence_number, session_id, created_at, ip_address, city, state, postal_code, browser, traffic_source, uri, event_type

2. Business Objective
Analyze e-commerce sales performance to understand revenue trends, product category contributions, and customer purchasing behavior, supporting data-driven business decisions.
3.Sales Performance Analysis
