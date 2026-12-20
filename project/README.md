# Supply Chain & Logistics Analytics using MySQL and Snowflake

## Project overview
This SQL portfolio project analyses supply chain and logistics operations. MySQL is used as the source OLTP database and Snowflake is used as the cloud data warehouse.

## Architecture
MySQL → CSV export → Amazon S3 → Snowflake RAW → STAGING → MART → ANALYTICS

This is a file-based ETL workflow. It is not a real-time CDC or continuous replication pipeline.

## Technologies
- MySQL 8.0
- Snowflake SQL
- Amazon S3
- CSV

## Source tables
CUSTOMERS, PRODUCTS, SUPPLIERS, WAREHOUSES, CARRIERS, ORDERS, ORDER_ITEMS, SHIPMENTS.

## Snowflake layers
- RAW: source CSV landing tables.
- STAGING: cleaned and typed data.
- MART: dimension tables and order-line fact table.
- ANALYTICS: business-facing SQL views.

## Business questions
The SQL scripts cover order value, monthly trends, top products, cancellations, warehouse and supplier performance, customer behaviour, carrier performance, delivery duration and shipping costs.

## Repository layout
See the numbered folders for source DDL, raw loading, staging transformations, data quality checks, warehouse tables, analytics queries, views and diagrams.

## How to use
1. Create and populate the MySQL source tables using the provided dataset.
2. Configure a Snowflake storage integration and external stage for your own S3 bucket.
3. Review and run the RAW table and COPY INTO statements.
4. Run staging transformations.
5. Run data quality checks and investigate any returned records.
6. Build dimensions, then the fact table.
7. Run business analysis queries and create analytical views.

## Important notes
- Replace the example S3 URL and integration placeholders with your own environment settings.
- Never commit passwords, AWS access keys, tokens or private connection details.
- Review the duplicate-shipment check before creating `FACT_ORDER_LINE`. If an order item has multiple shipments, joining shipment rows directly can duplicate order-item measures. Keep shipment analytics at shipment grain or aggregate shipment data first.
- Gross `ORDER_VALUE` is ordered quantity multiplied by unit price. It is not necessarily recognised or paid revenue.
- Validate row counts and data quality before reporting project results. Example expected dataset counts should be checked against the actual CSV files you loaded.

## Project status
SQL scripts are provided as a reproducible project template. Actual execution and validation results should be added by the project owner after running them in their Snowflake and MySQL environments.
