# 98. The Most Frequently Ordered Products for Each Customer

| | |
|---|---|
| **LeetCode** | [#1596](https://leetcode.com/problems/the-most-frequently-ordered-products-for-each-customer/) |
| **Difficulty** | Medium |
| **Concept** | Top-N per group **keeping all ties** |

---

## Problem

Find the **most frequently ordered product** for each customer. If a customer has several products tied at the top, return **all** of them.

## Schema

**Customers**

| Column | Type |
|---|---|
| customer_id | int (PK) |
| name | varchar |

**Orders**

| Column | Type |
|---|---|
| order_id | int (PK) |
| order_date | date |
| customer_id | int |
| product_id | int |

**Products**

| Column | Type |
|---|---|
| product_id | int (PK) |
| product_name | varchar |
| price | int |

## Example

**Input — Orders**

| order_id | order_date | customer_id | product_id |
|---|---|---|---|
| 1 | 2020-07-31 | 1 | 1 |
| 2 | 2020-07-30 | 2 | 2 |
| 3 | 2020-08-29 | 3 | 3 |
| 4 | 2020-07-29 | 4 | 1 |
| 5 | 2020-06-10 | 1 | 2 |
| 6 | 2020-08-01 | 2 | 1 |
| 7 | 2020-08-01 | 3 | 3 |
| 8 | 2020-08-03 | 1 | 2 |
| 9 | 2020-08-07 | 2 | 3 |
| 10 | 2020-07-15 | 1 | 2 |

**Output**

| customer_id | product_id | product_name |
|---|---|---|
| 1 | 2 | keyboard |
| 2 | 1 | mouse |
| 2 | 2 | keyboard |
| 2 | 3 | screen |
| 3 | 3 | screen |
| 4 | 1 | mouse |

**Explanation:** customer 1 ordered product 2 three times → clear winner. Customer 2 ordered products 1, 2 and 3 **once each** — a three-way tie, so all three are returned.

## Approach

Ties must be kept, which immediately rules out `ROW_NUMBER()`. Use `RANK()` (or `DENSE_RANK()`) over the per-product order counts — at rank 1 the two behave identically.

The structure is: count orders per `(customer, product)` → rank within each customer → keep rank 1 → join to `Products` for the name.

## Solution

```sql
WITH counts AS (
    SELECT customer_id, product_id, COUNT(*) AS cnt
    FROM Orders
    GROUP BY customer_id, product_id
),
ranked AS (
    SELECT customer_id, product_id,
           RANK() OVER (PARTITION BY customer_id ORDER BY cnt DESC) AS rnk
    FROM counts
)
SELECT r.customer_id, r.product_id, p.product_name
FROM ranked r
JOIN Products p ON p.product_id = r.product_id
WHERE r.rnk = 1
ORDER BY r.customer_id, r.product_id;
```

**Alternative — compare against the per-customer maximum count:**

```sql
WITH counts AS (
    SELECT customer_id, product_id, COUNT(*) AS cnt
    FROM Orders
    GROUP BY customer_id, product_id
)
SELECT c.customer_id, c.product_id, p.product_name
FROM counts c
JOIN Products p ON p.product_id = c.product_id
WHERE c.cnt = (SELECT MAX(c2.cnt) FROM counts c2 WHERE c2.customer_id = c.customer_id)
ORDER BY c.customer_id, c.product_id;
```

## Interview Syntax to Remember

```sql
-- Aggregate FIRST, then rank the aggregates. Two stages, always:
WITH counts AS (SELECT k, item, COUNT(*) cnt FROM t GROUP BY k, item)
SELECT ... RANK() OVER (PARTITION BY k ORDER BY cnt DESC) ...
-- You cannot rank on COUNT(*) and group in the same SELECT level when the
-- ranking needs the completed counts - the CTE is structural.

-- Ranking choice, one more time - this is the most tested distinction:
--   ROW_NUMBER -> exactly one row per group; WRONG when ties must be kept
--   RANK       -> keeps all ties                              <- here
--   DENSE_RANK -> keeps all ties, no gaps; identical at rank 1
-- At rank = 1, RANK and DENSE_RANK always agree. They diverge only from
-- rank 2 onward (Q44 is where that matters).

-- "Return all of them if there is a tie" is an explicit instruction to
-- avoid ROW_NUMBER. "The test cases guarantee a unique answer" is the
-- opposite signal (Q65). Read for this phrase in every top-N problem.

-- The Customers table is never joined - customer_id is already in Orders
-- and the name is not requested. Joining it anyway is harmless but shows
-- you did not check what the output actually needs.

-- Top-N per group in this repo:
--   Q43  max per group with ties     (DENSE_RANK = 1)
--   Q44  top 3 DISTINCT values       (DENSE_RANK <= 3)
--   Q90  Nth per group + fallback    (ROW_NUMBER + COUNT)
--   Q98  most frequent, ties kept    (RANK = 1)   <- here
```

## Common Mistakes

- Using `ROW_NUMBER()` and returning only one of customer 2's three tied products.
- Ranking before aggregating, which ranks individual order rows rather than product counts.
- Grouping by `customer_id` alone, losing the per-product breakdown.
- Ordering by `cnt` ascending and returning the least frequent product.
