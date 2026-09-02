# 35. Last Person to Fit in the Bus

| | |
|---|---|
| **LeetCode** | [#1204](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) |
| **Difficulty** | Medium |
| **Concept** | Running total (`SUM() OVER`) with a threshold |

---

## Problem

People board a bus in `turn` order. The bus has a weight limit of **1000 kg**. Find the name of the **last person** who can board without exceeding the limit.

## Schema

**Queue**

| Column | Type |
|---|---|
| person_id | int (PK) |
| person_name | varchar |
| weight | int |
| turn | int |

> `turn` values are unique, from 1 to n.

## Example

**Input — Queue**

| person_id | person_name | weight | turn |
|---|---|---|---|
| 5 | Alice | 250 | 1 |
| 4 | Bob | 175 | 5 |
| 3 | Alex | 350 | 2 |
| 6 | John Cena | 400 | 3 |
| 1 | Winston | 500 | 6 |
| 2 | Marie | 200 | 4 |

**Output**

| person_name |
|---|
| John Cena |

**Explanation:** cumulative weights by turn are 250, 600, 1000, 1200, … John Cena's boarding brings the total to exactly 1000, which is allowed. Marie would push it to 1200.

## Approach

Compute a **running total** of weight ordered by `turn`, keep the rows where it stays within 1000, and take the one with the largest running total.

The key detail: once someone is too heavy, everyone after them is skipped too — the problem does not let a lighter later person squeeze in. Taking the max running total under the limit naturally gives the last person before the first overflow.

## Solution

```sql
SELECT person_name
FROM (
    SELECT person_name,
           SUM(weight) OVER (ORDER BY turn) AS cum_weight
    FROM Queue
) t
WHERE cum_weight <= 1000
ORDER BY cum_weight DESC
LIMIT 1;
```

**Alternative — correlated subquery, if window functions are disallowed:**

```sql
SELECT q1.person_name
FROM Queue q1
WHERE (SELECT SUM(q2.weight) FROM Queue q2 WHERE q2.turn <= q1.turn) <= 1000
ORDER BY q1.turn DESC
LIMIT 1;
```

## Interview Syntax to Remember

```sql
-- Running total. This is THE cumulative-sum idiom:
SUM(weight) OVER (ORDER BY turn)

-- It is shorthand for an explicit frame:
SUM(weight) OVER (ORDER BY turn
                  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- Window frame vocabulary - know these five phrases:
UNBOUNDED PRECEDING     -- start of the partition
n PRECEDING             -- n rows back
CURRENT ROW
n FOLLOWING
UNBOUNDED FOLLOWING     -- end of the partition

-- ROWS vs RANGE - a real trap:
--   ROWS  counts physical rows
--   RANGE groups PEER rows (equal ORDER BY values) into the same frame
-- The DEFAULT when you write ORDER BY without a frame is
-- RANGE UNBOUNDED PRECEDING AND CURRENT ROW. With ties in the ORDER BY
-- column, RANGE includes all peers and your running total jumps.
-- Here `turn` is unique, so ROWS and RANGE agree.

-- Aggregate + OVER = window function: it keeps every row instead of
-- collapsing them the way GROUP BY does.
```

## Common Mistakes

- Using `MAX(cum_weight)` in an aggregate without carrying `person_name` along, then trying to select the name.
- Assuming the answer is the last row `<= 1000` by turn. It is, but only because the running total is monotonically increasing (all weights are positive) — worth stating rather than assuming.
- Writing `SUM(weight) OVER ()` with no `ORDER BY`, which gives the grand total on every row instead of a running one.
