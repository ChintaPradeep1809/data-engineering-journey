# 68. Employees Earning More Than Their Managers

| | |
|---|---|
| **LeetCode** | [#181](https://leetcode.com/problems/employees-earning-more-than-their-managers/) |
| **Difficulty** | Easy |
| **Concept** | Self join comparing a row to its parent |

---

## Problem

Find the employees who earn **more than their managers**.

## Schema

**Employee**

| Column | Type | Notes |
|---|---|---|
| id | int (PK) | |
| name | varchar | |
| salary | int | |
| managerId | int | nullable, references Employee.id |

## Example

**Input — Employee**

| id | name | salary | managerId |
|---|---|---|---|
| 1 | Joe | 70000 | 3 |
| 2 | Henry | 80000 | 4 |
| 3 | Sam | 60000 | null |
| 4 | Max | 90000 | null |

**Output**

| Employee |
|---|
| Joe |

**Explanation:** Joe earns 70000, his manager Sam earns 60000 → Joe qualifies. Henry earns 80000 but his manager Max earns 90000 → no.

## Approach

The simplest self join in the set, and a good one to be fluent in because it is such a common warm-up. Join the table to itself, matching each employee row to its manager row, then compare the salaries.

`INNER JOIN` is correct: employees with no manager (Sam, Max) cannot satisfy the condition and must not appear. The `NULL` managerId never matches, so they are excluded automatically.

## Solution

```sql
SELECT e.name AS Employee
FROM Employee e
JOIN Employee m ON e.managerId = m.id
WHERE e.salary > m.salary;
```

**Alternative — correlated subquery:**

```sql
SELECT name AS Employee
FROM Employee e
WHERE salary > (SELECT m.salary FROM Employee m WHERE m.id = e.managerId);
```

## Interview Syntax to Remember

```sql
-- Self join: one physical table, two logical roles, distinguished by alias.
FROM Employee e JOIN Employee m ON e.managerId = m.id
-- Name the aliases for their ROLE (e = employee, m = manager).
-- e1/e2 makes hierarchy queries much harder to read and review.

-- The join condition points CHILD -> PARENT:
ON e.managerId = m.id          -- correct
ON e.id = m.managerId          -- backwards: compares each manager to THEIR
                               -- manager, a completely different question

-- NULL managerId never matches in an INNER JOIN, so managerless employees
-- drop out for free. No explicit IS NOT NULL needed here - but say so
-- rather than leaving the interviewer to wonder if you noticed.

-- Contrast the two shapes:
--   Q68: compare a row to its PARENT      (self join, one level)
--   Q13: count a manager's CHILDREN       (self join + GROUP BY)
--   Q80: walk the WHOLE hierarchy         (RECURSIVE CTE)

-- The correlated-subquery form re-runs once per outer row. On a large
-- table the join is usually faster; worth mentioning unprompted.
```

## Common Mistakes

- Reversing the join condition and comparing managers to their own managers.
- Using `LEFT JOIN`, which adds nothing here (a `NULL` manager salary makes the comparison `UNKNOWN`) but signals fuzzy thinking about which rows should survive.
- Returning `e.name` without the `Employee` alias the judge expects.
