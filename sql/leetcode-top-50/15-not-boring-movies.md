# 15. Not Boring Movies

| | |
|---|---|
| **LeetCode** | [#620](https://leetcode.com/problems/not-boring-movies/) |
| **Difficulty** | Easy |
| **Concept** | Modulo filter + `ORDER BY DESC` |

---

## Problem

Report movies with an **odd-numbered id** whose description is **not** `"boring"`, ordered by rating descending.

## Schema

**Cinema**

| Column | Type |
|---|---|
| id | int (PK) |
| movie | varchar |
| description | varchar |
| rating | float (2 decimals, 0–10) |

## Example

**Input — Cinema**

| id | movie | description | rating |
|---|---|---|---|
| 1 | War | great 3D | 8.9 |
| 2 | Science | fiction | 8.5 |
| 3 | irish | boring | 6.2 |
| 4 | Ice song | Fantacy | 8.6 |
| 5 | House card | Interesting | 9.1 |

**Output**

| id | movie | description | rating |
|---|---|---|---|
| 5 | House card | Interesting | 9.1 |
| 1 | War | great 3D | 8.9 |

**Explanation:** ids 2 and 4 are even. Id 3 is odd but boring. The remaining two are sorted 9.1 then 8.9.

## Approach

Two filters and a sort. The only trap is that the description filter must not accidentally discard `NULL` descriptions if the column were nullable — here it is not, so a plain `<>` is safe.

## Solution

```sql
SELECT id, movie, description, rating
FROM Cinema
WHERE id % 2 = 1
  AND description <> 'boring'
ORDER BY rating DESC;
```

## Interview Syntax to Remember

```sql
-- Modulo by dialect:
id % 2 = 1        -- MySQL, PostgreSQL, SQL Server
MOD(id, 2) = 1    -- MySQL, Oracle (ANSI)

-- Careful with negative numbers: in MySQL/PostgreSQL, -3 % 2 = -1, not 1.
-- The portable "is odd" test is:  ABS(id) % 2 = 1   or   id % 2 <> 0

-- ORDER BY:
ORDER BY rating DESC              -- descending
ORDER BY rating DESC, movie ASC   -- tie-break with a second key
ORDER BY 4 DESC                   -- by position; brittle, avoid in production
-- ASC is the default and NULL ordering differs by engine:
--   MySQL     -> NULLs first on ASC
--   PostgreSQL-> NULLs last on ASC (override with NULLS FIRST / NULLS LAST)
```

## Common Mistakes

- Using `!= 'Boring'` with the wrong case. String comparison is case-**insensitive** in MySQL's default collation but case-**sensitive** in PostgreSQL — know which engine you are being asked about.
- Forgetting `DESC` and returning ascending ratings.
