# 61. Hopper Company Queries III

| | |
|---|---|
| **LeetCode** | [#1651](https://leetcode.com/problems/hopper-company-queries-iii/) |
| **Difficulty** | Hard |
| **Concept** | Forward-looking window frame (`CURRENT ROW AND 2 FOLLOWING`) |

---

## Problem

For each 3-month rolling window from Jan–Mar 2020 through Oct–Dec 2020, report the average ride distance and average ride duration, rounded to 2 decimals.

**The average is the 3-month total divided by 3** — not divided by the number of rides. Months with no rides count as 0.

Output `month` = the **first** month of each window, so months 1 through 10.

## Schema

**Drivers** — `driver_id` (PK), `join_date`
**Rides** — `ride_id` (PK), `user_id`, `requested_at`
**AcceptedRides** — `ride_id` (PK), `driver_id`, `ride_distance`, `ride_duration`

## Example

**Output** (first rows)

| month | average_ride_distance | average_ride_duration |
|---|---|---|
| 1 | 21.00 | 12.67 |
| 2 | 21.00 | 12.67 |
| 3 | 21.00 | 12.67 |
| … | … | … |

## Approach

The distinguishing feature versus every other rolling-window problem in this set: the window looks **forward**, not backward. Month 1's window is months 1, 2 and 3 — so the frame is `CURRENT ROW AND 2 FOLLOWING`.

Everything else follows Q60: build a 12-month spine so empty months contribute 0, total each month, then apply the frame and keep months 1–10.

Because empty months are already 0 rows in the spine, `AVG` over the frame divides by 3 automatically — exactly the "divide by 3, not by ride count" rule.

## Solution

```sql
WITH RECURSIVE months AS (
    SELECT 1 AS month
    UNION ALL
    SELECT month + 1 FROM months WHERE month < 12
),
monthly AS (
    SELECT m.month,
           IFNULL(SUM(a.ride_distance), 0) AS distance,
           IFNULL(SUM(a.ride_duration), 0) AS duration
    FROM months m
    LEFT JOIN Rides r
           ON MONTH(r.requested_at) = m.month
          AND YEAR(r.requested_at)  = 2020
    LEFT JOIN AcceptedRides a ON a.ride_id = r.ride_id
    GROUP BY m.month
)
SELECT month,
       ROUND(AVG(distance) OVER (ORDER BY month
                                 ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING), 2)
           AS average_ride_distance,
       ROUND(AVG(duration) OVER (ORDER BY month
                                 ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING), 2)
           AS average_ride_duration
FROM monthly
ORDER BY month
LIMIT 10;
```

## Interview Syntax to Remember

```sql
-- FORWARD-looking frame. Most rolling windows look back; this one looks ahead:
AVG(x) OVER (ORDER BY m ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING)   -- m, m+1, m+2
AVG(x) OVER (ORDER BY m ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)   -- m-2, m-1, m
AVG(x) OVER (ORDER BY m ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)   -- centred

-- Read the requested output label to decide which:
--   month = FIRST month of the window  -> look FORWARD
--   month = LAST  month of the window  -> look BACKWARD

-- Why AVG over the frame gives "divided by 3" for free: the spine
-- guarantees exactly 3 rows in every full window, including zero months.
-- Without the spine, missing months would shrink the frame and AVG would
-- divide by 1 or 2 - the classic wrong answer here.

-- The trailing windows for months 11 and 12 are incomplete (only 2 and 1
-- rows). LIMIT 10 discards them - the same "drop partial windows" idea as
-- Q40, handled by a LIMIT here because the spine order is known.

-- Two LEFT JOINs in sequence: spine -> Rides -> AcceptedRides. Every join
-- after a LEFT JOIN must also be LEFT, or the chain collapses to INNER.
```

## Common Mistakes

- Using a backward frame (`2 PRECEDING`), which reports Nov–Jan as month 1.
- Dividing by the ride count instead of 3 — the spec fixes the divisor.
- Skipping the month spine, so a month with no rides shrinks the window rather than contributing 0.
- Making the second join `INNER`, which silently drops the zero months you just built.
