# 70. Number of Calls Between Two Persons

| | |
|---|---|
| **LeetCode** | [#1699](https://leetcode.com/problems/number-of-calls-between-two-persons/) |
| **Difficulty** | Medium |
| **Concept** | Normalising an undirected pair with `LEAST`/`GREATEST` |

---

## Problem

Report the number of calls and the total call duration between **each pair of distinct persons**, treating `(x, y)` and `(y, x)` as the **same pair**.

## Schema

**Calls**

| Column | Type |
|---|---|
| from_id | int |
| to_id | int |
| duration | int |

> No primary key; the table may contain duplicate rows. A person cannot call themselves.

## Example

**Input — Calls**

| from_id | to_id | duration |
|---|---|---|
| 1 | 2 | 59 |
| 2 | 1 | 11 |
| 1 | 3 | 20 |
| 3 | 4 | 100 |
| 3 | 4 | 200 |
| 3 | 4 | 200 |
| 4 | 3 | 499 |

**Output**

| person1 | person2 | call_count | total_duration |
|---|---|---|---|
| 1 | 2 | 2 | 70 |
| 1 | 3 | 1 | 20 |
| 3 | 4 | 4 | 999 |

**Explanation:** `(1,2)` and `(2,1)` are the same pair → 2 calls, 59+11 = 70. The pair `(3,4)` has three rows plus one reversed row → 4 calls totalling 999.

## Approach

Direction is noise here. The clean fix is to **canonicalise** each row into a sorted pair before grouping:

```
person1 = LEAST(from_id, to_id)
person2 = GREATEST(from_id, to_id)
```

Now `(1,2)` and `(2,1)` both become `(1,2)` and land in the same group. Then it is a plain `GROUP BY`.

This is the same problem as Q41 (friend requests) approached from the other side: Q41 needed each **person**, so it unpivoted with `UNION ALL`; here we need each **pair**, so we normalise instead.

## Solution

```sql
SELECT LEAST(from_id, to_id)    AS person1,
       GREATEST(from_id, to_id) AS person2,
       COUNT(*)                 AS call_count,
       SUM(duration)            AS total_duration
FROM Calls
GROUP BY LEAST(from_id, to_id), GREATEST(from_id, to_id);
```

**Alternative — `UNION ALL` both directions, then keep one half:**

```sql
SELECT person1, person2, COUNT(*) AS call_count, SUM(duration) AS total_duration
FROM (
    SELECT from_id AS person1, to_id AS person2, duration FROM Calls WHERE from_id < to_id
    UNION ALL
    SELECT to_id,              from_id,          duration FROM Calls WHERE from_id > to_id
) t
GROUP BY person1, person2;
```

## Interview Syntax to Remember

```sql
-- Canonicalising an UNDIRECTED pair. Memorise this two-liner:
LEAST(a, b)     AS lo
GREATEST(a, b)  AS hi
-- MySQL / PostgreSQL / Oracle. SQL Server 2022+ has LEAST/GREATEST too;
-- before that, use CASE:
CASE WHEN a < b THEN a ELSE b END      -- LEAST
CASE WHEN a > b THEN a ELSE b END      -- GREATEST

-- GROUP BY must repeat the expressions, not the aliases, to be portable.
-- MySQL tolerates GROUP BY person1, person2; PostgreSQL and SQL Server
-- do not. Repeat them, or wrap the projection in a subquery/CTE.

-- The two symmetric-relationship patterns, and when to use each:
--   Need each PERSON's total?  -> UNION ALL both endpoints        (Q41)
--   Need each PAIR once?       -> LEAST/GREATEST normalisation    (Q70)
-- Recognising which shape a question wants is the actual skill.

-- Beware LEAST/GREATEST with NULLs: in MySQL and PostgreSQL, any NULL
-- argument makes the whole result NULL. Not an issue here (both columns
-- are NOT NULL), but it silently destroys groups when it does apply.

-- Do NOT deduplicate: the repeated (3,4,200) rows are genuinely separate
-- calls and must both be counted. COUNT(*), not COUNT(DISTINCT ...).
```

## Common Mistakes

- Grouping by `from_id, to_id` directly, which splits each pair into two rows by direction.
- Using `DISTINCT` and losing the genuinely repeated calls between 3 and 4.
- Writing `GROUP BY person1, person2` and assuming it is portable.
- Forgetting that a pair's rows can be split across both directions, so the count must span both.
