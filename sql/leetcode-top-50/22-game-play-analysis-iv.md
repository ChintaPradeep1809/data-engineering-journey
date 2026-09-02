# 22. Game Play Analysis IV

| | |
|---|---|
| **LeetCode** | [#550](https://leetcode.com/problems/game-play-analysis-iv/) |
| **Difficulty** | Medium |
| **Concept** | Day-1 retention (first event + date offset) |

---

## Problem

Report the **fraction of players that logged in again the day after their first login**, rounded to 2 decimals. The denominator is the total number of players.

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
| 3 | 1 | 2016-03-02 | 0 |
| 3 | 4 | 2018-07-03 | 5 |

**Output**

| fraction |
|---|
| 0.33 |

**Explanation:** player 1 logged in on 03-01 and again on 03-02 → retained. Player 2 logged in once. Player 3's second login is two years later. So 1 of 3 = 0.33.

## Approach

This is **Day-1 retention**, one of the most-asked analytics questions in real interviews. Three steps:

1. Find each player's first login date.
2. Check whether a row exists for `first_login + 1 day`.
3. Divide the retained count by the **total distinct players** — note the denominator is all players, not just retained ones.

## Solution

```sql
SELECT ROUND(
           COUNT(DISTINCT a.player_id) * 1.0
           / (SELECT COUNT(DISTINCT player_id) FROM Activity)
       , 2) AS fraction
FROM Activity a
JOIN (
    SELECT player_id, MIN(event_date) AS first_login
    FROM Activity
    GROUP BY player_id
) f
  ON a.player_id  = f.player_id
 AND a.event_date = DATE_ADD(f.first_login, INTERVAL 1 DAY);
```

**Alternative — `LEAD`, which reads more naturally as "the next login":**

```sql
WITH ordered AS (
    SELECT player_id,
           event_date,
           LEAD(event_date) OVER (PARTITION BY player_id ORDER BY event_date) AS next_date,
           ROW_NUMBER()     OVER (PARTITION BY player_id ORDER BY event_date) AS rn
    FROM Activity
)
SELECT ROUND(
           COUNT(CASE WHEN rn = 1 AND DATEDIFF(next_date, event_date) = 1 THEN 1 END) * 1.0
           / COUNT(DISTINCT player_id)
       , 2) AS fraction
FROM ordered;
```

## Interview Syntax to Remember

```sql
-- Retention template - reuse this shape for D1 / D7 / D30:
JOIN (SELECT id, MIN(dt) AS first_dt FROM t GROUP BY id) f
  ON a.id = f.id
 AND a.dt = DATE_ADD(f.first_dt, INTERVAL 1 DAY)   -- swap 1 for 7 or 30

-- A derived table (subquery in FROM) MUST have an alias in MySQL:
FROM (SELECT ...) f          -- the `f` is mandatory

-- CTE form, generally preferred for readability:
WITH first_logins AS (SELECT ...)
SELECT ... FROM first_logins;

-- Numerator and denominator must be counted over different scopes here:
-- numerator   = retained players (after the join)
-- denominator = ALL players (independent scalar subquery)
```

## Common Mistakes

- Using `COUNT(*)` in the denominator, which counts *rows* rather than distinct players.
- Comparing against the previous **row** instead of `first_login + 1 day` — a player whose 2nd and 3rd logins are consecutive would be wrongly counted as retained.
- Placing the denominator inside the same join, where the join has already filtered out non-retained players.
