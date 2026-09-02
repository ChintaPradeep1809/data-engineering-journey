# 72. Market Analysis I

| | |
|---|---|
| **LeetCode** | [#1158](https://leetcode.com/problems/market-analysis-i/) |
| **Difficulty** | Medium |
| **Concept** | `LEFT JOIN` with a filter that must stay in `ON` |

---

## Problem

For each user, report their join date and the **number of orders they placed as a buyer in 2019**. Users with no 2019 orders must still appear with 0.

## Schema

**Users**

| Column | Type |
|---|---|
| user_id | int (PK) |
| join_date | date |
| favorite_brand | varchar |

**Orders**

| Column | Type |
|---|---|
| order_id | int (PK) |
| order_date | date |
| item_id | int (FK to Items) |
| buyer_id | int (FK to Users) |
| seller_id | int (FK to Users) |

**Items**

| Column | Type |
|---|---|
| item_id | int (PK) |
| item_brand | varchar |

## Example

**Output**

| buyer_id | join_date | orders_in_2019 |
|---|---|---|
| 1 | 2018-01-01 | 1 |
| 2 | 2018-02-09 | 2 |
| 3 | 2018-01-19 | 0 |
| 4 | 2018-05-21 | 0 |

**Explanation:** users 3 and 4 placed no orders in 2019 but must still be listed, with 0.

## Approach

This problem exists to teach **one specific rule**: with a `LEFT JOIN`, a filter on the right table belongs in the `ON` clause, not `WHERE`.

- `ON ... AND YEAR(order_date) = 2019` — restricts *which rows join*. Non-matching users still appear with `NULL`, hence 0. ✅
- `WHERE YEAR(order_date) = 2019` — runs *after* the join and discards the `NULL` rows, silently turning it into an `INNER JOIN` and losing users 3 and 4. ❌

## Solution

```sql
SELECT u.user_id AS buyer_id,
       u.join_date,
       COUNT(o.order_id) AS orders_in_2019
FROM Users u
LEFT JOIN Orders o
       ON o.buyer_id = u.user_id
      AND o.order_date >= '2019-01-01'
      AND o.order_date <  '2020-01-01'
GROUP BY u.user_id, u.join_date;
```

## Interview Syntax to Remember

```sql
-- THE LEFT JOIN RULE. If you remember one thing from this file:
--   ON    -> decides which rows MATCH      (runs during the join)
--   WHERE -> decides which rows SURVIVE    (runs after the join)
-- A WHERE predicate on the RIGHT table of a LEFT JOIN kills the outer-ness.

LEFT JOIN Orders o ON o.buyer_id = u.user_id AND YEAR(o.order_date) = 2019
-- keeps every user                                    <- correct

LEFT JOIN Orders o ON o.buyer_id = u.user_id
WHERE YEAR(o.order_date) = 2019
-- silently an INNER JOIN                              <- wrong

-- The one exception, deliberately used for anti-joins (Q69):
WHERE o.order_id IS NULL      -- you WANT only the non-matches

-- COUNT(o.order_id), never COUNT(*): after a LEFT JOIN the unmatched row
-- still exists, so COUNT(*) returns 1 where the answer is 0. (Q12 again.)

-- Sargable date range beats a function on the column:
o.order_date >= '2019-01-01' AND o.order_date < '2020-01-01'   -- index-friendly
YEAR(o.order_date) = 2019                                      -- no index seek
-- Both are correct; the first is what you write in production.

-- Note Items is never joined - it is a red herring in this part.
-- Market Analysis II (Q73) is where it becomes necessary.
```

## Common Mistakes

- Putting the 2019 filter in `WHERE` and dropping the zero-order users. This is *the* mistake this problem is designed to catch.
- Using `COUNT(*)` and reporting 1 instead of 0.
- Joining `Items` unnecessarily, which can multiply rows and inflate the count.
- Grouping by `user_id` alone in a strict engine while selecting `join_date`.
