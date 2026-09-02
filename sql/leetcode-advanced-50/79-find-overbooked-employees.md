# 79. Find Overbooked Employees

| | |
|---|---|
| **LeetCode** | [#3611](https://leetcode.com/problems/find-overbooked-employees/) |
| **Difficulty** | Medium |
| **Concept** | Week bucketing + a `HAVING` count of qualifying periods |

---

## Problem

An employee is **meeting-heavy** in a week (Monday–Sunday) when their total meeting hours exceed **50% of a 40-hour week**, i.e. more than 20 hours.

Find employees who were meeting-heavy for **at least 2 weeks**, and report how many such weeks they had. Order by the week count descending, then by employee name ascending.

## Schema

**employees**

| Column | Type |
|---|---|
| employee_id | int (PK) |
| employee_name | varchar |
| department | varchar |

**meetings**

| Column | Type | Notes |
|---|---|---|
| meeting_id | int (PK) | |
| employee_id | int | |
| meeting_date | date | |
| meeting_type | varchar | `'Team'`, `'Client'`, `'Training'` |
| duration_hours | decimal | |

## Example

**Input — employees**

| employee_id | employee_name | department |
|---|---|---|
| 1 | Alice Johnson | Engineering |
| 2 | Bob Smith | Marketing |
| 4 | David Wilson | Engineering |

**Input — meetings:** June 2023 data in which Alice totals 21 hours in the week of Jun 5–11 and 21 in Jun 12–18; David totals 25 hours in Jun 5–11 and 22 in Jun 19–25; Bob exceeds 20 hours in only one week.

**Output**

| employee_id | employee_name | department | meeting_heavy_weeks |
|---|---|---|---|
| 1 | Alice Johnson | Engineering | 2 |
| 4 | David Wilson | Engineering | 2 |

**Explanation:** Alice and David each have 2 qualifying weeks; Bob has only 1 and is excluded.

## Approach

Two-level aggregation, which is the recurring shape for "count the periods that satisfy a condition":

1. **Per employee per week** — sum the meeting hours. The week must run Monday–Sunday, and must include the **year**, or the same week number in different years would collapse together.
2. **Per employee** — count the weeks above the threshold, keep those with 2 or more.

## Solution

```sql
WITH weekly AS (
    SELECT employee_id,
           YEAR(meeting_date)     AS yr,
           WEEK(meeting_date, 1)  AS wk,     -- mode 1 = Monday-start weeks
           SUM(duration_hours)    AS hours
    FROM meetings
    GROUP BY employee_id, YEAR(meeting_date), WEEK(meeting_date, 1)
)
SELECT e.employee_id,
       e.employee_name,
       e.department,
       COUNT(*) AS meeting_heavy_weeks
FROM weekly w
JOIN employees e ON e.employee_id = w.employee_id
WHERE w.hours > 20
GROUP BY e.employee_id, e.employee_name, e.department
HAVING COUNT(*) >= 2
ORDER BY meeting_heavy_weeks DESC, e.employee_name ASC;
```

> **Boundary note:** the statement says "exceeds 50% of 40 hours", so `> 20`. Some published solutions use `>= 20`. On the sample data every qualifying week is 21+ hours, so both agree — but if a submission is judged wrong, flip the operator and re-check.

## Interview Syntax to Remember

```sql
-- Week bucketing, and the Monday-vs-Sunday trap:
WEEK(d, 0)      -- MySQL: weeks start SUNDAY (the default!)
WEEK(d, 1)      -- MySQL: weeks start MONDAY  <- what this problem needs
WEEKOFYEAR(d)   -- MySQL: equivalent to WEEK(d, 3), ISO-8601
YEARWEEK(d, 1)  -- MySQL: year and week TOGETHER - safest, no manual pairing
DATE_TRUNC('week', d)   -- PostgreSQL: always Monday, returns a real DATE
DATEPART(ISO_WEEK, d)   -- SQL Server

-- ALWAYS pair the week with the YEAR. GROUP BY WEEK(d) alone merges
-- week 23 of 2023 with week 23 of 2024. Either group by both, or use
-- YEARWEEK(d, 1) which packs them into one value.

-- Two-level aggregation - the shape for "count the periods that qualify":
--   level 1 (CTE): aggregate to the PERIOD    -> SUM(hours) per week
--   level 2:       filter periods, then COUNT -> COUNT(*) per employee
-- SQL will not let you nest aggregates directly (SUM(COUNT(...)) is an
-- error), so the CTE is structural, not stylistic.

-- WHERE vs HAVING, both used here and each doing a different job:
WHERE  w.hours > 20      -- filters WEEKS  (rows of the CTE)
HAVING COUNT(*) >= 2     -- filters EMPLOYEES (groups)

-- Week boundaries also differ across the year boundary: ISO week 1 is the
-- week containing the first Thursday, so 1 Jan can fall in week 52 of the
-- PREVIOUS year. YEARWEEK/ISO functions handle this; manual YEAR() + WEEK()
-- pairing does not. Worth flagging in a real design discussion.
```

## Common Mistakes

- Using the default `WEEK(d)` (Sunday-start) when the spec says Monday.
- Grouping by week without the year.
- Filtering with `HAVING SUM(duration_hours) > 20` at the employee level, which tests the *total* across all weeks rather than per week.
- Sorting by employee name descending, or forgetting the two-key sort.
