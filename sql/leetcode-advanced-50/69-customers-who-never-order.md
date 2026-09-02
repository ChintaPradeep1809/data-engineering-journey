# 69. Customers Who Never Order

| | |
|---|---|
| **LeetCode** | [#183](https://leetcode.com/problems/customers-who-never-order/) |
| **Difficulty** | Easy |
| **Concept** | Anti-join, and the three ways to write one |

---

## Problem

Find all customers who **never** placed an order.

## Schema

**Customers**

| Column | Type |
|---|---|
| id | int (PK) |
| name | varchar |

**Orders**

| Column | Type |
|---|---|
| id | int (PK) |
| customerId | int (FK to Customers.id) |

## Example

**Input — Customers**

| id | name |
|---|---|
| 1 | Joe |
| 2 | Henry |
| 3 | Sam |
| 4 | Max |

**Input — Orders**

| id | customerId |
|---|---|
| 1 | 3 |
| 2 | 1 |

**Output**

| Customers |
|---|
| Henry |
| Max |

**Explanation:** Joe (1) and Sam (3) have orders; Henry (2) and Max (4) do not.

## Approach

The canonical **anti-join**: rows in the left table with no match on the right. It is worth knowing all three formulations cold, because interviewers frequently ask you to rewrite one as another and to compare them.

## Solution

```sql
SELECT c.name AS Customers
FROM Customers c
LEFT JOIN Orders o ON o.customerId = c.id
WHERE o.customerId IS NULL;
```

**Alternative — `NOT EXISTS`, the safest and usually best-optimised:**

```sql
SELECT c.name AS Customers
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 FROM Orders o WHERE o.customerId = c.id
);
```

**Alternative — `NOT IN`. Correct here only because `customerId` cannot be NULL:**

```sql
SELECT name AS Customers
FROM Customers
WHERE id NOT IN (SELECT customerId FROM Orders);
```

## Interview Syntax to Remember

```sql
-- THE ANTI-JOIN, three ways. Know all three and their trade-offs:

-- 1. LEFT JOIN + IS NULL
LEFT JOIN Orders o ON o.customerId = c.id WHERE o.customerId IS NULL
--    Test a NON-NULLABLE column of the right table (its key), never a
--    column that could legitimately be NULL in a matched row.

-- 2. NOT EXISTS  <- default choice
WHERE NOT EXISTS (SELECT 1 FROM Orders o WHERE o.customerId = c.id)
--    NULL-safe, short-circuits on the first match, optimises to an
--    anti-semi-join in every major engine.

-- 3. NOT IN  <- the dangerous one
WHERE id NOT IN (SELECT customerId FROM Orders)
--    If the subquery returns even ONE NULL, the predicate is UNKNOWN for
--    every row and the query returns ZERO rows. Silently. No error.
--    Safe only when the subquery column is provably NOT NULL.

-- Why NOT IN breaks: `id NOT IN (1, NULL)` expands to
--   id <> 1 AND id <> NULL  ->  TRUE AND UNKNOWN  ->  UNKNOWN  -> dropped.

-- Interview line worth having ready: "I default to NOT EXISTS because it
-- is NULL-safe and the optimiser treats it as an anti-join; NOT IN has a
-- correctness cliff on nullable columns."

-- The mirror image - the SEMI-join, "customers who DID order":
WHERE EXISTS (SELECT 1 FROM Orders o WHERE o.customerId = c.id)
-- Prefer this over an INNER JOIN when you want no duplicate rows: a
-- customer with 5 orders appears ONCE with EXISTS, five times with a join.
```

## Common Mistakes

- Using `NOT IN` reflexively on a nullable column and getting an empty result with no error.
- Using `INNER JOIN` and inverting the logic, which cannot express "no match".
- Putting the `IS NULL` test in the `ON` clause rather than `WHERE`, which filters before the join and returns everyone.
