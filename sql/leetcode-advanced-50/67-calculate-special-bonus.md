# 67. Calculate Special Bonus

| | |
|---|---|
| **LeetCode** | [#1873](https://leetcode.com/problems/calculate-special-bonus/) |
| **Difficulty** | Easy |
| **Concept** | `CASE` combining a numeric and a string condition |

---

## Problem

Calculate the bonus of each employee. An employee gets a **100% bonus** if their id is **odd** and their name **does not start with the character `'M'`**. Otherwise the bonus is 0. Order by `employee_id`.

## Schema

**Employees**

| Column | Type |
|---|---|
| employee_id | int (PK) |
| name | varchar |
| salary | int |

## Example

**Input — Employees**

| employee_id | name | salary |
|---|---|---|
| 2 | Meir | 3000 |
| 3 | Michael | 3800 |
| 7 | Addilyn | 7400 |
| 8 | Juan | 6100 |
| 9 | Kannon | 7700 |

**Output**

| employee_id | bonus |
|---|---|
| 2 | 0 |
| 3 | 0 |
| 7 | 7400 |
| 8 | 0 |
| 9 | 7700 |

**Explanation:** employee 2 has an even id → 0. Employee 3 is odd but named Michael → 0. Employees 7 and 9 are odd and not M-names → full salary.

## Approach

One `CASE` with two conditions joined by `AND`. The only subtlety is testing the first character — and that the comparison must be **case sensitive** on `'M'`, since a lowercase `'m'` name should still qualify under a strict reading.

## Solution

```sql
SELECT employee_id,
       CASE
           WHEN employee_id % 2 = 1 AND name NOT LIKE 'M%' THEN salary
           ELSE 0
       END AS bonus
FROM Employees
ORDER BY employee_id;
```

**Alternative — `LEFT` instead of `LIKE`:**

```sql
SELECT employee_id,
       CASE
           WHEN employee_id % 2 = 1 AND LEFT(name, 1) <> 'M' THEN salary
           ELSE 0
       END AS bonus
FROM Employees
ORDER BY employee_id;
```

**Alternative — MySQL `IF`, more compact:**

```sql
SELECT employee_id,
       IF(employee_id % 2 = 1 AND name NOT LIKE 'M%', salary, 0) AS bonus
FROM Employees
ORDER BY employee_id;
```

## Interview Syntax to Remember

```sql
-- "Starts with X" - three equivalent spellings:
name LIKE 'M%'          -- sargable, can use an index
LEFT(name, 1) = 'M'     -- NOT sargable (function on the column)
SUBSTRING(name, 1, 1) = 'M'

-- NOT LIKE negates the whole pattern:
name NOT LIKE 'M%'      -- does not start with M
-- Careful: if name were NULLable, NOT LIKE yields UNKNOWN for NULL and the
-- row is dropped. Guard with:  (name NOT LIKE 'M%' OR name IS NULL)

-- CASE-SENSITIVITY is the hidden trap. MySQL's default collation
-- (utf8mb4_0900_ai_ci) is case-INSENSITIVE, so 'M%' also matches 'meir'.
-- To force a case-sensitive comparison:
name NOT LIKE BINARY 'M%'                       -- MySQL
name COLLATE utf8mb4_bin NOT LIKE 'M%'          -- MySQL, explicit collation
-- PostgreSQL LIKE is case-SENSITIVE by default (use ILIKE for insensitive).
-- Knowing which way your engine leans is the point here.

-- Odd/even:
employee_id % 2 = 1     -- MySQL, PostgreSQL, SQL Server
MOD(employee_id, 2) = 1 -- ANSI / Oracle

-- IF(cond, a, b) is MySQL-only. CASE is portable - prefer it in interviews
-- unless you have been told the dialect.
```

## Common Mistakes

- Filtering with `WHERE` instead of `CASE`, which drops the zero-bonus employees. Every employee must appear.
- Forgetting `ELSE 0` and emitting `NULL`.
- Assuming `LIKE 'M%'` is case sensitive in MySQL when it is not.
