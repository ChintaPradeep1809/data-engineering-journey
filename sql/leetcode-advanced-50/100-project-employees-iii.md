# 100. Project Employees III

| | |
|---|---|
| **LeetCode** | [#1077](https://leetcode.com/problems/project-employees-iii/) |
| **Difficulty** | Medium |
| **Concept** | Most-experienced per group, keeping ties |

---

## Problem

Report, for each project, the employee(s) with the **most experience**. In case of a tie, report **all** of them.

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
| 3 | John | 3 |
| 4 | Doe | 2 |

**Output**

| project_id | employee_id |
|---|---|
| 1 | 1 |
| 1 | 3 |
| 2 | 1 |

**Explanation:** on project 1, Khaled and John both have 3 years — a tie, so both appear. On project 2, Khaled's 3 years beats Doe's 2.

## Approach

The closing problem of the set, and a fitting one: it is Q17's data with Q43's technique, and it rests on the single distinction most worth carrying into an interview — **`ROW_NUMBER` vs `RANK`**.

"In case of a tie, report all of them" is an explicit instruction to use `RANK()` (or `DENSE_RANK()`, identical at rank 1). `ROW_NUMBER()` would return one arbitrary employee per project and silently drop John.

## Solution

```sql
WITH ranked AS (
    SELECT p.project_id,
           p.employee_id,
           RANK() OVER (PARTITION BY p.project_id
                        ORDER BY e.experience_years DESC) AS rnk
    FROM Project p
    JOIN Employee e ON e.employee_id = p.employee_id
)
SELECT project_id, employee_id
FROM ranked
WHERE rnk = 1
ORDER BY project_id, employee_id;
```

**Alternative — compare against the per-project maximum:**

```sql
SELECT p.project_id, p.employee_id
FROM Project p
JOIN Employee e ON e.employee_id = p.employee_id
WHERE e.experience_years = (
    SELECT MAX(e2.experience_years)
    FROM Project p2
    JOIN Employee e2 ON e2.employee_id = p2.employee_id
    WHERE p2.project_id = p.project_id
)
ORDER BY p.project_id, p.employee_id;
```

**Alternative — tuple `IN`, compact in MySQL/PostgreSQL:**

```sql
SELECT p.project_id, p.employee_id
FROM Project p
JOIN Employee e ON e.employee_id = p.employee_id
WHERE (p.project_id, e.experience_years) IN (
    SELECT p2.project_id, MAX(e2.experience_years)
    FROM Project p2
    JOIN Employee e2 ON e2.employee_id = p2.employee_id
    GROUP BY p2.project_id
);
```

## Interview Syntax to Remember

```sql
-- THE RANKING DECISION, stated once more because it decides more
-- interview problems than anything else in SQL:
--
--   "report all of them if tied"   -> RANK() or DENSE_RANK()
--   "return exactly one row"       -> ROW_NUMBER() + a tie-break key
--   "top N DISTINCT values"        -> DENSE_RANK()
--
-- On values 3, 3, 2 partitioned by project:
--   ROW_NUMBER -> 1, 2, 3    (John gets 2 and is filtered out)
--   RANK       -> 1, 1, 3    (both 3-year employees kept)
--   DENSE_RANK -> 1, 1, 2    (same at rank 1)

-- Ranking a JOINED value: the window's ORDER BY can reference a column
-- from either table, since windows are evaluated after the join:
RANK() OVER (PARTITION BY p.project_id ORDER BY e.experience_years DESC)

-- The correlated-subquery form is the pre-window-function answer and is
-- worth being able to write: some interviewers explicitly ban window
-- functions to see whether you know what they replaced.

-- The Project/Employee pair across this repo, as a progression:
--   Q17   AVG experience per project        (plain aggregation)
--   Q100  MAX experience per project + ties (ranking)
-- Same two tables, and the second is where the real thinking starts.
```

## Common Mistakes

- Using `ROW_NUMBER()` and dropping a tied employee. This is the whole point of the problem.
- Selecting `name` or `experience_years` when only `project_id` and `employee_id` are requested.
- Taking the global maximum experience rather than the per-project maximum.
- Forgetting `PARTITION BY project_id`, which ranks everyone in one pool.
