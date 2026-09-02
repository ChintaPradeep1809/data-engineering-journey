# 78. Find Bursty Behavior

| | |
|---|---|
| **LeetCode** | [#3089](https://leetcode.com/problems/find-bursty-behavior/) |
| **Difficulty** | Medium |
| **Concept** | Rolling 7-day window compared against a baseline |

---

## Problem

Find users whose posting in **any 7-consecutive-day period** in February 2024 reached **at least double** their average weekly posting rate for the month. February is treated as exactly **4 weeks**.

Report `user_id`, `max_7day_posts`, and `avg_weekly_posts`, ordered by `user_id`.

## Schema

**Posts**

| Column | Type |
|---|---|
| post_id | int (PK) |
| user_id | int |
| post_date | date |

## Example

**Input — Posts**

| post_id | user_id | post_date |
|---|---|---|
| 1 | 1 | 2024-02-27 |
| 2 | 5 | 2024-02-06 |
| 3 | 3 | 2024-02-25 |
| 4 | 3 | 2024-02-14 |
| 5 | 3 | 2024-02-06 |
| 6 | 2 | 2024-02-25 |

**Output**

| user_id | max_7day_posts | avg_weekly_posts |
|---|---|---|
| 1 | 1 | 0.2500 |
| 2 | 1 | 0.2500 |
| 5 | 1 | 0.2500 |

**Explanation:** users 1, 2 and 5 each posted once, so their weekly average is `1/4 = 0.25` and their best 7-day count is 1 — and `1 >= 2 × 0.25`. User 3 posted 3 times (average `0.75`), but their posts are spread out, so no 7-day window holds more than 1, and `1 < 1.5`.

## Approach

Two measures per user, compared:

1. **Baseline** — `total posts ÷ 4`, since February is defined as 4 weeks.
2. **Peak** — the maximum posts in any 7-day window.

For the peak, the window must be **anchored at each actual post date**, not at fixed calendar weeks: any 7 consecutive days counts. A self join where each post `p1` gathers all posts within `[p1.post_date, p1.post_date + 6 days]` gives the count for the window starting at that post. Taking the `MAX` over those windows finds the burst.

This works because the busiest 7-day window can always be shifted to start on a post date without losing any posts.

## Solution

```sql
WITH windows AS (
    SELECT p1.user_id,
           p1.post_id,
           COUNT(*) AS window_posts
    FROM Posts p1
    JOIN Posts p2
      ON p2.user_id = p1.user_id
     AND p2.post_date BETWEEN p1.post_date
                          AND DATE_ADD(p1.post_date, INTERVAL 6 DAY)
    WHERE p1.post_date BETWEEN '2024-02-01' AND '2024-02-29'
    GROUP BY p1.user_id, p1.post_id
),
baseline AS (
    SELECT user_id,
           COUNT(*) / 4.0 AS avg_weekly_posts
    FROM Posts
    WHERE post_date BETWEEN '2024-02-01' AND '2024-02-29'
    GROUP BY user_id
)
SELECT w.user_id,
       MAX(w.window_posts) AS max_7day_posts,
       b.avg_weekly_posts
FROM windows w
JOIN baseline b ON b.user_id = w.user_id
GROUP BY w.user_id, b.avg_weekly_posts
HAVING MAX(w.window_posts) >= b.avg_weekly_posts * 2
ORDER BY w.user_id;
```

## Interview Syntax to Remember

```sql
-- SELF JOIN as a sliding window anchored on each row. Use this when the
-- window must start at a DATA POINT rather than a calendar boundary:
JOIN Posts p2
  ON p2.user_id = p1.user_id
 AND p2.post_date BETWEEN p1.post_date
                      AND DATE_ADD(p1.post_date, INTERVAL 6 DAY)
GROUP BY p1.user_id, p1.post_id      -- one row per anchor

-- 7 consecutive days = the anchor + 6 more. The N-1 off-by-one again.

-- Why not a window function? A RANGE frame CAN express this directly:
COUNT(*) OVER (PARTITION BY user_id ORDER BY post_date
               RANGE BETWEEN CURRENT ROW AND INTERVAL 6 DAY FOLLOWING)
-- ...but MySQL 8 does not accept INTERVAL in a RANGE frame, which is
-- exactly why the self join is the standard answer here. Knowing WHY the
-- older technique survives is a good thing to be able to explain.

-- GROUP BY p1.post_id (not just user_id) keeps one row PER ANCHOR, so the
-- outer MAX can then pick the best window. Two-level aggregation.

-- "At least double" -> >= 2 * baseline, not > .
-- Note this makes any single post qualify for a low-volume user, which is
-- why users 1, 2 and 5 pass on such sparse data. Trust the spec.

-- The divisor 4 is GIVEN by the problem, not derived from the data.
-- Do not compute weeks with WEEK() here.
```

## Common Mistakes

- Bucketing by calendar week (`WEEK(post_date)`) instead of any rolling 7-day span, which misses bursts that straddle a week boundary.
- Using `INTERVAL 7 DAY` and covering 8 days.
- Dividing by the number of *distinct weeks with posts* rather than the fixed 4.
- Using `>` rather than `>=` for "at least double".
