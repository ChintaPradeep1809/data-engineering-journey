# 60. Hopper Company Queries I

| | |
|---|---|
| **LeetCode** | [#1635](https://leetcode.com/problems/hopper-company-queries-i/) |
| **Difficulty** | Hard |
| **Concept** | Recursive CTE month spine + cumulative dimension count |

---

## Problem

For each month of 2020, report:

- **active_drivers** — drivers who had joined by the **end** of that month (cumulative)
- **accepted_rides** — rides accepted **during** that month

Return all 12 months, in order, even when both values are zero.

## Schema

**Drivers**

| Column | Type |
|---|---|
| driver_id | int (PK) |
| join_date | date |

**Rides**

| Column | Type |
|---|---|
| ride_id | int (PK) |
| user_id | int |
| requested_at | date |

**AcceptedRides**

| Column | Type |
|---|---|
| ride_id | int (PK) |
| driver_id | int |
| ride_distance | int |
| ride_duration | int |

## Example

**Output** (first and last rows)

| month | active_drivers | accepted_rides |
|---|---|---|
| 1 | 2 | 0 |
| 2 | 3 | 0 |
| 3 | 4 | 1 |
| … | … | … |
| 12 | 6 | 1 |

**Explanation:** drivers who joined **before** 2020 count in every month. `active_drivers` never decreases — it is a running headcount, not a per-month count.

## Approach

Three separate ideas, and each is a transferable technique:

1. **A month spine.** All 12 months must appear whether or not there is data, so the months cannot come from the data — generate them with a recursive CTE (see Q36 for why `GROUP BY` alone cannot invent empty buckets).
2. **A cumulative dimension count.** A driver is active in month *m* if they joined in 2020 on or before *m*, **or** joined in any earlier year. That is a range condition in the join, not an equality.
3. **A per-month fact count**, joined onto the spine so empty months land as 0.

## Solution

```sql
WITH RECURSIVE months AS (
    SELECT 1 AS month
    UNION ALL
    SELECT month + 1 FROM months WHERE month < 12
),
rides_per_month AS (
    SELECT MONTH(r.requested_at) AS month,
           COUNT(*) AS cnt
    FROM Rides r
    JOIN AcceptedRides a ON a.ride_id = r.ride_id
    WHERE YEAR(r.requested_at) = 2020
    GROUP BY MONTH(r.requested_at)
)
SELECT m.month,
       COUNT(d.driver_id)   AS active_drivers,
       IFNULL(rp.cnt, 0)    AS accepted_rides
FROM months m
LEFT JOIN Drivers d
       ON YEAR(d.join_date) < 2020
       OR (YEAR(d.join_date) = 2020 AND MONTH(d.join_date) <= m.month)
LEFT JOIN rides_per_month rp ON rp.month = m.month
GROUP BY m.month, rp.cnt
ORDER BY m.month;
```

## Interview Syntax to Remember

```sql
-- RECURSIVE CTE - the standard way to generate a series with no source table.
-- Learn this skeleton; it is the backbone of every "spine" query:
WITH RECURSIVE t AS (
    SELECT 1 AS n                       -- anchor: the seed row
    UNION ALL
    SELECT n + 1 FROM t WHERE n < 12    -- recursive step + TERMINATION guard
)
-- The WHERE in the recursive arm is what stops it. Omit it and you get
-- an infinite loop (MySQL cuts it off at cte_max_recursion_depth = 1000).
-- MySQL and PostgreSQL need the RECURSIVE keyword; SQL Server does not.

-- Generating a series in other engines:
generate_series(1, 12)                   -- PostgreSQL
UNION ALL of 12 literal SELECTs          -- portable, fine for small fixed ranges

-- CUMULATIVE dimension count = a NON-equality join to the spine:
LEFT JOIN Drivers d ON <joined on or before month m>
-- Equality (MONTH(join_date) = m) would give JOINS PER MONTH, a different
-- and much more common metric. Read the question carefully:
--   "active drivers"  -> cumulative headcount  (>= condition)
--   "new drivers"     -> per-month count       (= condition)

-- Note the spine drives everything: it is the LEFT side of both joins,
-- so all 12 months survive regardless of data.
```

## Common Mistakes

- Deriving months from the data, which drops months with no activity.
- Using an equality on the month and reporting *new* drivers instead of *active* ones.
- Forgetting drivers who joined before 2020 — they count in every month of 2020.
- Omitting the recursive termination condition.
