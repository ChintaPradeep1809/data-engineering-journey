# 84. Number of Transactions per Visit

| | |
|---|---|
| **LeetCode** | [#1336](https://leetcode.com/problems/number-of-transactions-per-visit/) |
| **Difficulty** | Hard |
| **Concept** | Building a histogram, including empty buckets |

---

## Problem

Report how many visits involved 0 transactions, how many involved 1, how many involved 2, and so on — **up to the maximum number of transactions in any single visit**, including counts with **zero** visits. Order by `transactions_count`.

## Schema

**Visits**

| Column | Type |
|---|---|
| user_id | int |
| visit_date | date |

> `(user_id, visit_date)` is the primary key.

**Transactions**

| Column | Type |
|---|---|
| user_id | int |
| transaction_date | date |
| amount | int |

> No primary key — several transactions can occur on one visit.

## Example

**Input — Visits:** 10 visits, including `(1, 2020-01-01)`, `(9, 2020-01-25)`, `(8, 2020-01-28)` …

**Input — Transactions:** 8 rows, including **three** for user 9 on 2020-01-25.

**Output**

| transactions_count | visits_count |
|---|---|
| 0 | 4 |
| 1 | 5 |
| 2 | 0 |
| 3 | 1 |

**Explanation:** four visits had no transaction, five had exactly one, **none had exactly two**, and one (user 9) had three. The `2` row must still appear with 0.

## Approach

A histogram with **no gaps**, which needs three stages:

1. **Per-visit transaction counts.** `LEFT JOIN` visits to the per-(user, date) transaction counts, so a visit with no transactions scores 0.
2. **A bucket spine** running 0 to the observed maximum — recursive CTE again, because `GROUP BY` cannot produce the empty `2` bucket (Q36's lesson).
3. **`LEFT JOIN` the counts onto the spine** and count.

Note the join key is `(user_id, date)` — a visit is identified by both, not by user alone.

## Solution

```sql
WITH per_visit AS (
    SELECT v.user_id,
           v.visit_date,
           COUNT(t.user_id) AS cnt
    FROM Visits v
    LEFT JOIN Transactions t
           ON t.user_id = v.user_id
          AND t.transaction_date = v.visit_date
    GROUP BY v.user_id, v.visit_date
),
buckets AS (
    WITH RECURSIVE s AS (
        SELECT 0 AS n
        UNION ALL
        SELECT n + 1 FROM s WHERE n < (SELECT MAX(cnt) FROM per_visit)
    )
    SELECT n FROM s
)
SELECT b.n AS transactions_count,
       COUNT(pv.user_id) AS visits_count
FROM buckets b
LEFT JOIN per_visit pv ON pv.cnt = b.n
GROUP BY b.n
ORDER BY b.n;
```

> MySQL requires `WITH RECURSIVE` at the start of the statement. If the nested form is rejected, hoist it:

```sql
WITH RECURSIVE s AS (
    SELECT 0 AS n
    UNION ALL
    SELECT n + 1 FROM s
    WHERE n < (SELECT MAX(c) FROM (
            SELECT COUNT(*) AS c FROM Transactions GROUP BY user_id, transaction_date
        ) x)
),
per_visit AS (
    SELECT v.user_id, v.visit_date, COUNT(t.user_id) AS cnt
    FROM Visits v
    LEFT JOIN Transactions t
           ON t.user_id = v.user_id AND t.transaction_date = v.visit_date
    GROUP BY v.user_id, v.visit_date
)
SELECT s.n AS transactions_count, COUNT(pv.user_id) AS visits_count
FROM s
LEFT JOIN per_visit pv ON pv.cnt = s.n
GROUP BY s.n
ORDER BY s.n;
```

## Interview Syntax to Remember

```sql
-- HISTOGRAMS ALWAYS NEED A SPINE. GROUP BY can only emit buckets that
-- exist in the data, so the empty `2` bucket must be manufactured.
-- Third appearance of this rule: Q36 (categories), Q60 (months), Q84 (counts).

-- Note the spine starts at 0, not 1 - "zero transactions" is a real bucket
-- and it is the largest one here.

-- COUNT(col) vs COUNT(*), twice in one query and for different reasons:
COUNT(t.user_id)   -- per_visit:  0 for a visit with no transactions
COUNT(pv.user_id)  -- final:      0 for a bucket with no visits
-- COUNT(*) would return 1 in both places. This single distinction is
-- responsible for more wrong answers than any other in SQL interviews.

-- A visit is identified by (user_id, visit_date) - BOTH columns. Joining
-- on user_id alone would attach every one of a user's transactions to
-- every one of their visits, multiplying rows.

-- Nested CTEs: MySQL wants RECURSIVE declared on the OUTERMOST WITH.
-- When in doubt, hoist the recursive CTE to the top level - it is also
-- easier to read.

-- Bucketing a continuous measure instead of a discrete count uses the same
-- spine idea with a range join:
LEFT JOIN facts f ON f.value >= b.lo AND f.value < b.hi
```

## Common Mistakes

- Deriving the bucket list from the data, which drops the `2` row.
- Starting the spine at 1 and losing the zero-transaction bucket.
- Using `COUNT(*)` in either aggregation and turning zeros into ones.
- Joining transactions to visits on `user_id` only, inflating the per-visit counts.
