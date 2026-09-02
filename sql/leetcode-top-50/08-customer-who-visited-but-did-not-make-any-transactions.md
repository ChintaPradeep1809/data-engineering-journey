# 08. Customer Who Visited but Did Not Make Any Transactions

| | |
|---|---|
| **LeetCode** | [#1581](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/) |
| **Difficulty** | Easy |
| **Concept** | Anti-join (`LEFT JOIN ... IS NULL`) + `GROUP BY` |

---

## Problem

Find the ids of customers who visited without making any transactions, and the **number of such visits** each of them made.

## Schema

**Visits**

| Column | Type |
|---|---|
| visit_id | int (PK) |
| customer_id | int |

**Transactions**

| Column | Type |
|---|---|
| transaction_id | int (PK) |
| visit_id | int |
| amount | int |

## Example

**Input — Visits**

| visit_id | customer_id |
|---|---|
| 1 | 23 |
| 2 | 9 |
| 4 | 30 |
| 5 | 54 |
| 6 | 96 |
| 7 | 54 |
| 8 | 54 |

**Input — Transactions**

| transaction_id | visit_id | amount |
|---|---|---|
| 2 | 5 | 310 |
| 3 | 5 | 300 |
| 9 | 5 | 200 |
| 12 | 1 | 910 |
| 13 | 2 | 970 |

**Output**

| customer_id | count_no_trans |
|---|---|
| 54 | 2 |
| 30 | 1 |
| 96 | 1 |

**Explanation:** customer 54 has visits 5, 7 and 8. Visit 5 has transactions, so only visits 7 and 8 count — giving 2.

## Approach

Two steps. First find visits with **no** transaction — an anti-join. Then group those visits by customer and count them.

Note the counting unit: the answer counts **visits**, not customers.

## Solution

```sql
SELECT v.customer_id, COUNT(*) AS count_no_trans
FROM Visits v
LEFT JOIN Transactions t
  ON v.visit_id = t.visit_id
WHERE t.visit_id IS NULL
GROUP BY v.customer_id;
```

**Alternative — `NOT EXISTS`, usually the clearest way to express an anti-join:**

```sql
SELECT customer_id, COUNT(*) AS count_no_trans
FROM Visits v
WHERE NOT EXISTS (
    SELECT 1 FROM Transactions t WHERE t.visit_id = v.visit_id
)
GROUP BY customer_id;
```

## Interview Syntax to Remember

```sql
-- The anti-join pattern: LEFT JOIN, then keep only the non-matches
LEFT JOIN B ON A.k = B.k
WHERE B.k IS NULL          -- test a NON-NULLABLE column of B, e.g. its key

-- Three ways to express "not in the other table":
NOT EXISTS (SELECT 1 FROM B WHERE B.k = A.k)   -- safest, NULL-proof
LEFT JOIN ... WHERE B.k IS NULL                -- classic, well optimised
NOT IN (SELECT k FROM B)                       -- DANGER: returns NO rows if
                                               -- the subquery yields any NULL

-- COUNT variants:
COUNT(*)         -- all rows in the group
COUNT(col)       -- rows where col IS NOT NULL
COUNT(DISTINCT col)
```

## Common Mistakes

- Filtering in `WHERE` on a column of `Transactions` other than the join key — anything like `WHERE t.amount IS NULL` works here by luck but breaks when the column is genuinely nullable.
- Moving the `IS NULL` test into the `ON` clause. `ON` filters *before* the join; `WHERE` filters *after*. For an anti-join it must be `WHERE`.
- Counting `COUNT(DISTINCT v.customer_id)` — the question asks for visits per customer, which is `COUNT(*)`.
