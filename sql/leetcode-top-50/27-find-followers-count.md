# 27. Find Followers Count

| | |
|---|---|
| **LeetCode** | [#1729](https://leetcode.com/problems/find-followers-count/) |
| **Difficulty** | Easy |
| **Concept** | `GROUP BY` + `COUNT` + `ORDER BY` |

---

## Problem

For each user, return the number of followers. Order the result by `user_id` ascending.

## Schema

**Followers**

| Column | Type |
|---|---|
| user_id | int |
| follower_id | int |

> `(user_id, follower_id)` is the primary key.

## Example

**Input — Followers**

| user_id | follower_id |
|---|---|
| 0 | 1 |
| 1 | 0 |
| 2 | 0 |
| 2 | 1 |

**Output**

| user_id | followers_count |
|---|---|
| 0 | 1 |
| 1 | 1 |
| 2 | 2 |

## Approach

Direct aggregation — no join needed, because the question only concerns users who *have* at least one follower. Users with zero followers do not appear in the table and are not expected in the output.

## Solution

```sql
SELECT user_id,
       COUNT(follower_id) AS followers_count
FROM Followers
GROUP BY user_id
ORDER BY user_id;
```

## Interview Syntax to Remember

```sql
-- GROUP BY implicitly deduplicates the key: one output row per distinct key.
-- These two are equivalent:
SELECT DISTINCT user_id FROM Followers;
SELECT user_id FROM Followers GROUP BY user_id;
-- Prefer DISTINCT when you want no aggregate; GROUP BY when you do.

-- SQL does NOT guarantee row order without ORDER BY, even when results
-- "look" sorted in testing. If the problem asks for an order, write it.

-- Worth flagging aloud: this query cannot show users with 0 followers,
-- because they have no rows. To include them you would need a Users table
-- and a LEFT JOIN - the same reasoning as Q12.
```

## Common Mistakes

- Grouping by `follower_id`, which answers the reverse question ("how many people does each user follow").
- Omitting `ORDER BY user_id` and relying on incidental ordering.
