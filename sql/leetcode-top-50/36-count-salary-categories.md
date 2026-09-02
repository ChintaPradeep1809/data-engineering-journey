# 36. Count Salary Categories

| | |
|---|---|
| **LeetCode** | [#1907](https://leetcode.com/problems/count-salary-categories/) |
| **Difficulty** | Medium |
| **Concept** | Bucketing with `CASE` + forcing zero-count categories |

---

## Problem

Count the accounts in each salary category:

- **Low Salary** — income < 20000
- **Average Salary** — income between 20000 and 50000 inclusive
- **High Salary** — income > 50000

**Every category must appear, even with a count of 0.**

## Schema

**Accounts**

| Column | Type |
|---|---|
| account_id | int (PK) |
| income | int |

## Example

**Input — Accounts**

| account_id | income |
|---|---|
| 3 | 108939 |
| 2 | 12747 |
| 8 | 87709 |
| 6 | 91796 |

**Output**

| category | accounts_count |
|---|---|
| Low Salary | 1 |
| Average Salary | 0 |
| High Salary | 3 |

**Explanation:** no account falls in the average band, but the row must still appear with 0.

## Approach

A plain `GROUP BY` over a `CASE` expression will **not** work — a category with no rows produces no group, and "Average Salary" would silently vanish. The categories must come from somewhere other than the data.

The standard fix is `UNION ALL` of three scalar counts: each branch always returns exactly one row, because an aggregate without `GROUP BY` returns one row even over an empty set (see Q28).

## Solution

```sql
SELECT 'Low Salary' AS category,
       COUNT(*) AS accounts_count
FROM Accounts WHERE income < 20000

UNION ALL

SELECT 'Average Salary',
       COUNT(*)
FROM Accounts WHERE income BETWEEN 20000 AND 50000

UNION ALL

SELECT 'High Salary',
       COUNT(*)
FROM Accounts WHERE income > 50000;
```

**Alternative — one pass, using a category list as the spine:**

```sql
SELECT c.category,
       COUNT(a.account_id) AS accounts_count
FROM (
    SELECT 'Low Salary' AS category
    UNION ALL SELECT 'Average Salary'
    UNION ALL SELECT 'High Salary'
) c
LEFT JOIN Accounts a
  ON c.category = CASE
         WHEN a.income < 20000 THEN 'Low Salary'
         WHEN a.income <= 50000 THEN 'Average Salary'
         ELSE 'High Salary'
     END
GROUP BY c.category;
```

## Interview Syntax to Remember

```sql
-- GROUP BY can only produce groups that EXIST in the data.
-- To guarantee every bucket appears you need one of:
--   1. UNION ALL of per-bucket scalar aggregates (simplest here)
--   2. A dimension/spine table LEFT JOINed to the facts (Q12's pattern)
--   3. Conditional aggregation into COLUMNS instead of rows:
SELECT SUM(CASE WHEN income <  20000 THEN 1 ELSE 0 END) AS low,
       SUM(CASE WHEN income <= 50000 THEN 1 ELSE 0 END) AS avg_,
       SUM(CASE WHEN income >  50000 THEN 1 ELSE 0 END) AS high
FROM Accounts;
-- (option 3 gives one row with three columns, not three rows -
--  the wrong SHAPE for this problem, but the right tool when the
--  categories belong side by side.)

-- CASE branches are evaluated top to bottom and stop at the first match,
-- so `WHEN income <= 50000` after `WHEN income < 20000` implicitly means
-- "between 20000 and 50000" - no need to restate the lower bound.

-- A SELECT with no FROM (or FROM DUAL in Oracle/MySQL) makes a literal row -
-- the quick way to build a small spine inline.
```

## Common Mistakes

- Using `GROUP BY CASE ...`, which drops empty categories — the exact thing the problem tests.
- Writing overlapping `CASE` conditions and double-counting; remember branches short-circuit.
- Getting the boundaries wrong: 20000 and 50000 are both **inclusive** in the average band.
