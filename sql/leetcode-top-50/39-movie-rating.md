# 39. Movie Rating

| | |
|---|---|
| **LeetCode** | [#1341](https://leetcode.com/problems/movie-rating/) |
| **Difficulty** | Medium |
| **Concept** | Two unrelated top-1 queries stitched with `UNION ALL` |

---

## Problem

Report two rows:

1. The **name of the user** who rated the most movies. Ties broken by lexicographically smaller name.
2. The **title of the movie** with the highest average rating in **February 2020**. Ties broken by lexicographically smaller title.

## Schema

**Movies**

| Column | Type |
|---|---|
| movie_id | int (PK) |
| title | varchar |

**Users**

| Column | Type |
|---|---|
| user_id | int (PK) |
| name | varchar |

**MovieRating**

| Column | Type |
|---|---|
| movie_id | int |
| user_id | int |
| rating | int |
| created_at | date |

> `(movie_id, user_id)` is the primary key.

## Example

**Input — MovieRating** (abridged, Movies: 1 Avengers, 2 Frozen 2, 3 Joker; Users: 1 Daniel, 2 Monica, 3 Maria, 4 James)

| movie_id | user_id | rating | created_at |
|---|---|---|---|
| 1 | 1 | 3 | 2020-01-12 |
| 1 | 2 | 4 | 2020-02-11 |
| 1 | 3 | 2 | 2020-02-12 |
| 1 | 4 | 1 | 2020-01-01 |
| 2 | 1 | 5 | 2020-02-17 |
| 2 | 2 | 2 | 2020-02-01 |
| 2 | 3 | 2 | 2020-03-01 |
| 3 | 1 | 3 | 2020-02-22 |
| 3 | 2 | 4 | 2020-02-25 |

**Output**

| results |
|---|
| Daniel |
| Frozen 2 |

**Explanation:** Daniel and Monica each rated 3 movies; "Daniel" sorts first. In February, Frozen 2 averages 3.5 and Joker averages 3.5 — "Frozen 2" sorts first.

## Approach

Two completely independent top-1 queries producing a single-column result, combined with `UNION ALL`. Each branch needs its own `ORDER BY ... LIMIT 1`, which is why each must be parenthesised.

The tie-breaks are the whole difficulty: both require a secondary sort on the name/title ascending.

## Solution

```sql
(
    SELECT u.name AS results
    FROM MovieRating mr
    JOIN Users u ON u.user_id = mr.user_id
    GROUP BY mr.user_id, u.name
    ORDER BY COUNT(*) DESC, u.name ASC
    LIMIT 1
)
UNION ALL
(
    SELECT m.title AS results
    FROM MovieRating mr
    JOIN Movies m ON m.movie_id = mr.movie_id
    WHERE mr.created_at >= '2020-02-01'
      AND mr.created_at <  '2020-03-01'
    GROUP BY mr.movie_id, m.title
    ORDER BY AVG(mr.rating) DESC, m.title ASC
    LIMIT 1
);
```

## Interview Syntax to Remember

```sql
-- Each branch of a UNION needs PARENTHESES to carry its own ORDER BY/LIMIT.
-- Without them, MySQL applies the ORDER BY to the combined result and the
-- LIMIT to the whole thing - a very common bug.
( SELECT ... ORDER BY ... LIMIT 1 )
UNION ALL
( SELECT ... ORDER BY ... LIMIT 1 )

-- ORDER BY can reference an aggregate that is NOT in the SELECT list:
ORDER BY COUNT(*) DESC, u.name ASC        -- COUNT(*) is not selected

-- Tie-breaking is a deliberate second ORDER BY key. Whenever a problem
-- says "if there is a tie", it is telling you to add one.

-- Month filtering - prefer a half-open range over a function on the column:
WHERE created_at >= '2020-02-01' AND created_at < '2020-03-01'   -- sargable
WHERE MONTH(created_at) = 2 AND YEAR(created_at) = 2020          -- kills the index
-- "Sargable" (search-argument-able) means the optimiser can use an index.
-- Wrapping a column in a function almost always makes it non-sargable.

-- UNION ALL, not UNION: a user name could coincidentally equal a movie
-- title, and UNION would deduplicate the two rows into one.
```

## Common Mistakes

- Omitting the per-branch parentheses.
- Using `UNION` instead of `UNION ALL` and risking a collapsed row.
- Missing the alphabetical tie-break, giving a nondeterministic answer.
- Filtering February with `MONTH() = 2` and forgetting the year.
