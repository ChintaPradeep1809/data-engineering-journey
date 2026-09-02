# 23. Number of Unique Subjects Taught by Each Teacher

| | |
|---|---|
| **LeetCode** | [#2356](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/) |
| **Difficulty** | Easy |
| **Concept** | `COUNT(DISTINCT ...)` |

---

## Problem

Report the number of **unique subjects** each teacher teaches in the university.

## Schema

**Teacher**

| Column | Type |
|---|---|
| teacher_id | int |
| subject_id | int |
| dept_id | int |

> `(subject_id, dept_id)` is the primary key — the same subject can be taught in several departments.

## Example

**Input — Teacher**

| teacher_id | subject_id | dept_id |
|---|---|---|
| 1 | 2 | 3 |
| 1 | 2 | 4 |
| 1 | 3 | 3 |
| 2 | 1 | 1 |
| 2 | 2 | 1 |
| 2 | 3 | 1 |
| 2 | 4 | 1 |

**Output**

| teacher_id | cnt |
|---|---|
| 1 | 2 |
| 2 | 4 |

**Explanation:** teacher 1 teaches subject 2 in two different departments, but that is still **one** subject → 2 unique subjects total.

## Approach

The whole problem is one keyword. `COUNT(*)` would count teaching assignments; the question asks for distinct subjects, so `DISTINCT` inside the aggregate is required.

## Solution

```sql
SELECT teacher_id,
       COUNT(DISTINCT subject_id) AS cnt
FROM Teacher
GROUP BY teacher_id;
```

## Interview Syntax to Remember

```sql
-- COUNT, in full:
COUNT(*)               -- all rows, NULLs included
COUNT(col)             -- rows where col IS NOT NULL
COUNT(DISTINCT col)    -- distinct non-NULL values
COUNT(DISTINCT a, b)   -- MySQL: distinct COMBINATIONS of (a, b)
                       -- Elsewhere: COUNT(DISTINCT (a, b)) in PostgreSQL,
                       -- or COUNT(DISTINCT CONCAT_WS('|', a, b)) as a fallback

-- DISTINCT inside an aggregate scopes to the GROUP, not the whole table.

-- Cost note: COUNT(DISTINCT ...) needs a hash or sort to dedupe, so it is
-- meaningfully more expensive than COUNT(*) on large tables. Interviewers
-- like asking how you would approximate it -> APPROX_COUNT_DISTINCT
-- (SQL Server / BigQuery / Snowflake), HLL sketches in Spark and Redshift.
```

## Common Mistakes

- Using `COUNT(*)`, which returns 3 for teacher 1 instead of 2.
- Trying `SELECT DISTINCT teacher_id, COUNT(subject_id)` — outer `DISTINCT` deduplicates the *result rows*, not the values inside the aggregate.
