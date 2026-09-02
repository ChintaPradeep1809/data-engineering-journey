# 37. Employees Whose Manager Left the Company

| | |
|---|---|
| **LeetCode** | [#1978](https://leetcode.com/problems/employees-whose-manager-left-the-company/) |
| **Difficulty** | Easy |
| **Concept** | Self anti-join + `NULL` distinction |

---

## Problem

Find the ids of employees whose **salary is strictly less than 30000** and whose **manager has left the company**. When a manager leaves, their row is deleted but the `manager_id` on their reports remains. Order by `employee_id`.

## Schema

**Employees**

| Column | Type |
|---|---|
| employee_id | int (PK) |
| name | varchar |
| manager_id | int (nullable) |
| salary | int |

## Example

**Input — Employees**

| employee_id | name | manager_id | salary |
|---|---|---|---|
| 3 | Mila | 9 | 60301 |
| 12 | Antonella | null | 31000 |
| 13 | Emery | null | 67084 |
| 1 | Kalel | 11 | 21241 |
| 9 | Mikaela | null | 50937 |
| 11 | Joziah | 6 | 28485 |

**Output**

| employee_id |
|---|
| 11 |

**Explanation:** Joziah earns 28485 (< 30000) and reports to manager 6, who no longer exists in the table. Kalel also earns under 30000, but manager 11 (Joziah) is still present.

## Approach

Two conditions and one trap. The trap is `manager_id IS NULL`: employees 12, 13 and 9 have no manager at all, which is **not** the same as having a manager who left. They must be excluded.

So the filter is: salary < 30000 **AND** manager_id is not null **AND** no employee row exists with that id.

## Solution

```sql
SELECT employee_id
FROM Employees e
WHERE e.salary < 30000
  AND e.manager_id IS NOT NULL
  AND NOT EXISTS (
      SELECT 1 FROM Employees m WHERE m.employee_id = e.manager_id
  )
ORDER BY employee_id;
```

**Alternative — `LEFT JOIN` anti-join form:**

```sql
SELECT e.employee_id
FROM Employees e
LEFT JOIN Employees m
       ON e.manager_id = m.employee_id
WHERE e.salary < 30000
  AND e.manager_id IS NOT NULL
  AND m.employee_id IS NULL
ORDER BY e.employee_id;
```

## Interview Syntax to Remember

```sql
-- Two different NULLs, and this problem hinges on telling them apart:
--   e.manager_id IS NULL  -> the employee never had a manager
--   m.employee_id IS NULL -> the LEFT JOIN found no matching manager row
-- Only the second means "the manager left".

-- Why NOT IN is dangerous here:
WHERE manager_id NOT IN (SELECT employee_id FROM Employees)
-- employee_id is NOT NULL so this happens to work, but if the subquery
-- column were nullable, a single NULL makes every comparison UNKNOWN
-- and the query returns ZERO rows. NOT EXISTS never has this problem.

-- Self anti-join: the same table as both parent and child.
```

## Common Mistakes

- Omitting `manager_id IS NOT NULL`, which wrongly includes managerless employees — though here they all earn over 30000, so the bug hides on this dataset and would surface on real data.
- Using `NOT IN` reflexively instead of `NOT EXISTS`.
