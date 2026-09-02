# 13. Managers with at Least 5 Direct Reports

| | |
|---|---|
| **LeetCode** | [#570](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/) |
| **Difficulty** | Medium |
| **Concept** | Self join + `GROUP BY` / `HAVING` |

---

## Problem

Find managers with **at least five direct reports**. Return their names.

## Schema

**Employee**

| Column | Type |
|---|---|
| id | int (PK) |
| name | varchar |
| department | varchar |
| managerId | int (nullable, references Employee.id) |

## Example

**Input — Employee**

| id | name | department | managerId |
|---|---|---|---|
| 101 | John | A | null |
| 102 | Dan | A | 101 |
| 103 | James | A | 101 |
| 104 | Amy | A | 101 |
| 105 | Anne | A | 101 |
| 106 | Ron | B | 101 |

**Output**

| name |
|---|
| John |

**Explanation:** John (101) is the manager of 5 employees, so he qualifies.

## Approach

`Employee` is a self-referencing hierarchy table. Group the rows by `managerId`, keep groups of size ≥ 5 with `HAVING`, then self join back to `Employee` to convert the id into a name.

## Solution

```sql
SELECT e.name
FROM Employee e
JOIN Employee r
  ON r.managerId = e.id
GROUP BY e.id, e.name
HAVING COUNT(*) >= 5;
```

**Alternative — subquery form; some interviewers prefer it for readability:**

```sql
SELECT name
FROM Employee
WHERE id IN (
    SELECT managerId
    FROM Employee
    GROUP BY managerId
    HAVING COUNT(*) >= 5
);
```

## Interview Syntax to Remember

```sql
-- WHERE vs HAVING - the most-asked distinction in SQL interviews:
WHERE   -- filters ROWS,   runs BEFORE grouping, cannot see aggregates
HAVING  -- filters GROUPS, runs AFTER  grouping, is built for aggregates

SELECT dept, COUNT(*)
FROM emp
WHERE active = 1          -- drop rows first (cheaper)
GROUP BY dept
HAVING COUNT(*) >= 5;     -- then drop whole groups

-- Self join to resolve a hierarchy: alias the same table twice,
-- one alias playing "manager", the other "report".
FROM Employee e JOIN Employee r ON r.managerId = e.id

-- GROUP BY the primary key (e.id) rather than the name - two managers
-- can share a name, and grouping by name would merge them.
```

## Common Mistakes

- Trying `WHERE COUNT(*) >= 5`, which is a syntax error — aggregates are not available to `WHERE`.
- Grouping by `name` instead of `id`, merging distinct managers who happen to share a name.
- Forgetting the join back and returning `managerId` when the question asks for `name`.
