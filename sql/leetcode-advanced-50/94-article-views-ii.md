# 94. Article Views II

| | |
|---|---|
| **LeetCode** | [#1149](https://leetcode.com/problems/article-views-ii/) |
| **Difficulty** | Medium |
| **Concept** | `HAVING COUNT(DISTINCT ...)` on a composite group |

---

## Problem

Find all the people who viewed **more than one article on the same date**. Return their ids as `id`, sorted ascending.

## Schema

**Views**

| Column | Type |
|---|---|
| article_id | int |
| author_id | int |
| viewer_id | int |
| view_date | date |

> No primary key — the table may contain duplicate rows.

## Example

**Input — Views**

| article_id | author_id | viewer_id | view_date |
|---|---|---|---|
| 1 | 3 | 5 | 2019-08-01 |
| 3 | 4 | 5 | 2019-08-01 |
| 1 | 3 | 6 | 2019-08-02 |
| 2 | 7 | 7 | 2019-08-01 |
| 2 | 7 | 6 | 2019-08-02 |

**Output**

| id |
|---|
| 5 |

**Explanation:** viewer 5 read articles 1 **and** 3 on 2019-08-01 → qualifies. Viewer 6 read two articles, but on **different** dates, so they do not.

## Approach

The grouping key is the pair `(viewer_id, view_date)` — not the viewer alone. That composite grouping is the whole idea: "on the same date" means the date belongs in the `GROUP BY`, not in a filter.

Then `COUNT(DISTINCT article_id) > 1`, with `DISTINCT` because the table permits duplicate rows and a viewer reading the same article twice in a day does not count.

Finally an outer `DISTINCT`, since one viewer could qualify on several different dates.

## Solution

```sql
SELECT DISTINCT viewer_id AS id
FROM Views
GROUP BY viewer_id, view_date
HAVING COUNT(DISTINCT article_id) > 1
ORDER BY id;
```

**Alternative — the grouping and the deduplication separated, which is clearer to read:**

```sql
SELECT DISTINCT id
FROM (
    SELECT viewer_id AS id
    FROM Views
    GROUP BY viewer_id, view_date
    HAVING COUNT(DISTINCT article_id) > 1
) t
ORDER BY id;
```

## Interview Syntax to Remember

```sql
-- COMPOSITE GROUP BY. "Per X per Y" always means both columns in the key:
GROUP BY viewer_id, view_date        -- one group per viewer PER DAY
GROUP BY viewer_id                   -- one group per viewer, ALL TIME
-- Grouping by the viewer alone answers "read >1 article ever", which
-- would wrongly include viewer 6. Reading the grain out of the wording
-- is the actual exercise here.

-- SELECT DISTINCT applied ON TOP of a GROUP BY is legal and does what you
-- want: GROUP BY collapses to (viewer, date) rows, then DISTINCT collapses
-- those to unique viewers. Execution order makes it work:
--   GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY

-- COUNT(DISTINCT article_id) vs COUNT(*):
--   COUNT(*)                 -- counts view EVENTS; duplicate rows inflate it
--   COUNT(DISTINCT article)  -- counts distinct ARTICLES   <- correct
-- The problem says duplicate rows are possible, which is an explicit hint
-- that DISTINCT is required.

-- Q04 vs Q94, same table, different question:
--   Q04: author viewed their OWN article   -> WHERE author_id = viewer_id
--   Q94: >1 article on the SAME DAY        -> GROUP BY viewer, date + HAVING
```

## Common Mistakes

- Grouping by `viewer_id` only, which returns viewer 6 as well.
- Using `COUNT(*) > 1`, which counts duplicate rows for the same article as two articles.
- Omitting the outer `DISTINCT` and listing a viewer once per qualifying date.
- Returning `viewer_id` without the `id` alias the judge expects.
