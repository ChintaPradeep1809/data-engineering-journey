# 30. The Number of Employees Which Report to Each Employee

| | |
|---|---|
| **LeetCode** | [#1731](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/) |
| **Difficulty** | Easy |
| **Concept** | Self join + aggregation + rounding |

---

## Problem

For each employee who has **at least one** other employee reporting to them, report their id, name, the number of reports, and the **average age of the reports rounded to the nearest integer**. Order by `employee_id`.

## Schema

**Employees**

| Column | Type |
|---|---|
| employee_id | int (PK) |
| name | varchar |
| reports_to | int (nullable) |
| age | int |

## Example

**Input — Employees**

| employee_id | name | reports_to | age |
|---|---|---|---|
| 9 | Hercy | null | 43 |
| 6 | Alice | 9 | 41 |
| 4 | Bob | 9 | 36 |
| 2 | Winston | null | 37 |

**Output**

| employee_id | name | reports_count | average_age |
|---|---|---|---|
| 9 | Hercy | 2 | 39 |

**Explanation:** Hercy has two reports, aged 41 and 36. Their average is 38.5, which rounds to **39**.

## Approach

Self join manager to report, group by manager, count and average. The rounding is where this problem earns its place: 38.5 must become 39, and some engines round half-to-even (giving 38) unless you are explicit.

## Solution

```sql
SELECT m.employee_id,
       m.name,
       COUNT(*) AS reports_count,
       ROUND(AVG(r.age * 1.0)) AS average_age
FROM Employees m
JOIN Employees r
  ON r.reports_to = m.employee_id
GROUP BY m.employee_id, m.name
ORDER BY m.employee_id;
```

## Interview Syntax to Remember

```sql
-- Rounding half-values is engine-specific and genuinely bites:
--   MySQL ROUND()      -> half away from zero on DECIMAL, but
--                         BANKER'S rounding on FLOAT/DOUBLE
--   PostgreSQL ROUND() -> half away from zero on numeric,
--                         half-to-even on double precision
--   SQL Server ROUND() -> half away from zero
-- Multiplying by 1.0 (or casting to DECIMAL) forces exact arithmetic,
-- which is why `AVG(age * 1.0)` is safer than `AVG(age)` here.

ROUND(x)         -- 0 decimals
ROUND(x, 0)      -- same
CAST(x AS DECIMAL(10,2))

-- Self join naming convention: give the aliases MEANING (m = manager,
-- r = report). `e1`/`e2` makes hierarchy queries hard to review.
```

## Common Mistakes

- Returning employees with zero reports. `INNER JOIN` correctly excludes them — a `LEFT JOIN` here would be wrong.
- Getting 38 instead of 39 because integer or float arithmetic triggered banker's rounding.
- Using `FLOOR(AVG(age))` or `TRUNCATE`, which chop rather than round.
