# 91. Running Total for Different Genders

| | |
|---|---|
| **LeetCode** | [#1308](https://leetcode.com/problems/running-total-for-different-genders/) |
| **Difficulty** | Medium |
| **Concept** | Running total partitioned by a category |

---

## Problem

Report the **total score** for each gender on each day, as a running total. Order by gender, then day.

## Schema

**Scores**

| Column | Type |
|---|---|
| player_name | varchar (PK) |
| gender | varchar |
| day | date |
| score_points | int |

> `(gender, day)` is the primary key.

## Example

**Input — Scores**

| player_name | gender | day | score_points |
|---|---|---|---|
| Aron | F | 2020-01-01 | 17 |
| Alice | F | 2020-01-07 | 23 |
| Bajrang | M | 2020-01-07 | 7 |
| Khali | M | 2019-12-25 | 11 |
| Slaman | M | 2019-12-30 | 13 |
| Joe | M | 2019-12-31 | 3 |
| Jose | M | 2019-12-18 | 2 |
| Priya | F | 2019-12-31 | 23 |
| Priyanka | F | 2019-12-30 | 17 |

**Output**

| gender | day | total |
|---|---|---|
| F | 2019-12-30 | 17 |
| F | 2019-12-31 | 40 |
| F | 2020-01-01 | 57 |
| F | 2020-01-07 | 80 |
| M | 2019-12-18 | 2 |
| M | 2019-12-25 | 13 |
| M | 2019-12-30 | 26 |
| M | 2019-12-31 | 29 |
| M | 2020-01-07 | 36 |

**Explanation:** each gender's total accumulates independently — F reaches 80 and M reaches 36, and neither leaks into the other.

## Approach

A direct running total, `PARTITION BY gender`. The value of this problem is as clean drilling of the frame semantics: because `(gender, day)` is the primary key there is exactly one row per gender per day, so no pre-aggregation is needed and `ROWS` and `RANGE` agree.

## Solution

```sql
SELECT gender,
       day,
       SUM(score_points) OVER (PARTITION BY gender ORDER BY day) AS total
FROM Scores
ORDER BY gender, day;
```

**Alternative — correlated subquery, for when window functions are off the table:**

```sql
SELECT s.gender,
       s.day,
       (SELECT SUM(s2.score_points)
        FROM Scores s2
        WHERE s2.gender = s.gender AND s2.day <= s.day) AS total
FROM Scores s
ORDER BY s.gender, s.day;
```

## Interview Syntax to Remember

```sql
-- Running total, partitioned by a category:
SUM(x) OVER (PARTITION BY cat ORDER BY dt)

-- Two ORDER BYs in one query doing DIFFERENT jobs - a point people miss:
SUM(...) OVER (PARTITION BY gender ORDER BY day)   -- defines ACCUMULATION order
...
ORDER BY gender, day                                -- defines OUTPUT row order
-- They are independent. The window's ORDER BY does NOT sort the result,
-- and omitting the outer ORDER BY leaves the output order undefined even
-- though it often "looks" sorted.

-- Watch for DUPLICATE keys in the ORDER BY column. If two rows shared a
-- (gender, day), the default RANGE frame would add BOTH at that step,
-- giving equal running totals on both rows. Here the primary key rules
-- that out - but on real data, either pre-aggregate:
SELECT gender, day, SUM(score_points) ... GROUP BY gender, day
-- or force strict row-by-row accumulation:
SUM(x) OVER (PARTITION BY cat ORDER BY dt
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- The running-total family in this repo:
--   Q35  running total + threshold        (SUM OVER, find the cutoff)
--   Q55  running total per player         (basic)
--   Q75  RANGE frame with gaps as zero    (value-based window)
--   Q91  running total per category       <- here
```

## Common Mistakes

- Omitting `PARTITION BY gender` and accumulating both genders into one series.
- Omitting `ORDER BY day` inside `OVER()`, which yields the grand total on every row.
- Relying on the window's `ORDER BY` to sort the output and skipping the final `ORDER BY`.
