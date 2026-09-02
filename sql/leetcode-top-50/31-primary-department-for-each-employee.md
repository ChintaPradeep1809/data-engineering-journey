# 31. Primary Department for Each Employee

| | |
|---|---|
| **LeetCode** | [#1789](https://leetcode.com/problems/primary-department-for-each-employee/) |
| **Difficulty** | Easy |
| **Concept** | `UNION` of two cases / `GROUP BY` with a conditional pick |

---

## Problem

Employees can belong to multiple departments. When they do, exactly one row is flagged `primary_flag = 'Y'`. When an employee belongs to **only one** department, the flag is `'N'` but that department is still their primary one. Report each employee's primary department.

## Schema

**Employee**

| Column | Type | Notes |
|---|---|---|
| employee_id | int | |
| department_id | int | |
| primary_flag | enum | `'Y'` or `'N'` |

> `(employee_id, department_id)` is the primary key.

## Example

**Input — Employee**

| employee_id | department_id | primary_flag |
|---|---|---|
| 1 | 1 | N |
| 2 | 1 | Y |
| 2 | 2 | N |
| 3 | 3 | N |
| 4 | 2 | N |
| 4 | 3 | Y |
| 4 | 4 | N |

**Output**

| employee_id | department_id |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 3 |
| 4 | 3 |

**Explanation:** employees 1 and 3 have exactly one department each, so it is primary despite the `'N'`. Employees 2 and 4 take their flagged row.

## Approach

Two disjoint cases that together cover everyone: employees with a `'Y'` row, and employees with exactly one row. `UNION ALL` is safe because no employee can fall into both — an employee with a `'Y'` flag has more than one department by construction.

## Solution

```sql
SELECT employee_id, department_id
FROM Employee
WHERE primary_flag = 'Y'

UNION ALL

SELECT employee_id, department_id
FROM Employee
GROUP BY employee_id
HAVING COUNT(*) = 1;
```

**Alternative — one pass with a window function, no `UNION`:**

```sql
SELECT employee_id, department_id
FROM (
    SELECT employee_id,
           department_id,
           primary_flag,
           COUNT(*) OVER (PARTITION BY employee_id) AS dept_count
    FROM Employee
) t
WHERE primary_flag = 'Y'
   OR dept_count = 1;
```

## Interview Syntax to Remember

```sql
-- Set operators, all requiring the same column count and compatible types:
UNION       -- combine + deduplicate (implicit DISTINCT, costs a sort)
UNION ALL   -- combine, keep duplicates - faster, use when branches are disjoint
INTERSECT   -- rows in both
EXCEPT      -- rows in the first not the second (MINUS in Oracle)

-- ORDER BY attaches to the WHOLE set operation and goes last, once:
SELECT a FROM t1 UNION ALL SELECT a FROM t2 ORDER BY a;

-- An aggregate window function partitions WITHOUT collapsing rows -
-- this is the key difference from GROUP BY:
COUNT(*) OVER (PARTITION BY employee_id)   -- group size, attached to every row
```

## Common Mistakes

- Selecting `department_id` alongside `GROUP BY employee_id` in a strict engine. It happens to be safe here because the group has exactly one row, but `ONLY_FULL_GROUP_BY` will still reject it — use `MIN(department_id)` or the window version if portability matters.
- Assuming a single-department employee always carries `'Y'`. The problem states the opposite, and that is the entire difficulty.
