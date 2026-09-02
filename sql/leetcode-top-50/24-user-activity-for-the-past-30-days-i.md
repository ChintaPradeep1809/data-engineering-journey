# 24. User Activity for the Past 30 Days I

| | |
|---|---|
| **LeetCode** | [#1141](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/) |
| **Difficulty** | Easy |
| **Concept** | Rolling date window + `COUNT(DISTINCT)` |

---

## Problem

Find the **daily active user count** for a period of 30 days ending `2019-07-27` inclusive. A user is active on a day if they made at least one activity on that day. Days with zero users are omitted.

## Schema

**Activity**

| Column | Type |
|---|---|
| user_id | int |
| session_id | int |
| activity_date | date |
| activity_type | enum |

> No primary key — the table may contain duplicate rows.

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
| 3 | 2 | 2019-07-21 | end_session |
| 4 | 3 | 2019-06-25 | open_session |
| 4 | 3 | 2019-06-25 | end_session |

**Output**

| day | active_users |
|---|---|
| 2019-07-20 | 2 |
| 2019-07-21 | 2 |

**Explanation:** the 06-25 rows fall outside the 30-day window. On 07-20 users 1 and 2 were active; the three separate 07-20 rows for user 1 collapse to one user.

## Approach

Two independent decisions:

1. **The window.** 30 days ending 2019-07-27 inclusive means `2019-06-28` through `2019-07-27`. Getting the boundary right is the point of the problem — the start date is `end - 29 days`, not `end - 30`.
2. **The count.** `COUNT(DISTINCT user_id)`, since one user generates many rows per day.

## Solution

```sql
SELECT activity_date AS day,
       COUNT(DISTINCT user_id) AS active_users
FROM Activity
WHERE activity_date > DATE_SUB('2019-07-27', INTERVAL 30 DAY)
  AND activity_date <= '2019-07-27'
GROUP BY activity_date;
```

**Equivalent, with an explicit inclusive range:**

```sql
SELECT activity_date AS day,
       COUNT(DISTINCT user_id) AS active_users
FROM Activity
WHERE activity_date BETWEEN DATE_SUB('2019-07-27', INTERVAL 29 DAY) AND '2019-07-27'
GROUP BY activity_date;
```

## Interview Syntax to Remember

```sql
-- Off-by-one on inclusive windows is the classic bug. Both are correct:
d >  end - INTERVAL 30 DAY  AND d <= end     -- exclusive lower bound
d >= end - INTERVAL 29 DAY  AND d <= end     -- inclusive lower bound
-- 29 with BETWEEN, 30 with a strict >. Say this out loud in the interview.

DATE_SUB(d, INTERVAL 30 DAY)   -- MySQL
DATE_ADD(d, INTERVAL -30 DAY)  -- MySQL, same thing
d - INTERVAL '30 days'         -- PostgreSQL
DATEADD(DAY, -30, d)           -- SQL Server

-- DAU / WAU / MAU is always COUNT(DISTINCT user_id) over the bucket -
-- never COUNT(*), which measures events rather than people.
```

## Common Mistakes

- Using `COUNT(*)` and reporting event volume instead of active users.
- Sliding the window by one day (`- 30` with `BETWEEN`), which includes 31 days.
- Using `CURDATE()` instead of the fixed literal — the problem pins the end date.
