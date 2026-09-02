# 75. Find Cumulative Salary of an Employee

| | |
|---|---|
| **LeetCode** | [#579](https://leetcode.com/problems/find-cumulative-salary-of-an-employee/) |
| **Difficulty** | Hard |
| **Concept** | `RANGE` frame (value-based, not row-based) |

---

## Problem

Report a cumulative salary summary for each employee:

- For each month, sum the salary of that month **plus the previous two months**
- **Missing months count as 0** — they do not shift the window
- **Exclude the most recent month** each employee worked
- Order by `id` ascending, then `month` descending

## Schema

**Employee**

| Column | Type |
|---|---|
| id | int |
| month | int |
| salary | int |

> `(id, month)` is the primary key.

## Example

**Input — Employee**

| id | month | salary |
|---|---|---|
| 1 | 1 | 20 |
| 1 | 2 | 30 |
| 1 | 3 | 40 |
| 1 | 4 | 60 |
| 1 | 7 | 90 |
| 1 | 8 | 90 |
| 2 | 1 | 20 |
| 2 | 2 | 30 |
| 3 | 2 | 40 |
| 3 | 3 | 60 |
| 3 | 4 | 70 |

**Output**

| id | month | Salary |
|---|---|---|
| 1 | 7 | 90 |
| 1 | 4 | 130 |
| 1 | 3 | 90 |
| 1 | 2 | 50 |
| 1 | 1 | 20 |
| 2 | 1 | 20 |
| 3 | 3 | 100 |
| 3 | 2 | 40 |

**Explanation:** employee 1's month 8 is dropped (most recent). Month 7 sums months 5, 6, 7 — but 5 and 6 do not exist, so the answer is just **90**, not `40+60+90`. Month 4 gives `30+40+60 = 130`.

## Approach

This problem is the single best illustration of **`ROWS` vs `RANGE`** in the whole set.

The rule "missing months count as 0" means the window is defined by the **month value**, not by row position. Employee 1 has no rows for months 5 and 6, so:

- `ROWS BETWEEN 2 PRECEDING` → takes the previous two *rows*: months 3 and 4. Sum = 190. ❌
- `RANGE BETWEEN 2 PRECEDING` → takes rows whose *month value* is within 2: months 5, 6, 7, of which only 7 exists. Sum = 90. ✅

`RANGE` handles the gaps automatically. No date spine required.

## Solution

```sql
SELECT id, month, Salary
FROM (
    SELECT id, month,
           SUM(salary) OVER (
               PARTITION BY id
               ORDER BY month
               RANGE BETWEEN 2 PRECEDING AND CURRENT ROW
           ) AS Salary,
           MAX(month) OVER (PARTITION BY id) AS last_month
    FROM Employee
) t
WHERE month <> last_month
ORDER BY id, month DESC;
```

## Interview Syntax to Remember

```sql
-- ROWS vs RANGE - the distinction this problem is built around:
ROWS  BETWEEN 2 PRECEDING AND CURRENT ROW   -- 2 physical ROWS back
RANGE BETWEEN 2 PRECEDING AND CURRENT ROW   -- ORDER BY value within 2

-- With months 1,2,3,4,7 for one employee, evaluated at month 7:
--   ROWS  -> months 3, 4, 7    (the 3 preceding rows)      = 190
--   RANGE -> months 5, 6, 7    (values 5..7, only 7 exists) = 90
-- Gaps in the sequence are exactly where they diverge.

-- RANGE with a numeric offset needs a NUMERIC or DATE ORDER BY column and
-- is supported in MySQL 8+, PostgreSQL 11+, Oracle, SQL Server 2012+.
-- On dates it takes an INTERVAL:
RANGE BETWEEN INTERVAL '6' DAY PRECEDING AND CURRENT ROW

-- Rule of thumb:
--   "last N rows / last N records"    -> ROWS
--   "last N days / months, gaps as 0" -> RANGE
-- Q40 pre-aggregated to one row per day and used ROWS; RANGE is the
-- alternative there. Here RANGE is the only clean option.

-- MAX(month) OVER (PARTITION BY id) attaches the group maximum to every
-- row, so "exclude the latest month" needs no self join or subquery.

-- Window functions cannot go in WHERE, so both the SUM and the MAX are
-- computed in a subquery and filtered outside.
```

## Common Mistakes

- Using `ROWS` and summing the wrong months across gaps — the intended trap.
- Filtering the most recent month **before** the window runs, which changes what the remaining months accumulate.
- Forgetting `PARTITION BY id` and accumulating across employees.
- Missing the `ORDER BY id, month DESC` — the descending month order is explicit in the spec.
