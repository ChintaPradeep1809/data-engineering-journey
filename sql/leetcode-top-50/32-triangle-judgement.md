# 32. Triangle Judgement

| | |
|---|---|
| **LeetCode** | [#610](https://leetcode.com/problems/triangle-judgement/) |
| **Difficulty** | Easy |
| **Concept** | `CASE WHEN` in the `SELECT` list |

---

## Problem

For every three line segments, report whether they can form a triangle.

## Schema

**Triangle**

| Column | Type |
|---|---|
| x | int |
| y | int |
| z | int |

> `(x, y, z)` is the primary key.

## Example

**Input — Triangle**

| x | y | z |
|---|---|---|
| 13 | 15 | 30 |
| 10 | 20 | 15 |

**Output**

| x | y | z | triangle |
|---|---|---|---|
| 13 | 15 | 30 | No |
| 10 | 20 | 15 | Yes |

**Explanation:** 13 + 15 = 28 < 30, so the first cannot close. The second satisfies the inequality on all three pairs.

## Approach

Apply the triangle inequality: the sum of any two sides must be **strictly greater** than the third. All three pairings must hold — checking only one is a common shortcut that fails.

The output is a derived label rather than a filter, so this belongs in `SELECT` as a `CASE` expression.

## Solution

```sql
SELECT x, y, z,
       CASE WHEN x + y > z
             AND x + z > y
             AND y + z > x
            THEN 'Yes'
            ELSE 'No'
       END AS triangle
FROM Triangle;
```

## Interview Syntax to Remember

```sql
-- CASE is an EXPRESSION, not a statement: it can go in SELECT, WHERE,
-- ORDER BY, GROUP BY, HAVING, and inside aggregates.

-- Searched CASE (any boolean condition):
CASE WHEN cond1 THEN r1
     WHEN cond2 THEN r2
     ELSE r3
END

-- Simple CASE (equality against one expression only):
CASE col WHEN 'a' THEN 1 WHEN 'b' THEN 2 ELSE 0 END

-- Evaluation stops at the FIRST matching WHEN, so order your branches
-- from most specific to most general.
-- Without ELSE, non-matching rows yield NULL - almost never what you want.

-- Shorthands worth knowing:
IF(cond, a, b)          -- MySQL only
IIF(cond, a, b)         -- SQL Server
NULLIF(a, b)            -- NULL when a = b, else a
COALESCE(a, b)          -- first non-NULL
```

## Common Mistakes

- Checking only `x + y > z` and missing the other two orderings.
- Using `>=` instead of `>`. Sides of 1, 2, 3 are collinear, not a triangle.
- Omitting `ELSE 'No'` and emitting `NULL` for failing rows.
