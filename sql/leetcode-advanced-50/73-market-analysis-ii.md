# 73. Market Analysis II

| | |
|---|---|
| **LeetCode** | [#1159](https://leetcode.com/problems/market-analysis-ii/) |
| **Difficulty** | Hard |
| **Concept** | Nth row per group, then `LEFT JOIN` back for a `yes`/`no` label |

---

## Problem

For each user, report whether the **brand of the second item they sold** is their favourite brand. If a user has sold fewer than two items, report `'no'`.

## Schema

**Users** — `user_id` (PK), `join_date`, `favorite_brand`
**Orders** — `order_id` (PK), `order_date`, `item_id`, `buyer_id`, `seller_id`
**Items** — `item_id` (PK), `item_brand`

> Each seller sells at most one item per day, so ordering by `order_date` is unambiguous.

## Example

**Input — Users**

| user_id | join_date | favorite_brand |
|---|---|---|
| 1 | 2019-01-01 | Lenovo |
| 2 | 2019-02-09 | Samsung |
| 3 | 2019-01-19 | LG |
| 4 | 2019-05-21 | HP |

**Input — Orders**

| order_id | order_date | item_id | buyer_id | seller_id |
|---|---|---|---|---|
| 1 | 2019-08-01 | 4 | 1 | 2 |
| 2 | 2019-08-02 | 2 | 1 | 3 |
| 3 | 2019-08-03 | 3 | 2 | 3 |
| 4 | 2019-08-04 | 1 | 4 | 2 |
| 5 | 2019-08-04 | 1 | 3 | 4 |
| 6 | 2019-08-05 | 2 | 2 | 4 |

**Input — Items:** 1 = Samsung, 2 = Lenovo, 3 = LG, 4 = HP

**Output**

| seller_id | 2nd_item_fav_brand |
|---|---|
| 1 | no |
| 2 | yes |
| 3 | yes |
| 4 | no |

**Explanation:** user 1 sold nothing → `no`. User 2's second sale was item 1 (Samsung) and their favourite is Samsung → `yes`. User 4's second sale was item 2 (Lenovo) but their favourite is HP → `no`.

## Approach

Three moves:

1. Rank each seller's orders by date and keep rank 2.
2. `LEFT JOIN` that back onto **all** users — this is what makes sellers with 0 or 1 sales appear at all.
3. Compare brands with a `CASE`. Because the join is outer, a user with no second sale has `NULL` for the brand, and `NULL = anything` is `UNKNOWN` — so the `ELSE 'no'` branch catches them automatically.

That last point is the elegant bit: no special-casing is needed for "fewer than two items".

## Solution

```sql
WITH second_sale AS (
    SELECT seller_id, item_id,
           ROW_NUMBER() OVER (PARTITION BY seller_id ORDER BY order_date) AS rn
    FROM Orders
)
SELECT u.user_id AS seller_id,
       CASE WHEN i.item_brand = u.favorite_brand THEN 'yes' ELSE 'no' END
           AS 2nd_item_fav_brand
FROM Users u
LEFT JOIN second_sale s ON s.seller_id = u.user_id AND s.rn = 2
LEFT JOIN Items i       ON i.item_id   = s.item_id
ORDER BY u.user_id;
```

## Interview Syntax to Remember

```sql
-- Nth row per group. Filter the rank in the JOIN, not in a WHERE:
LEFT JOIN ranked s ON s.seller_id = u.user_id AND s.rn = 2
-- Putting `s.rn = 2` in WHERE would drop every user without a 2nd sale -
-- exactly the rows the problem needs (the Q72 rule again).

-- NULL comparison does the work for you:
CASE WHEN i.item_brand = u.favorite_brand THEN 'yes' ELSE 'no' END
-- No 2nd sale -> item_brand is NULL -> `NULL = 'HP'` is UNKNOWN -> not
-- TRUE -> falls to ELSE 'no'. Exactly the required behaviour, for free.
-- This is one of the rare cases where NULL's three-valued logic HELPS.

-- ROW_NUMBER vs RANK here: the problem guarantees one sale per seller per
-- day, so there are no ties and either works. With ties possible,
-- ROW_NUMBER is required - RANK could return two "2nd" items, or none at
-- all (1,1,3 has no rank 2).

-- Chained LEFT JOINs: once the chain is outer, EVERY subsequent join must
-- also be LEFT, or one INNER collapses the whole thing.

-- An identifier starting with a digit MUST be quoted:
AS `2nd_item_fav_brand`   -- MySQL backticks
AS "2nd_item_fav_brand"   -- ANSI
```

## Common Mistakes

- Starting from `Orders` instead of `Users`, which loses sellers who never sold (user 1).
- Filtering `rn = 2` in `WHERE`, collapsing the outer join.
- Using `RANK()` where ties are possible and getting duplicate or missing second items.
- Writing `ELSE` as `'NO'` or `NULL` — the judge expects lowercase `'no'`.
