# 56. User Activity for the Past 30 Days II

| | |
|---|---|
| **LeetCode** | [#1142](https://leetcode.com/problems/user-activity-for-the-past-30-days-ii/) |
| **Difficulty** | Easy |
| **Concept** | Ratio of two distinct counts + the empty-result trap |

---

## Problem

Find the **average number of sessions per user** for a period of 30 days ending `2019-07-27` inclusive, rounded to 2 decimals. A session belongs to the period if at least one of its activities falls in it. Users with no activity in the period are excluded.

If there is no activity at all in the window, return `0.00`.

## Schema

**Activity**

| Column | Type |
|---|---|
| user_id | int |
| session_id | int |
| activity_date | date |
| activity_type | enum |

> No primary key — duplicate rows are possible.

## Example

**Input — Activity**

| user_id | session_id | activity_date | activity_type |
|---|---|---|---|
| 1 | 1 | 2019-07-20 | open_session |
| 1 | 1 | 2019-07-20 | scroll_down |
| 1 | 1 | 2019-07-20 | end_session |
| 2 | 4 | 2019-07-20 | open_session |
| 2 | 4 | 2019-07-21 | send_message |
| 2 | 4 | 2019-07-21 | end_session |
| 3 | 2 | 2019-07-21 | open_session |
| 3 | 2 | 2019-07-21 | send_message |
| 3 | 2 | 2019-07-21 | end_session |
| 3 | 5 | 2019-07-21 | open_session |
| 3 | 5 | 2019-07-21 | scroll_down |
| 3 | 5 | 2019-07-21 | end_session |

**Output**

| average_sessions_per_user |
|---|
| 1.33 |

**Explanation:** user 1 has 1 session, user 2 has 1, user 3 has 2 → 4 sessions ÷ 3 users = 1.33.

## Approach

This is the sibling of Q24, and the difference is instructive. Q24 asked for a count *per day*; this asks for a **single overall ratio**.

Both numerator and denominator need `DISTINCT` — the table has repeated rows, and each session spans several activity rows. Then divide distinct sessions by distinct users.

The `0.00` requirement for an empty window is the trap: with no matching rows, `COUNT(DISTINCT ...)` returns 0 and the division becomes `0/0` → `NULL`, so it must be coalesced.

## Solution

```sql
SELECT IFNULL(ROUND(COUNT(DISTINCT session_id) / COUNT(DISTINCT user_id), 2), 0.00)
           AS average_sessions_per_user
FROM Activity
WHERE activity_date > DATE_SUB('2019-07-27', INTERVAL 30 DAY)
  AND activity_date <= '2019-07-27';
```

**Alternative — aggregate twice, which some find clearer to explain:**

```sql
SELECT IFNULL(ROUND(AVG(session_count), 2), 0.00) AS average_sessions_per_user
FROM (
    SELECT user_id, COUNT(DISTINCT session_id) AS session_count
    FROM Activity
    WHERE activity_date > DATE_SUB('2019-07-27', INTERVAL 30 DAY)
      AND activity_date <= '2019-07-27'
    GROUP BY user_id
) t;
```

## Interview Syntax to Remember

```sql
-- Two DISTINCT counts over the SAME filtered rows, divided.
-- No join, no subquery needed - one pass does it:
COUNT(DISTINCT session_id) / COUNT(DISTINCT user_id)

-- Why both need DISTINCT:
--   the table has duplicate rows            -> user_id repeats
--   one session spans many activity rows    -> session_id repeats
-- COUNT(*) would measure ACTIVITIES, which is a third, different number.

-- 0/0 in SQL is NULL, not an error and not 0. Guard it:
IFNULL(x, 0)  /  COALESCE(x, 0)

-- Contrast with Q24 (same table, same window, different question):
--   Q24: COUNT(DISTINCT user_id) ... GROUP BY activity_date  -> per-day DAU
--   Q56: COUNT(DISTINCT session)/COUNT(DISTINCT user)        -> one ratio
-- Reading which one is being asked for is half the exercise.

-- The window boundary again: "30 days ending 2019-07-27 inclusive"
d >  '2019-07-27' - INTERVAL 30 DAY  AND d <= '2019-07-27'
```

## Common Mistakes

- Dropping `DISTINCT` from either count and measuring activity rows rather than sessions or users.
- Returning `NULL` instead of `0.00` when the window is empty.
- Reusing Q24's `GROUP BY activity_date` and producing a per-day breakdown instead of one number.
