# 89. Report Contiguous Dates

| | |
|---|---|
| **LeetCode** | [#1225](https://leetcode.com/problems/report-contiguous-dates/) |
| **Difficulty** | Hard |
| **Concept** | Gaps and islands across **two** tables, with a status label |

---

## Problem

A system runs one task per day, which either succeeds or fails. Combine the two tables and report the **contiguous date periods** of each state within 2019, ordered by start date.

## Schema

**Failed**

| Column | Type |
|---|---|
| fail_date | date (PK) |

**Succeeded**

| Column | Type |
|---|---|
| success_date | date (PK) |

> A date appears in exactly one of the two tables.

## Example

**Input — Failed:** 2018-12-28, 2018-12-29, 2019-01-04, 2019-01-05
**Input — Succeeded:** 2018-12-30, 2018-12-31, 2019-01-01, 2019-01-02, 2019-01-03, 2019-01-06

**Output**

| period_state | start_date | end_date |
|---|---|---|
| succeeded | 2019-01-01 | 2019-01-03 |
| failed | 2019-01-04 | 2019-01-05 |
| succeeded | 2019-01-06 | 2019-01-06 |

**Explanation:** the 2018 dates are filtered out first. Note the December successes and the January successes would be contiguous *if* 2018 were included — filtering to 2019 correctly splits them, and `2019-01-01` starts a fresh period.

## Approach

Two ideas combined:

1. **Normalise both tables into one event stream** with a `state` label (`UNION ALL`, as in Q57).
2. **Island the combined stream, partitioned by state.** Because the two states interleave, the island key must be computed **within each state**:

```
date - ROW_NUMBER() OVER (PARTITION BY state ORDER BY date)
```

A run of consecutive same-state days keeps a constant key; the moment the state flips or a day is skipped, the key changes.

Filtering to 2019 must happen **before** the row numbering, or the 2018 rows shift the numbers and merge periods that should be separate.

## Solution

```sql
WITH events AS (
    SELECT fail_date    AS dt, 'failed'    AS state FROM Failed
    WHERE fail_date    BETWEEN '2019-01-01' AND '2019-12-31'
    UNION ALL
    SELECT success_date AS dt, 'succeeded' AS state FROM Succeeded
    WHERE success_date BETWEEN '2019-01-01' AND '2019-12-31'
),
islands AS (
    SELECT dt, state,
           DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (PARTITION BY state ORDER BY dt) DAY)
               AS grp
    FROM events
)
SELECT state      AS period_state,
       MIN(dt)    AS start_date,
       MAX(dt)    AS end_date
FROM islands
GROUP BY state, grp
ORDER BY start_date;
```

## Interview Syntax to Remember

```sql
-- Islands PARTITIONED BY the state. This is the key upgrade over Q62:
DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (PARTITION BY state ORDER BY dt) DAY)
-- Numbering within each state means a state CHANGE breaks the run even
-- when the dates are consecutive. Numbering globally would not.

-- Then GROUP BY BOTH the state and the island key:
GROUP BY state, grp
-- grp alone is not unique across states - two different states can
-- coincidentally produce the same key value.

-- FILTER BEFORE NUMBERING. Applying the 2019 filter after ROW_NUMBER
-- would let the 2018 rows consume row numbers, shifting every key and
-- silently merging or splitting periods. Same lesson as Q34 and Q50:
-- with window functions, the ORDER of filtering vs windowing is semantic.

-- The full gaps-and-islands family, now complete in this repo:
--   Q33  detect runs of length >= 3         (LAG / self join)
--   Q50  filter, then island                (integer key)
--   Q59  consecutive DATES per user         (date key, partitioned)
--   Q62  report island BOUNDARIES           (MIN/MAX per island)
--   Q89  islands across two tables + label  (partitioned by state) <- here

-- An alternative island key when runs are defined by a VALUE CHANGE
-- rather than a sequence - worth knowing, it handles non-contiguous keys:
SUM(CASE WHEN state <> prev_state THEN 1 ELSE 0 END) OVER (ORDER BY dt)

-- Real uses: uptime/downtime intervals, deployment windows, shift
-- scheduling, status-change history, SCD Type 2 validity ranges.
```

## Common Mistakes

- Numbering across the whole combined stream instead of per state, merging failures and successes into one period.
- Filtering to 2019 after the windowing, which corrupts the island keys.
- Grouping by `grp` alone and colliding two states that share a key value.
- Using `UNION` instead of `UNION ALL` (harmless here since dates are unique, but the wrong habit).
