# 95. Page Recommendations

| | |
|---|---|
| **LeetCode** | [#1264](https://leetcode.com/problems/page-recommendations/) |
| **Difficulty** | Medium |
| **Concept** | Friend-of-a-friend recommendation over an undirected graph |

---

## Problem

Recommend pages to user 1: all pages liked by **their friends**, excluding pages user 1 already likes. Return distinct page ids.

## Schema

**Friendship**

| Column | Type | Notes |
|---|---|---|
| user1_id | int | |
| user2_id | int | |

> `(user1_id, user2_id)` is the primary key. Friendship is **undirected** — a friend can appear in either column.

**Likes**

| Column | Type |
|---|---|
| user_id | int |
| page_id | int |

> `(user_id, page_id)` is the primary key.

## Example

**Input — Friendship**

| user1_id | user2_id |
|---|---|
| 1 | 2 |
| 1 | 3 |
| 1 | 4 |
| 2 | 3 |
| 2 | 4 |
| 2 | 5 |
| 6 | 1 |

**Input — Likes**

| user_id | page_id |
|---|---|
| 1 | 88 |
| 2 | 23 |
| 3 | 24 |
| 4 | 56 |
| 5 | 11 |
| 6 | 33 |
| 2 | 77 |
| 3 | 77 |
| 6 | 88 |

**Output**

| recommended_page |
|---|
| 23 |
| 24 |
| 56 |
| 33 |
| 77 |

**Explanation:** user 1's friends are 2, 3, 4 and **6** — note 6 appears in the *first* column of the last row. Page 88 is excluded because user 1 already likes it. Page 11 is excluded because user 5 is not user 1's friend. Page 77 is liked by two friends but appears once.

## Approach

Two things to get right:

1. **The friendship is undirected.** Row `(6, 1)` makes 6 a friend of 1 just as much as `(1, 2)` does. Checking only `user1_id = 1` misses user 6 and loses page 33 — the trap the test data is built around.
2. **Exclude what user 1 already likes** — an anti-join.

Collect the friends with a `UNION` over both columns, join to their likes, then subtract user 1's own likes.

## Solution

```sql
WITH friends AS (
    SELECT user2_id AS friend_id FROM Friendship WHERE user1_id = 1
    UNION
    SELECT user1_id               FROM Friendship WHERE user2_id = 1
)
SELECT DISTINCT l.page_id AS recommended_page
FROM friends f
JOIN Likes l ON l.user_id = f.friend_id
WHERE l.page_id NOT IN (SELECT page_id FROM Likes WHERE user_id = 1);
```

**Alternative — `NOT EXISTS` for the exclusion, and the friend list built with `CASE`:**

```sql
WITH friends AS (
    SELECT CASE WHEN user1_id = 1 THEN user2_id ELSE user1_id END AS friend_id
    FROM Friendship
    WHERE user1_id = 1 OR user2_id = 1
)
SELECT DISTINCT l.page_id AS recommended_page
FROM friends f
JOIN Likes l ON l.user_id = f.friend_id
WHERE NOT EXISTS (
    SELECT 1 FROM Likes m WHERE m.user_id = 1 AND m.page_id = l.page_id
);
```

## Interview Syntax to Remember

```sql
-- UNDIRECTED EDGE: the target can be in EITHER column. Always handle both:
SELECT user2_id FROM Friendship WHERE user1_id = 1
UNION
SELECT user1_id FROM Friendship WHERE user2_id = 1

-- Or fold it into one scan with CASE:
SELECT CASE WHEN user1_id = 1 THEN user2_id ELSE user1_id END
FROM Friendship WHERE user1_id = 1 OR user2_id = 1

-- The three undirected-graph patterns now in this repo:
--   Q41  count per PERSON      -> UNION ALL both endpoints
--   Q70  group per PAIR        -> LEAST/GREATEST normalisation
--   Q95  neighbours of ONE node-> UNION of both directions   <- here

-- UNION (deduplicating) is right for the friend list: a duplicate friend
-- would multiply their liked pages. The outer DISTINCT would clean that
-- up anyway, but deduplicating early is cheaper and states the intent.

-- The exclusion is an ANTI-JOIN. NOT IN is safe here only because page_id
-- is part of a primary key and cannot be NULL; NOT EXISTS is the habit
-- to build (Q69).

-- This is literally a collaborative-filtering recommender in miniature:
-- "items liked by my neighbours that I have not engaged with". The same
-- query shape underlies people-you-may-know and product recommendations.
```

## Common Mistakes

- Reading friendships in one direction only, missing user 6 and page 33. This is the intended trap.
- Forgetting to exclude user 1's own likes, so page 88 appears.
- Omitting `DISTINCT` and listing page 77 twice.
- Using `UNION ALL` for the friend list, which can duplicate a friend if the pair is recorded both ways.
