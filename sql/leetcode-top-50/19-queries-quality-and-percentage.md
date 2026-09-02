# 19. Queries Quality and Percentage

| | |
|---|---|
| **LeetCode** | [#1211](https://leetcode.com/problems/queries-quality-and-percentage/) |
| **Difficulty** | Easy |
| **Concept** | Two aggregates in one pass, `AVG` over `CASE` |

---

## Problem

For each `query_name` report:

- **quality** — the average of `rating / position`
- **poor_query_percentage** — the percentage of queries with `rating < 3`

Both rounded to 2 decimals.

## Schema

**Queries**

| Column | Type |
|---|---|
| query_name | varchar (nullable) |
| result | varchar |
| position | int (1–500) |
| rating | int (≤ 500) |

## Example

**Input — Queries**

| query_name | result | position | rating |
|---|---|---|---|
| Dog | Golden Retriever | 1 | 5 |
| Dog | German Shepherd | 2 | 5 |
| Dog | Mule | 200 | 1 |
| Cat | Shirazi | 5 | 2 |
| Cat | Siamese | 3 | 3 |
| Cat | Sphynx | 7 | 4 |

**Output**

| query_name | quality | poor_query_percentage |
|---|---|---|
| Dog | 2.50 | 33.33 |
| Cat | 0.66 | 33.33 |

**Explanation:** Dog quality = `(5/1 + 5/2 + 1/200) / 3 = 2.50`. One of Dog's 3 rows has rating < 3 → 33.33%.

## Approach

Both measures come from a single `GROUP BY` pass. Quality is a per-row ratio averaged afterwards — **not** a ratio of sums. The poor percentage reuses the `AVG(CASE ...) * 100` rate idiom from Q14.

## Solution

```sql
SELECT query_name,
       ROUND(AVG(rating * 1.0 / position), 2) AS quality,
       ROUND(AVG(CASE WHEN rating < 3 THEN 1 ELSE 0 END) * 100, 2) AS poor_query_percentage
FROM Queries
WHERE query_name IS NOT NULL
GROUP BY query_name;
```

**Alternative — `SUM`/`COUNT` form of the percentage:**

```sql
SELECT query_name,
       ROUND(AVG(rating * 1.0 / position), 2) AS quality,
       ROUND(SUM(CASE WHEN rating < 3 THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2)
           AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```

## Interview Syntax to Remember

```sql
-- Average of ratios vs ratio of averages - NOT the same number:
AVG(a / b)        -- per-row ratio, then averaged   <- what this problem wants
SUM(a) / SUM(b)   -- aggregate first, then divide   <- a weighted average

-- Two aggregates over the same group cost one pass; no self join needed.

-- The percentage idiom:
AVG(CASE WHEN cond THEN 1 ELSE 0 END) * 100
SUM(CASE WHEN cond THEN 1 ELSE 0 END) * 100.0 / COUNT(*)

-- GROUP BY treats all NULLs as ONE group (unlike = comparison, where
-- NULL = NULL is UNKNOWN). If NULL keys should not appear, filter in WHERE.
```

## Common Mistakes

- Writing `SUM(rating) / SUM(position)`, which is a different statistic entirely.
- Integer division on `rating / position` — without `* 1.0` this floors to 0 in strict engines, making every quality `0.00`.
- Overlooking that `query_name` is nullable, so a stray `NULL` group can appear.
