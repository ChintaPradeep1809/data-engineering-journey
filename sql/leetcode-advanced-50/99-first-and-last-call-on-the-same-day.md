# 99. First and Last Call On the Same Day

| | |
|---|---|
| **LeetCode** | [#1972](https://leetcode.com/problems/first-and-last-call-on-the-same-day/) |
| **Difficulty** | Hard |
| **Concept** | `FIRST_VALUE` / `LAST_VALUE` and the `LAST_VALUE` frame trap |

---

## Problem

Find the users whose **first and last call on any given day were with the same person**. Return the distinct user ids.

## Schema

**Calls**

| Column | Type |
|---|---|
| caller_id | int |
| recipient_id | int |
| call_time | datetime |

> `(caller_id, recipient_id, call_time)` is the primary key. Each call is recorded once, from the caller's perspective.

## Example

Consider a user who on 2021-08-24 first called person 8 and, later that day, was called by person 8 — that user qualifies. A user whose first call of the day was with person 4 and last with person 5 does not.

**Output shape**

| user_id |
|---|
| 1 |
| 4 |
| 5 |
| 8 |

## Approach

Two ideas stack here.

**First**, a call involves two people but is stored once. From each person's own point of view, the "other party" differs depending on whether they were the caller or the recipient. So the table must be **unpivoted into a per-person view** (Q41's pattern):

- as caller → the other party is `recipient_id`
- as recipient → the other party is `caller_id`

**Second**, within each `(user, day)`, compare the first and last call partner. `FIRST_VALUE` and `LAST_VALUE` do this — but `LAST_VALUE` carries a notorious trap described below.

## Solution

```sql
WITH per_user AS (
    SELECT caller_id    AS user_id, recipient_id AS other_id, call_time FROM Calls
    UNION ALL
    SELECT recipient_id AS user_id, caller_id    AS other_id, call_time FROM Calls
),
bounds AS (
    SELECT user_id,
           DATE(call_time) AS day,
           FIRST_VALUE(other_id) OVER w AS first_other,
           LAST_VALUE(other_id)  OVER w AS last_other
    FROM per_user
    WINDOW w AS (
        PARTITION BY user_id, DATE(call_time)
        ORDER BY call_time
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    )
)
SELECT DISTINCT user_id
FROM bounds
WHERE first_other = last_other;
```

**Alternative — `MIN`/`MAX` on the call time, avoiding `LAST_VALUE` entirely:**

```sql
WITH per_user AS (
    SELECT caller_id AS user_id, recipient_id AS other_id, call_time FROM Calls
    UNION ALL
    SELECT recipient_id,          caller_id,               call_time FROM Calls
),
ranked AS (
    SELECT user_id, DATE(call_time) AS day, other_id,
           ROW_NUMBER() OVER (PARTITION BY user_id, DATE(call_time) ORDER BY call_time ASC)  AS rn_first,
           ROW_NUMBER() OVER (PARTITION BY user_id, DATE(call_time) ORDER BY call_time DESC) AS rn_last
    FROM per_user
)
SELECT DISTINCT f.user_id
FROM ranked f
JOIN ranked l ON l.user_id = f.user_id AND l.day = f.day
WHERE f.rn_first = 1 AND l.rn_last = 1 AND f.other_id = l.other_id;
```

## Interview Syntax to Remember

```sql
-- *** THE LAST_VALUE TRAP *** - one of the most-asked window gotchas.
-- The default frame with ORDER BY is:
--     RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
-- so LAST_VALUE looks only at rows up to the CURRENT ROW and returns the
-- CURRENT row's value, not the partition's last. It appears to "work"
-- on the final row and is wrong everywhere else.

LAST_VALUE(x) OVER (PARTITION BY k ORDER BY t)          -- WRONG: = current row
LAST_VALUE(x) OVER (PARTITION BY k ORDER BY t
                    ROWS BETWEEN UNBOUNDED PRECEDING
                             AND UNBOUNDED FOLLOWING)   -- correct

-- FIRST_VALUE is unaffected: the frame always starts at UNBOUNDED
-- PRECEDING, so the first row is always in view. The asymmetry is exactly
-- why LAST_VALUE catches people out.

-- Safer alternatives that need no frame reasoning:
FIRST_VALUE(x) OVER (PARTITION BY k ORDER BY t DESC)    -- "last" via reversal
MAX(x) OVER (PARTITION BY k)                            -- if you want the max
ROW_NUMBER() = 1 on ASC and on DESC                     -- the second solution

-- NAMED WINDOW clause - avoids repeating a long OVER spec:
SELECT FIRST_VALUE(x) OVER w, LAST_VALUE(x) OVER w
FROM t
WINDOW w AS (PARTITION BY k ORDER BY t ROWS BETWEEN ... AND ...);
-- MySQL 8+, PostgreSQL, Oracle. Not SQL Server. Rarely used, and worth
-- knowing precisely because so few candidates do.

-- DATE(call_time) truncates a DATETIME to its day, and it appears in BOTH
-- the PARTITION BY and the SELECT - they must match exactly.
```

## Common Mistakes

- Using `LAST_VALUE` with the default frame and silently comparing each row against itself, which makes almost everyone qualify.
- Not unpivoting, so a user's calls are only counted when they were the caller.
- Partitioning by `user_id` alone and comparing the first and last call across all days.
- Using `UNION` instead of `UNION ALL` in the unpivot.
