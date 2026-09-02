# 90. Get the Second Most Recent Activity

| | |
|---|---|
| **LeetCode** | [#1369](https://leetcode.com/problems/get-the-second-most-recent-activity/) |
| **Difficulty** | Hard |
| **Concept** | Nth per group **with a fallback** when N does not exist |

---

## Problem

Report the **second most recent activity** of each user. If a user has only **one** activity, return that one instead.

## Schema

**UserActivity**

| Column | Type |
|---|---|
| username | varchar |
| activity | varchar |
| startDate | date |
| endDate | date |

> No primary key; a user's activity periods do not overlap.

## Example

**Input — UserActivity**

| username | activity | startDate | endDate |
|---|---|---|---|
| Alice | Travel | 2020-02-12 | 2020-02-20 |
| Alice | Dancing | 2020-02-21 | 2020-02-23 |
| Alice | Travel | 2020-02-24 | 2020-02-28 |
| Bob | Travel | 2020-02-11 | 2020-02-18 |

**Output**

| username | activity | startDate | endDate |
|---|---|---|---|
| Alice | Dancing | 2020-02-21 | 2020-02-23 |
| Bob | Travel | 2020-02-11 | 2020-02-18 |

**Explanation:** Alice has three activities; the second most recent by start date is Dancing. Bob has only one, so it is returned as-is.

## Approach

The fallback rule is what makes this Hard. A plain `rn = 2` filter silently drops single-activity users like Bob.

The compact solution computes **both** the rank and the group size in one pass, then accepts a row if it is either the second most recent **or** the only row:

```
rn = 2  OR  cnt = 1
```

Those two conditions are mutually exclusive — a group of size 1 has no `rn = 2` — so exactly one row per user is returned.

## Solution

```sql
WITH ranked AS (
    SELECT username, activity, startDate, endDate,
           ROW_NUMBER() OVER (PARTITION BY username ORDER BY startDate DESC) AS rn,
           COUNT(*)     OVER (PARTITION BY username)                         AS cnt
    FROM UserActivity
)
SELECT username, activity, startDate, endDate
FROM ranked
WHERE rn = 2
   OR cnt = 1;
```

**Alternative — `UNION ALL` of the two cases, more explicit but more code:**

```sql
SELECT username, activity, startDate, endDate
FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY username ORDER BY startDate DESC) AS rn
    FROM UserActivity
) t
WHERE rn = 2

UNION ALL

SELECT username, activity, startDate, endDate
FROM UserActivity
GROUP BY username, activity, startDate, endDate
HAVING (SELECT COUNT(*) FROM UserActivity u WHERE u.username = UserActivity.username) = 1;
```

## Interview Syntax to Remember

```sql
-- "Nth per group, or a fallback if N does not exist" - the compact idiom:
ROW_NUMBER() OVER (PARTITION BY k ORDER BY d DESC) AS rn,
COUNT(*)     OVER (PARTITION BY k)                 AS cnt
...
WHERE rn = 2 OR cnt = 1
-- Computing the rank AND the group size in ONE pass is the whole trick.
-- Two windows over the same partition cost one sort, not two.

-- Why the conditions cannot both fire: cnt = 1 implies max(rn) = 1, so
-- rn = 2 is impossible in that group. No risk of duplicate output rows,
-- which means UNION ALL semantics are safe without a DISTINCT.

-- ROW_NUMBER, not RANK: two activities could share a startDate, and RANK
-- would then produce two rank-2 rows (or skip rank 2 entirely). The
-- problem wants exactly one row per user, so ROW_NUMBER is required.

-- The generalisation, worth stating: "give me the Nth, else the last one"
WHERE rn = N OR (cnt < N AND rn = cnt)

-- Related shapes elsewhere in this repo:
--   Q21  first row per group                (ROW_NUMBER = 1)
--   Q25  first per group KEEPING TIES       (RANK = 1)
--   Q73  Nth per group, LEFT JOIN fallback  (label instead of a row)
--   Q90  Nth per group, ROW fallback        <- here
```

## Common Mistakes

- Filtering `rn = 2` alone and losing every single-activity user. This is the intended trap.
- Ordering `startDate ASC` and returning the second *oldest* activity.
- Using `RANK()` and returning two rows for a user with tied start dates.
- Computing the group size with a separate self join instead of a second window, which works but doubles the cost.
