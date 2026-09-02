# 55. Game Play Analysis III

| | |
|---|---|
| **LeetCode** | [#534](https://leetcode.com/problems/game-play-analysis-iii/) |
| **Difficulty** | Medium |
| **Concept** | Running total partitioned per entity |

---

## Problem

For each player and date, report the **total number of games played so far** by that player — the cumulative sum of `games_played` up to and including that date.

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
| 1 | 2 | 2016-05-02 | 6 |
| 1 | 3 | 2017-06-25 | 1 |
| 3 | 1 | 2016-03-02 | 0 |
| 3 | 4 | 2018-07-03 | 5 |

**Output**

| player_id | event_date | games_played_so_far |
|---|---|---|
| 1 | 2016-03-01 | 5 |
| 1 | 2016-05-02 | 11 |
| 1 | 2017-06-25 | 12 |
| 3 | 2016-03-02 | 0 |
| 3 | 2018-07-03 | 5 |

**Explanation:** player 1 accumulates 5 → 11 → 12. Player 3's counter restarts because `PARTITION BY` resets the running total per player.

## Approach

A textbook running total. The only decision is `PARTITION BY player_id`, which restarts the accumulation for each player rather than summing across the whole table.

Because `(player_id, event_date)` is the primary key there are no duplicate dates, so the default `RANGE` frame and an explicit `ROWS` frame agree here — but see the note below for why that is luck rather than design.

## Solution

```sql
SELECT player_id,
       event_date,
       SUM(games_played) OVER (
           PARTITION BY player_id
           ORDER BY event_date
       ) AS games_played_so_far
FROM Activity;
```

**Alternative — correlated subquery, the pre-window formulation:**

```sql
SELECT a.player_id,
       a.event_date,
       (SELECT SUM(b.games_played)
        FROM Activity b
        WHERE b.player_id = a.player_id
          AND b.event_date <= a.event_date) AS games_played_so_far
FROM Activity a;
```

## Interview Syntax to Remember

```sql
-- Running total, partitioned. The single most reused window idiom:
SUM(x) OVER (PARTITION BY key ORDER BY dt)

-- PARTITION BY resets the accumulator per group.
-- Drop it and you get one running total across the entire table:
SUM(x) OVER (ORDER BY dt)          -- global running total
SUM(x) OVER ()                     -- grand total on every row (no ORDER BY)

-- The implicit frame when you write ORDER BY without a frame clause is:
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
-- RANGE groups PEER rows (equal ORDER BY values) into one step. With
-- duplicate event_dates, all peers would be added at once. Here the PK
-- guarantees uniqueness, so it does not bite - but write ROWS when you
-- want strict row-by-row accumulation and duplicates are possible:
SUM(x) OVER (PARTITION BY k ORDER BY dt
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- Compare the shapes - this is the whole point of window functions:
SUM(x) ... GROUP BY k    -- collapses each group to ONE row
SUM(x) OVER (PARTITION BY k)  -- keeps EVERY row, attaches the aggregate
```

## Common Mistakes

- Omitting `PARTITION BY`, which accumulates across all players.
- Omitting `ORDER BY` inside `OVER()`, which turns the running total into a grand total repeated on every row.
- Using `GROUP BY player_id`, which collapses the per-date rows the question asks you to keep.
