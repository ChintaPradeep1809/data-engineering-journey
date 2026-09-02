# 58. Reported Posts II

| | |
|---|---|
| **LeetCode** | [#1132](https://leetcode.com/problems/reported-posts-ii/) |
| **Difficulty** | Medium |
| **Concept** | Average of daily ratios (not a ratio of totals) |

---

## Problem

Find the **average daily percentage** of posts that were removed after being reported as spam, rounded to 2 decimals.

## Schema

**Actions**

| Column | Type | Notes |
|---|---|---|
| user_id | int | |
| post_id | int | |
| action_date | date | |
| action | enum | `'view'`, `'like'`, `'reaction'`, `'comment'`, `'report'`, `'share'` |
| extra | varchar | the report reason, e.g. `'spam'`, `'racism'` |

**Removals**

| Column | Type |
|---|---|
| post_id | int (PK) |
| remove_date | date |

## Example

**Input — Actions**

| user_id | post_id | action_date | action | extra |
|---|---|---|---|---|
| 1 | 1 | 2019-07-01 | view | null |
| 1 | 1 | 2019-07-01 | like | null |
| 2 | 2 | 2019-07-04 | report | spam |
| 3 | 4 | 2019-07-04 | report | spam |
| 4 | 3 | 2019-07-02 | report | spam |
| 5 | 2 | 2019-07-03 | report | racism |
| 5 | 5 | 2019-07-03 | report | racism |

**Input — Removals**

| post_id | remove_date |
|---|---|
| 2 | 2019-07-20 |
| 3 | 2019-07-18 |

**Output**

| average_daily_percent |
|---|
| 75.00 |

**Explanation:** on 2019-07-02, one post was reported as spam (post 3) and it was removed → 100%. On 2019-07-04, two posts were reported as spam (posts 2 and 4) and one was removed → 50%. The average of 100 and 50 is **75.00**.

Note this is *not* 2 removed ÷ 3 reported = 66.67%. The days are weighted equally, regardless of volume.

## Approach

Two-stage aggregation, and recognising that is the whole problem:

1. **Per day**, compute `removed distinct posts ÷ reported distinct posts × 100`.
2. **Across days**, take the plain average of those percentages.

`DISTINCT` matters in both counts because several users can report the same post on the same day.

## Solution

```sql
WITH daily AS (
    SELECT a.action_date,
           COUNT(DISTINCT r.post_id) * 100.0
             / COUNT(DISTINCT a.post_id) AS percent
    FROM Actions a
    LEFT JOIN Removals r ON r.post_id = a.post_id
    WHERE a.extra = 'spam'
      AND a.action = 'report'
    GROUP BY a.action_date
)
SELECT ROUND(AVG(percent), 2) AS average_daily_percent
FROM daily;
```

## Interview Syntax to Remember

```sql
-- Average of ratios vs ratio of sums - the distinction this problem tests:
AVG(daily_pct)                       -- every DAY counts equally  <- here
SUM(removed) * 100.0 / SUM(reported) -- every POST counts equally

-- The wording decides it:
--   "average daily percentage"  -> compute per day, then average
--   "percentage of all posts"   -> one ratio over the whole set
-- Say which one you are computing out loud; interviewers listen for this.
-- (Same lesson as Q19, in a two-table setting.)

-- Two-stage aggregation needs a CTE or derived table: SQL cannot nest
-- aggregates directly. This is a syntax error:
AVG(COUNT(DISTINCT x))          -- illegal
-- Aggregate once in a CTE, then aggregate the CTE.

-- COUNT(DISTINCT right_table.col) after a LEFT JOIN counts only matches,
-- so unremoved posts contribute 0 without any CASE expression.

-- Multiply by 100.0 (not 100) to force decimal division.
```

## Common Mistakes

- Computing one global ratio (66.67) instead of averaging the daily ratios (75.00). This is the intended trap.
- Filtering only on `extra = 'spam'` without `action = 'report'`. It happens to work on this data since only reports carry `extra`, but it is not implied by the schema.
- Dropping `DISTINCT` when several users report the same post on the same day.
- Using `INNER JOIN` to `Removals`, which drops the reported-but-not-removed posts from the denominator and makes every day 100%.
