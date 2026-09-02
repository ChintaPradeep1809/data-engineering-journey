# 10. Average Time of Process per Machine

| | |
|---|---|
| **LeetCode** | [#1661](https://leetcode.com/problems/average-time-of-process-per-machine/) |
| **Difficulty** | Easy |
| **Concept** | Self join on a status column, conditional aggregation |

---

## Problem

Each process has a `start` row and an `end` row. Find the **average processing time** per machine, rounded to 3 decimal places.

## Schema

**Activity**

| Column | Type | Notes |
|---|---|---|
| machine_id | int | |
| process_id | int | |
| activity_type | enum | `'start'` or `'end'` |
| timestamp | float | seconds |

> `(machine_id, process_id, activity_type)` is the primary key. Every process has exactly one `start` and one `end`.

## Example

**Input — Activity**

| machine_id | process_id | activity_type | timestamp |
|---|---|---|---|
| 0 | 0 | start | 0.712 |
| 0 | 0 | end | 1.520 |
| 0 | 1 | start | 3.140 |
| 0 | 1 | end | 4.120 |
| 1 | 0 | start | 0.550 |
| 1 | 0 | end | 1.550 |
| 1 | 1 | start | 0.430 |
| 1 | 1 | end | 1.420 |

**Output**

| machine_id | processing_time |
|---|---|
| 0 | 0.894 |
| 1 | 0.995 |

**Explanation:** machine 0 runs took 0.808 and 0.980 seconds; their average is 0.894.

## Approach

Two equally good routes:

1. **Self join** — pair each `start` row with its matching `end` row on `(machine_id, process_id)`, subtract, average.
2. **Conditional aggregation** — in one pass, sum the `end` timestamps and subtract the sum of `start` timestamps, then divide by the number of processes. This avoids the join entirely and is the faster pattern on large tables.

## Solution

```sql
SELECT a.machine_id,
       ROUND(AVG(b.timestamp - a.timestamp), 3) AS processing_time
FROM Activity a
JOIN Activity b
  ON a.machine_id = b.machine_id
 AND a.process_id = b.process_id
 AND a.activity_type = 'start'
 AND b.activity_type = 'end'
GROUP BY a.machine_id;
```

**Alternative — single pass, no join:**

```sql
SELECT machine_id,
       ROUND(
           (  SUM(CASE WHEN activity_type = 'end'   THEN timestamp ELSE 0 END)
            - SUM(CASE WHEN activity_type = 'start' THEN timestamp ELSE 0 END)
           ) / COUNT(DISTINCT process_id)
       , 3) AS processing_time
FROM Activity
GROUP BY machine_id;
```

> Watch the parentheses in that second form: the subtraction must be bracketed as a unit before dividing, and `ROUND(..., 3)` wraps the whole division.

## Interview Syntax to Remember

```sql
-- Extra predicates belong in ON when they define the pairing
JOIN Activity b
  ON a.process_id = b.process_id
 AND b.activity_type = 'end'      -- part of the match, so it goes in ON

-- Conditional aggregation: the workhorse pivot idiom
SUM(CASE WHEN cond THEN val ELSE 0 END)
COUNT(CASE WHEN cond THEN 1 END)    -- ELSE NULL is implicit; NULLs are not counted
AVG(CASE WHEN cond THEN val END)    -- averages only the matching rows

ROUND(number, decimals)             -- ROUND(3.14159, 3) -> 3.142
```

## Common Mistakes

- Averaging before subtracting, or dividing by `COUNT(*)` (which double-counts, since each process contributes two rows).
- Forgetting `ROUND(..., 3)` — the judge compares exact decimal output.
- Placing `b.activity_type = 'end'` in `WHERE` on a `LEFT JOIN`, which quietly converts it back into an inner join. (Harmless with `INNER JOIN` here, but a habit worth breaking.)
