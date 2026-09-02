# 18. Percentage of Users Attended a Contest

| | |
|---|---|
| **LeetCode** | [#1633](https://leetcode.com/problems/percentage-of-users-attended-a-contest/) |
| **Difficulty** | Easy |
| **Concept** | Scalar subquery as a denominator + multi-key `ORDER BY` |

---

## Problem

Find the percentage of users registered in each contest, rounded to 2 decimals. Order by percentage descending; break ties by `contest_id` ascending.

## Schema

**Users**

| Column | Type |
|---|---|
| user_id | int (PK) |
| user_name | varchar |

**Register**

| Column | Type |
|---|---|
| contest_id | int |
| user_id | int |

> `(contest_id, user_id)` is the primary key.

## Example

**Input — Users**

| user_id | user_name |
|---|---|
| 6 | Alice |
| 2 | Bob |
| 7 | Alex |

**Input — Register**

| contest_id | user_id |
|---|---|
| 215 | 6 |
| 209 | 2 |
| 208 | 2 |
| 210 | 6 |
| 208 | 6 |
| 209 | 7 |
| 209 | 6 |
| 215 | 7 |
| 208 | 7 |
| 210 | 2 |
| 207 | 2 |
| 210 | 7 |

**Output**

| contest_id | percentage |
|---|---|
| 208 | 100.00 |
| 209 | 100.00 |
| 210 | 100.00 |
| 215 | 66.67 |
| 207 | 33.33 |

**Explanation:** there are 3 users in total. Contests 208/209/210 have all 3 → 100%. Contest 215 has 2 → 66.67%.

## Approach

The denominator is a **constant across all groups** — the total user count. Compute it with a scalar subquery. Because it does not depend on the outer row, the engine evaluates it once.

## Solution

```sql
SELECT contest_id,
       ROUND(COUNT(user_id) * 100.0 / (SELECT COUNT(*) FROM Users), 2) AS percentage
FROM Register
GROUP BY contest_id
ORDER BY percentage DESC, contest_id ASC;
```

## Interview Syntax to Remember

```sql
-- Scalar subquery: returns exactly one row and one column, so it can be
-- used anywhere a single value is legal - SELECT list, WHERE, ON.
(SELECT COUNT(*) FROM Users)

-- Uncorrelated (as here) -> evaluated once.
-- Correlated (references the outer query) -> re-evaluated per outer row, slower.

-- Force decimal division. Integer / integer truncates in PostgreSQL,
-- SQL Server and Oracle (2/3 = 0):
COUNT(*) * 100.0 / total          -- multiply by a decimal literal
CAST(COUNT(*) AS DECIMAL) / total -- or cast explicitly

-- ORDER BY with mixed directions and an alias:
ORDER BY percentage DESC, contest_id ASC
```

## Common Mistakes

- Writing `COUNT(user_id) / (SELECT COUNT(*) FROM Users) * 100` in an engine with integer division — the division floors to 0 before the multiply.
- Forgetting the tie-break, so contests 208, 209 and 210 come back in arbitrary order.
- Joining `Users` to `Register` to get the total. That inflates the per-group count; the total belongs in a scalar subquery, not a join.
