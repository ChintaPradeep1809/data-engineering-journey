# 16. Average Selling Price

| | |
|---|---|
| **LeetCode** | [#1251](https://leetcode.com/problems/average-selling-price/) |
| **Difficulty** | Easy |
| **Concept** | Join on a date **range** + weighted average |

---

## Problem

The average selling price is `total revenue ÷ total units sold`. Report it per product, rounded to 2 decimals. Products with no sales report `0`.

## Schema

**Prices**

| Column | Type |
|---|---|
| product_id | int |
| start_date | date |
| end_date | date |
| price | int |

> `(product_id, start_date, end_date)` is the primary key; periods do not overlap.

**UnitsSold**

| Column | Type |
|---|---|
| product_id | int |
| purchase_date | date |
| units | int |

## Example

**Input — Prices**

| product_id | start_date | end_date | price |
|---|---|---|---|
| 1 | 2019-02-17 | 2019-02-28 | 5 |
| 1 | 2019-03-01 | 2019-03-22 | 20 |
| 2 | 2019-02-01 | 2019-02-20 | 15 |
| 2 | 2019-02-21 | 2019-03-31 | 30 |

**Input — UnitsSold**

| product_id | purchase_date | units |
|---|---|---|
| 1 | 2019-02-25 | 100 |
| 1 | 2019-03-01 | 15 |
| 2 | 2019-02-10 | 200 |
| 2 | 2019-03-22 | 30 |

**Output**

| product_id | average_price |
|---|---|
| 1 | 6.96 |
| 2 | 16.96 |

**Explanation:** product 1 → `(100×5 + 15×20) / 115 = 800/115 = 6.96`.

## Approach

The join condition is not an equality — a sale matches a price row when its date falls **inside** that row's validity window. This is a *range join*, the backbone of slowly-changing-dimension lookups in a warehouse.

Then take a **weighted** average: sum the revenue, sum the units, divide the totals. Averaging the per-row prices would be wrong.

## Solution

```sql
SELECT p.product_id,
       IFNULL(ROUND(SUM(u.units * p.price) / SUM(u.units), 2), 0) AS average_price
FROM Prices p
LEFT JOIN UnitsSold u
       ON u.product_id = p.product_id
      AND u.purchase_date BETWEEN p.start_date AND p.end_date
GROUP BY p.product_id;
```

## Interview Syntax to Remember

```sql
-- Range join: the ON clause takes any boolean, not just equality
ON u.purchase_date BETWEEN p.start_date AND p.end_date

-- BETWEEN is INCLUSIVE on both ends:
--   x BETWEEN a AND b   ==   x >= a AND x <= b
-- For timestamps prefer half-open ranges, because BETWEEN '2019-01-01'
-- AND '2019-01-31' silently misses everything after midnight on the 31st:
WHERE ts >= '2019-01-01' AND ts < '2019-02-01'

-- Weighted average vs plain average - a real analytics distinction:
SUM(qty * price) / SUM(qty)   -- weighted: correct here
AVG(price)                    -- unweighted: ignores volume, wrong here
```

## Common Mistakes

- Using `AVG(p.price)`, which treats a 100-unit sale and a 15-unit sale as equally important.
- Using `INNER JOIN` and dropping products that never sold (the problem requires `0` for them).
- Forgetting `IFNULL` — `SUM(...)/SUM(...)` over an unmatched product is `NULL/NULL`, which is `NULL`, not `0`.
