# 02. Find Customer Referee

| | |
|---|---|
| **LeetCode** | [#584](https://leetcode.com/problems/find-customer-referee/) |
| **Difficulty** | Easy |
| **Concept** | `NULL` handling in `WHERE` |

---

## Problem

Find the names of customers **not** referred by the customer with `id = 2`.

## Schema

**Customer**

| Column | Type | Notes |
|---|---|---|
| id | int | primary key |
| name | varchar | |
| referee_id | int | nullable |

## Example

**Input — Customer**

| id | name | referee_id |
|---|---|---|
| 1 | Will | null |
| 2 | Jane | null |
| 3 | Alex | 2 |
| 4 | Bill | null |
| 5 | Zack | 1 |
| 6 | Mark | 2 |

**Output**

| name |
|---|
| Will |
| Jane |
| Bill |
| Zack |

**Explanation:** Alex and Mark were referred by 2, so they drop out. Everyone else qualifies — **including the rows where `referee_id` is NULL**.

## Approach

This is the classic NULL trap. `referee_id <> 2` evaluates to `UNKNOWN` (not `TRUE`) when the value is NULL, and `WHERE` keeps only `TRUE` — so those rows vanish silently. You have to ask for them explicitly.

## Solution

```sql
SELECT name
FROM Customer
WHERE referee_id IS NULL
   OR referee_id <> 2;
```

**Alternative — collapse the NULL into a real value first:**

```sql
SELECT name
FROM Customer
WHERE COALESCE(referee_id, 0) <> 2;
```

## Interview Syntax to Remember

```sql
-- NULL is not a value, it is "unknown". Never compare it with = or <>
WHERE col IS NULL          -- correct
WHERE col IS NOT NULL      -- correct
WHERE col = NULL           -- always UNKNOWN -> returns nothing

-- Three-valued logic: TRUE / FALSE / UNKNOWN
-- WHERE keeps only TRUE. UNKNOWN is discarded just like FALSE.

COALESCE(a, b, c)   -- first non-NULL argument (ANSI standard, n args)
IFNULL(a, b)        -- MySQL, exactly 2 args
NVL(a, b)           -- Oracle
ISNULL(a, b)        -- SQL Server
```

## Common Mistakes

- Writing only `WHERE referee_id != 2` and losing all four NULL rows. This is the single most common miss on this problem.
- Assuming `<>` and `!=` behave differently — they are identical; `<>` is the ANSI spelling.
