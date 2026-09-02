# 92. Tournament Winners

| | |
|---|---|
| **LeetCode** | [#1194](https://leetcode.com/problems/tournament-winners/) |
| **Difficulty** | Hard |
| **Concept** | Unpivot both sides of an event, aggregate, then top-1 per group |

---

## Problem

The winner of each group is the player with the **highest total score** across all their matches. If there is a tie, the winner is the player with the **lowest id**. Report the group id and the winner's player id.

## Schema

**Players**

| Column | Type |
|---|---|
| player_id | int (PK) |
| group_id | int |

**Matches**

| Column | Type |
|---|---|
| match_id | int (PK) |
| first_player | int |
| second_player | int |
| first_score | int |
| second_score | int |

> Both players in a match always belong to the same group.

## Example

**Input — Players**

| player_id | group_id |
|---|---|
| 15 | 1 |
| 25 | 1 |
| 30 | 1 |
| 45 | 1 |
| 10 | 2 |
| 35 | 2 |
| 50 | 2 |
| 20 | 3 |
| 40 | 3 |

**Input — Matches**

| match_id | first_player | second_player | first_score | second_score |
|---|---|---|---|---|
| 1 | 15 | 45 | 3 | 0 |
| 2 | 30 | 25 | 1 | 2 |
| 3 | 30 | 15 | 2 | 0 |
| 4 | 40 | 20 | 5 | 2 |
| 5 | 35 | 50 | 1 | 1 |

**Output**

| group_id | player_id |
|---|---|
| 1 | 15 |
| 2 | 35 |
| 3 | 40 |

**Explanation:** in group 1, player 15 scores 3+0 = 3 and player 30 scores 1+2 = 3 — a tie, broken by the lower id, so **15** wins. In group 2, players 35 and 50 both score 1, so 35 wins on id.

## Approach

A player's score is spread across **two columns** depending on whether they were listed first or second. So step one is to **unpivot the match into player-score events** with `UNION ALL` (the Q41/Q87 pattern), giving one row per player per match.

Then it is: sum per player → join to their group → pick the top per group with the tie-break.

The tie-break is the crux: `ORDER BY total DESC, player_id ASC` inside `ROW_NUMBER()`, which resolves ties deterministically in one step.

## Solution

```sql
WITH scores AS (
    SELECT first_player  AS player_id, first_score  AS score FROM Matches
    UNION ALL
    SELECT second_player AS player_id, second_score AS score FROM Matches
),
totals AS (
    SELECT p.group_id,
           s.player_id,
           SUM(s.score) AS total
    FROM scores s
    JOIN Players p ON p.player_id = s.player_id
    GROUP BY p.group_id, s.player_id
),
ranked AS (
    SELECT group_id, player_id,
           ROW_NUMBER() OVER (PARTITION BY group_id
                              ORDER BY total DESC, player_id ASC) AS rn
    FROM totals
)
SELECT group_id, player_id
FROM ranked
WHERE rn = 1
ORDER BY group_id;
```

## Interview Syntax to Remember

```sql
-- UNPIVOT both sides of a two-sided event. This shape recurs constantly
-- (matches, calls, transfers, trades, sender/receiver messages):
SELECT first_player  AS player, first_score  AS score FROM Matches
UNION ALL
SELECT second_player,           second_score          FROM Matches;

-- UNION ALL is mandatory: two players can score the same in the same
-- match (match 5: 1-1), and UNION would collapse those into one row and
-- lose a player's points entirely.

-- TIE-BREAKING inside a window's ORDER BY - the clean way:
ROW_NUMBER() OVER (PARTITION BY group_id ORDER BY total DESC, player_id ASC)
-- The second sort key IS the tie-break rule. No extra query, no MIN()
-- wrapper. Whenever a problem says "in case of a tie...", it is telling
-- you to add a key here.

-- ROW_NUMBER, not RANK: the tie-break guarantees a unique winner, so we
-- want exactly one row. RANK would still return both tied players
-- because it ranks on the ORDER BY as a whole only for equal tuples -
-- but relying on that is fragile. ROW_NUMBER states the intent.

-- Three-stage CTE pipeline, each stage doing one job:
--   scores  -> normalise the shape
--   totals  -> aggregate
--   ranked  -> rank and pick
-- Naming stages after what they PRODUCE makes a Hard query reviewable.
-- Interviewers grade readability on Hard problems.

-- Players who never played simply do not appear in `scores`, so an empty
-- group produces no winner. Fine here; worth stating aloud.
```

## Common Mistakes

- Using `UNION` and losing tied scores within a match.
- Aggregating only `first_score` and ignoring matches where the player was listed second.
- Applying the tie-break as a separate `MIN(player_id)` step after finding the max total, which is more code and easy to get wrong.
- Grouping by `player_id` alone and losing `group_id`, then having to rejoin.
