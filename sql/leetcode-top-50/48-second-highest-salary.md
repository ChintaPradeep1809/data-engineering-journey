# 48. Second Highest Salary

| | |
|---|---|
| **LeetCode** | [#176](https://leetcode.com/problems/second-highest-salary/) |
| **Difficulty** | Medium |
| **Concept** | Nth-highest value, returning `null` when absent |

---

## Problem

Find the **second highest distinct salary**. If there is no second highest salary, return `null`.

## Schema

**Employee**

| Column | Type |
|---|---|
| id | int (PK) |
| salary | int |

## Example

**Input — Employee**

| id | salary |
|---|---|
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |

**Output**

| SecondHighestSalary |
|---|
| 200 |

**Second case** — input `[(1, 100)]`:

| SecondHighestSalary |
|---|
| null |

## Approach

The `null` requirement is what makes this Medium rather than Easy. As in Q28, an aggregate without `GROUP BY` always returns exactly one row, so wrapping the result in `MAX` gives `null` for free. A bare `LIMIT 1 OFFSET 1` returns **zero rows** instead, which fails the second test case.

## Solution

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

**Alternative — `LIMIT`/`OFFSET` wrapped in a subquery to force the null row:**

```sql
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

**Alternative — `DENSE_RANK`, and the version that generalises to Nth:**

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) t
WHERE rnk = 2;
```

## Interview Syntax to Remember

```sql
-- LIMIT / OFFSET by dialect:
LIMIT 1 OFFSET 1                          -- MySQL, PostgreSQL, SQLite
LIMIT 1, 1                                -- MySQL shorthand: OFFSET, COUNT (reversed!)
OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY      -- SQL Server 2012+, ANSI standard
WHERE rownum <= n                         -- Oracle 11g and earlier

-- Getting NULL instead of "no rows" - the two reliable tricks:
SELECT MAX(x) FROM ... WHERE ...          -- aggregate always returns 1 row
SELECT (SELECT x FROM ... LIMIT 1) AS c   -- scalar subquery yields NULL if empty

-- DISTINCT matters. With salaries [300, 300, 200], the second highest
-- DISTINCT salary is 200, not 300. MAX(salary) WHERE salary < MAX handles
-- this naturally; a raw ORDER BY ... OFFSET 1 without DISTINCT does not.

-- Nth highest generalisation - the follow-up question is almost certain:
--   OFFSET N-1        with LIMIT 1
--   DENSE_RANK() = N  in a subquery
```

## Common Mistakes

- Using `LIMIT 1 OFFSET 1` unwrapped, which returns an empty result rather than `null` for a single-employee table.
- Forgetting `DISTINCT` when duplicate salaries exist.
- Returning the wrong column name — the judge expects `SecondHighestSalary`.
