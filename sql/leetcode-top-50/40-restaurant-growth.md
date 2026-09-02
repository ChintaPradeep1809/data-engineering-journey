# 40. Restaurant Growth

| | |
|---|---|
| **LeetCode** | [#1321](https://leetcode.com/problems/restaurant-growth/) |
| **Difficulty** | Medium |
| **Concept** | 7-day moving sum and moving average |

---

## Problem

Compute a **moving average of customer payments over a 7-day window** (current day plus the 6 before it). Report `visited_on`, the window total `amount`, and `average_amount` rounded to 2 decimals, starting from the 7th day onward. Order by `visited_on`.

## Schema

**Customer**

| Column | Type |
|---|---|
| customer_id | int |
| name | varchar |
| visited_on | date |
| amount | int |

> `(customer_id, visited_on)` is the primary key. **There can be several rows on the same day**, and days are contiguous.

## Example

**Input — Customer** (abridged; several customers may share a day)

| customer_id | name | visited_on | amount |
|---|---|---|---|
| 1 | Jhon | 2019-01-01 | 100 |
| 2 | Daniel | 2019-01-02 | 110 |
| 3 | Jade | 2019-01-03 | 120 |
| 4 | Khaled | 2019-01-04 | 130 |
| 5 | Winston | 2019-01-05 | 110 |
| 6 | Elvis | 2019-01-06 | 140 |
| 7 | Anna | 2019-01-07 | 150 |
| 8 | Maria | 2019-01-08 | 80 |
| 9 | Jaze | 2019-01-09 | 110 |
| 1 | Jhon | 2019-01-10 | 130 |
| 3 | Jade | 2019-01-10 | 150 |

**Output**

| visited_on | amount | average_amount |
|---|---|---|
| 2019-01-07 | 860 | 122.86 |
| 2019-01-08 | 840 | 120.00 |
| 2019-01-09 | 840 | 120.00 |
| 2019-01-10 | 1000 | 142.86 |

**Explanation:** for 01-07 the window is 01-01 → 01-07, totalling 860; 860/7 = 122.86. Note 01-10 has two rows that must first be summed into a single day.

## Approach

Two stages, and skipping the first is the classic error:

1. **Collapse to one row per day.** Multiple customers can visit on the same date; a window over the raw rows would count "7 rows", not "7 days".
2. **Apply a 7-row frame** over those daily totals, then drop the first six days (which have an incomplete window).

## Solution

```sql
WITH daily AS (
    SELECT visited_on, SUM(amount) AS day_amount
    FROM Customer
    GROUP BY visited_on
),
windowed AS (
    SELECT visited_on,
           SUM(day_amount) OVER (
               ORDER BY visited_on
               ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
           ) AS amount,
           ROW_NUMBER() OVER (ORDER BY visited_on) AS rn
    FROM daily
)
SELECT visited_on,
       amount,
       ROUND(amount / 7.0, 2) AS average_amount
FROM windowed
WHERE rn >= 7
ORDER BY visited_on;
```

## Interview Syntax to Remember

```sql
-- The moving-window frame - memorise this literally:
SUM(x) OVER (ORDER BY d ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)  -- 7 rows
AVG(x) OVER (ORDER BY d ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
-- "N-day window" = N-1 PRECEDING. Off-by-one lives here.

-- ROWS vs RANGE, and why it matters SO much in this problem:
--   ROWS  BETWEEN 6 PRECEDING ... -> 6 physical rows back
--   RANGE BETWEEN INTERVAL '6' DAY PRECEDING ... -> 6 CALENDAR days back
-- With duplicate dates, ROWS over raw rows is WRONG. Either pre-aggregate
-- to one row per day (done above) or use a RANGE frame with an INTERVAL,
-- which also handles MISSING days correctly - ROWS does not.

-- Dropping incomplete leading windows: rank the rows and filter rn >= 7.
-- Do NOT rely on `visited_on >= MIN(visited_on) + 6 days`, which breaks
-- the moment a date is missing.

-- CTEs chain, and each is referenceable by the next:
WITH a AS (...), b AS (SELECT ... FROM a) SELECT ... FROM b;
```

## Common Mistakes

- Windowing over raw rows without the daily `GROUP BY`, which gives wrong totals on 2019-01-10 where two customers visited.
- Dividing by `COUNT(*) OVER (...)` instead of 7. The spec fixes the divisor at 7.
- Emitting the first six days with partial windows.
