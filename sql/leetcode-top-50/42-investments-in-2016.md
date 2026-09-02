# 42. Investments in 2016

| | |
|---|---|
| **LeetCode** | [#585](https://leetcode.com/problems/investments-in-2016/) |
| **Difficulty** | Medium |
| **Concept** | Two independent group conditions via window `COUNT` |

---

## Problem

Report the sum of `tiv_2016` for all policyholders who:

1. have the **same `tiv_2015` value** as one or more other policyholders, **and**
2. are **not** located in the same city as any other policyholder — their `(lat, lon)` pair is unique.

Round to 2 decimals.

## Schema

**Insurance**

| Column | Type |
|---|---|
| pid | int (PK) |
| tiv_2015 | float |
| tiv_2016 | float |
| lat | float |
| lon | float |

## Example

**Input — Insurance**

| pid | tiv_2015 | tiv_2016 | lat | lon |
|---|---|---|---|---|
| 1 | 10 | 5 | 10 | 10 |
| 2 | 20 | 20 | 20 | 20 |
| 3 | 10 | 30 | 20 | 20 |
| 4 | 10 | 40 | 40 | 40 |

**Output**

| tiv_2016 |
|---|
| 45.00 |

**Explanation:** policies 1, 3 and 4 share `tiv_2015 = 10`. Of those, policy 3 sits at (20,20), the same location as policy 2, so it is excluded. Policies 1 and 4 have unique locations → 5 + 40 = 45.

## Approach

Two conditions computed over **different groupings** of the same table:

- `tiv_2015` must be shared → its group count > 1
- `(lat, lon)` must be unique → its group count = 1

Window functions let you attach both counts to every row in one pass, which is far cleaner than two correlated subqueries.

## Solution

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM (
    SELECT tiv_2016,
           COUNT(*) OVER (PARTITION BY tiv_2015) AS tiv_cnt,
           COUNT(*) OVER (PARTITION BY lat, lon) AS loc_cnt
    FROM Insurance
) t
WHERE tiv_cnt > 1
  AND loc_cnt = 1;
```

**Alternative — subquery form, if window functions are off limits:**

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM Insurance
WHERE tiv_2015 IN (
        SELECT tiv_2015 FROM Insurance GROUP BY tiv_2015 HAVING COUNT(*) > 1
      )
  AND (lat, lon) IN (
        SELECT lat, lon FROM Insurance GROUP BY lat, lon HAVING COUNT(*) = 1
      );
```

## Interview Syntax to Remember

```sql
-- Multiple independent groupings in ONE pass - the key window insight.
-- GROUP BY forces you to pick a single grouping; OVER (PARTITION BY ...)
-- lets each column use its own:
COUNT(*) OVER (PARTITION BY tiv_2015)   -- how many share this tiv_2015
COUNT(*) OVER (PARTITION BY lat, lon)   -- how many share this location

-- PARTITION BY accepts multiple columns, like GROUP BY.
-- An aggregate window function with no ORDER BY covers the WHOLE partition
-- (not a running total) - exactly what a "group size" needs.

-- Window functions run AFTER WHERE, so filtering on them requires a
-- subquery or CTE. This constraint drives the shape of the whole query.

-- Comparing floats for equality (tiv_2015) is generally unsafe in
-- production; here the data is clean. In real work, round or use DECIMAL.
```

## Common Mistakes

- Trying to satisfy both conditions with a single `GROUP BY` — they partition on different keys and cannot share one.
- Grouping location by `lat` alone. Two policies can share a latitude and differ in longitude; the pair is the key.
- Placing the window conditions in `WHERE` without nesting.
