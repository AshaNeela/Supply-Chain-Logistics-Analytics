# Supply-Chain-Logistics-Analytics
Created a SQL-based analytical data warehouse that helps evaluate order operations, product performance, warehouse activity and shipment efficiency
# Supply Chain & Logistics Analytics using MySQL and Snowflake

## 1. Project Overview

This project analyses supply chain and logistics operations using MySQL and Snowflake.

The objective is to transform operational data into meaningful business insights using SQL.

## 2. Technologies Used

- MySQL 8.4
- Snowflake Cloud Data Warehouse
- SQL
- Amazon S3
- CSV files

## 3. Project Architecture

MySQL Source Database → CSV Export → Amazon S3 → Snowflake RAW → STAGING → MART → ANALYTICS

## 4. Dataset

The project contains eight source tables:

- Customers
- Products
- Suppliers
- Warehouses
- Carriers
- Orders
- Order Items
- Shipments

## 5. Snowflake Data Warehouse Design

The project follows a star schema.

**Fact table:**
- FACT_ORDER_LINE

**Dimension tables:**
- DIM_CUSTOMER
- DIM_PRODUCT
- DIM_SUPPLIER
- DIM_WAREHOUSE
- DIM_CARRIER
- DIM_DATE

## 6. Data Processing

- Loaded CSV files into Snowflake using an external stage and COPY INTO.
- Cleaned source data in the STAGING layer.
- Converted data types and standardised text values.
- Performed data quality checks.
- Created fact and dimension tables.

## 7. Business Analysis

The project answers questions related to:

- Monthly order value
- Top-performing products
- Customer order behaviour
- Order cancellation percentage
- Warehouse performance
- Supplier performance
- Carrier performance
- Average delivery duration
- Shipping costs

## 8. SQL Concepts Used

- SELECT, WHERE, GROUP BY, ORDER BY
- INNER JOIN and LEFT JOIN
- Aggregate functions
- Subqueries and CTEs
- CASE statements
- Window functions
- DENSE_RANK and LAG
- Date calculations
- Views

## 9. Project Outcome

Created a SQL-based analytical data warehouse that helps evaluate order operations, product performance, warehouse activity and shipment efficiency.
