# 96. Leetcodify Similar Friends

| | |
|---|---|
| **LeetCode** | [#1919](https://leetcode.com/problems/leetcodify-similar-friends/) |
| **Difficulty** | Hard |
| **Concept** | Self join on a composite key + `HAVING COUNT(DISTINCT)` threshold |

---

## Problem

Two users are **similar friends** if they listened to **at least three distinct songs on the same day**. Report the pairs `(user1_id, user2_id)`.

## Schema

**Listens**

| Column | Type |
|---|---|
| user_id | int |
| song_id | int |
| day | date |

> No primary key — the same user can play the same song several times a day.

**Friendship**

| Column | Type |
|---|---|
| user1_id | int |
| user2_id | int |

> `(user1_id, user2_id)` is the primary key, and `user1_id < user2_id`.

## Example

**Input — Listens** (abridged)

| user_id | song_id | day |
|---|---|---|
| 1 | 10 | 2021-03-15 |
| 1 | 11 | 2021-03-15 |
| 1 | 12 | 2021-03-15 |
| 2 | 10 | 2021-03-15 |
| 2 | 11 | 2021-03-15 |
| 2 | 12 | 2021-03-15 |
| 3 | 10 | 2021-03-15 |
| 3 | 11 | 2021-03-15 |

**Output**

| user1_id | user2_id |
|---|---|
| 1 | 2 |

**Explanation:** users 1 and 2 shared songs 10, 11 and 12 on 2021-03-15 — three distinct songs. User 3 shared only two with each of them, so no pair involving 3 qualifies.

## Approach

Self join `Listens` to itself matching on **both** `song_id` and `day`, with `a.user_id < b.user_id` to produce each pair once and to exclude self-pairs.

Then group by `(user1, user2, day)` — the "same day" requirement puts the day in the key — and require `COUNT(DISTINCT song_id) >= 3`.

`DISTINCT` is essential: the table permits repeat plays, and three plays of one song must not count as three songs.

The outer `DISTINCT` collapses pairs that qualify on more than one day.

## Solution

```sql
SELECT DISTINCT a.user_id AS user1_id,
                b.user_id AS user2_id
FROM Listens a
JOIN Listens b
  ON a.song_id = b.song_id
 AND a.day     = b.day
 AND a.user_id < b.user_id
GROUP BY a.user_id, b.user_id, a.day
HAVING COUNT(DISTINCT a.song_id) >= 3;
```

**Alternative — deduplicate first, which is usually faster because it shrinks the self join:**

```sql
WITH plays AS (
    SELECT DISTINCT user_id, song_id, day FROM Listens
)
SELECT DISTINCT a.user_id AS user1_id, b.user_id AS user2_id
FROM plays a
JOIN plays b
  ON a.song_id = b.song_id AND a.day = b.day AND a.user_id < b.user_id
GROUP BY a.user_id, b.user_id, a.day
HAVING COUNT(*) >= 3;
```

## Interview Syntax to Remember

```sql
-- SELF JOIN ON A COMPOSITE KEY to find co-occurrence:
ON a.song_id = b.song_id AND a.day = b.day AND a.user_id < b.user_id

-- The `<` predicate does TWO jobs at once, and this is the idiom to know:
--   1. removes self-pairs   (a.user_id = b.user_id)
--   2. emits each pair ONCE (1,2) but never (2,1)
-- Using <> instead would produce BOTH orderings and double the output.
-- It also matches the Friendship convention that user1_id < user2_id.

-- COUNT(DISTINCT ...) with a threshold - the "at least N in common" shape:
GROUP BY a.user_id, b.user_id, a.day
HAVING COUNT(DISTINCT a.song_id) >= 3

-- The day is in the GROUP BY because the requirement is "3 songs on the
-- SAME day", not "3 songs ever". Drop it and users who overlap slowly
-- across months would wrongly qualify. (Same grain lesson as Q94.)

-- Deduplicating BEFORE the self join is a real optimisation: a self join
-- on a table with repeats produces a cartesian blow-up per (song, day).
-- Shrinking the input first then allows plain COUNT(*).

-- This is a CO-OCCURRENCE / SIMILARITY query - the same shape as
-- market-basket analysis ("customers who bought both A and B"), document
-- similarity, and collaborative filtering.

-- The outer DISTINCT handles pairs qualifying on multiple days.
```

## Common Mistakes

- Using `a.user_id <> b.user_id` and emitting each pair twice.
- Omitting `COUNT(DISTINCT ...)` so repeat plays of one song inflate the count to three.
- Leaving `day` out of the `GROUP BY`, which counts shared songs across all time.
- Forgetting the outer `DISTINCT` and repeating a pair that matched on several days.
