# E-Commerce Sales Database & Analysis (SQL)

## Overview
Relational database design and analysis project built in MySQL. Models a full e-commerce order pipeline  customers, products, orders, employees, shippers, suppliers and answers 15 business questions using SQL, including window functions and subqueries.

## Tools Used
MySQL / MySQL Workbench

## What I Did
- Designed and built an 8-table relational schema (`Customers`, `Orders`, `OrderDetails`, `Products`, `Categories`, `Employees`, `Shippers`, `Suppliers`) with primary and foreign key constraints.
- Wrote 15 analytical queries covering multi-table joins, aggregations, and window functions.
- Used `RANK()` to rank employees by total sales, `PERCENT_RANK()` to find order-quantity percentiles, and `PARTITION BY` to calculate year-over-year sales growth per product.
- Used a correlated subquery to find the highest-revenue product in each category, and a `HAVING` clause to flag products ordered only once.

## Example Questions Answered
- Which employees generated the most total sales, and how do they rank against each other?
- What is the year-over-year sales growth for each product?
- Which product in each category generates the most revenue?
- Which customers placed multiple orders on the same date?
- What orders exceed $100 in total value with at least one item discounted 5% or more?

## Files in this Repo
- `Toluwanimi_SQL_Project.sql` — full schema (table creation, foreign keys, sample data) and all 15 analytical queries

## Skills Demonstrated
Relational database design, SQL joins, aggregation (`GROUP BY`), window functions (`RANK`, `PERCENT_RANK`, `PARTITION BY`), correlated subqueries, business-question-driven query writing
