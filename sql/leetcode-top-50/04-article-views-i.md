# 04. Article Views I

| | |
|---|---|
| **LeetCode** | [#1148](https://leetcode.com/problems/article-views-i/) |
| **Difficulty** | Easy |
| **Concept** | `DISTINCT`, aliasing, `ORDER BY` |

---

## Problem

Find all authors that viewed **at least one of their own articles**. Return the result sorted by id ascending.

## Schema

**Views**

| Column | Type |
|---|---|
| article_id | int |
| author_id | int |
| viewer_id | int |
| view_date | date |

> There is no primary key — the table may contain duplicate rows.

## Example

**Input — Views**

| article_id | author_id | viewer_id | view_date |
|---|---|---|---|
| 1 | 3 | 5 | 2019-08-01 |
| 1 | 3 | 6 | 2019-08-02 |
| 2 | 7 | 7 | 2019-08-01 |
| 2 | 7 | 6 | 2019-08-02 |
| 4 | 7 | 1 | 2019-07-22 |
| 3 | 4 | 4 | 2019-07-21 |
| 3 | 4 | 4 | 2019-07-21 |

**Output**

| id |
|---|
| 4 |
| 7 |

**Explanation:** author 7 viewed article 2 (their own) and author 4 viewed article 3 — twice, which must be deduplicated to a single row.

## Approach

Filter where `author_id = viewer_id`, then `DISTINCT` because the table permits duplicate rows. The output column has to be renamed to `id`.

## Solution

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id;
```

## Interview Syntax to Remember

```sql
-- WHERE can compare two columns of the same row, not just column vs literal
WHERE author_id = viewer_id

-- DISTINCT applies to the WHOLE select list, never to one column
SELECT DISTINCT a, b   -- distinct PAIRS of (a, b)

-- Written order:
SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT
-- Execution order:
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT

-- ORDER BY runs AFTER SELECT, so it CAN use the alias `id`.
-- WHERE runs BEFORE SELECT, so it CANNOT.
```

Memorising that execution order pays off across a dozen problems in this list — it explains why aliases work in `ORDER BY` but not `WHERE`, and why `HAVING` sees aggregates but `WHERE` does not.

## Common Mistakes

- Omitting `DISTINCT` — the repeated `(3, 4, 4)` row yields author 4 twice.
- Trying to use the alias in `WHERE` (`WHERE id = ...`) — aliases are not in scope there.
