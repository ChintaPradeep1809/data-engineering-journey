# 52. Tree Node

| | |
|---|---|
| **LeetCode** | [#608](https://leetcode.com/problems/tree-node/) |
| **Difficulty** | Medium |
| **Concept** | `CASE` classification + `EXISTS` on a self-reference |

---

## Problem

Each node in a tree is one of three types:

- **Root** — it has no parent
- **Leaf** — it has a parent but no children
- **Inner** — it has both a parent and at least one child

Report the type of every node.

## Schema

**Tree**

| Column | Type | Notes |
|---|---|---|
| id | int (PK) | |
| p_id | int | parent id, `NULL` for the root |

## Example

**Input — Tree**

| id | p_id |
|---|---|
| 1 | null |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 2 |

**Output**

| id | type |
|---|---|
| 1 | Root |
| 2 | Inner |
| 3 | Leaf |
| 4 | Leaf |
| 5 | Leaf |

**Explanation:** node 1 has no parent → Root. Node 2 has parent 1 and children 4, 5 → Inner. Node 3 has a parent but no children → Leaf.

## Approach

Two independent facts per node: *does it have a parent* (read `p_id` directly) and *does it have children* (does any other row point at it).

The branch order matters. Test `Root` first, because a root with children would otherwise match the Inner test as well.

## Solution

```sql
SELECT id,
       CASE
           WHEN p_id IS NULL THEN 'Root'
           WHEN id IN (SELECT DISTINCT p_id FROM Tree WHERE p_id IS NOT NULL) THEN 'Inner'
           ELSE 'Leaf'
       END AS type
FROM Tree
ORDER BY id;
```

**Alternative — `EXISTS`, which reads better and avoids the `NOT IN`/NULL family of problems:**

```sql
SELECT t.id,
       CASE
           WHEN t.p_id IS NULL THEN 'Root'
           WHEN EXISTS (SELECT 1 FROM Tree c WHERE c.p_id = t.id) THEN 'Inner'
           ELSE 'Leaf'
       END AS type
FROM Tree t
ORDER BY t.id;
```

**Alternative — one pass with a self `LEFT JOIN` and aggregation:**

```sql
SELECT t.id,
       CASE
           WHEN t.p_id IS NULL     THEN 'Root'
           WHEN COUNT(c.id) > 0    THEN 'Inner'
           ELSE 'Leaf'
       END AS type
FROM Tree t
LEFT JOIN Tree c ON c.p_id = t.id
GROUP BY t.id, t.p_id
ORDER BY t.id;
```

## Interview Syntax to Remember

```sql
-- CASE branches are evaluated top to bottom and STOP at the first match.
-- Ordering them from most specific to most general is not style, it is
-- correctness: the Root test must precede the Inner test.

-- Correlated EXISTS on the same table = "does this row have children?"
EXISTS (SELECT 1 FROM Tree c WHERE c.p_id = t.id)
-- SELECT 1 is convention: EXISTS only cares whether a row comes back,
-- never about its contents, so there is no cost to the column list.

-- EXISTS vs IN on a NULLABLE column - the reason EXISTS is preferred:
id IN     (SELECT p_id FROM Tree)   -- works, NULLs just never match
id NOT IN (SELECT p_id FROM Tree)   -- BROKEN: one NULL makes it return nothing
EXISTS / NOT EXISTS                 -- always safe

-- This table is an adjacency list. Classifying nodes needs only one level,
-- so no recursion here - but walking the whole hierarchy needs a
-- RECURSIVE CTE (see Q80).
```

## Common Mistakes

- Putting the Inner test before the Root test, so a root with children is labelled Inner.
- Writing `WHERE p_id IS NOT NULL` in the subquery's absence and letting a `NULL` parent id sneak into the `IN` list — harmless for `IN`, fatal if you flip to `NOT IN`.
- Returning only the nodes that appear as parents and losing the leaves.
