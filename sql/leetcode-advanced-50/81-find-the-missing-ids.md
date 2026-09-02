# 81. Find the Missing IDs

| | |
|---|---|
| **LeetCode** | [#1613](https://leetcode.com/problems/find-the-missing-ids/) |
| **Difficulty** | Hard |
| **Concept** | **Recursive CTE** as a number generator + anti-join |

---

## Problem

Find the **missing customer ids** — the ids not present in the table but within the range from 1 to the maximum `customer_id` in the table. Order the result ascending.

## Schema

**Customers**

| Column | Type |
|---|---|
| customer_id | int (PK) |
| customer_name | varchar |

> The maximum `customer_id` will not exceed 100.

## Example

**Input — Customers**

| customer_id | customer_name |
|---|---|
| 1 | Alice |
| 4 | Bob |
| 5 | Charlie |

**Output**

| ids |
|---|
| 2 |
| 3 |

**Explanation:** the maximum id is 5, so the range is 1–5. Ids 2 and 3 are absent.

## Approach

You cannot find missing rows by querying only the rows that exist — the answer is not in the data. You have to **manufacture the complete range** first, then subtract what is present.

This is the "generate a spine, then anti-join" pattern, and it is the same reasoning as Q36 (empty buckets) and Q60 (missing months). Here the spine is a number sequence built with a recursive CTE.

## Solution

```sql
WITH RECURSIVE seq AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 100
)
SELECT s.n AS ids
FROM seq s
WHERE s.n < (SELECT MAX(customer_id) FROM Customers)
  AND NOT EXISTS (SELECT 1 FROM Customers c WHERE c.customer_id = s.n)
ORDER BY ids;
```

**Alternative — bound the recursion by the data instead of hardcoding 100:**

```sql
WITH RECURSIVE seq AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM seq
    WHERE n < (SELECT MAX(customer_id) FROM Customers)
)
SELECT s.n AS ids
FROM seq s
LEFT JOIN Customers c ON c.customer_id = s.n
WHERE c.customer_id IS NULL
ORDER BY ids;
```

## Interview Syntax to Remember

```sql
-- Recursive CTE as a NUMBER GENERATOR. Together with the hierarchy walk
-- (Q80), this is one of the two things recursive CTEs are actually for:
WITH RECURSIVE seq AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 100
)

-- Generating a series elsewhere:
generate_series(1, 100)                        -- PostgreSQL, one call
SELECT TOP 100 ROW_NUMBER() OVER (ORDER BY (SELECT NULL))
  FROM sys.all_objects                         -- SQL Server tally-table trick
CONNECT BY LEVEL <= 100                        -- Oracle
-- Many production warehouses keep a permanent `numbers` / `dim_date`
-- table precisely so this is a join, not a recursion. Mentioning that is
-- a good design signal.

-- "MISSING VALUES" is always: generate the full domain, then anti-join.
-- You cannot detect absence by scanning presence.
--   full range  -> recursive CTE / numbers table / calendar table
--   subtract    -> NOT EXISTS  /  LEFT JOIN ... IS NULL

-- Note the bound is `< MAX(customer_id)`, strictly. The maximum id itself
-- exists by definition, so it can never be missing.

-- Watch cte_max_recursion_depth (MySQL default 1000). For a bigger range,
-- either raise it or build the sequence in a cross join of digit tables:
SET SESSION cte_max_recursion_depth = 100000;
```

## Common Mistakes

- Trying to derive missing ids from gaps between consecutive existing rows using `LAG` — workable but far more code, and it needs care at the boundaries.
- Using `NOT IN` on a nullable column (safe here, since a primary key cannot be `NULL`, but a bad reflex — see Q69).
- Using `<=` on the maximum and emitting an id that exists.
- Hardcoding a recursion limit smaller than the real maximum id.
