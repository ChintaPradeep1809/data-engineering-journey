# 20. Monthly Transactions I

| | |
|---|---|
| **LeetCode** | [#1193](https://leetcode.com/problems/monthly-transactions-i/) |
| **Difficulty** | Medium |
| **Concept** | Date truncation + conditional aggregation |

---

## Problem

For each month and country, report the number of transactions and their total amount, plus the number of **approved** transactions and their total amount.

## Schema

**Transactions**

| Column | Type | Notes |
|---|---|---|
| id | int (PK) | |
| country | varchar | |
| state | enum | `'approved'` or `'declined'` |
| amount | int | |
| trans_date | datetime | |

## Example

**Input — Transactions**

| id | country | state | amount | trans_date |
|---|---|---|---|---|
| 121 | US | approved | 1000 | 2018-12-18 |
| 122 | US | declined | 2000 | 2018-12-19 |
| 123 | US | approved | 2000 | 2019-01-01 |
| 124 | DE | approved | 2000 | 2019-01-07 |

**Output**

| month | country | trans_count | approved_count | trans_total_amount | approved_total_amount |
|---|---|---|---|---|---|
| 2018-12 | US | 2 | 1 | 3000 | 1000 |
| 2019-01 | US | 1 | 1 | 2000 | 2000 |
| 2019-01 | DE | 1 | 1 | 2000 | 2000 |

## Approach

Group by month and country, then fold four measures into that single pass using conditional aggregation. This is the canonical "pivot without a PIVOT clause" pattern and shows up constantly in reporting work.

## Solution

```sql
SELECT DATE_FORMAT(trans_date, '%Y-%m') AS month,
       country,
       COUNT(*) AS trans_count,
       COUNT(CASE WHEN state = 'approved' THEN 1 END) AS approved_count,
       SUM(amount) AS trans_total_amount,
       SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END) AS approved_total_amount
FROM Transactions
GROUP BY month, country;
```

## Interview Syntax to Remember

```sql
-- Month bucketing by dialect - know at least two:
DATE_FORMAT(d, '%Y-%m')            -- MySQL      -> '2018-12'
TO_CHAR(d, 'YYYY-MM')              -- PostgreSQL / Oracle
DATE_TRUNC('month', d)             -- PostgreSQL -> a real DATE, keeps sortability
FORMAT(d, 'yyyy-MM')               -- SQL Server
LEFT(CAST(d AS CHAR), 7)           -- portable hack, works but reads poorly

-- Prefer DATE_TRUNC when the result must still sort/compare as a date.
-- Prefer the string form when the required output literally is '2019-01'.

-- Conditional aggregation = pivoting rows into columns:
COUNT(CASE WHEN state='approved' THEN 1 END)          -- ELSE NULL implicit; not counted
SUM(CASE WHEN state='approved' THEN amount ELSE 0 END)

-- COUNT ignores NULL, so ELSE is optional for COUNT.
-- SUM needs ELSE 0 (or it returns NULL for an all-non-matching group).

-- MySQL lets GROUP BY reference a SELECT alias (`month`); PostgreSQL and
-- SQL Server do not - repeat the expression or wrap it in a subquery/CTE.
```

## Common Mistakes

- Grouping by the raw `trans_date`, which splits each month into separate days.
- Using `COUNT(state)` for the approved count — that counts declined rows too, since `state` is never NULL.
- Assuming `GROUP BY month` (the alias) is portable. It is a MySQL convenience only.
