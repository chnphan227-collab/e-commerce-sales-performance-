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

Analyze e-commerce sales performance to:

- Evaluate overall sales results and revenue trends.
- Identify the contribution of products, brands, and categories to total revenue.
- Understand the key components influencing Average Order Value (AOV).
- Examine order status patterns and identify potential cancellation and return issues.

The analysis aims to generate actionable insights that support data-driven sales and operational decisions.

---

## 3. Dataset Overview

The theLook E-commerce dataset contains information about users, orders, order items, products, inventory, distribution centers, and website events.

### Tables and Grain

| Table | Grain | Description |
|---|---|---|
| `users` | One row per user | User profiles and acquisition information |
| `orders` | One row per order | Order-level information and status |
| `order_items` | One row per order item | Product-level transaction information |
| `products` | One row per product | Product attributes, categories, brands, and pricing |
| `events` | One row per event | Website user activity and event information |
| `inventory_items` | One row per inventory item | Individual inventory item information |
| `distribution_centers` | One row per distribution center | Distribution center information |

### Data Dictionary

The Data Dictionary documents the tables and their fields, including data types and descriptions.

[View Data Dictionary](docs/data_dictionary.md)

---

## 4. Data Understanding & Validation

Before conducting the analysis, data validation is performed to assess data quality and understand the structure of the dataset.

The validation process covers:

- **Primary Key Validation:** Checking uniqueness and NULL values in key fields.
- **Foreign Key Validation:** Checking relationships between tables and identifying orphan records.
- **NULL Validation:** Identifying missing values in relevant fields.
- **Duplicate Validation:** Checking for duplicate records.
- **Data Consistency:** Examining relationships between order-level and item-level information, particularly order statuses and timestamps.
- **Business Logic Validation:** Assessing whether the data supports the definitions used for sales metrics.

Data quality findings and relevant limitations will be documented as part of the analysis.

---

## 5. Sales Performance Analysis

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

## 6. Key Insights & Recommendations

This section will present the key findings from the analysis, explain their business implications, and provide recommendations based on the observed data.

*To be completed after the analytical process.*

---

## 7. Tools & Technologies

| Tool | Purpose |
|---|---|
| Google BigQuery | Data exploration, validation, and SQL analysis |
| Python (Google Colab) | Exploratory Data Analysis and further investigation |
| Power BI | Dashboard development and data visualization |
