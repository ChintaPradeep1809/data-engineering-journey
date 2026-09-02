# 77. Find Trending Hashtags

| | |
|---|---|
| **LeetCode** | [#3087](https://leetcode.com/problems/find-trending-hashtags/) |
| **Difficulty** | Medium |
| **Concept** | Extracting a token from free text with `SUBSTRING_INDEX` |

---

## Problem

Find the **top 3 trending hashtags** in **February 2024**. Each tweet contains exactly one hashtag. Order by count descending, then by hashtag descending.

## Schema

**Tweets**

| Column | Type |
|---|---|
| user_id | int |
| tweet_id | int (PK) |
| tweet_date | date |
| tweet | varchar |

## Example

**Input — Tweets**

| user_id | tweet_id | tweet | tweet_date |
|---|---|---|---|
| 135 | 13 | Enjoying a great start to the day! #HappyDay | 2024-02-01 |
| 136 | 14 | Another #HappyDay with good vibes! | 2024-02-03 |
| 137 | 15 | Productivity peaks! #WorkLife | 2024-02-04 |
| 138 | 16 | Exploring new tech frontiers. #TechLife | 2024-02-04 |
| 139 | 17 | Gratitude for today's moments. #HappyDay | 2024-02-05 |
| 140 | 18 | Innovation drives us. #TechLife | 2024-02-07 |
| 141 | 19 | Connecting with nature's serenity. #Nature | 2024-02-09 |

**Output**

| hashtag | hashtag_count |
|---|---|
| #HappyDay | 3 |
| #TechLife | 2 |
| #WorkLife | 1 |

**Explanation:** `#WorkLife` and `#Nature` both have count 1, so the descending hashtag sort breaks the tie — `#WorkLife` > `#Nature` alphabetically, so it takes the third slot.

## Approach

The hashtag can sit anywhere in the tweet, including at the end with no trailing space. `SUBSTRING_INDEX` handles this cleanly with a two-step extraction:

1. `SUBSTRING_INDEX(tweet, '#', -1)` — everything **after the last** `#`.
2. `SUBSTRING_INDEX(<that>, ' ', 1)` — everything **before the first** space.

Nesting them isolates the hashtag word whether it is mid-sentence or terminal. Then prepend the `#` back on, since step 1 stripped it.

## Solution

```sql
SELECT CONCAT('#', SUBSTRING_INDEX(SUBSTRING_INDEX(tweet, '#', -1), ' ', 1)) AS hashtag,
       COUNT(*) AS hashtag_count
FROM Tweets
WHERE tweet_date >= '2024-02-01'
  AND tweet_date <= '2024-02-29'
GROUP BY hashtag
ORDER BY hashtag_count DESC, hashtag DESC
LIMIT 3;
```

**Alternative — regex extraction (MySQL 8+), more explicit about the token shape:**

```sql
SELECT REGEXP_SUBSTR(tweet, '#[A-Za-z0-9_]+') AS hashtag,
       COUNT(*) AS hashtag_count
FROM Tweets
WHERE tweet_date BETWEEN '2024-02-01' AND '2024-02-29'
GROUP BY hashtag
ORDER BY hashtag_count DESC, hashtag DESC
LIMIT 3;
```

## Interview Syntax to Remember

```sql
-- SUBSTRING_INDEX - MySQL's delimiter-based extractor. Very handy:
SUBSTRING_INDEX(str, delim, n)
--   n > 0  -> everything BEFORE the nth delimiter from the LEFT
--   n < 0  -> everything AFTER  the nth delimiter from the RIGHT
SUBSTRING_INDEX('a.b.c', '.',  1)  -- 'a'
SUBSTRING_INDEX('a.b.c', '.', -1)  -- 'c'
SUBSTRING_INDEX('a.b.c', '.',  2)  -- 'a.b'

-- NESTING the two directions extracts the middle token - the key idiom:
SUBSTRING_INDEX(SUBSTRING_INDEX(s, '#', -1), ' ', 1)
-- If the delimiter is ABSENT, SUBSTRING_INDEX returns the WHOLE string
-- rather than NULL or '', which is why a terminal hashtag works with no
-- special case.

-- Other engines:
SPLIT_PART(s, '#', 2)             -- PostgreSQL (1-based part number)
REGEXP_SUBSTR(s, '#[A-Za-z0-9_]+')-- MySQL 8+, Oracle, Snowflake
SUBSTRING(s FROM '#[A-Za-z0-9_]+')-- PostgreSQL regex extraction

-- GROUP BY on a computed alias works in MySQL; elsewhere repeat the
-- expression or wrap it in a CTE.

-- 2024 is a LEAP YEAR - February has 29 days. Hardcoding '2024-02-28'
-- silently drops a day. The safer, leap-proof habit is a half-open range:
WHERE tweet_date >= '2024-02-01' AND tweet_date < '2024-03-01'

-- The tie-break is DESC on the hashtag, which is unusual - most problems
-- break ties ascending. Read it rather than assuming.
```

## Common Mistakes

- Using `SUBSTRING_INDEX(tweet, '#', 1)`, which returns the text *before* the hashtag.
- Forgetting to re-add the `#` prefix after extraction.
- Ending February at the 28th and missing leap-day tweets.
- Sorting the tie-break ascending and returning `#Nature` instead of `#WorkLife`.
