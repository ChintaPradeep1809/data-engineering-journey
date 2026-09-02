# 45. Fix Names in a Table

| | |
|---|---|
| **LeetCode** | [#1667](https://leetcode.com/problems/fix-names-in-a-table/) |
| **Difficulty** | Easy |
| **Concept** | String manipulation — `UPPER`, `LOWER`, `SUBSTRING`, `CONCAT` |

---

## Problem

Fix the names so that only the **first character is uppercase** and the rest are lowercase. Return the result ordered by `user_id`.

## Schema

**Users**

| Column | Type |
|---|---|
| user_id | int (PK) |
| name | varchar |

## Example

**Input — Users**

| user_id | name |
|---|---|
| 1 | aLice |
| 2 | bOB |

**Output**

| user_id | name |
|---|---|
| 1 | Alice |
| 2 | Bob |

## Approach

Split the string in two, transform each part, and glue them back together. There is no built-in "title case" function in standard SQL (PostgreSQL's `INITCAP` is the exception), so this composition is the expected answer.

## Solution

```sql
SELECT user_id,
       CONCAT(
           UPPER(LEFT(name, 1)),
           LOWER(SUBSTRING(name, 2))
       ) AS name
FROM Users
ORDER BY user_id;
```

## Interview Syntax to Remember

```sql
-- SQL string indexing is 1-BASED, not 0-based. SUBSTRING(name, 2) starts
-- at the SECOND character. This trips up everyone coming from Python.

SUBSTRING(s, start, len)   -- MySQL / SQL Server; len optional in MySQL
SUBSTR(s, start, len)      -- Oracle / SQLite / MySQL alias
LEFT(s, n) / RIGHT(s, n)   -- MySQL / SQL Server
UPPER(s) / LOWER(s)        -- universal
LENGTH(s) / CHAR_LENGTH(s) -- see Q05 for the byte-vs-character trap
TRIM(s) / LTRIM(s) / RTRIM(s)
REPLACE(s, from, to)
INITCAP(s)                 -- PostgreSQL / Oracle only: does this in one call

-- Concatenation is the least portable thing in SQL:
CONCAT(a, b, c)   -- MySQL (n args), PostgreSQL, SQL Server 2012+
a || b            -- PostgreSQL, Oracle, SQLite (ANSI standard)
a + b             -- SQL Server
-- MySQL's CONCAT returns NULL if ANY argument is NULL.
-- Use CONCAT_WS(sep, ...) instead - it skips NULLs.

-- SUBSTRING past the end of a string returns '' , not an error -
-- so a one-character name works fine here.
```

## Common Mistakes

- Using `SUBSTRING(name, 1)` for the tail, which repeats the first character.
- Forgetting `LOWER()` on the remainder and returning `ALice` for `aLice`.
- Assuming `INITCAP` exists in MySQL — it does not.
