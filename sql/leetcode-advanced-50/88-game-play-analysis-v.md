# 88. Game Play Analysis V

| | |
|---|---|
| **LeetCode** | [#1097](https://leetcode.com/problems/game-play-analysis-v/) |
| **Difficulty** | Hard |
| **Concept** | **Cohort retention** — install-date cohorts with a day-1 rate |

---

## Problem

The **install date** of a player is the first login date. Define **Day 1 retention** for an install date as: of the players who installed on that date, the fraction who logged in **again the day after** installing, rounded to 2 decimals.

Report the install date, the number of players who installed that day, and the Day 1 retention.

## Schema

**Activity**

| Column | Type |
|---|---|
| player_id | int |
| device_id | int |
| event_date | date |
| games_played | int |

> `(player_id, event_date)` is the primary key.

## Example

**Input — Activity**

| player_id | device_id | event_date | games_played |
|---|---|---|---|
| 1 | 2 | 2016-03-01 | 5 |
| 1 | 2 | 2016-03-02 | 6 |
| 2 | 3 | 2017-06-25 | 1 |
| 3 | 1 | 2016-03-01 | 0 |
| 3 | 4 | 2016-07-03 | 5 |

**Output**

| install_dt | installs | Day1_retention |
|---|---|---|
| 2016-03-01 | 2 | 0.50 |
| 2017-06-25 | 1 | 0.00 |

**Explanation:** on 2016-03-01, two players installed (1 and 3). Player 1 returned on 03-02; player 3's next login is in July. So retention is 1/2 = **0.50**.

## Approach

This is **cohort analysis**, the single most valuable analytics pattern in the list — and Q22 is its simpler cousin (one global number rather than a per-cohort breakdown).

Three steps:

1. **Assign each player to a cohort** — their install date, `MIN(event_date)`.
2. **Test the retention event** — does a login exist at `install_date + 1 day`?
3. **Aggregate by cohort**, counting installs and averaging the 0/1 retention flag.

The `AVG(CASE...)` rate idiom from Q14 does step 3 in one expression.

## Solution

```sql
WITH installs AS (
    SELECT player_id,
           MIN(event_date) AS install_dt
    FROM Activity
    GROUP BY player_id
)
SELECT i.install_dt,
       COUNT(*) AS installs,
       ROUND(AVG(CASE WHEN a.event_date IS NOT NULL THEN 1 ELSE 0 END), 2)
           AS Day1_retention
FROM installs i
LEFT JOIN Activity a
       ON a.player_id  = i.player_id
      AND a.event_date = DATE_ADD(i.install_dt, INTERVAL 1 DAY)
GROUP BY i.install_dt
ORDER BY i.install_dt;
```

## Interview Syntax to Remember

```sql
-- COHORT ANALYSIS TEMPLATE. Reuse this shape for D1/D7/D30, and for
-- revenue or engagement cohorts by swapping the measure:
WITH cohort AS (                      -- 1. assign each entity to a cohort
    SELECT id, MIN(dt) AS cohort_dt FROM events GROUP BY id
)
SELECT c.cohort_dt,
       COUNT(*) AS cohort_size,       -- 3. cohort denominator
       ROUND(AVG(CASE WHEN e.dt IS NOT NULL THEN 1 ELSE 0 END), 2) AS retention
FROM cohort c
LEFT JOIN events e                    -- 2. did the retention event happen?
       ON e.id = c.id
      AND e.dt = DATE_ADD(c.cohort_dt, INTERVAL 1 DAY)   -- swap 1 for 7 or 30
GROUP BY c.cohort_dt;

-- The LEFT JOIN is load-bearing. An INNER JOIN would drop non-returning
-- players entirely, so every cohort would report 1.00 retention. This is
-- the classic silent failure in retention queries - always sanity-check
-- that a cohort can score 0.00.

-- COUNT(*) is correct for the denominator because `installs` already has
-- exactly one row per player. Verify that before trusting COUNT(*).

-- Q22 vs Q88 - same data, different grain:
--   Q22: one overall D1 retention number
--   Q88: D1 retention PER INSTALL COHORT   <- what analytics teams build
-- Extending Q88 to a full cohort GRID (cohort x day-offset) is the
-- natural follow-up: cross join the cohorts to a day-offset spine, then
-- LEFT JOIN the events. Be ready to describe that.

-- Naming: install/signup date = the cohort key; days since install =
-- the "age" axis. Interviewers use these words - use them back.
```

## Common Mistakes

- Using `INNER JOIN` and reporting 1.00 retention for every cohort.
- Comparing against the player's *next* login rather than `install + 1 day` — a player whose second login is a week later must count as not retained.
- Grouping by `player_id` instead of the cohort date.
- Counting distinct returning players in the denominator rather than all installs.
