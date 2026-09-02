# 85. Students Report By Geography

| | |
|---|---|
| **LeetCode** | [#618](https://leetcode.com/problems/students-report-by-geography/) |
| **Difficulty** | Hard |
| **Concept** | **Pivoting** rows into columns of unequal length |

---

## Problem

Pivot the continent column so that each continent becomes its own column, listing its students **alphabetically**. The continents are exactly America, Asia and Europe. Continents have different numbers of students, so shorter columns are padded with `null`.

## Schema

**Student**

| Column | Type |
|---|---|
| name | varchar |
| continent | varchar |

## Example

**Input — Student**

| name | continent |
|---|---|
| Jane | America |
| Pascal | Europe |
| Xi | Asia |
| Jack | America |

**Output**

| America | Asia | Europe |
|---|---|---|
| Jack | Xi | Pascal |
| Jane | null | null |

**Explanation:** America has two students (sorted: Jack, Jane), Asia and Europe have one each — so rows 2 of Asia and Europe are `null`.

## Approach

The columns are fixed and known, so this is a **static pivot**. The mechanism:

1. Number the students **within each continent**, alphabetically.
2. `GROUP BY` that row number — it becomes the output row index.
3. Use conditional aggregation to place each continent's name in its own column.

`MAX(CASE WHEN ...)` is the pivot workhorse: for a given row number, exactly one continent has a value and the rest are `NULL`, and `MAX` ignores `NULL`s — so it collapses the group down to the one real value per column.

## Solution

```sql
WITH numbered AS (
    SELECT name,
           continent,
           ROW_NUMBER() OVER (PARTITION BY continent ORDER BY name) AS rn
    FROM Student
)
SELECT MAX(CASE WHEN continent = 'America' THEN name END) AS America,
       MAX(CASE WHEN continent = 'Asia'    THEN name END) AS Asia,
       MAX(CASE WHEN continent = 'Europe'  THEN name END) AS Europe
FROM numbered
GROUP BY rn
ORDER BY rn;
```

**SQL Server, using the native `PIVOT` operator:**

```sql
SELECT America, Asia, Europe
FROM (
    SELECT name, continent,
           ROW_NUMBER() OVER (PARTITION BY continent ORDER BY name) AS rn
    FROM Student
) src
PIVOT (MAX(name) FOR continent IN ([America], [Asia], [Europe])) p
ORDER BY rn;
```

## Interview Syntax to Remember

```sql
-- THE PIVOT IDIOM. Almost no engine needs a special operator - this is
-- the portable way and the one to reach for:
SELECT MAX(CASE WHEN k = 'A' THEN v END) AS A,
       MAX(CASE WHEN k = 'B' THEN v END) AS B
FROM t
GROUP BY <row key>;

-- MAX (or MIN) is the standard choice for TEXT; SUM or COUNT for numbers:
SUM(CASE WHEN k = 'A' THEN amt ELSE 0 END) AS A     -- numeric pivot
MAX(CASE WHEN k = 'A' THEN v END)          AS A     -- text pivot
-- Note NO `ELSE` in the text version: ELSE NULL is implicit and MAX skips
-- NULLs, which is exactly what makes the collapse work.

-- The GROUP BY key is what defines a ROW of the output. Here it is a
-- synthetic ROW_NUMBER, because the continents share no natural key -
-- that synthetic index is the whole trick of this problem.

-- Ragged columns fall out for free: for rn = 2 only America has a value,
-- so Asia and Europe are NULL. No padding logic needed.

-- Native pivot operators (know they exist, but they are all restrictive):
PIVOT / UNPIVOT              -- SQL Server, Oracle
crosstab()                   -- PostgreSQL, needs the tablefunc extension
PIVOT(... FOR ... IN (...))  -- Snowflake, Spark SQL, BigQuery

-- SQL is STATICALLY TYPED in its column list: you cannot produce a
-- variable number of columns from data. A DYNAMIC pivot requires
-- generating the SQL text in an application or stored procedure. Saying
-- this when asked "what if continents are added?" is the right answer.
```

## Common Mistakes

- Omitting `ROW_NUMBER()` and grouping by something else, which collapses everything into a single row.
- Using `MIN`/`MAX` without partitioning, which puts one name per column and loses the rest.
- Adding `ELSE ''` to the `CASE`, which defeats the `NULL`-skipping behaviour that `MAX` relies on.
- Forgetting the alphabetical ordering inside each continent.
