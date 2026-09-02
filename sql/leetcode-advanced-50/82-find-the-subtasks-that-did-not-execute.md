# 82. Find the Subtasks That Did Not Execute

| | |
|---|---|
| **LeetCode** | [#1767](https://leetcode.com/problems/find-the-subtasks-that-did-not-execute/) |
| **Difficulty** | Hard |
| **Concept** | **Recursive CTE** generating a *variable-length* series per row |

---

## Problem

Each task is divided into subtasks numbered `1` to `subtasks_count`. The `Executed` table records which subtasks completed. Report the subtasks that **did not execute**.

## Schema

**Tasks**

| Column | Type |
|---|---|
| task_id | int (PK) |
| subtasks_count | int |

**Executed**

| Column | Type |
|---|---|
| task_id | int |
| subtask_id | int |

> `(task_id, subtask_id)` is the primary key.

## Example

**Input — Tasks**

| task_id | subtasks_count |
|---|---|
| 1 | 3 |
| 2 | 2 |
| 3 | 4 |

**Input — Executed**

| task_id | subtask_id |
|---|---|
| 1 | 2 |
| 3 | 1 |
| 3 | 2 |
| 3 | 3 |
| 3 | 4 |

**Output**

| task_id | subtask_id |
|---|---|
| 1 | 1 |
| 1 | 3 |
| 2 | 1 |
| 2 | 2 |

**Explanation:** task 1 has subtasks 1–3, of which only 2 ran. Task 2 has 1–2, neither ran. Task 3 is fully complete.

## Approach

A step beyond Q81. There the sequence had one fixed upper bound; here **each task has its own length**, so the generator must expand every row into its own range.

The neat trick in the recursive step: seed with `(task_id, subtasks_count)` and **count down** to 1. That way each task's range terminates at its own boundary, with no need to know the global maximum.

Then anti-join against `Executed`.

## Solution

```sql
WITH RECURSIVE all_subtasks AS (
    -- anchor: the highest subtask of each task
    SELECT task_id, subtasks_count AS subtask_id
    FROM Tasks

    UNION ALL

    -- step: count down to 1, per task
    SELECT task_id, subtask_id - 1
    FROM all_subtasks
    WHERE subtask_id > 1
)
SELECT a.task_id, a.subtask_id
FROM all_subtasks a
LEFT JOIN Executed e
       ON e.task_id = a.task_id
      AND e.subtask_id = a.subtask_id
WHERE e.subtask_id IS NULL;
```

**Alternative — `NOT EXISTS`, identical logic:**

```sql
WITH RECURSIVE all_subtasks AS (
    SELECT task_id, subtasks_count AS subtask_id FROM Tasks
    UNION ALL
    SELECT task_id, subtask_id - 1 FROM all_subtasks WHERE subtask_id > 1
)
SELECT task_id, subtask_id
FROM all_subtasks a
WHERE NOT EXISTS (
    SELECT 1 FROM Executed e
    WHERE e.task_id = a.task_id AND e.subtask_id = a.subtask_id
);
```

## Interview Syntax to Remember

```sql
-- Recursive CTE seeded FROM A TABLE, expanding each row into its own range.
-- The anchor is a query, not a literal - that is what makes the range
-- length vary per row:
SELECT task_id, subtasks_count AS subtask_id FROM Tasks     -- anchor
UNION ALL
SELECT task_id, subtask_id - 1 FROM cte WHERE subtask_id > 1  -- step

-- COUNTING DOWN is the idiom to remember. Counting UP would need each
-- row to know its own limit inside the recursive arm:
SELECT t.task_id, c.subtask_id + 1
FROM cte c JOIN Tasks t ON t.task_id = c.task_id
WHERE c.subtask_id < t.subtasks_count      -- extra join, same result
-- Counting down needs no join in the recursive arm. Simpler and faster.

-- Compare the three spine shapes now in this repo:
--   Q60  fixed 1..12 months        (literal anchor, fixed bound)
--   Q81  fixed 1..100 numbers      (literal anchor, data-derived bound)
--   Q82  per-row variable length   (table anchor)      <- most general

-- Anti-join afterwards, as always:
LEFT JOIN Executed e ON <keys> WHERE e.subtask_id IS NULL
-- The IS NULL test must be in WHERE, not ON (Q08 / Q72).

-- Both key columns must be in the join. Matching on subtask_id alone
-- would let task 3's executed subtask 2 mask task 1's missing subtask 2.
```

## Common Mistakes

- Generating one global 1..max range and applying it to every task, which reports subtasks that a short task never had.
- Joining on `subtask_id` only and letting one task's executions hide another's gaps.
- Writing the recursive step without the `> 1` guard, producing zero and negative subtask ids (or an infinite recursion).
- Assuming `Executed` contains only valid subtask ids and skipping the range generation entirely.
