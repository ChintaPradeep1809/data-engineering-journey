# 49. Rank Scores

| | |
|---|---|
| **LeetCode** | [#178](https://leetcode.com/problems/rank-scores/) |
| **Difficulty** | Medium |
| **Concept** | `DENSE_RANK()` — no gaps after ties |

---

## Problem

Rank the scores from highest to lowest. Equal scores share a rank, and **after a tie the next rank must be the next consecutive integer** — no gaps. Order the output by score descending.

## Schema

**Scores**

| Column | Type |
|---|---|
| id | int (PK) |
| score | decimal(3,2) |

## Example

**Input — Scores**

| id | score |
|---|---|
| 1 | 3.50 |
| 2 | 3.65 |
| 3 | 4.00 |
| 4 | 3.85 |
| 5 | 4.00 |
| 6 | 3.65 |

**Output**

| score | rank |
|---|---|
| 4.00 | 1 |
| 4.00 | 1 |
| 3.85 | 2 |
| 3.65 | 3 |
| 3.65 | 3 |
| 3.50 | 4 |

**Explanation:** the two 4.00s both rank 1, and 3.85 is rank **2** — not 3. That "no gap" requirement is the definition of `DENSE_RANK`.

## Approach

One window function. The problem statement is essentially a plain-English description of `DENSE_RANK()`, which is why it is worth doing right after Q44 — together they lock in the distinction between the three ranking functions.

## Solution

```sql
SELECT score,
       DENSE_RANK() OVER (ORDER BY score DESC) AS 'rank'
FROM Scores;
```

> `rank` is a reserved word in MySQL 8+ and SQL Server, so the alias must be quoted or backticked.

**Alternative — correlated subquery, no window functions:**

```sql
SELECT s.score,
       (SELECT COUNT(DISTINCT s2.score) FROM Scores s2 WHERE s2.score >= s.score) AS 'rank'
FROM Scores s
ORDER BY s.score DESC;
```

## Interview Syntax to Remember

```sql
-- The three ranking functions on scores 4.00, 4.00, 3.85:
-- ROW_NUMBER  -> 1, 2, 3
-- RANK        -> 1, 1, 3    ("Olympic" ranking - gap after the tie)
-- DENSE_RANK  -> 1, 1, 2    (no gap)  <- what this problem wants

-- No PARTITION BY means one single partition covering the whole table.
FUNC() OVER (ORDER BY score DESC)           -- global ranking
FUNC() OVER (PARTITION BY dept ORDER BY x)  -- per-group ranking

-- Escaping reserved words as aliases:
AS 'rank'    -- MySQL (or backticks: AS `rank`)
AS "rank"    -- PostgreSQL / ANSI
AS [rank]    -- SQL Server

-- Related window functions worth knowing:
NTILE(4)      OVER (ORDER BY x)   -- quartile buckets
PERCENT_RANK()OVER (ORDER BY x)   -- relative rank from 0 to 1
CUME_DIST()   OVER (ORDER BY x)   -- cumulative distribution
FIRST_VALUE(x)/LAST_VALUE(x) OVER (...)
NTH_VALUE(x, n) OVER (...)

-- ORDER BY inside OVER() controls the RANKING.
-- ORDER BY at the end of the query controls the OUTPUT ORDER.
-- They are independent - though here they happen to coincide.
```

## Common Mistakes

- Using `RANK()`, which yields 1, 1, 3 and fails the no-gap rule.
- Leaving `rank` unquoted and hitting a syntax error on MySQL 8+.
- Selecting `id` as well — the expected output has only `score` and `rank`.
