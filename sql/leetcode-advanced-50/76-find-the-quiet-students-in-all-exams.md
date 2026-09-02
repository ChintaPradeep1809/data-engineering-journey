# 76. Find the Quiet Students in All Exams

| | |
|---|---|
| **LeetCode** | [#1412](https://leetcode.com/problems/find-the-quiet-students-in-all-exams/) |
| **Difficulty** | Hard |
| **Concept** | "Never the extreme" — double ranking + `HAVING` |

---

## Problem

A **quiet student** took at least one exam and **never scored the highest or the lowest** in any exam they took. Report the quiet students, ordered by `student_id`. Students who took no exam are excluded.

## Schema

**Student**

| Column | Type |
|---|---|
| student_id | int (PK) |
| student_name | varchar |

**Exam**

| Column | Type |
|---|---|
| exam_id | int |
| student_id | int |
| score | int |

> `(exam_id, student_id)` is the primary key.

## Example

**Input — Student:** 1 Daniel, 2 Jade, 3 Stella, 4 Jonathan, 5 Will

**Input — Exam**

| exam_id | student_id | score |
|---|---|---|
| 10 | 1 | 70 |
| 10 | 2 | 80 |
| 10 | 3 | 90 |
| 20 | 1 | 80 |
| 30 | 1 | 70 |
| 30 | 3 | 80 |
| 30 | 4 | 90 |
| 40 | 1 | 60 |
| 40 | 2 | 70 |
| 40 | 4 | 80 |

**Output**

| student_id | student_name |
|---|---|
| 2 | Jade |

**Explanation:** Jade scored 80 in exam 10 (between 70 and 90) and 70 in exam 40 (between 60 and 80) — never an extreme. Daniel was lowest in exams 10, 30 and 40. Note exam 20 has **one** student, so Daniel is simultaneously the highest *and* the lowest there.

## Approach

"Never X" is a group-level condition, so the shape is: compute a per-row flag, then use `HAVING` to require the flag is never set (Q64's lesson, applied to two flags at once).

Rank each student within each exam **twice** — ascending and descending. A student is at an extreme in an exam if either rank equals 1. A quiet student has **no** exam where either rank is 1.

The single-student exam 20 is the edge case that catches naive solutions: with one row, both ranks are 1, so Daniel is correctly flagged twice.

## Solution

```sql
WITH ranked AS (
    SELECT student_id,
           RANK() OVER (PARTITION BY exam_id ORDER BY score ASC)  AS low_rank,
           RANK() OVER (PARTITION BY exam_id ORDER BY score DESC) AS high_rank
    FROM Exam
)
SELECT r.student_id, s.student_name
FROM ranked r
JOIN Student s ON s.student_id = r.student_id
GROUP BY r.student_id, s.student_name
HAVING SUM(CASE WHEN r.low_rank  = 1 THEN 1 ELSE 0 END) = 0
   AND SUM(CASE WHEN r.high_rank = 1 THEN 1 ELSE 0 END) = 0
ORDER BY r.student_id;
```

**Alternative — compare against per-exam MIN/MAX instead of ranks:**

```sql
WITH bounds AS (
    SELECT exam_id, MIN(score) AS lo, MAX(score) AS hi
    FROM Exam
    GROUP BY exam_id
)
SELECT e.student_id, s.student_name
FROM Exam e
JOIN bounds b  ON b.exam_id = e.exam_id
JOIN Student s ON s.student_id = e.student_id
GROUP BY e.student_id, s.student_name
HAVING SUM(CASE WHEN e.score = b.lo OR e.score = b.hi THEN 1 ELSE 0 END) = 0
ORDER BY e.student_id;
```

## Interview Syntax to Remember

```sql
-- "NEVER / ALWAYS" -> per-row flag, then a HAVING that counts violations:
HAVING SUM(CASE WHEN violates THEN 1 ELSE 0 END) = 0     -- never violates
HAVING COUNT(*) = SUM(CASE WHEN holds THEN 1 ELSE 0 END)  -- always holds
-- Same family as Q64 (only in Q1) and Q29 (bought ALL products).

-- MySQL shorthand, seen constantly in published solutions:
HAVING SUM(low_rank = 1) = 0
-- A boolean evaluates to 1/0, so SUM counts the TRUEs. Compact, but
-- MySQL-only - write the CASE form unless you know the dialect.

-- TWO windows over the same partition, opposite directions. This gives
-- you "is it the min?" and "is it the max?" in one pass:
RANK() OVER (PARTITION BY exam_id ORDER BY score ASC)
RANK() OVER (PARTITION BY exam_id ORDER BY score DESC)

-- RANK, not ROW_NUMBER: if two students TIE for the top score, both are
-- extremes and both must be flagged. ROW_NUMBER would flag only one and
-- wrongly declare the other quiet. Ties are the crux here.

-- Edge case worth naming aloud: an exam with ONE student makes that
-- student both highest and lowest. Both ranks are 1, so it just works -
-- but only because RANK was used per exam, not globally.

-- Students with no exams never enter `ranked`, so the INNER JOIN excludes
-- them for free - exactly as the spec requires.
```

## Common Mistakes

- Using `ROW_NUMBER()` and missing a tied top or bottom scorer.
- Filtering with `WHERE low_rank <> 1` instead of `HAVING`, which removes only the offending *rows* and still reports the student as quiet based on their other exams.
- Using `LEFT JOIN` from `Student` and accidentally including students who never took an exam.
- Forgetting single-student exams, where highest and lowest coincide.
