# 83. Total Sales Amount by Year

| | |
|---|---|
| **LeetCode** | [#1384](https://leetcode.com/problems/total-sales-amount-by-year/) |
| **Difficulty** | Hard |
| **Concept** | Splitting a date range across year boundaries |

---

## Problem

Each sales row gives a product's **average daily sales** over a period spanning `period_start` to `period_end` (both inclusive). Report the **total sales amount per product per year**, ordered by `product_id` then `report_year`.

## Schema

**Product**

| Column | Type |
|---|---|
| product_id | int (PK) |
| product_name | varchar |

**Sales**

| Column | Type |
|---|---|
| product_id | int (PK) |
| period_start | date |
| period_end | date |
| average_daily_sales | int |

## Example

**Input — Sales**

| product_id | period_start | period_end | average_daily_sales |
|---|---|---|---|
| 1 | 2019-01-25 | 2019-02-28 | 100 |
| 2 | 2018-12-01 | 2020-01-01 | 10 |
| 3 | 2019-12-01 | 2020-01-31 | 1 |

**Input — Product:** 1 = LC Phone, 2 = LC T-Shirt, 3 = LC Keychain

**Output**

| product_id | product_name | report_year | total_amount |
|---|---|---|---|
| 1 | LC Phone | 2019 | 3500 |
| 2 | LC T-Shirt | 2018 | 310 |
| 2 | LC T-Shirt | 2019 | 3650 |
| 2 | LC T-Shirt | 2020 | 10 |
| 3 | LC Keychain | 2019 | 31 |
| 3 | LC Keychain | 2020 | 31 |

**Explanation:** product 2's period spans **three** calendar years, so it produces three rows. In 2018 it covers Dec 1–31 = 31 days × 10 = 310. In 2019 it covers the whole year = 365 × 10 = 3650. In 2020 it covers Jan 1 only = 1 × 10 = 10.

## Approach

A period must be **exploded into one row per overlapping year**, then clipped to that year's boundaries. This is the *allocate a range across buckets* problem — very common in finance and billing work.

For each (period, year) pair:

- **overlap start** = `MAX(period_start, Jan 1 of year)`
- **overlap end** = `MIN(period_end, Dec 31 of year)`
- **days** = `DATEDIFF(end, start) + 1` — the `+1` because both ends are inclusive
- **amount** = days × average_daily_sales

Generate the candidate years with a small spine and join on overlap.

## Solution

```sql
WITH RECURSIVE years AS (
    SELECT YEAR((SELECT MIN(period_start) FROM Sales)) AS yr
    UNION ALL
    SELECT yr + 1 FROM years
    WHERE yr < YEAR((SELECT MAX(period_end) FROM Sales))
)
SELECT s.product_id,
       p.product_name,
       CAST(y.yr AS CHAR) AS report_year,
       (DATEDIFF(
            LEAST(s.period_end,   MAKEDATE(y.yr, 1) + INTERVAL 1 YEAR - INTERVAL 1 DAY),
            GREATEST(s.period_start, MAKEDATE(y.yr, 1))
        ) + 1) * s.average_daily_sales AS total_amount
FROM Sales s
JOIN years y
  ON y.yr BETWEEN YEAR(s.period_start) AND YEAR(s.period_end)
JOIN Product p ON p.product_id = s.product_id
ORDER BY s.product_id, report_year;
```

**Alternative — an explicit year list, which is what most accepted solutions use and is clearer to read:**

```sql
SELECT s.product_id,
       p.product_name,
       y.yr AS report_year,
       (DATEDIFF(LEAST(s.period_end,   y.yr_end),
                 GREATEST(s.period_start, y.yr_start)) + 1)
           * s.average_daily_sales AS total_amount
FROM Sales s
JOIN (
    SELECT '2018' AS yr, '2018-01-01' AS yr_start, '2018-12-31' AS yr_end
    UNION ALL SELECT '2019', '2019-01-01', '2019-12-31'
    UNION ALL SELECT '2020', '2020-01-01', '2020-12-31'
) y ON y.yr BETWEEN YEAR(s.period_start) AND YEAR(s.period_end)
JOIN Product p ON p.product_id = s.product_id
ORDER BY s.product_id, report_year;
```

## Interview Syntax to Remember

```sql
-- CLIPPING a range to a bucket - the core of range allocation:
GREATEST(period_start, bucket_start)   -- overlap start
LEAST(period_end,      bucket_end)     -- overlap end
-- If the clipped start exceeds the clipped end, there is no overlap.
-- The BETWEEN join here guarantees overlap, so no guard is needed.

-- INCLUSIVE day count needs the +1:
DATEDIFF(d2, d1) + 1
-- Jan 1 to Jan 1 is 0 by DATEDIFF but is ONE day of sales. Forgetting the
-- +1 is the most common bug in billing and tenure calculations.

-- The overlap test - memorise this; two ranges overlap iff:
a_start <= b_end AND b_start <= a_end
-- Here it collapses to a year BETWEEN test because buckets are contiguous.

-- 2020 is a LEAP YEAR (366 days). Computing days from real dates handles
-- that automatically; hardcoding 365 does not. Never hardcode year length.

-- MySQL date construction:
MAKEDATE(2019, 1)                       -- 2019-01-01 (year, day-of-year)
MAKEDATE(y, 1) + INTERVAL 1 YEAR - INTERVAL 1 DAY   -- Dec 31 of that year
DATE_FORMAT(d, '%Y')                    -- year as a STRING
-- The expected output year is a string in some judges - CAST if needed.

-- This "explode a period across calendar buckets" pattern appears in
-- subscription revenue recognition, prorated billing, and headcount FTE
-- reporting. It is a genuinely valuable one to have ready.
```

## Common Mistakes

- Attributing the whole period to a single year (usually the start year), which loses the 2018 and 2020 rows for product 2.
- Omitting the `+1` and under-counting every period by one day.
- Hardcoding 365 days and getting 2020 wrong.
- Failing to clip, so a period contributes its full length to every year it touches.
