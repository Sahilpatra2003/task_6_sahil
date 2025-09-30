# 📊 Task 6 – Sales Trend Analysis Using Aggregations

## 📌 Objective
The goal of this task is to **analyze monthly revenue and order volume** from the `online_sales` dataset.  
This involves using SQL aggregation functions to identify sales trends and highlight top-performing months.

---

## 🛠️ Tools & Technologies
- **Database**: PostgreSQL / MySQL / SQLite  
- **Language**: SQL  
- **Dataset**: `online_sales` (orders table with fields: `order_date`, `amount`, `product_id`, `order_id`)  

---

## 📂 Dataset Structure
| Column       | Type      | Description                           |
|--------------|-----------|---------------------------------------|
| order_id     | INT       | Unique identifier for each order      |
| order_date   | DATE/TIME | Date when the order was placed        |
| amount       | DECIMAL   | Order amount (Revenue)                |
| product_id   | INT       | Product identifier                    |

---

## 🧮 SQL Queries

### 1. Monthly Revenue & Order Volume
```sql
SELECT
    EXTRACT(YEAR FROM order_date) AS year,
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS order_volume
FROM online_sales
GROUP BY year, month
ORDER BY year, month;

2. Top 3 Months by Revenue
SELECT
    EXTRACT(YEAR FROM order_date) AS year,
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(amount) AS total_revenue
FROM online_sales
GROUP BY year, month
ORDER BY total_revenue DESC
LIMIT 3;


Sample Output (Illustrative)

| Year | Month | Total Revenue | Order Volume |
| ---- | ----- | ------------- | ------------ |
| 2023 | 01    | 120,500       | 320          |
| 2023 | 02    | 98,200        | 290          |
| 2023 | 03    | 150,400       | 410          |


Key Learnings

Grouping data using GROUP BY year, month.

Using aggregate functions (SUM, COUNT, AVG).

Difference between COUNT(*) and COUNT(DISTINCT col).

Handling NULLs with aggregate functions.

Ordering results using ORDER BY.

Extracting Top-N results with LIMIT.



Interview Questions & Answers

How do you group data by month and year?
→ Use EXTRACT(YEAR FROM order_date) and EXTRACT(MONTH FROM order_date) with GROUP BY.

Difference between COUNT(*) and COUNT(DISTINCT col)?
→ COUNT(*) counts all rows, while COUNT(DISTINCT col) counts only unique non-NULL values.

How do you calculate monthly revenue?
→ Use SUM(amount) grouped by year and month.

What are aggregate functions in SQL?
→ Functions like SUM, AVG, COUNT, MIN, MAX used to summarize data.

How are NULLs handled in aggregates?
→ Most aggregates ignore NULLs by default. Use COALESCE() if needed.

Role of ORDER BY and GROUP BY?
→ GROUP BY groups data, while ORDER BY sorts final results.

How do you get the top 3 months by sales?
→ Order by SUM(amount) DESC and apply LIMIT 3.

