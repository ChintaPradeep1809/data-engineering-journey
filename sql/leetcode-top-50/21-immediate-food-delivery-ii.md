# 21. Immediate Food Delivery II

| | |
|---|---|
| **LeetCode** | [#1174](https://leetcode.com/problems/immediate-food-delivery-ii/) |
| **Difficulty** | Medium |
| **Concept** | "First row per group" + percentage |

---

## Problem

An order is **immediate** if the preferred delivery date equals the order date, otherwise **scheduled**. The **first order** of a customer is the one with the earliest order date. Find the percentage of immediate first orders, rounded to 2 decimals.

## Schema

**Delivery**

| Column | Type |
|---|---|
| delivery_id | int (PK) |
| customer_id | int |
| order_date | date |
| customer_pref_delivery_date | date |

> Each customer has exactly one first order (no ties).

## Example

**Input — Delivery**

| delivery_id | customer_id | order_date | customer_pref_delivery_date |
|---|---|---|---|
| 1 | 1 | 2019-08-01 | 2019-08-02 |
| 2 | 2 | 2019-08-02 | 2019-08-02 |
| 3 | 1 | 2019-08-11 | 2019-08-12 |
| 4 | 3 | 2019-08-24 | 2019-08-24 |
| 5 | 3 | 2019-08-21 | 2019-08-22 |
| 6 | 2 | 2019-08-11 | 2019-08-13 |
| 7 | 4 | 2019-08-09 | 2019-08-09 |

**Output**

| immediate_percentage |
|---|
| 50.00 |

**Explanation:** the first orders are delivery 1 (customer 1, scheduled), 2 (customer 2, immediate), 5 (customer 3, scheduled) and 7 (customer 4, immediate) → 2 of 4 = 50%.

## Approach

Two stages. First reduce the table to one row per customer — their earliest order. Then apply the `AVG(CASE ...) * 100` rate idiom over just those rows.

The `MIN` subquery is the classic way; the window-function version is the pattern that generalises when you need *columns* from the first row rather than just a filter.

## Solution

```sql
SELECT ROUND(
           AVG(CASE WHEN order_date = customer_pref_delivery_date THEN 1 ELSE 0 END) * 100
       , 2) AS immediate_percentage
FROM Delivery
WHERE (customer_id, order_date) IN (
    SELECT customer_id, MIN(order_date)
    FROM Delivery
    GROUP BY customer_id
);
```

**Alternative — window function, the more scalable pattern:**

```sql
SELECT ROUND(
           AVG(CASE WHEN order_date = customer_pref_delivery_date THEN 1 ELSE 0 END) * 100
       , 2) AS immediate_percentage
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date) AS rn
    FROM Delivery
) t
WHERE rn = 1;
```

## Interview Syntax to Remember

```sql
-- Row-value (tuple) comparison - compact and MySQL/PostgreSQL friendly:
WHERE (customer_id, order_date) IN (SELECT customer_id, MIN(order_date) ...)
-- Not supported in SQL Server; there use the ROW_NUMBER form or a join.

-- "First / last row per group" - the three standard tools:
ROW_NUMBER() OVER (PARTITION BY k ORDER BY d) = 1   -- exactly one row, arbitrary tie-break
RANK()       OVER (PARTITION BY k ORDER BY d) = 1   -- keeps ALL tied rows, gaps after ties
DENSE_RANK() OVER (PARTITION BY k ORDER BY d) = 1   -- keeps all ties, no gaps

-- Window functions cannot appear in WHERE (they are computed after it),
-- so they must be wrapped in a subquery or CTE and filtered outside.
```

## Common Mistakes

- Filtering on `MIN(order_date)` alone without pairing it to the customer — that would match any customer's order falling on the global minimum date.
- Trying `WHERE ROW_NUMBER() OVER (...) = 1` directly. Window functions are evaluated after `WHERE`; you must nest the query.
