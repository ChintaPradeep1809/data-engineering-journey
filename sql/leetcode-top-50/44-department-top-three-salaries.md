# 44. Department Top Three Salaries

| | |
|---|---|
| **LeetCode** | [#185](https://leetcode.com/problems/department-top-three-salaries/) |
| **Difficulty** | Hard |
| **Concept** | Top-N per group — `DENSE_RANK` specifically |

---

## Problem

A company executive is a person with a salary among the **top three unique salaries** in their department. Report those employees with their department name.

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
| 1 | Joe | 85000 | 1 |
| 2 | Henry | 80000 | 2 |
| 3 | Sam | 60000 | 2 |
| 4 | Max | 90000 | 1 |
| 5 | Janet | 69000 | 1 |
| 6 | Randy | 85000 | 1 |
| 7 | Will | 70000 | 1 |

**Input — Department:** 1 = IT, 2 = Sales

**Output**

| Department | Employee | Salary |
|---|---|---|
| IT | Max | 90000 |
| IT | Joe | 85000 |
| IT | Randy | 85000 |
| IT | Will | 70000 |
| Sales | Henry | 80000 |
| Sales | Sam | 60000 |

**Explanation:** IT's top three **distinct** salaries are 90000, 85000 and 70000. Joe and Randy tie at 85000 so both appear — and Will at 70000 still makes the cut, because 85000 occupies only one of the three slots.

## Approach

The phrase **"top three unique salaries"** is the entire problem. It rules out both other ranking functions:

- `ROW_NUMBER()` would number Joe 2 and Randy 3, pushing Will out.
- `RANK()` would give 1, 2, 2, **4** — Will's 70000 becomes rank 4 and is wrongly excluded.
- `DENSE_RANK()` gives 1, 2, 2, **3** — correct.

This problem is the canonical reason to know the three apart.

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
WHERE e.rnk <= 3;
```

**Alternative — correlated count, the pre-window formulation. Worth knowing because interviewers sometimes ban window functions:**

```sql
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM Employee e
JOIN Department d ON d.id = e.departmentId
WHERE (
    SELECT COUNT(DISTINCT e2.salary)
    FROM Employee e2
    WHERE e2.departmentId = e.departmentId
      AND e2.salary > e.salary
) < 3;
```

Read it as: *fewer than three distinct salaries in this department beat mine.*

## Interview Syntax to Remember

```sql
-- Ranking functions side by side on salaries 90, 85, 85, 70:
-- ROW_NUMBER  -> 1, 2, 3, 4     (arbitrary tie order)
-- RANK        -> 1, 2, 2, 4     (gap after the tie)
-- DENSE_RANK  -> 1, 2, 2, 3     (no gap)
--
-- "Top N unique/distinct values"  -> DENSE_RANK
-- "Top N rows"                    -> ROW_NUMBER
-- "Top N including all ties"      -> RANK

-- Full window syntax:
FUNC() OVER (
    PARTITION BY col      -- optional; omit for one global partition
    ORDER BY col DESC     -- required for ranking functions
    ROWS/RANGE ...        -- frame; not applicable to ranking functions
)

-- Ranking functions ignore any frame clause - the frame only affects
-- aggregate windows like SUM/AVG OVER.
```

## Common Mistakes

- Reaching for `RANK()` because it "keeps ties" and then losing Will at 70000. The gap is what kills you.
- Using `LIMIT 3` per department — SQL has no per-group `LIMIT`; that is precisely what window functions replace.
- Filtering `rnk <= 3` inside the subquery, which is not allowed since window functions are computed after `WHERE`.
