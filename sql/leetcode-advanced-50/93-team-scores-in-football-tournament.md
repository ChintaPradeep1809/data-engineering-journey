# 93. Team Scores in Football Tournament

| | |
|---|---|
| **LeetCode** | [#1212](https://leetcode.com/problems/team-scores-in-football-tournament/) |
| **Difficulty** | Medium |
| **Concept** | Conditional points from both sides of a fixture |

---

## Problem

Compute the score of each team after all matches. Points: **3** for a win, **1** for a draw, **0** for a loss. Every team must appear, including those that played no matches (with 0 points). Order by points descending, then `team_id` ascending.

## Schema

**Teams**

| Column | Type |
|---|---|
| team_id | int (PK) |
| team_name | varchar |

**Matches**

| Column | Type |
|---|---|
| match_id | int (PK) |
| host_team | int |
| guest_team | int |
| host_goals | int |
| guest_goals | int |

## Example

**Input — Teams:** 10 Leetcode FC, 20 NewYork FC, 30 Atlanta FC, 40 Chicago FC, 50 Toronto FC

**Input — Matches**

| match_id | host_team | guest_team | host_goals | guest_goals |
|---|---|---|---|---|
| 1 | 10 | 20 | 3 | 0 |
| 2 | 30 | 10 | 2 | 2 |
| 3 | 10 | 50 | 5 | 1 |
| 4 | 20 | 30 | 1 | 0 |
| 5 | 50 | 30 | 1 | 0 |

**Output**

| team_name | num_points |
|---|---|
| Leetcode FC | 7 |
| NewYork FC | 3 |
| Toronto FC | 3 |
| Atlanta FC | 1 |
| Chicago FC | 0 |

**Explanation:** Leetcode FC won matches 1 and 3 and drew match 2 → 3+3+1 = 7. Chicago FC played nothing → 0.

## Approach

Each team can earn points as **host** or as **guest**, and the comparison flips between the two roles. Two clean routes:

1. **Unpivot first** — turn each match into two `(team, points)` rows, then sum. Symmetric and easy to extend (goal difference, goals for/against).
2. **Left join twice** — join `Teams` to `Matches` once as host and once as guest, and sum two conditional expressions.

The `LEFT JOIN` from `Teams` is essential either way, otherwise Chicago FC disappears.

## Solution

```sql
WITH points AS (
    SELECT host_team AS team_id,
           CASE WHEN host_goals >  guest_goals THEN 3
                WHEN host_goals =  guest_goals THEN 1
                ELSE 0 END AS pts
    FROM Matches

    UNION ALL

    SELECT guest_team,
           CASE WHEN guest_goals >  host_goals THEN 3
                WHEN guest_goals =  host_goals THEN 1
                ELSE 0 END
    FROM Matches
)
SELECT t.team_name,
       IFNULL(SUM(p.pts), 0) AS num_points
FROM Teams t
LEFT JOIN points p ON p.team_id = t.team_id
GROUP BY t.team_id, t.team_name
ORDER BY num_points DESC, t.team_id ASC;
```

**Alternative — single pass, two conditional sums, no unpivot:**

```sql
SELECT t.team_name,
       SUM(CASE WHEN t.team_id = m.host_team  AND m.host_goals  > m.guest_goals THEN 3
                WHEN t.team_id = m.guest_team AND m.guest_goals > m.host_goals  THEN 3
                WHEN m.host_goals = m.guest_goals
                     AND t.team_id IN (m.host_team, m.guest_team)               THEN 1
                ELSE 0 END) AS num_points
FROM Teams t
LEFT JOIN Matches m ON t.team_id IN (m.host_team, m.guest_team)
GROUP BY t.team_id, t.team_name
ORDER BY num_points DESC, t.team_id ASC;
```

## Interview Syntax to Remember

```sql
-- A join condition can use IN to match EITHER of two columns:
LEFT JOIN Matches m ON t.team_id IN (m.host_team, m.guest_team)
-- Compact, but it cannot use an index well. The UNION ALL version is
-- usually faster on real data - worth saying which you would ship.

-- Multi-branch CASE for a scoring rule. Branches are evaluated in order,
-- so the win test must precede the draw test:
CASE WHEN a > b THEN 3 WHEN a = b THEN 1 ELSE 0 END

-- LEFT JOIN + IFNULL is what keeps a team with NO matches at 0 rather
-- than NULL. SUM over zero rows returns NULL, not 0 - a recurring trap:
IFNULL(SUM(p.pts), 0)
-- COUNT over zero rows returns 0; SUM returns NULL. Know the difference.

-- Sorting on an aggregate alias, descending then ascending:
ORDER BY num_points DESC, t.team_id ASC
-- MySQL and PostgreSQL both allow a SELECT alias in ORDER BY (it runs
-- after SELECT). Repeating the aggregate also works and is portable.

-- The unpivot-then-aggregate shape appears in Q41, Q87, Q92 and here.
-- Once a fact has two role columns (host/guest, sender/receiver,
-- buyer/seller), unpivoting is almost always the cleanest first move.
```

## Common Mistakes

- Starting from `Matches` instead of `Teams`, dropping teams that never played.
- Forgetting `IFNULL` and reporting `null` instead of `0` for Chicago FC.
- Awarding a draw's point to only one side.
- Ordering ties by `team_name` instead of `team_id`.
