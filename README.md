# E-commerce Sales Performance Analysis

## 1. Introduction

### Business Background

TheLook is a simulated online fashion retailer. Management wants to evaluate the store's sales performance, understand the key factors influencing revenue, and identify potential issues in the order fulfillment process.

### Dataset Source

This project uses the publicly available [theLook E-commerce dataset](https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce?hl=en&project=causal-flame-283208), hosted on Google BigQuery.

**Note:** The dataset contains synthetic data and does not represent actual business transactions.

### Analysis Tools

- **SQL:** Google BigQuery
- **Python:** Google Colab
- **Data Visualization:** Power BI

---

## 2. Business Objective

Analyze e-commerce sales performance to: Analyze e-commerce sales performance to understand revenue trends, product category contributions, and customer purchasing behavior, supporting data-driven business decisions.

The analysis aims to generate actionable insights that support data-driven sales and operational decisions.

---

## 3. Dataset Overview

The theLook E-commerce dataset contains information about users, orders, order items, products, inventory, distribution centers, and website events.

### Tables and Columns

| Table | Columns |
|---|---|
| `users` | `id`, `first_name`, `last_name`, `email`, `age`, `gender`, `state`, `street_address`, `postal_code`, `city`, `country`, `latitude`, `longitude`, `traffic_source`, `created_at` |
| `orders` | `order_id`, `user_id`, `status`, `gender`, `created_at`, `returned_at`, `shipped_at`, `delivered_at`, `num_of_item` |
| `order_items` | `id`, `order_id`, `user_id`, `product_id`, `inventory_item_id`, `status`, `created_at`, `shipped_at`, `delivered_at`, `returned_at`, `sale_price` |
| `products` | `id`, `cost`, `category`, `name`, `brand`, `retail_price`, `department`, `sku`, `distribution_center_id` |
| `events` | `id`, `user_id`, `sequence_number`, `session_id`, `created_at`, `ip_address`, `city`, `state`, `postal_code`, `browser`, `traffic_source`, `uri`, `event_type` |
| `inventory_items` | `id`, `product_id`, `created_at`, `sold_at`, `cost`, `product_category`, `product_name`, `product_brand`, `product_retail_price`, `product_department`, `product_sku`, `product_distribution_center_id` |
| `distribution_centers` | `id`, `name`, `latitude`, `longitude` |

### Data Dictionary

The Data Dictionary documents the tables and their fields, including data types and descriptions.

[View Data Dictionary](docs/data_dictionary.md)

---

## 4. Sales Performance Analysis

The analysis is organized into five areas:

### A. Performance

Evaluate the store's overall sales performance through:

- Completed Revenue
- Completed Orders
- Average Order Value (AOV)

### B. Trend

Examine how key sales metrics change over time:

- Monthly Revenue
- Monthly Completed Orders
- Monthly AOV

### C. Contribution

Identify the products and product groups contributing to total revenue:

- Revenue by Category
- Revenue by Brand
- Revenue by Product
- Revenue Contribution Percentage
- Cumulative Revenue Contribution Percentage

### D. Drivers

Investigate the components influencing changes in Average Order Value:

- Average Selling Price (ASP)
- Average Items per Order
- Product Mix Analysis

### E. Execution

Examine order processing outcomes and identify potential operational issues:

- Order Status Distribution
- Cancellation Rate
- Return Rate
- Cancellation and Return Patterns by Product, Brand, and Location

---

## 5. Key Insights & Recommendations

This section will present the key findings from the analysis, explain their business implications, and provide recommendations based on the observed data.

*To be completed after the analytical process.*
