# 17. Project Employees I

| | |
|---|---|
| **LeetCode** | [#1075](https://leetcode.com/problems/project-employees-i/) |
| **Difficulty** | Easy |
| **Concept** | `JOIN` + `AVG` + `ROUND` |

---

## Problem

Report the **average experience years** of all the employees on each project, rounded to 2 decimals.

## Schema

**Project**

| Column | Type |
|---|---|
| project_id | int |
| employee_id | int (FK to Employee) |

> `(project_id, employee_id)` is the primary key.

**Employee**

| Column | Type |
|---|---|
| employee_id | int (PK) |
| name | varchar |
| experience_years | int |

## Example

**Input — Project**

| project_id | employee_id |
|---|---|
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 1 |
| 2 | 4 |

**Input — Employee**

| employee_id | name | experience_years |
|---|---|---|
| 1 | Khaled | 3 |
| 2 | Ali | 2 |
| 3 | John | 1 |
| 4 | Doe | 2 |

**Output**

| project_id | average_years |
|---|---|
| 1 | 2.00 |
| 2 | 2.50 |

**Explanation:** project 1 → `(3+2+1)/3 = 2.00`; project 2 → `(3+2)/2 = 2.50`.

## Approach

The plain aggregation template: join the bridge table to the dimension, group by the project, average the measure. Every `employee_id` in `Project` is a valid foreign key, so `INNER JOIN` loses nothing.

## Solution

```sql
SELECT p.project_id,
       ROUND(AVG(e.experience_years), 2) AS average_years
FROM Project p
JOIN Employee e
  ON p.employee_id = e.employee_id
GROUP BY p.project_id;
```

## Interview Syntax to Remember

```sql
-- The five standard aggregates:
COUNT(...)  SUM(...)  AVG(...)  MIN(...)  MAX(...)

-- Every aggregate except COUNT(*) SKIPS NULLs. This changes results:
AVG(col)                    -- divides by the count of NON-NULL values
SUM(col) / COUNT(*)         -- divides by ALL rows -> different answer
COALESCE(AVG(col), 0)       -- turn an empty/all-NULL group into 0

-- ROUND vs the alternatives:
ROUND(x, 2)     -- half away from zero
TRUNCATE(x, 2)  -- MySQL: chop, no rounding
CEIL(x) / FLOOR(x)
FORMAT(x, 2)    -- MySQL: returns a STRING with thousands separators - avoid

-- Integer division trap: in some engines AVG over an INT column
-- truncates. Cast when unsure:  AVG(CAST(col AS DECIMAL(10,2)))
```

## Common Mistakes

- Grouping by `employee_id` instead of `project_id`.
- Omitting `ROUND(..., 2)` — `2` and `2.00` are not the same output to the judge.
