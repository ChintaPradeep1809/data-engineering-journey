# 86. Product's Price for Each Store

| | |
|---|---|
| **LeetCode** | [#1777](https://leetcode.com/problems/products-price-for-each-store/) |
| **Difficulty** | Easy |
| **Concept** | Pivoting with a natural row key |

---

## Problem

Find the price of each product in each store. There are exactly three stores: `store1`, `store2`, `store3`. Report `null` when a product is not sold in a store.

## Schema

**Products**

| Column | Type |
|---|---|
| product_id | int |
| store | enum (`'store1'`, `'store2'`, `'store3'`) |
| price | int |

> `(product_id, store)` is the primary key.

## Example

**Input — Products**

| product_id | store | price |
|---|---|---|
| 0 | store1 | 95 |
| 0 | store3 | 105 |
| 0 | store2 | 100 |
| 1 | store1 | 70 |
| 1 | store3 | 80 |

**Output**

| product_id | store1 | store2 | store3 |
|---|---|---|---|
| 0 | 95 | 100 | 105 |
| 1 | 70 | null | 80 |

**Explanation:** product 1 is not sold in store2, so that cell is `null`.

## Approach

The same pivot mechanism as Q85, but easier in one important way: there is a **natural row key**. Products group by `product_id`, so no synthetic `ROW_NUMBER` is needed.

Because `(product_id, store)` is the primary key, each cell has at most one value — so `MIN`, `MAX` or `SUM` all give the same answer. `MIN`/`MAX` are the safer habit, since they return `NULL` rather than `0` for a missing cell.

## Solution

```sql
SELECT product_id,
       MAX(CASE WHEN store = 'store1' THEN price END) AS store1,
       MAX(CASE WHEN store = 'store2' THEN price END) AS store2,
       MAX(CASE WHEN store = 'store3' THEN price END) AS store3
FROM Products
GROUP BY product_id;
```

**Alternative — `SUM`. Works here, but note the behaviour difference:**

```sql
SELECT product_id,
       SUM(CASE WHEN store = 'store1' THEN price END) AS store1,
       SUM(CASE WHEN store = 'store2' THEN price END) AS store2,
       SUM(CASE WHEN store = 'store3' THEN price END) AS store3
FROM Products
GROUP BY product_id;
```

## Interview Syntax to Remember

```sql
-- Pivot with a NATURAL row key - the common, simple case:
SELECT id,
       MAX(CASE WHEN k = 'a' THEN v END) AS a,
       MAX(CASE WHEN k = 'b' THEN v END) AS b
FROM t GROUP BY id;

-- Choosing the aggregate. All three work when each cell is unique, but
-- they behave DIFFERENTLY on a missing cell:
MAX(CASE WHEN ... THEN v END)          -- NULL if missing   <- preferred
SUM(CASE WHEN ... THEN v END)          -- NULL if missing (no ELSE)
SUM(CASE WHEN ... THEN v ELSE 0 END)   -- 0 if missing      <- WRONG here
-- The spec asks for null, so never add ELSE 0.

-- Use SUM only when a cell can legitimately hold MULTIPLE rows that should
-- be added. Use MAX/MIN when a cell holds at most one value.

-- The primary key (product_id, store) is what guarantees one value per
-- cell. Point this out - it is the reason the aggregate choice is free.

-- Q85 vs Q86 - the distinction worth internalising:
--   Q86: natural row key (product_id)  -> GROUP BY it directly
--   Q85: NO natural key                -> invent one with ROW_NUMBER
-- Every pivot question is one of these two.
```

## Common Mistakes

- Using `ELSE 0` and returning `0` where the expected output is `null`.
- Grouping by `product_id, store`, which reproduces the original long shape.
- Trying `SELECT store` alongside the pivot columns — the store dimension is consumed by the pivot and no longer belongs in the output.
