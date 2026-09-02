# 47. Delete Duplicate Emails

| | |
|---|---|
| **LeetCode** | [#196](https://leetcode.com/problems/delete-duplicate-emails/) |
| **Difficulty** | Easy |
| **Concept** | `DELETE` with a self join — DML, not a query |

---

## Problem

Delete all duplicate emails, **keeping only one unique email with the smallest `id`**. This problem asks for a `DELETE` statement, not a `SELECT`.

## Schema

**Person**

| Column | Type |
|---|---|
| id | int (PK) |
| email | varchar |

## Example

**Input — Person**

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |
| 3 | john@example.com |

**Output — Person after the delete**

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |

**Explanation:** row 3 duplicates row 1; the smaller id (1) survives.

## Approach

Self join the table to itself on equal emails, and delete the row whose id is **larger** than some other row with the same email. The `DELETE p1` prefix names which alias to remove from — without it, MySQL cannot tell which side of the join you mean.

## Solution

```sql
DELETE p1
FROM Person p1
JOIN Person p2
  ON p1.email = p2.email
 AND p1.id > p2.id;
```

**Alternative — subquery form. Note the extra nesting:**

```sql
DELETE FROM Person
WHERE id NOT IN (
    SELECT keep_id FROM (
        SELECT MIN(id) AS keep_id FROM Person GROUP BY email
    ) t
);
```

**Alternative — window function (MySQL 8+, PostgreSQL):**

```sql
DELETE FROM Person
WHERE id IN (
    SELECT id FROM (
        SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
        FROM Person
    ) t
    WHERE rn > 1
);
```

## Interview Syntax to Remember

```sql
-- Multi-table DELETE syntax - the alias after DELETE says what to remove:
DELETE p1 FROM Person p1 JOIN Person p2 ON ...     -- MySQL
DELETE FROM Person p1 USING Person p2 WHERE ...    -- PostgreSQL
DELETE p1 FROM Person p1 JOIN Person p2 ON ...     -- SQL Server

-- MySQL error 1093: "You can't specify target table 'Person' for update
-- in FROM clause". You may not read the table you are deleting from in a
-- direct subquery. The fix is the extra derived-table wrapper - the
-- `SELECT ... FROM (SELECT ...) t` above materialises it first.
-- PostgreSQL has no such restriction.

-- DML vocabulary:
DELETE FROM t WHERE ...   -- row by row, logged, transactional, rollback-able
TRUNCATE TABLE t          -- all rows, DDL, resets AUTO_INCREMENT, faster
DROP TABLE t              -- removes the table itself
UPDATE t SET c = v WHERE ...

-- ALWAYS run the DELETE's WHERE clause as a SELECT first. A DELETE with a
-- mistaken join can empty a table, and in an interview saying this out
-- loud reads as production judgement.
```

## Common Mistakes

- Writing `DELETE FROM Person p1 JOIN ...` without naming the alias after `DELETE`.
- Using `p1.id <> p2.id` instead of `>`, which deletes **both** copies and leaves nothing.
- Hitting error 1093 by referencing `Person` directly in the subquery without the derived-table wrapper.
