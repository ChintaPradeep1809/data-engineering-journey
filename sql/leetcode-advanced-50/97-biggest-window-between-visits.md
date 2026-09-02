# 97. Biggest Window Between Visits

| | |
|---|---|
| **LeetCode** | [#1709](https://leetcode.com/problems/biggest-window-between-visits/) |
| **Difficulty** | Medium |
| **Concept** | `LEAD` with a default for the final row |

---

## Problem

For each user, find the **largest window of days** between consecutive visits. The last visit is compared against `2021-01-01`. Order by `user_id`.

## Schema

**UserVisits**

| Column | Type |
|---|---|
| user_id | int |
| visit_date | date |

> No primary key.

## Example

**Input — UserVisits**

| user_id | visit_date |
|---|---|
| 1 | 2020-11-28 |
| 1 | 2020-10-20 |
| 1 | 2020-12-3 |
| 2 | 2020-10-5 |
| 2 | 2020-12-9 |
| 3 | 2020-11-11 |

**Output**

| user_id | biggest_window |
|---|---|
| 1 | 39 |
| 2 | 65 |
| 3 | 51 |

**Explanation:** user 1's visits are 10-20, 11-28, 12-03, then the boundary 2021-01-01. The gaps are 39, 5 and 29 days → 39. User 3 has a single visit, so the only gap is from 11-11 to 2021-01-01 = 51 days.

## Approach

`LEAD` gives the next visit date. The elegant part is its **third argument**: a default used when there is no next row. Setting that default to `'2021-01-01'` implements the "compare the last visit against the boundary" rule with no `UNION`, no `COALESCE`, no special case.

That also makes single-visit users work automatically — user 3's only row has no successor, so it takes the default.

## Solution

```sql
SELECT user_id,
       MAX(DATEDIFF(next_visit, visit_date)) AS biggest_window
FROM (
    SELECT user_id,
           visit_date,
           LEAD(visit_date, 1, '2021-01-01') OVER (
               PARTITION BY user_id ORDER BY visit_date
           ) AS next_visit
    FROM UserVisits
) t
GROUP BY user_id
ORDER BY user_id;
```

**Alternative — `COALESCE` instead of the default argument, if you find it clearer:**

```sql
SELECT user_id,
       MAX(DATEDIFF(COALESCE(next_visit, '2021-01-01'), visit_date)) AS biggest_window
FROM (
    SELECT user_id, visit_date,
           LEAD(visit_date) OVER (PARTITION BY user_id ORDER BY visit_date) AS next_visit
    FROM UserVisits
) t
GROUP BY user_id
ORDER BY user_id;
```

## Interview Syntax to Remember

```sql
-- LEAD/LAG take a THIRD argument: the default when the neighbour is missing.
LEAD(col, offset, default) OVER (PARTITION BY ... ORDER BY ...)
LAG (col, offset, default) OVER (...)

LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date)
-- Without the default, the last row is NULL, DATEDIFF returns NULL, and
-- MAX skips it - so single-visit users would vanish from the output
-- entirely rather than reporting 51. The default is doing real work here,
-- not just tidying up.

-- The default argument must be type-compatible with the column. Some
-- engines require an explicit cast: LEAD(d, 1, DATE '2021-01-01').

-- Gap analysis - the general shape, reusable everywhere:
DATEDIFF(LEAD(dt) OVER (PARTITION BY k ORDER BY dt), dt)   -- gap to next
DATEDIFF(dt, LAG(dt) OVER (PARTITION BY k ORDER BY dt))    -- gap from previous
-- MAX of that = longest gap; MIN = shortest; AVG = mean inter-event time.

-- Real uses: churn detection (longest inactivity), session timeout
-- boundaries, sensor dropout intervals, SLA gap monitoring.

-- Window functions can't be filtered or aggregated in the same SELECT
-- level, so the LEAD goes in a subquery and MAX/GROUP BY sit outside.
```

## Common Mistakes

- Omitting the default and losing users whose only visit has no successor.
- Reversing the `DATEDIFF` arguments and getting negative windows (MySQL computes `d1 − d2`).
- Using `LAG` instead of `LEAD`, which measures the gap backwards and never reaches the 2021-01-01 boundary.
- Forgetting `PARTITION BY user_id`, which chains one user's last visit to the next user's first.
