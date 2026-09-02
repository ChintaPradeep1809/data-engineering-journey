# 12. Students and Examinations

| | |
|---|---|
| **LeetCode** | [#1280](https://leetcode.com/problems/students-and-examinations/) |
| **Difficulty** | Easy |
| **Concept** | `CROSS JOIN` + `LEFT JOIN` (dense grid) |

---

## Problem

Find the number of times **each student attended each exam**. Every student-subject pair must appear, even when the count is 0. Order by `student_id`, then `subject_name`.

## Schema

**Students**

| Column | Type |
|---|---|
| student_id | int (PK) |
| student_name | varchar |

**Subjects**

| Column | Type |
|---|---|
| subject_name | varchar (PK) |

**Examinations**

| Column | Type |
|---|---|
| student_id | int |
| subject_name | varchar |

> No primary key — one row per exam sitting, so students may repeat.

## Example

**Input — Students**

| student_id | student_name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 13 | John |
| 6 | Alex |

**Input — Subjects**

| subject_name |
|---|
| Math |
| Physics |
| Programming |

**Input — Examinations** (abridged)

| student_id | subject_name |
|---|---|
| 1 | Math |
| 1 | Physics |
| 1 | Programming |
| 2 | Programming |
| 1 | Physics |
| 1 | Math |

**Output** (first rows)

| student_id | student_name | subject_name | attended_exams |
|---|---|---|---|
| 1 | Alice | Math | 2 |
| 1 | Alice | Physics | 2 |
| 1 | Alice | Programming | 1 |
| 2 | Bob | Math | 0 |
| 2 | Bob | Physics | 0 |
| 2 | Bob | Programming | 1 |

**Explanation:** Bob only sat Programming, but Math and Physics still appear with 0.

## Approach

Three moves, and the order matters:

1. `CROSS JOIN` Students with Subjects to build **every** possible pair — this is what guarantees the zero rows exist.
2. `LEFT JOIN` Examinations onto that grid.
3. `COUNT` a column **from Examinations** so unmatched pairs count as 0.

## Solution

```sql
SELECT s.student_id,
       s.student_name,
       sub.subject_name,
       COUNT(e.student_id) AS attended_exams
FROM Students s
CROSS JOIN Subjects sub
LEFT JOIN Examinations e
       ON e.student_id   = s.student_id
      AND e.subject_name = sub.subject_name
GROUP BY s.student_id, s.student_name, sub.subject_name
ORDER BY s.student_id, sub.subject_name;
```

## Interview Syntax to Remember

```sql
-- CROSS JOIN = cartesian product, no ON clause.
-- The standard way to build a dense grid / calendar spine before
-- left-joining sparse facts onto it. Core reporting-layer technique.
FROM Students s CROSS JOIN Subjects sub

-- COUNT(*) vs COUNT(col) - the decisive difference in this problem:
COUNT(*)            -- counts the grid row itself -> would give 1, never 0
COUNT(e.student_id) -- counts only non-NULL matches -> correctly gives 0

-- GROUP BY must list every non-aggregated SELECT column.
-- (MySQL with ONLY_FULL_GROUP_BY disabled will let you skip them; every
--  other engine errors out. Always list them.)
```

## Common Mistakes

- Using `COUNT(*)`, which returns 1 instead of 0 for students who never sat an exam. This is the single most instructive bug in the whole list.
- Using an `INNER JOIN` and losing the zero rows entirely.
- Omitting `student_name` from `GROUP BY` — it works in loose MySQL and fails everywhere else.
