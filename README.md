# Olist E-commerce SQL Analysis

## Overview
SQL analysis of a Brazilian e-commerce dataset (about 100K orders across 8 related tables) using MySQL. The project answers six business questions using joins, CTEs, aggregations and window functions.

## Dataset
Brazilian E-Commerce Public Dataset by Olist (Kaggle): [https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce]

## Tools
MySQL 8, MySQL Workbench

## Business Questions
1. How does monthly revenue trend?
2. Which product categories earn the most?
3. Which states have the most customers and orders?
4. Do late deliveries lower review scores?
5. Who are the top 10 sellers by revenue?
6. Which payment methods are used most?

## Key Findings
- [Finding 1, e.g. Revenue peaked in (month, year) at about (value).]
- [Finding 2, e.g. The top category was (name), with (value) in sales.]
- [Finding 3, e.g. Late orders had an average review score of (X) compared with (Y) for on-time orders.]
- [Finding 4, e.g. (Payment type) was used for about (X)% of payments.]

## SQL Techniques Used
JOINs (multiple tables), GROUP BY, CASE, CTEs, window functions (RANK), date functions

## Files
- `olist_analysis.sql`: all queries with comments
- `Screenshots/`: query results

## Sample Result
![Monthly revenue](Screenshots/01_monthly_revenue.png)
