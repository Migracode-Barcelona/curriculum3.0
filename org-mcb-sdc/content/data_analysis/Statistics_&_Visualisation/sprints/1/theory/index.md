+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++

# Week 13: CTEs & Subqueries

Subqueries and common table expressions (CTEs) allow you to break a SQL problem into smaller steps. A subquery is a query nested inside another query. A CTE, written with the `WITH` clause, gives an intermediate query a name so it can be used by the main query. Both are useful when the answer depends on a calculated or filtered result.

## 1. What is a subquery?

A subquery is a `SELECT` statement inside another SQL statement. The inner query runs first and produces a value or a temporary result that the outer query uses. Subqueries are often useful when you need to compare rows with an overall calculation, such as an average, maximum, or total.

```sql
SELECT product_name, price
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

The inner query calculates the average price. The outer query then returns products whose price is greater than that value.

## 2. Subqueries in the WHERE clause

A subquery in `WHERE` is useful when the filtering condition must be calculated from the data. The inner query can return one value or several values.

- **One value:** Use comparison operators such as `=`, `>`, `<`, `>=`, or `<=`.
- **Several values:** Use `IN` when the subquery returns a list of possible values.

```sql
SELECT customer_id, total_amount
FROM orders
WHERE total_amount IN (
    SELECT MAX(total_amount)
    FROM orders
    GROUP BY customer_id
);
```

The inner query returns the largest order amount for each customer. `IN` allows the outer query to keep rows whose amount matches one of those values.

Always consider what the inner query returns. A comparison such as `>` expects one value, while `IN` is designed for multiple values.

## 3. Subqueries in the FROM clause

A subquery in `FROM` acts like a temporary table. This is useful when you first need to calculate a summary and then filter or sort that summary in an outer query.

```sql
SELECT customer_id, total_spent
FROM (
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY customer_id
) AS customer_totals
WHERE total_spent > 1000;
```

The inner query creates one row per customer. The outer query then keeps only customers whose calculated total is greater than 1,000. The temporary result must have an alias, here called `customer_totals`.

## 4. Common Table Expressions with WITH

A common table expression (CTE) is a named temporary result created at the beginning of a query. CTEs use the `WITH` clause and make multi-step queries easier to read.

```sql
WITH customer_totals AS (
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY customer_id
)
SELECT customer_id, total_spent
FROM customer_totals
WHERE total_spent > 1000;
```

This returns the same result as the previous example. The difference is that the intermediate result has a clear name and is separated from the final `SELECT` statement.

## 5. Multiple CTEs

A query can contain more than one CTE. Each CTE is separated by a comma, and a later CTE can use an earlier CTE. This lets you describe a problem as a sequence of named steps.

```sql
WITH customer_totals AS (
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY customer_id
),
large_customers AS (
    SELECT customer_id, total_spent
    FROM customer_totals
    WHERE total_spent > 1000
)
SELECT *
FROM large_customers;
```

Here, `customer_totals` is created first. The second CTE filters that result, and the final query returns the rows from `large_customers`.

## 6. Subqueries or CTEs?

- **Use a subquery when:** The nested calculation is short and only used once.
- **Use a CTE when:** The query has several steps or the intermediate result needs a meaningful name.
- **Use multiple CTEs when:** You want to make a complex analysis easier to follow step by step.

Both approaches can often solve the same problem. Choose the version that is easiest to read, check, and explain.

## 7. A Simple Way to Build a Multi-Step Query

When a question seems difficult, break it into these steps:

1. **Identify the intermediate result:** What calculation or filtered table do you need first?
2. **Write and test that step:** Run the inner query or CTE on its own and inspect the result.
3. **Give it a clear name:** For a CTE, use a name such as `customer_totals` or `monthly_sales`.
4. **Write the final query:** Use the intermediate result to answer the original question.
5. **Check the result:** Make sure the number of rows and calculated values make sense.

## Recommended Reading

- **SQLite: The WITH Clause**  
  https://www.sqlite.org/lang_with.html  
  Official SQLite documentation for ordinary and recursive common table expressions. Focus on ordinary CTEs and the basic `WITH` syntax.

- **SQLZoo: Subqueries**  
  https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial  
  Interactive beginner exercises for `SELECT` statements that contain nested `SELECT` statements.