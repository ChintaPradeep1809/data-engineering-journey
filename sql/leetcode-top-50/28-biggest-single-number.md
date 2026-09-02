# 28. Biggest Single Number

| | |
|---|---|
| **LeetCode** | [#619](https://leetcode.com/problems/biggest-single-number/) |
| **Difficulty** | Easy |
| **Concept** | `HAVING COUNT = 1` + `MAX` over a subquery, `NULL` when empty |

---

## Problem

A **single number** is a number that appears only once in the table. Find the largest single number. If there is none, report `null`.

## Schema

**MyNumbers**

| Column | Type |
|---|---|
| num | int |

> No primary key — duplicates are the whole point.

## Example

**Input — MyNumbers**

| num |
|---|
| 8 |
| 8 |
| 3 |
| 3 |
| 1 |
| 4 |
| 5 |
| 6 |

**Output**

| num |
|---|
| 6 |

**Explanation:** the single numbers are 1, 4, 5 and 6; the largest is 6.

**Second case:** if the table were `[8, 8, 7, 7]`, the output would be `null`.

## Approach

Find numbers with `COUNT(*) = 1`, then take the maximum of those. The subtle requirement is the empty case: the query must return one row containing `null`, **not** zero rows.

Wrapping the filtered set in an outer `MAX(...)` handles this for free — an aggregate with no `GROUP BY` always returns exactly one row, and `MAX` over an empty set is `NULL`.

## Solution

```sql
SELECT MAX(num) AS num
FROM (
    SELECT num
    FROM MyNumbers
    GROUP BY num
    HAVING COUNT(*) = 1
) t;
```

## Interview Syntax to Remember

```sql
-- Aggregate with NO GROUP BY = one single row over the whole table,
-- even when the table is empty. This is why the outer MAX gives NULL
-- instead of an empty result set:
SELECT MAX(x) FROM empty_table;   -- returns 1 row: NULL
SELECT x FROM empty_table;        -- returns 0 rows

-- With a GROUP BY, an empty input returns ZERO rows instead:
SELECT k, MAX(x) FROM empty_table GROUP BY k;   -- 0 rows

-- That difference - "one NULL row" vs "no rows" - is a favourite
-- interview question and the reason LIMIT 1 fails this problem.

-- Derived tables need an alias in MySQL: ... ) t
```

## Common Mistakes

- Using `ORDER BY num DESC LIMIT 1` instead of `MAX`. It gives the right number when one exists, but returns **zero rows** rather than `null` when nothing is single.
- Using `HAVING COUNT(*) < 2` — equivalent here, but `= 1` states the intent.
