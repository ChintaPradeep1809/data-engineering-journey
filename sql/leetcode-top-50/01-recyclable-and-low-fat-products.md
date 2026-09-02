# 01. Recyclable and Low Fat Products

| | |
|---|---|
| **LeetCode** | [#1757](https://leetcode.com/problems/recyclable-and-low-fat-products/) |
| **Difficulty** | Easy |
| **Concept** | `SELECT` + `WHERE` + `AND` |

---

## Problem

Find the ids of products that are **both** low fat and recyclable.

## Schema

**Products**

| Column | Type | Notes |
|---|---|---|
| product_id | int | primary key |
| low_fats | enum | `'Y'` or `'N'` |
| recyclable | enum | `'Y'` or `'N'` |

## Example

**Input — Products**

| product_id | low_fats | recyclable |
|---|---|---|
| 0 | Y | N |
| 1 | Y | Y |
| 2 | N | Y |
| 3 | Y | Y |
| 4 | N | N |

**Output**

| product_id |
|---|
| 1 |
| 3 |

**Explanation:** only products 1 and 3 carry `Y` in both columns.

## Approach

Single-table filter. Two conditions joined with `AND` — no joins, no aggregation.

## Solution

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y'
  AND recyclable = 'Y';
```

## Interview Syntax to Remember

```sql
-- ENUM columns compare as strings, always quoted
WHERE low_fats = 'Y'

-- AND = both true | OR = either | NOT = negate
-- Precedence: NOT > AND > OR  -> parenthesise when mixing
WHERE (a = 1 OR b = 2) AND c = 3
```

## Common Mistakes

- Writing `WHERE low_fats AND recyclable = 'Y'`. SQL does not distribute the comparison; each condition needs its own operand.
- Using `==` for equality (a Python habit). SQL equality is a single `=`, and string literals use single quotes.
