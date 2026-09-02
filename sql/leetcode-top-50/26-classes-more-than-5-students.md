# 26. Classes More Than 5 Students

| | |
|---|---|
| **LeetCode** | [#596](https://leetcode.com/problems/classes-more-than-5-students/) |
| **Difficulty** | Easy |
| **Concept** | `GROUP BY` + `HAVING` |

---

## Problem

Find all classes that have **at least five students**.

## Schema

**Courses**

| Column | Type |
|---|---|
| student | varchar |
| class | varchar |

> `(student, class)` is the primary key, so a student cannot appear twice in the same class.

## Example

**Input — Courses**

| student | class |
|---|---|
| A | Math |
| B | English |
| C | Math |
| D | Biology |
| E | Math |
| F | Computer |
| G | Math |
| H | Math |
| I | Math |

**Output**

| class |
|---|
| Math |

**Explanation:** Math has 6 students; every other class has 1.

## Approach

The textbook `HAVING` problem. Group by class, count, keep groups above the threshold.

Because `(student, class)` is the primary key, duplicates are impossible and `COUNT(*)` is safe. Without that guarantee you would need `COUNT(DISTINCT student)` — and pointing that out is exactly what separates a careful answer from a lucky one.

## Solution

```sql
SELECT class
FROM Courses
GROUP BY class
HAVING COUNT(*) >= 5;
```

**Defensive version, if duplicates were possible:**

```sql
SELECT class
FROM Courses
GROUP BY class
HAVING COUNT(DISTINCT student) >= 5;
```

## Interview Syntax to Remember

```sql
-- The GROUP BY + HAVING skeleton:
SELECT   key, AGG(...)
FROM     t
WHERE    <row filter, runs first>
GROUP BY key
HAVING   <group filter, can use aggregates>
ORDER BY ...

-- HAVING may reference an aggregate that is NOT in the SELECT list:
SELECT class FROM Courses GROUP BY class HAVING COUNT(*) >= 5;  -- valid

-- "at least 5" -> >= 5.  "more than 5" -> > 5.
-- The title of this problem says "more than 5", the statement says
-- "at least 5". The statement wins. Read the spec, not the title.
```

## Common Mistakes

- Using `> 5` because of the problem title. The body says "at least 5", i.e. `>= 5`.
- Reaching for a subquery when `HAVING` does the job in one clause.
