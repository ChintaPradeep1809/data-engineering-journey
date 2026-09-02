# 63. Find Median Given Frequency of Numbers

| | |
|---|---|
| **LeetCode** | [#571](https://leetcode.com/problems/find-median-given-frequency-of-numbers/) |
| **Difficulty** | Hard |
| **Concept** | Median over a **frequency-compressed** table |

---

## Problem

The table stores each number once with a frequency. Report the **median** of the decompressed dataset, rounded to one decimal place.

## Schema

**Numbers**

| Column | Type | Notes |
|---|---|---|
| num | int (PK) | the value |
| frequency | int | how many times it occurs |

## Example

**Input — Numbers**

| num | frequency |
|---|---|
| 0 | 7 |
| 1 | 1 |
| 2 | 3 |
| 3 | 1 |

**Output**

| median |
|---|
| 0.0 |

**Explanation:** decompressed, the data is `[0,0,0,0,0,0,0,1,2,2,2,3]` — 12 values. The median is the average of positions 6 and 7, both `0` → `0.0`.

## Approach

You cannot literally expand the rows (frequencies could be enormous), so work with **cumulative frequency** instead.

The elegant symmetric test: a value sits at the median if the running total from the **bottom** reaches at least half the count **and** the running total from the **top** also reaches at least half. For an even total that condition captures both middle values; for an odd total it captures exactly one. Averaging the survivors then handles both cases in one expression.

## Solution

```sql
WITH cum AS (
    SELECT num,
           SUM(frequency) OVER (ORDER BY num ASC)  AS running_asc,
           SUM(frequency) OVER (ORDER BY num DESC) AS running_desc,
           SUM(frequency) OVER ()                  AS total
    FROM Numbers
)
SELECT ROUND(AVG(num * 1.0), 1) AS median
FROM cum
WHERE running_asc  >= total / 2.0
  AND running_desc >= total / 2.0;
```

Walking the example (total = 12, half = 6):

| num | running_asc | running_desc | asc ≥ 6 | desc ≥ 6 |
|---|---|---|---|---|
| 0 | 7 | 12 | ✅ | ✅ |
| 1 | 8 | 5 | ✅ | ❌ |
| 2 | 11 | 4 | ✅ | ❌ |
| 3 | 12 | 1 | ✅ | ❌ |

Only `0` survives → median `0.0`.

## Interview Syntax to Remember

```sql
-- Three windows over the same rows, each with a different ORDER BY.
-- Nothing stops you varying the ordering per window - a key insight:
SUM(f) OVER (ORDER BY num ASC)    -- cumulative from the low end
SUM(f) OVER (ORDER BY num DESC)   -- cumulative from the high end
SUM(f) OVER ()                    -- grand total (no ORDER BY = whole partition)

-- The symmetric median test, and why it handles odd AND even:
WHERE running_asc >= total/2.0 AND running_desc >= total/2.0
-- odd  total: exactly one value satisfies both
-- even total: the two middle values satisfy both, and AVG averages them

-- Here the default RANGE frame is actually WANTED. With ORDER BY num and
-- no explicit frame, peers (equal num) are summed together - correct,
-- since each num appears once and carries its whole frequency.

-- Frequency tables are a compression scheme you WILL meet in real data
-- (histograms, aggregated event counts, pre-rolled fact tables).
-- The rule: never decompress. Work with cumulative sums instead.

-- ROUND(x, 1) and the * 1.0 cast guarantee 0.0 rather than integer 0.
```

## Common Mistakes

- Ignoring `frequency` and taking the median of the distinct `num` values (which would give `1.5` here).
- Using integer division for `total / 2`, which floors and misclassifies the boundary.
- Trying to expand rows with a recursive CTE — correct in principle, but it blows up on large frequencies and misses the intended technique.
- Returning `0` instead of `0.0`.
