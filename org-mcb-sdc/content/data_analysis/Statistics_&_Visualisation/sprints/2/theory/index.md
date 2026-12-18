+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++


# Window Functions

Window functions perform calculations across a set of table rows that are related to the current row. Unlike standard aggregate functions (`GROUP BY`), window functions do not collapse the rows into a single output. Instead, they keep the original rows intact while appending the calculated value.

## 1. The OVER() Clause

The `OVER()` clause defines the "window" (the set of rows) the function operates on.

- **Empty `OVER()`:** The window is the entire result set.
- It allows you to compare an individual row's value against an aggregate of the whole table (e.g., calculating a single item's price as a percentage of total revenue) without requiring complex subqueries.

## 2. PARTITION BY

`PARTITION BY` divides the result set into partitions (groups) to which the window function is applied independently.

- It functions similarly to `GROUP BY`, but retains the row-level detail.
- **Example:** `SUM(price) OVER (PARTITION BY order_id)` calculates the total order cost and displays it on every individual item row belonging to that order.

## 3. Ranking Functions

Ranking functions assign a rank to each row within a partition based on a specific ordering.

- **`RANK()`:** Assigns a rank with gaps. If two rows tie for rank 1, the next row is ranked 3.
- **`DENSE_RANK()`:** Assigns a rank without gaps. If two rows tie for rank 1, the next row is ranked 2.
- **`ROW_NUMBER()`:** Assigns a unique, sequential integer to each row, regardless of ties.
- Always requires an `ORDER BY` inside the `OVER()` clause.

## 4. Value Functions (LEAD and LAG)

These functions allow you to access data from subsequent or preceding rows in the same result set without using self-joins.

- **`LAG(column, offset)`:** Accesses data from a previous row. Crucial for calculating day-over-day changes or time between orders.
- **`LEAD(column, offset)`:** Accesses data from a subsequent row.
- Both require an `ORDER BY` inside the `OVER()` clause to ensure the sequence is predictable.

## Recommended Reading

- **Mode Analytics: SQL Window Functions**  
  https://mode.com/sql-tutorial/sql-window-functions/  
  A highly visual, beginner-friendly breakdown of window functions applied to real-world datasets.

- **Dench: DuckDB Window Functions Practical Guide**  
  https://www.dench.com/blog/duckdb-window-functions  
  An overview specifically focused on DuckDB's implementation of window functions, covering syntax and performance tips.