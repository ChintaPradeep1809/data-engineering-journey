# 34. Product Price at a Given Date

| | |
|---|---|
| **LeetCode** | [#1164](https://leetcode.com/problems/product-price-at-a-given-date/) |
| **Difficulty** | Medium |
| **Concept** | Latest-value-as-of-a-date + default fallback |

---

## Problem

Find the price of all products on `2019-08-16`. Products whose price has never changed on or before that date default to **10**.

## Schema

**Products**

| Column | Type |
|---|---|
| product_id | int |
| new_price | int |
| change_date | date |

> `(product_id, change_date)` is the primary key.

## Example

**Input — Products**

| product_id | new_price | change_date |
|---|---|---|
| 1 | 20 | 2019-08-14 |
| 2 | 50 | 2019-08-14 |
| 1 | 30 | 2019-08-15 |
| 1 | 35 | 2019-08-16 |
| 2 | 65 | 2019-08-17 |
| 3 | 20 | 2019-08-18 |

**Output**

| product_id | price |
|---|---|
| 2 | 50 |
| 1 | 35 |
| 3 | 10 |

**Explanation:** product 1's last change on or before 08-16 was to 35. Product 2's 08-17 change is in the future, so it stays at 50. Product 3 has no change on or before 08-16 at all, so it takes the default 10.

## Approach

This is an **as-of / point-in-time lookup** — the same shape as querying a slowly changing dimension, and very common in warehouse interviews.

Two parts:

1. For products that changed on or before the date, take the price from their **latest such change**.
2. For products absent from that set entirely, emit 10.

`UNION ALL` handles the two disjoint groups cleanly.

## Solution

```sql
SELECT product_id, new_price AS price
FROM Products
WHERE (product_id, change_date) IN (
    SELECT product_id, MAX(change_date)
    FROM Products
    WHERE change_date <= '2019-08-16'
    GROUP BY product_id
)

UNION ALL

SELECT DISTINCT product_id, 10 AS price
FROM Products
WHERE product_id NOT IN (
    SELECT product_id FROM Products WHERE change_date <= '2019-08-16'
);
```

**Alternative — single pass with a window function:**

```sql
SELECT DISTINCT p.product_id,
       COALESCE(t.new_price, 10) AS price
FROM Products p
LEFT JOIN (
    SELECT product_id, new_price,
           ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC) AS rn
    FROM Products
    WHERE change_date <= '2019-08-16'
) t
  ON p.product_id = t.product_id AND t.rn = 1;
```

## Interview Syntax to Remember

```sql
-- "Latest value as of a date" - memorise this shape:
ROW_NUMBER() OVER (PARTITION BY key ORDER BY effective_date DESC) = 1
-- with a WHERE effective_date <= @as_of applied BEFORE the ranking.

-- Filter first, then rank. Ranking first and filtering after gives the
-- latest row overall, not the latest row as of the cutoff. This ordering
-- bug is the single most common failure on as-of queries.

-- Supplying a default for missing rows:
COALESCE(x, 10)
-- or a UNION ALL branch with a NOT IN / NOT EXISTS guard.

-- Careful with NOT IN: if the subquery can return NULL, the whole
-- predicate becomes UNKNOWN and you get ZERO rows. NOT EXISTS is safer.
```

## Common Mistakes

- Ranking before applying the `<= '2019-08-16'` filter, which lets a future price win.
- Forgetting products with no qualifying change — they need the default, not omission.
- Using `MAX(new_price)` instead of the price at `MAX(change_date)`. The highest price is not the latest price.
