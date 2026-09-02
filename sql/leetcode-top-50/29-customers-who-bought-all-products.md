# 29. Customers Who Bought All Products

| | |
|---|---|
| **LeetCode** | [#1045](https://leetcode.com/problems/customers-who-bought-all-products/) |
| **Difficulty** | Medium |
| **Concept** | Relational division |

---

## Problem

Report the customer ids that bought **all** the products in the `Product` table.

## Schema

**Customer**

| Column | Type |
|---|---|
| customer_id | int |
| product_key | int (FK to Product) |

> No primary key — a customer may buy the same product more than once.

**Product**

| Column | Type |
|---|---|
| product_key | int (PK) |

## Example

**Input — Customer**

| customer_id | product_key |
|---|---|
| 1 | 5 |
| 2 | 6 |
| 3 | 5 |
| 3 | 6 |
| 1 | 6 |

**Input — Product**

| product_key |
|---|
| 5 |
| 6 |

**Output**

| customer_id |
|---|
| 1 |
| 3 |

**Explanation:** customers 1 and 3 bought both products; customer 2 bought only product 6.

## Approach

This is **relational division** — "find the x's related to *every* y" — and it is worth recognising by name. Two standard implementations:

1. **Count matching** — a customer bought everything if their distinct product count equals the total product count.
2. **Double `NOT EXISTS`** — there is no product that the customer has not bought. This is the textbook form and generalises to any division problem.

## Solution

```sql
SELECT customer_id
FROM Customer
GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) = (SELECT COUNT(*) FROM Product);
```

**Alternative — the classic double-negative form:**

```sql
SELECT DISTINCT c.customer_id
FROM Customer c
WHERE NOT EXISTS (
    SELECT 1
    FROM Product p
    WHERE NOT EXISTS (
        SELECT 1
        FROM Customer c2
        WHERE c2.customer_id = c.customer_id
          AND c2.product_key = p.product_key
    )
);
```

Read it as: *there is no product such that this customer has not bought it.*

## Interview Syntax to Remember

```sql
-- Relational division, the counting form:
GROUP BY x
HAVING COUNT(DISTINCT y) = (SELECT COUNT(*) FROM Y)
-- DISTINCT is essential: without it, buying product 5 three times
-- would falsely satisfy a 3-product requirement.

-- EXISTS vs IN:
EXISTS  -- semi-join, stops at the first match, NULL-safe
IN      -- fine for small literal lists; NOT IN breaks on NULLs
JOIN    -- can multiply rows if the right side is not unique

-- A HAVING clause may compare an aggregate to a scalar subquery.
-- Since the subquery is uncorrelated, it is evaluated once.
```

## Common Mistakes

- Dropping `DISTINCT` inside `COUNT`, so a customer with repeat purchases of one product is wrongly included.
- Trying to solve it with a single `JOIN` and `COUNT(*)`, which counts purchase rows rather than distinct products.
