# 59. Active Users

| | |
|---|---|
| **LeetCode** | [#1454](https://leetcode.com/problems/active-users/) |
| **Difficulty** | Medium |
| **Concept** | Gaps and islands on **dates** — consecutive-day streaks |

---

## Problem

Find users who logged in for **5 or more consecutive days**. Report their id and name, ordered by id.

## Schema

**Accounts**

| Column | Type |
|---|---|
| id | int (PK) |
| name | varchar |

**Logins**

| Column | Type | Notes |
|---|---|---|
| id | int | FK to Accounts |
| login_date | date | **may contain duplicate rows** |

## Example

**Input — Accounts**

| id | name |
|---|---|
| 1 | Winston |
| 7 | Jonathan |

**Input — Logins**

| id | login_date |
|---|---|
| 7 | 2020-05-30 |
| 1 | 2020-05-30 |
| 7 | 2020-05-31 |
| 7 | 2020-06-01 |
| 7 | 2020-06-02 |
| 7 | 2020-06-02 |
| 7 | 2020-06-03 |
| 1 | 2020-06-07 |
| 7 | 2020-06-10 |

**Output**

| id | name |
|---|---|
| 7 | Jonathan |

**Explanation:** Jonathan logged in on 05-30, 05-31, 06-01, 06-02, 06-03 — five consecutive days. Note 06-02 appears **twice** and must be deduplicated first, or the streak logic breaks.

## Approach

This is the date version of the gaps-and-islands pattern from Q50. The island key for a date sequence is:

```
login_date - ROW_NUMBER() OVER (PARTITION BY id ORDER BY login_date)
```

Within a run of consecutive days, the date and the row number advance in lockstep, so their difference is **constant**. A gap in the dates makes it jump.

The mandatory first step is `DISTINCT` — a duplicate date would give two rows the same date but different row numbers, breaking the arithmetic and inflating the streak length.

## Solution

```sql
WITH distinct_logins AS (
    SELECT DISTINCT id, login_date
    FROM Logins
),
islands AS (
    SELECT id,
           login_date,
           DATE_SUB(login_date,
                    INTERVAL ROW_NUMBER() OVER (PARTITION BY id ORDER BY login_date) DAY
           ) AS grp
    FROM distinct_logins
)
SELECT DISTINCT i.id, a.name
FROM islands i
JOIN Accounts a ON a.id = i.id
GROUP BY i.id, a.name, i.grp
HAVING COUNT(*) >= 5
ORDER BY i.id;
```

**Alternative — `LAG` over 4 rows, viable only because the threshold is fixed at 5:**

```sql
WITH d AS (SELECT DISTINCT id, login_date FROM Logins),
     w AS (
        SELECT id, login_date,
               LAG(login_date, 4) OVER (PARTITION BY id ORDER BY login_date) AS d4
        FROM d
     )
SELECT DISTINCT w.id, a.name
FROM w JOIN Accounts a ON a.id = w.id
WHERE DATEDIFF(w.login_date, w.d4) = 4
ORDER BY w.id;
```

## Interview Syntax to Remember

```sql
-- Gaps and islands on DATES. Subtract the row number as an INTERVAL:
DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (PARTITION BY id ORDER BY dt) DAY)

-- Compare with the integer version from Q50:
id - ROW_NUMBER() OVER (ORDER BY id)
-- Same idea: a monotonic counter subtracted from a monotonic key is
-- CONSTANT inside a run and jumps at every gap.

-- DEDUPLICATE FIRST. This is not optional. With a repeated date the row
-- numbers still increment, so the differences drift and the streak breaks
-- (or is over-counted). SELECT DISTINCT id, login_date is step zero.

-- Once you have grp, everything is ordinary aggregation:
GROUP BY id, grp HAVING COUNT(*) >= 5      -- streak length
MIN(dt), MAX(dt)                           -- streak start and end

-- Real-world uses of this exact query: login streaks, consecutive-day
-- engagement, subscription continuity, SLA breach windows, uptime runs.

-- The final DISTINCT matters: a user with two separate 5-day streaks
-- produces two qualifying groups and would otherwise be listed twice.
```

## Common Mistakes

- Skipping the `DISTINCT` on `(id, login_date)` — the duplicate 06-02 row corrupts the island key.
- Forgetting `PARTITION BY id`, which merges all users into one timeline.
- Omitting the outer `DISTINCT` and duplicating users who have more than one qualifying streak.
- Using `COUNT(*) = 5` instead of `>= 5`, which misses longer streaks.
