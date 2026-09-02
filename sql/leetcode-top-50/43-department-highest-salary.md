# 43. Department Highest Salary

| | |
|---|---|
| **LeetCode** | [#184](https://leetcode.com/problems/department-highest-salary/) |
| **Difficulty** | Medium |
| **Concept** | Max per group, keeping ties |

---

## Problem

Find employees who have the **highest salary in their department**. Report the department name, employee name and salary.

## Schema

**Employee**

| Column | Type |
|---|---|
| id | int (PK) |
| name | varchar |
| salary | int |
| departmentId | int (FK to Department) |

**Department**

| Column | Type |
|---|---|
| id | int (PK) |
| name | varchar |

## Example

**Input — Employee**

| id | name | salary | departmentId |
|---|---|---|---|
| 1 | Joe | 70000 | 1 |
| 2 | Jim | 90000 | 1 |
| 3 | Henry | 80000 | 2 |
| 4 | Sam | 60000 | 2 |
| 5 | Max | 90000 | 1 |

**Input — Department**

| id | name |
|---|---|
| 1 | IT |
| 2 | Sales |

**Output**

| Department | Employee | Salary |
|---|---|---|
| IT | Jim | 90000 |
| IT | Max | 90000 |
| Sales | Henry | 80000 |

**Explanation:** Jim **and** Max both earn 90000 in IT, so both appear. Ties must be kept.

## Approach

Because ties are kept, `ROW_NUMBER()` is wrong — use `RANK()` or `DENSE_RANK()`, which both give 1 to every tied top earner. (At rank 1 they are identical; they diverge only from rank 2 onward.)

## Solution

```sql
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM (
    SELECT name, salary, departmentId,
           DENSE_RANK() OVER (PARTITION BY departmentId ORDER BY salary DESC) AS rnk
    FROM Employee
) e
JOIN Department d ON d.id = e.departmentId
WHERE e.rnk = 1;
```

**Alternative — correlated subquery, the pre-window classic:**

```sql
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM Employee e
JOIN Department d ON d.id = e.departmentId
WHERE e.salary = (
    SELECT MAX(salary) FROM Employee e2 WHERE e2.departmentId = e.departmentId
);
```

**Alternative — tuple `IN`:**

```sql
SELECT d.name AS Department, e.name AS Employee, e.salary AS Salary
FROM Employee e
JOIN Department d ON d.id = e.departmentId
WHERE (e.departmentId, e.salary) IN (
    SELECT departmentId, MAX(salary) FROM Employee GROUP BY departmentId
);
```

## Interview Syntax to Remember

```sql
-- Choosing a ranking function - the decision table:
--   ROW_NUMBER  -> exactly one row per group, ties broken arbitrarily
--   RANK        -> keeps ties, leaves gaps      (1,1,3)
--   DENSE_RANK  -> keeps ties, no gaps          (1,1,2)
-- "Highest salary, including ties" -> RANK or DENSE_RANK, never ROW_NUMBER.

-- Column aliases with capitals must match the expected output exactly.
-- Quote them if they contain spaces or reserved words:
SELECT d.name AS Department        -- fine
SELECT d.name AS "Dept Name"       -- needed for a space

-- A correlated subquery re-runs per outer row. Readable, but the window
-- version is one pass - a good performance point to raise unprompted.
```

## Common Mistakes

- Using `ROW_NUMBER() = 1` and returning only Jim, silently dropping Max.
- Grouping by department and selecting `name` alongside `MAX(salary)` — the name is not functionally dependent on the group, so you get an arbitrary employee (or an error under `ONLY_FULL_GROUP_BY`).
- Forgetting the `Department`/`Employee`/`Salary` capitalised aliases.
