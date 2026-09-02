# 62. Find the Start and End Number of Continuous Ranges

| | |
|---|---|
| **LeetCode** | [#1285](https://leetcode.com/problems/find-the-start-and-end-number-of-continuous-ranges/) |
| **Difficulty** | Medium |
| **Concept** | Gaps and islands — reporting run **boundaries** |

---

## Problem

Report the **start and end number of each continuous range** of ids in the table, ordered by `start_id`.

## Schema

**Logs**

| Column | Type |
|---|---|
| log_id | int (PK) |

## Example

**Input — Logs**

| log_id |
|---|
| 1 |
| 2 |
| 3 |
| 7 |
| 8 |
| 10 |

**Output**

| start_id | end_id |
|---|---|
| 1 | 3 |
| 7 | 8 |
| 10 | 10 |

**Explanation:** 1–3 are contiguous, then 4–6 are missing. 7–8 are contiguous. 10 stands alone, so it is a range of length one.

## Approach

The purest gaps-and-islands problem in the set — no filtering, no extra tables, just the core idea:

```
log_id - ROW_NUMBER() OVER (ORDER BY log_id)
```

is **constant** inside a contiguous run and jumps at every gap. Group by that key and take `MIN` and `MAX`.

Tracing it:

| log_id | rn | log_id − rn |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 3 | 0 |
| 7 | 4 | 3 |
| 8 | 5 | 3 |
| 10 | 6 | 4 |

Three distinct keys → three ranges.

## Solution

```sql
WITH islands AS (
    SELECT log_id,
           log_id - ROW_NUMBER() OVER (ORDER BY log_id) AS grp
    FROM Logs
)
SELECT MIN(log_id) AS start_id,
       MAX(log_id) AS end_id
FROM islands
GROUP BY grp
ORDER BY start_id;
```

**Alternative — `LAG`/`LEAD` boundary detection, without the arithmetic trick:**

```sql
WITH bounds AS (
    SELECT log_id,
           CASE WHEN LAG(log_id)  OVER (ORDER BY log_id) = log_id - 1
                THEN 0 ELSE 1 END AS is_start,
           CASE WHEN LEAD(log_id) OVER (ORDER BY log_id) = log_id + 1
                THEN 0 ELSE 1 END AS is_end
    FROM Logs
),
starts AS (SELECT log_id, ROW_NUMBER() OVER (ORDER BY log_id) rn FROM bounds WHERE is_start = 1),
ends   AS (SELECT log_id, ROW_NUMBER() OVER (ORDER BY log_id) rn FROM bounds WHERE is_end   = 1)
SELECT s.log_id AS start_id, e.log_id AS end_id
FROM starts s JOIN ends e ON s.rn = e.rn
ORDER BY start_id;
```

## Interview Syntax to Remember

```sql
-- This is THE canonical gaps-and-islands query. If you learn one, learn this:
SELECT MIN(x) AS start, MAX(x) AS end
FROM (SELECT x, x - ROW_NUMBER() OVER (ORDER BY x) AS grp FROM t) s
GROUP BY grp;

-- Why it works: x increases by 1 per row inside a run, and ROW_NUMBER()
-- also increases by 1 per row. Their difference cannot change inside a run.
-- At a gap, x jumps but ROW_NUMBER does not, so the difference jumps too.

-- The grp value itself is MEANINGLESS - never output it. It is only a
-- label that happens to be equal within a run.

-- Variants of the same pattern, all in this repo:
--   Q50  filter first, then island        (runs of qualifying rows)
--   Q59  DATE_SUB(dt, INTERVAL rn DAY)    (consecutive DATES)
--   Q62  MIN/MAX per island               (run BOUNDARIES)   <- here
--   Q89  islands across two tables        (contiguous periods)

-- Real uses: free/booked inventory ranges, contiguous partition ranges,
-- missing-ID detection, uptime intervals, contract periods.
```

## Common Mistakes

- Grouping by `log_id` rather than the island key, which produces one range per row.
- Using `RANK()` instead of `ROW_NUMBER()`. Ties are impossible on a primary key here, but with duplicates `RANK` leaves gaps and breaks the arithmetic.
- Assuming a single row cannot be a range — `10` correctly produces `(10, 10)`.
