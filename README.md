# E-commerce Data Engineering Project

## Project Overview
This project demonstrates an end-to-end data engineering pipeline using PySpark. It processes customer, product, and order data and generates useful business insights.

## Technologies Used
- Python
- PySpark
- SQL
- Google Colab
- CSV
- Parquet

## Dataset
- customers.csv
- products.csv
- orders.csv

## Project Workflow

1. Read source CSV files using PySpark.
2. Joined customers, products, and orders datasets.
3. Calculated total order amounts.
4. Performed data quality checks.
5. Created Silver Layer by removing duplicates and missing values.
6. Created Gold Layer with product-wise revenue.
7. Saved processed data in Parquet format.
8. Performed SQL analysis.
9. Implemented a basic incremental loading demonstration.

## Key Results
- Initial Orders: 5
- Incremental Orders: 2
- Final Orders: 7
- Initial Revenue: ₹1,17,000
- Updated Revenue: ₹1,67,000

## Business Analysis
- Product-wise revenue
- Customer-wise revenue
- Best-selling products
- Total revenue

## Conclusion
This project helped me understand PySpark transformations, joins, data quality checks, SQL analysis, Parquet storage, and incremental loading concepts.
