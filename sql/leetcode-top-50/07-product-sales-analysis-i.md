# 07. Product Sales Analysis I

| | |
|---|---|
| **LeetCode** | [#1068](https://leetcode.com/problems/product-sales-analysis-i/) |
| **Difficulty** | Easy |
| **Concept** | `INNER JOIN` on a foreign key |

---

## Problem

Report the `product_name`, `year` and `price` for each sale in the `Sales` table.

## Schema

**Sales**

| Column | Type |
|---|---|
| sale_id | int |
| product_id | int |
| year | int |
| quantity | int |
| price | int |

> `(sale_id, year)` is the primary key. `product_id` is a foreign key to `Product`.

**Product**

| Column | Type |
|---|---|
| product_id | int (PK) |
| product_name | varchar |

## Example

**Input — Sales**

| sale_id | product_id | year | quantity | price |
|---|---|---|---|---|
| 1 | 100 | 2008 | 10 | 5000 |
| 2 | 100 | 2009 | 12 | 5000 |
| 7 | 200 | 2011 | 15 | 9000 |

**Input — Product**

| product_id | product_name |
|---|---|
| 100 | Nokia |
| 200 | Apple |
| 300 | Samsung |

**Output**

| product_name | year | price |
|---|---|---|
| Nokia | 2008 | 5000 |
| Nokia | 2009 | 5000 |
| Apple | 2011 | 9000 |

**Explanation:** every sale is reported; Samsung has no sales so it never appears.

## Approach

The simplest join in the set: look up a name from a dimension table for each row of a fact table. Since `product_id` is a foreign key, every sale is guaranteed a match — `INNER JOIN` is correct and no deduplication is needed.

## Solution

```sql
SELECT p.product_name, s.year, s.price
FROM Sales s
JOIN Product p
  ON s.product_id = p.product_id;
```

## Interview Syntax to Remember

```sql
-- JOIN with no qualifier means INNER JOIN
JOIN  ==  INNER JOIN

-- Qualify columns with an alias whenever the name exists in both tables.
-- `SELECT product_id FROM Sales s JOIN Product p ON ...` is an
-- "ambiguous column" error; `s.product_id` is not.

-- `year` is a reserved-ish word in some engines. Escape when needed:
`year`     -- MySQL backticks
"year"     -- PostgreSQL / ANSI double quotes
[year]     -- SQL Server brackets
```

This is the fact-table-to-dimension-table lookup that underpins every star schema, so expect it as a warm-up in data engineering interviews.

## Common Mistakes

- Adding `DISTINCT` out of caution — sales 1 and 2 are legitimately different rows and must both appear.
- Using the old comma-join syntax (`FROM Sales s, Product p WHERE ...`). It works but reads as dated and makes outer joins impossible.
