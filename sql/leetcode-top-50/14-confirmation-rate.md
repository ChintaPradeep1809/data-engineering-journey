# 14. Confirmation Rate

| | |
|---|---|
| **LeetCode** | [#1934](https://leetcode.com/problems/confirmation-rate/) |
| **Difficulty** | Medium |
| **Concept** | `LEFT JOIN` + `AVG` over a `CASE` (rate calculation) |

---

## Problem

The confirmation rate of a user is the number of `'confirmed'` messages divided by the total number of requested confirmation messages. A user with no requests has a rate of `0`. Report the rate of every user, rounded to 2 decimals.

## Schema

**Signups**

| Column | Type |
|---|---|
| user_id | int (PK) |
| time_stamp | datetime |

**Confirmations**

| Column | Type | Notes |
|---|---|---|
| user_id | int | FK to Signups |
| time_stamp | datetime | |
| action | enum | `'confirmed'` or `'timeout'` |

> `(user_id, time_stamp)` is the primary key.

## Example

**Input — Signups**

| user_id | time_stamp |
|---|---|
| 3 | 2020-03-21 10:16:13 |
| 7 | 2020-01-04 13:57:59 |
| 2 | 2020-07-29 23:09:44 |
| 6 | 2020-12-09 10:39:37 |

**Input — Confirmations**

| user_id | time_stamp | action |
|---|---|---|
| 3 | 2021-01-06 03:30:46 | timeout |
| 3 | 2021-07-14 14:00:00 | timeout |
| 7 | 2021-06-12 11:57:29 | confirmed |
| 7 | 2021-06-13 12:58:28 | confirmed |
| 7 | 2021-06-14 13:59:27 | confirmed |
| 2 | 2021-01-22 00:00:00 | confirmed |
| 2 | 2021-02-28 23:59:59 | timeout |

**Output**

| user_id | confirmation_rate |
|---|---|
| 6 | 0.00 |
| 3 | 0.00 |
| 7 | 1.00 |
| 2 | 0.50 |

**Explanation:** user 6 requested nothing → 0.00. User 3 timed out twice → 0.00. User 2 confirmed 1 of 2 → 0.50.

## Approach

The elegant trick: `AVG` of a 1/0 indicator **is** a rate. Because `AVG` ignores `NULL`s but `ELSE 0` makes every joined row contribute, the average of the CASE expression gives confirmed ÷ total directly — no separate numerator and denominator needed.

For users with no confirmation rows at all, the `LEFT JOIN` produces a single all-NULL row; `AVG` over it returns `NULL`, so wrap the result in `IFNULL`/`COALESCE` to reach `0.00`.

## Solution

```sql
SELECT s.user_id,
       ROUND(
           IFNULL(AVG(CASE WHEN c.action = 'confirmed' THEN 1 ELSE 0 END), 0)
       , 2) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c
       ON s.user_id = c.user_id
GROUP BY s.user_id;
```

**Alternative — explicit numerator over denominator, easier to explain aloud:**

```sql
SELECT s.user_id,
       ROUND(
           COUNT(CASE WHEN c.action = 'confirmed' THEN 1 END)
           / GREATEST(COUNT(c.user_id), 1)
       , 2) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c
       ON s.user_id = c.user_id
GROUP BY s.user_id;
```

## Interview Syntax to Remember

```sql
-- The rate idiom worth memorising: AVG of a 0/1 flag = a percentage
AVG(CASE WHEN cond THEN 1 ELSE 0 END)         -- fraction, 0.0 to 1.0
AVG(CASE WHEN cond THEN 1 ELSE 0 END) * 100   -- percentage

-- Why ELSE 0 matters:
AVG(CASE WHEN cond THEN 1 END)          -- ELSE NULL -> AVG ignores them -> always 1.0
AVG(CASE WHEN cond THEN 1 ELSE 0 END)   -- non-matches count in the denominator

-- Guard against divide-by-zero:
NULLIF(x, 0)         -- returns NULL when x = 0, so x/NULLIF(y,0) yields NULL not an error
GREATEST(x, 1)       -- clamp the denominator to at least 1
```

## Common Mistakes

- Dropping `ELSE 0`, which makes every rate `1.00` for anyone with at least one confirmation.
- Forgetting `IFNULL` and returning `null` instead of `0.00` for user 6.
- Using `COUNT(*)` as the denominator — for a user with no confirmations the LEFT JOIN still yields one row, so `COUNT(*)` returns 1 instead of 0.
