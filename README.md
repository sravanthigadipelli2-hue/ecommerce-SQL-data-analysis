# E-Commerce SQL Data Analysis

A collection of structured SQL queries designed to analyze e-commerce order data, track city-wise revenue performance, rank transactions, and identify repeat buyers.

## SQL Concepts Covered
* **DDL & DML:** Table creation (`CREATE TABLE`) and data insertion (`INSERT INTO`)
* **Aggregations & Grouping:** `SUM()`, `COUNT()`, `GROUP BY`, and `HAVING` clauses
* **Window Functions:** `DENSE_RANK()` with `PARTITION BY` for category-level order ranking
* **Filtering & Sorting:** `ORDER BY` for revenue-based prioritization

## Queries Included
1. **City-Wise Revenue Breakdown:** Calculates total orders and revenue generated per city.
2. **Category Order Ranking:** Ranks customer purchases within each product category from highest to lowest value.
3. **Repeat Customer Detection:** Filters customers with multiple orders and calculates their total spend.
