# 50. Human Traffic of Stadium

| | |
|---|---|
| **LeetCode** | [#601](https://leetcode.com/problems/human-traffic-of-stadium/) |
| **Difficulty** | Hard |
| **Concept** | Gaps and islands — consecutive runs |

---

## Problem

Find all rows with an id that is part of **three or more consecutive rows** where `people >= 100`. Return them ordered by `visit_date`.

## Schema

**Stadium**

| Column | Type |
|---|---|
| id | int (PK, autoincrement) |
| visit_date | date (unique) |
| people | int |

> Ids increase with dates, but ids may have **gaps**.

## Example

**Input — Stadium**

| id | visit_date | people |
|---|---|---|
| 1 | 2017-01-01 | 10 |
| 2 | 2017-01-02 | 109 |
| 3 | 2017-01-03 | 150 |
| 4 | 2017-01-04 | 99 |
| 5 | 2017-01-05 | 145 |
| 6 | 2017-01-06 | 1455 |
| 7 | 2017-01-07 | 199 |
| 8 | 2017-01-09 | 188 |

**Output**

| id | visit_date | people |
|---|---|---|
| 5 | 2017-01-05 | 145 |
| 6 | 2017-01-06 | 1455 |
| 7 | 2017-01-07 | 199 |
| 8 | 2017-01-09 | 188 |

**Explanation:** ids 2–3 qualify on people but form a run of only 2. Ids 5–8 form a run of 4 — note id 8 counts even though its **date** skips a day, because consecutiveness is defined on **id**, not date.

## Approach

This is the classic **gaps-and-islands** problem, and the capstone of the list. The trick:

1. Keep only rows with `people >= 100`.
2. Number them with `ROW_NUMBER()` ordered by id.
3. Compute `id - row_number`. Within a consecutive run this difference is **constant**, because both increase in lockstep. When a row is filtered out, the difference jumps.
4. That difference becomes a group key. Count each group and keep those with 3 or more members.

Walking through the arithmetic:

| id | rn | id - rn | island |
|---|---|---|---|
| 2 | 1 | 1 | A |
| 3 | 2 | 1 | A |
| 5 | 3 | 2 | B |
| 6 | 4 | 2 | B |
| 7 | 5 | 2 | B |
| 8 | 6 | 2 | B |

Island A has 2 rows (discarded); island B has 4 (kept).

## Solution

```sql
WITH busy AS (
    SELECT id, visit_date, people,
           id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM Stadium
    WHERE people >= 100
)
SELECT id, visit_date, people
FROM busy
WHERE grp IN (
    SELECT grp FROM busy GROUP BY grp HAVING COUNT(*) >= 3
)
ORDER BY visit_date;
```

**Alternative — window `COUNT` over the island, avoiding the second scan:**

```sql
WITH busy AS (
    SELECT id, visit_date, people,
           id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM Stadium
    WHERE people >= 100
),
sized AS (
    SELECT id, visit_date, people,
           COUNT(*) OVER (PARTITION BY grp) AS island_size
    FROM busy
)
SELECT id, visit_date, people
FROM sized
WHERE island_size >= 3
ORDER BY visit_date;
```

**Alternative — triple self join. Verbose, but it is what interviewers expect if they ban window functions:**

```sql
SELECT DISTINCT s1.id, s1.visit_date, s1.people
FROM Stadium s1, Stadium s2, Stadium s3
WHERE s1.people >= 100 AND s2.people >= 100 AND s3.people >= 100
  AND (
        (s1.id = s2.id - 1 AND s1.id = s3.id - 2)   -- s1 first in the run
     OR (s1.id = s2.id + 1 AND s1.id = s3.id - 1)   -- s1 in the middle
     OR (s1.id = s2.id + 2 AND s1.id = s3.id + 1)   -- s1 last
      )
ORDER BY s1.visit_date;
```

## Interview Syntax to Remember

```sql
-- GAPS AND ISLANDS - the single most valuable advanced SQL pattern.
-- Islands = runs of consecutive rows. Gaps = the breaks between them.

-- The island key, for a dense integer sequence:
id - ROW_NUMBER() OVER (ORDER BY id)                    AS grp

-- For DATES, subtract row_number as an interval instead:
DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (ORDER BY dt) DAY)   AS grp

-- When the run is defined by a VALUE CHANGE rather than a sequence,
-- use a running sum of a "did it change" flag:
SUM(CASE WHEN val <> prev_val THEN 1 ELSE 0 END) OVER (ORDER BY t) AS grp

-- Once you have grp, everything is an ordinary GROUP BY:
--   run length      -> COUNT(*)
--   run start / end -> MIN(dt) / MAX(dt)

-- Real-world uses: consecutive login streaks, uptime/downtime windows,
-- sessionisation, contiguous free inventory, billing periods.
```

## Common Mistakes

- Building the island key on `visit_date` instead of `id`. The problem defines consecutiveness on id, and id 8 skips a calendar day — a date-based key would wrongly split the run.
- Applying `ROW_NUMBER()` **before** the `people >= 100` filter, which makes the difference constant everywhere and collapses all rows into one island.
- Filtering with `HAVING COUNT(*) >= 3` and returning only the group key, rather than joining back to recover the individual rows.
