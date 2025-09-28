Project summary

Objective: Use SQL to extract, analyze, and optimize information from an Ecommerce dataset. The deliverables include a SQL file containing queries and screenshots of the outputs. This README explains the purpose of each query, how to run them, and highlights best-practice SQL patterns (SELECT, WHERE, ORDER BY, GROUP BY, JOINS, subqueries, aggregates, views, and indexing).

Tools supported: MySQL, PostgreSQL, or SQLite

Dataset used: Ecommerce_SQL_Database (or any equivalent ecommerce dataset). Example tables typically present: customers, orders, order_items, products, categories, payments, employees, shipping.

Screenshots & output pages for the task are available in the uploaded file. 

Task-4

How to run (quick)

SQLite

# create DB and import SQL dump
sqlite3 ecommerce.db < data/ecommerce_db_dump.sql

# run queries interactively
sqlite3 ecommerce.db
.read sql/queries.sql


MySQL

mysql -u your_user -p
CREATE DATABASE ecommerce;
USE ecommerce;
SOURCE data/ecommerce_db_dump.sql;
SOURCE sql/queries.sql;


PostgreSQL

psql -U your_user -d postgres
CREATE DATABASE ecommerce;
\c ecommerce
\i data/ecommerce_db_dump.sql
\i sql/queries.sql

What’s included in sql/queries.sql

Each query in queries.sql is labeled and commented. Below are the main query categories with short examples you can copy-paste and adapt.

1) Basic SELECT + WHERE + ORDER BY

Purpose: simple filtering and sorting.

-- Q1: Top 20 customers by total order value (simple SELECT/WHERE/ORDER BY)
SELECT c.customer_id, c.name, SUM(oi.quantity * oi.unit_price) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_date >= '2024-01-01'
GROUP BY c.customer_id, c.name
ORDER BY total_spent DESC
LIMIT 20;


2) GROUP BY + Aggregate functions (SUM, AVG, COUNT)

Purpose: summary-level metrics (sales, average order value, counts).

-- Q2: Monthly sales and average order value
SELECT
  DATE_TRUNC('month', o.order_date) AS month,
  SUM(oi.quantity * oi.unit_price) AS monthly_sales,
  AVG(oi.quantity * oi.unit_price) AS avg_item_value,
  COUNT(DISTINCT o.order_id) AS orders_count
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY 1
ORDER BY 1;


3) JOINS (INNER, LEFT, RIGHT)

Purpose: combine product/customer/order info, and include/exclude unmatched rows.

-- Q3: All orders with customer info (LEFT JOIN keeps orders even if customer record missing)
SELECT o.order_id, o.order_date, c.customer_id, c.name, p.product_id, p.product_name, oi.quantity
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id;


If using MySQL (no RIGHT needed here), but show RIGHT JOIN example where appropriate:

-- Example RIGHT JOIN: products that never sold (MySQL/Postgres syntax)
SELECT p.product_id, p.product_name
FROM order_items oi
RIGHT JOIN products p ON oi.product_id = p.product_id
WHERE oi.product_id IS NULL;


4) Subqueries (correlated and non-correlated)

Purpose: pick top-N per group, filter by aggregate values, or compute running comparisons.

-- Q4: Customers whose total spending > average customer spending (subquery)
SELECT customer_id, total_spent
FROM (
  SELECT c.customer_id, SUM(oi.quantity * oi.unit_price) AS total_spent
  FROM customers c
  JOIN orders o ON c.customer_id = o.customer_id
  JOIN order_items oi ON o.order_id = oi.order_id
  GROUP BY c.customer_id
) t
WHERE total_spent > (SELECT AVG(total_spent) FROM (
                       SELECT SUM(oi.quantity * oi.unit_price) AS total_spent
                       FROM customers c
                       JOIN orders o ON c.customer_id = o.customer_id
                       JOIN order_items oi ON o.order_id = oi.order_id
                       GROUP BY c.customer_id
                     ) s);


5) Views for analysis

Purpose: create reusable result sets for complex joins/aggregates.

-- Q5: Create a view for customer lifetime value (LTV)
CREATE VIEW v_customer_ltv AS
SELECT c.customer_id, c.name, COUNT(DISTINCT o.order_id) AS orders_count,
       SUM(oi.quantity * oi.unit_price) AS total_spent,
       AVG(oi.quantity * oi.unit_price) AS avg_item_value
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY c.customer_id, c.name;


6) Optimization: Indexes

Purpose: speed up frequent lookups and joins.

-- Q6: Create indexes to optimize common joins and filters
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_products_category_id ON products(category_id);

-- Composite index example for queries filtering by order_date and customer_id
CREATE INDEX idx_orders_date_customer ON orders(order_date, customer_id);


Tip: Use EXPLAIN (MySQL/Postgres) to check query plans and confirm index usage.

Visuals / Screenshots

All screenshot outputs and exported outputs for each query are available in the task document and screenshots folder (or combined inside Task-4.pdf). Use those images in your repo under /screenshots/ or keep the provided PDF for a compact single-file submission. 

Task-4

Example workflow to capture outputs (for submission)

Run each SQL query in your DB client (MySQL Workbench, pgAdmin, sqlite3 CLI, or DBeaver).

Export result as CSV and/or take a screenshot.

Put the screenshot in /screenshots/ and reference it next to the corresponding query in results/outputs.md. Or combine all outputs in a single PDF (Task-4.pdf style). 

Task-4

Tips & Best practices

Keep queries modular: write smaller CTEs or subqueries and combine them. This improves readability and debugging.

Use EXPLAIN and ANALYZE to find slow queries before adding indexes.

For big data, prefer materialized views (Postgres) when a derived table is expensive and infrequently updated.

Document every query with a short comment explaining purpose, table assumptions, and expected output columns.

Include LIMIT during development to avoid huge result dumps.

What to include in your GitHub submission

sql/queries.sql — all queries in order (commented and numbered).

sql/indexes.sql — index creation scripts and reasoning.

data/ — schema or dump used to run locally (if permitted).

screenshots/ — PNGs of the outputs, or the combined Task-4.pdf (as included). 

Task-4

README.md — (this file) with steps to reproduce and short explanations.
