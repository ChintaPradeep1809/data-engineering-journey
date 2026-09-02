# 25. Product Sales Analysis III

| | |
|---|---|
| **LeetCode** | [#1070](https://leetcode.com/problems/product-sales-analysis-iii/) |
| **Difficulty** | Medium |
| **Concept** | "First per group" keeping ties |

---

## Problem

For each product, report the sales that happened in its **first year of sale**: the product id, first year, quantity and price.

## Schema

**Sales**

| Column | Type |
|---|---|
| sale_id | int |
| product_id | int |
| year | int |
| quantity | int |
| price | int |

> `(sale_id, year)` is the primary key.

## Example

**Input — Sales**

| sale_id | product_id | year | quantity | price |
|---|---|---|---|---|
| 1 | 100 | 2008 | 10 | 5000 |
| 2 | 100 | 2009 | 12 | 5000 |
| 7 | 200 | 2011 | 15 | 9000 |

**Output**

| product_id | first_year | quantity | price |
|---|---|---|---|
| 100 | 2008 | 10 | 5000 |
| 200 | 2011 | 15 | 9000 |

## Approach

Similar to Q21, but with a crucial difference: **a product can have several sales in its first year, and all of them must be returned.** That rules out `ROW_NUMBER()`, which would keep only one. Use the tuple-`IN` filter, or `RANK`/`DENSE_RANK`, both of which keep ties.

## Solution

```sql
SELECT product_id, year AS first_year, quantity, price
FROM Sales
WHERE (product_id, year) IN (
    SELECT product_id, MIN(year)
    FROM Sales
    GROUP BY product_id
);
```

**Alternative — window function that preserves ties:**

```sql
SELECT product_id, first_year, quantity, price
FROM (
    SELECT product_id,
           year AS first_year,
           quantity,
           price,
           RANK() OVER (PARTITION BY product_id ORDER BY year) AS rnk
    FROM Sales
) t
WHERE rnk = 1;
```

## Interview Syntax to Remember

```sql
-- The three ranking functions, and when each is right:
ROW_NUMBER()  -- 1,2,3,4  : always unique. Use to pick EXACTLY ONE row.
RANK()        -- 1,1,3,4  : ties share a rank, then a GAP.
DENSE_RANK()  -- 1,1,2,3  : ties share a rank, NO gap. Use for "top N salaries".

-- Q21 wanted one row per customer -> ROW_NUMBER.
-- Q25 wants every row in the first year -> RANK or DENSE_RANK.
-- Choosing between them is a standard interview follow-up.

-- Correlated-subquery form, if window functions are off the table:
WHERE year = (SELECT MIN(s2.year) FROM Sales s2 WHERE s2.product_id = Sales.product_id)
```

## Common Mistakes

- Using `ROW_NUMBER() = 1` and dropping legitimate additional first-year sales.
- Adding `MIN(year)` to a `GROUP BY product_id` and then trying to select `quantity` and `price` — those columns are not functionally dependent on the group and are meaningless (or an error) there.
