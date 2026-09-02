# 54. Nth Highest Salary

| | |
|---|---|
| **LeetCode** | [#177](https://leetcode.com/problems/nth-highest-salary/) |
| **Difficulty** | Medium |
| **Concept** | Parameterised Nth value inside a stored function |

---

## Problem

Write a **function** that returns the *n*th highest distinct salary. If there are fewer than *n* distinct salaries, return `null`.

This one is unusual: LeetCode asks for a `CREATE FUNCTION` body, not a bare query.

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

**n = 2 → Output**

| getNthHighestSalary(2) |
|---|
| 200 |

**n = 8 → Output**

| getNthHighestSalary(8) |
|---|
| null |

## Approach

`LIMIT 1 OFFSET N-1` gives the *n*th distinct salary. The catch is that `LIMIT` will not accept an expression in MySQL, so `N - 1` must be computed into a variable **before** the query.

Wrapping the whole thing in `MAX()` or a scalar subquery guarantees a single `null` row rather than an empty result when *n* exceeds the number of distinct salaries (the same lesson as Q48).

## Solution

```sql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    DECLARE M INT;
    SET M = N - 1;              -- LIMIT/OFFSET cannot take an expression
    RETURN (
        SELECT DISTINCT salary
        FROM Employee
        ORDER BY salary DESC
        LIMIT 1 OFFSET M
    );
END
```

**Alternative — `DENSE_RANK`, which needs no variable and is the version to give if asked for a plain query:**

```sql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    RETURN (
        SELECT MAX(salary) FROM (
            SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
            FROM Employee
        ) t
        WHERE rnk = N
    );
END
```

**As a standalone query (n = 3):**

```sql
SELECT MAX(salary) AS NthHighestSalary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) t
WHERE rnk = 3;
```

## Interview Syntax to Remember

```sql
-- MySQL stored function skeleton:
CREATE FUNCTION fname(arg INT) RETURNS INT
BEGIN
    DECLARE v INT;      -- all DECLAREs must come FIRST in the block
    SET v = arg - 1;
    RETURN (SELECT ...);
END

-- LIMIT/OFFSET accept only literals or variables in MySQL - never an
-- expression. `LIMIT 1 OFFSET N-1` is a syntax error; assign it first.

-- Nth highest, the three ways:
LIMIT 1 OFFSET N-1                        -- needs DISTINCT for distinct values
DENSE_RANK() OVER (ORDER BY x DESC) = N   -- distinct ranks, ties share
ROW_NUMBER() OVER (ORDER BY x DESC) = N   -- Nth ROW, not Nth distinct value

-- DENSE_RANK is right here: with salaries 300,300,200 the 2nd HIGHEST
-- DISTINCT salary is 200. ROW_NUMBER would answer 300.

-- Returning NULL rather than an empty set when N is out of range:
SELECT MAX(x) FROM (...) WHERE rnk = N    -- aggregate always yields one row
```

## Common Mistakes

- Writing `LIMIT 1 OFFSET N-1` directly and hitting a syntax error.
- Dropping `DISTINCT` (or using `ROW_NUMBER`) so duplicate salaries consume rank positions.
- Returning an empty result instead of `null` for an out-of-range *n*.
