# 05. Invalid Tweets

| | |
|---|---|
| **LeetCode** | [#1683](https://leetcode.com/problems/invalid-tweets/) |
| **Difficulty** | Easy |
| **Concept** | String length functions |

---

## Problem

A tweet is **invalid** if the number of characters in its content is **strictly greater than 15**. Return the ids of the invalid tweets.

## Schema

**Tweets**

| Column | Type |
|---|---|
| tweet_id | int (PK) |
| content | varchar(50) |

## Example

**Input — Tweets**

| tweet_id | content |
|---|---|
| 1 | Vote for Biden |
| 2 | Let us make America great again! |

**Output**

| tweet_id |
|---|
| 2 |

**Explanation:** tweet 1 is 14 characters (valid); tweet 2 is 32 characters (invalid).

## Approach

Apply a length function in the `WHERE` clause. The only real decision is **which** length function — and that is the interview point.

## Solution

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

## Interview Syntax to Remember

```sql
-- CHAR_LENGTH vs LENGTH - this distinction gets asked
CHAR_LENGTH('hello')  -- counts CHARACTERS
LENGTH('hello')       -- counts BYTES in MySQL

-- For pure ASCII the two agree, which is exactly why the bug hides in testing.
-- An accented letter or emoji is multiple bytes in UTF-8, so LENGTH over-counts
-- and you return rows that are actually valid.

-- Dialect map for character count:
CHAR_LENGTH(s)  -- MySQL, PostgreSQL (ANSI standard)
LENGTH(s)       -- PostgreSQL / Oracle -> already counts characters there
LEN(s)          -- SQL Server (careful: LEN ignores trailing spaces)
DATALENGTH(s)   -- SQL Server -> bytes
```

## Common Mistakes

- Using `LENGTH()` in MySQL on multi-byte content — inflated counts return wrong rows.
- Using `>= 15` instead of `> 15`. "Strictly greater" means a 15-character tweet is still valid.
