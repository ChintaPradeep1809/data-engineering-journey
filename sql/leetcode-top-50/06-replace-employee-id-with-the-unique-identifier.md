# 06. Replace Employee ID With The Unique Identifier

| | |
|---|---|
| **LeetCode** | [#1378](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/) |
| **Difficulty** | Easy |
| **Concept** | `LEFT JOIN` |

---

## Problem

Show the **unique id** of each user. If a user does not have a unique id, show `null` instead.

## Schema

**Employees**

| Column | Type |
|---|---|
| id | int (PK) |
| name | varchar |

**EmployeeUNI**

| Column | Type |
|---|---|
| id | int |
| unique_id | int |

> `(id, unique_id)` is the primary key. Not every employee has a row here.

## Example

**Input — Employees**

| id | name |
|---|---|
| 1 | Alice |
| 7 | Bob |
| 11 | Meir |
| 90 | Winston |
| 3 | Jonathan |

**Input — EmployeeUNI**

| id | unique_id |
|---|---|
| 3 | 1 |
| 11 | 2 |
| 90 | 3 |

**Output**

| unique_id | name |
|---|---|
| null | Alice |
| null | Bob |
| 2 | Meir |
| 3 | Winston |
| 1 | Jonathan |

**Explanation:** Alice and Bob have no matching row, so they still appear — with `null`.

## Approach

"Show `null` when there is no match" is the definition of an outer join. Drive from `Employees` (every employee must survive) and `LEFT JOIN` the id table.

## Solution

```sql
SELECT eu.unique_id, e.name
FROM Employees e
LEFT JOIN EmployeeUNI eu
  ON e.id = eu.id;
```

## Interview Syntax to Remember

```sql
-- Join types, in one place:
INNER JOIN   -- only matching rows from both sides
LEFT JOIN    -- all LEFT rows + matches; unmatched right columns become NULL
RIGHT JOIN   -- all RIGHT rows + matches (rare - flip the tables and use LEFT)
FULL JOIN    -- all rows both sides (not supported in MySQL; emulate with UNION)
CROSS JOIN   -- cartesian product, no ON clause

-- The table you must NOT lose rows from goes on the LEFT.
-- Table aliases (e, eu) are declared in FROM/JOIN and usable in SELECT and ON.
```

## Common Mistakes

- Using `INNER JOIN`, which silently drops Alice and Bob — the exact rows the problem asks you to keep.
- Putting the filter side on the left by accident; the driving table determines which rows survive.
