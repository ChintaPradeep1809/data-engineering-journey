# 87. Rearrange Products Table

| | |
|---|---|
| **LeetCode** | [#1795](https://leetcode.com/problems/rearrange-products-table/) |
| **Difficulty** | Easy |
| **Concept** | **Unpivoting** — wide to long |

---

## Problem

Rearrange the table so that each row holds `(product_id, store, price)` for one store. **Omit rows where the product is not sold in that store** (price is `null`).

This is the exact inverse of Q86.

## Schema

**Products**

| Column | Type |
|---|---|
| product_id | int (PK) |
| store1 | int (nullable) |
| store2 | int (nullable) |
| store3 | int (nullable) |

## Example

**Input — Products**

| product_id | store1 | store2 | store3 |
|---|---|---|---|
| 0 | 95 | 100 | 105 |
| 1 | 70 | null | 80 |

**Output**

| product_id | store | price |
|---|---|---|
| 0 | store1 | 95 |
| 0 | store2 | 100 |
| 0 | store3 | 105 |
| 1 | store1 | 70 |
| 1 | store3 | 80 |

**Explanation:** product 1 has no store2 price, so that row is dropped rather than emitted with `null`.

## Approach

Unpivoting is `UNION ALL` — one branch per column, each contributing a literal store label and its price column. Filter out the `NULL` prices in each branch.

This is a genuinely everyday data engineering task: source systems constantly deliver wide, column-per-metric tables that need melting into a long, tidy fact shape before they can be modelled.

## Solution

```sql
SELECT product_id, 'store1' AS store, store1 AS price
FROM Products WHERE store1 IS NOT NULL

UNION ALL

SELECT product_id, 'store2', store2
FROM Products WHERE store2 IS NOT NULL

UNION ALL

SELECT product_id, 'store3', store3
FROM Products WHERE store3 IS NOT NULL;
```

**Alternative — cross join to a label spine, which scales better when there are many columns:**

```sql
SELECT p.product_id,
       s.store,
       CASE s.store WHEN 'store1' THEN p.store1
                    WHEN 'store2' THEN p.store2
                    WHEN 'store3' THEN p.store3 END AS price
FROM Products p
CROSS JOIN (SELECT 'store1' AS store
            UNION ALL SELECT 'store2'
            UNION ALL SELECT 'store3') s
WHERE CASE s.store WHEN 'store1' THEN p.store1
                   WHEN 'store2' THEN p.store2
                   WHEN 'store3' THEN p.store3 END IS NOT NULL;
```

## Interview Syntax to Remember

```sql
-- UNPIVOT = UNION ALL, one branch per column:
SELECT id, 'col_a' AS key, col_a AS val FROM t WHERE col_a IS NOT NULL
UNION ALL
SELECT id, 'col_b',        col_b        FROM t WHERE col_b IS NOT NULL;

-- Column names and TYPES come from the FIRST branch. Later branches only
-- need compatible types and the same column COUNT - their aliases are
-- ignored, which is why they can be omitted.

-- UNION ALL, not UNION: two stores can legitimately charge the same price
-- for the same product, and UNION would silently merge those rows.

-- Native operators, all limited:
UNPIVOT (price FOR store IN (store1, store2, store3))  -- SQL Server, Oracle
-- PostgreSQL has no UNPIVOT; the idiomatic form is a LATERAL join:
CROSS JOIN LATERAL (VALUES ('store1', store1),
                           ('store2', store2),
                           ('store3', store3)) AS v(store, price)
WHERE v.price IS NOT NULL
-- Spark/Databricks: stack(3, 'store1', store1, 'store2', store2, ...)

-- WIDE vs LONG, and why this matters beyond the puzzle:
--   WIDE (Q86): one row per entity, one column per category. Good for
--               reports and human reading.
--   LONG (Q87): one row per (entity, category). Good for storage, and
--               REQUIRED if categories can be added - a new store means a
--               new ROW in long form, but a SCHEMA CHANGE in wide form.
-- Warehouse fact tables are long for exactly this reason. Being able to
-- argue this trade-off is worth more than the query itself.
```

## Common Mistakes

- Emitting `NULL` price rows instead of filtering them out.
- Using `UNION` instead of `UNION ALL` and losing legitimate duplicate prices.
- Forgetting the literal store label, leaving no way to tell which column a price came from.
