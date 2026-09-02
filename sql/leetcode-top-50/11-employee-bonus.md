# 11. Employee Bonus

| | |
|---|---|
| **LeetCode** | [#577](https://leetcode.com/problems/employee-bonus/) |
| **Difficulty** | Easy |
| **Concept** | `LEFT JOIN` + `NULL` in a filter |

---

## Problem

Report the name and bonus of employees with a bonus **less than 1000**. Employees with no bonus record count as well.

## Schema

**Employee**

| Column | Type |
|---|---|
| empId | int (PK) |
| name | varchar |
| supervisor | int |
| salary | int |

**Bonus**

| Column | Type |
|---|---|
| empId | int (PK, FK to Employee) |
| bonus | int |

## Example

**Input — Employee**

| empId | name | supervisor | salary |
|---|---|---|---|
| 3 | Brad | null | 4000 |
| 1 | John | 3 | 1000 |
| 2 | Dan | 3 | 2000 |
| 4 | Thomas | 3 | 4000 |

**Input — Bonus**

| empId | bonus |
|---|---|
| 2 | 500 |
| 4 | 2000 |

**Output**

| name | bonus |
|---|---|
| Brad | null |
| John | null |
| Dan | 500 |

**Explanation:** Dan's 500 is under 1000. Brad and John have no bonus row at all, so they qualify with `null`. Thomas has 2000 and is excluded.

## Approach

This problem combines the two ideas from Q02 and Q06. `LEFT JOIN` keeps bonus-less employees; the `NULL`-safe filter keeps them after the join.

## Solution

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b
  ON e.empId = b.empId
WHERE b.bonus < 1000
   OR b.bonus IS NULL;
```

**Alternative — `COALESCE` makes the intent explicit:**

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b
  ON e.empId = b.empId
WHERE COALESCE(b.bonus, 0) < 1000;
```

## Interview Syntax to Remember

```sql
-- After a LEFT JOIN, every column of the right table can be NULL.
-- Any comparison on those columns needs a NULL branch, or the
-- unmatched rows you just worked to preserve get thrown away again.

WHERE b.bonus < 1000 OR b.bonus IS NULL   -- explicit
WHERE COALESCE(b.bonus, 0) < 1000         -- compact, but blocks index use on b.bonus

-- Rule of thumb: LEFT JOIN + a WHERE predicate on the right table
--                = an accidental INNER JOIN, unless you handle NULL.
```

## Common Mistakes

- Writing only `WHERE b.bonus < 1000`, which silently degrades the `LEFT JOIN` to an `INNER JOIN` and drops Brad and John.
- Substituting a value in the `SELECT` list (e.g. `COALESCE(b.bonus, 0) AS bonus`). The expected output shows `null`, not `0`.
