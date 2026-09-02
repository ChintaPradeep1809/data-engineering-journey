# 80. All People Report to the Given Manager

| | |
|---|---|
| **LeetCode** | [#1270](https://leetcode.com/problems/all-people-report-to-the-given-manager/) |
| **Difficulty** | Medium |
| **Concept** | **Recursive CTE** — walking a hierarchy to arbitrary depth |

---

## Problem

Find the ids of all employees who report **directly or indirectly** to the head of the company, whose `employee_id = 1`. Employee 1 is their own manager and must be excluded.

## Schema

**Employees**

| Column | Type | Notes |
|---|---|---|
| employee_id | int (PK) | |
| employee_name | varchar | |
| manager_id | int | employee 1's manager_id is 1 |

## Example

**Input — Employees**

| employee_id | employee_name | manager_id |
|---|---|---|
| 1 | Boss | 1 |
| 3 | Alice | 3 |
| 2 | Bob | 1 |
| 4 | Daniel | 2 |
| 7 | Luis | 4 |
| 8 | Jhon | 3 |
| 9 | Angela | 8 |
| 77 | Robert | 1 |

**Output**

| employee_id |
|---|
| 2 |
| 77 |
| 4 |
| 7 |

**Explanation:** 2 and 77 report to 1 directly. 4 reports to 2, and 7 reports to 4 — three levels down. Alice (3) is her own manager, forming a separate component that never reaches 1, so she and her subtree (8, 9) are excluded.

## Approach

The chain can be arbitrarily deep, so a fixed number of self joins will not do. This is what **recursive CTEs** are for.

The structure is always the same two parts:

- **Anchor** — the starting set: employees whose manager is 1 (excluding 1 itself).
- **Recursive step** — employees whose manager is in the set produced so far.

The CTE repeats the step until it yields no new rows, then stops.

## Solution

```sql
WITH RECURSIVE subordinates AS (
    -- anchor: direct reports of the head
    SELECT employee_id
    FROM Employees
    WHERE manager_id = 1
      AND employee_id <> 1

    UNION ALL

    -- recursive step: reports of anyone already found
    SELECT e.employee_id
    FROM Employees e
    JOIN subordinates s ON e.manager_id = s.employee_id
    WHERE e.employee_id <> 1
)
SELECT employee_id
FROM subordinates;
```

**Alternative — three self joins. Works only because this problem caps the depth at 3:**

```sql
SELECT DISTINCT e3.employee_id
FROM Employees e1
JOIN Employees e2 ON e2.manager_id = e1.employee_id
JOIN Employees e3 ON e3.manager_id = e2.employee_id
WHERE e1.employee_id = 1 AND e3.employee_id <> 1;
```

...but this is fragile: it silently breaks the moment a fourth level appears. Say so if you offer it.

## Interview Syntax to Remember

```sql
-- RECURSIVE CTE - the single most important advanced SQL structure.
-- Learn this skeleton by heart:
WITH RECURSIVE cte AS (
    SELECT ...              FROM base WHERE <seed condition>   -- ANCHOR
    UNION ALL
    SELECT ...              FROM base b JOIN cte c ON <link>   -- STEP
)
SELECT * FROM cte;

-- Rules that trip people up:
--   * The RECURSIVE keyword is required in MySQL 8+ and PostgreSQL.
--     SQL Server uses plain WITH (no keyword). Oracle supports both.
--   * The recursive arm must reference the CTE exactly ONCE.
--   * UNION ALL is the norm; UNION deduplicates each iteration and can
--     also stop an infinite loop on a cyclic graph (at a cost).
--   * Termination happens when the step produces ZERO new rows.
--   * MySQL caps iterations at cte_max_recursion_depth (default 1000);
--     PostgreSQL has no cap, so a cycle runs forever.

-- CYCLES. This data has a self-loop (employee 3 manages 3). Our anchor
-- excludes it, but in general guard against cycles by carrying a path:
--   ... , CONCAT(path, '>', e.employee_id) AS path
--   WHERE FIND_IN_SET(e.employee_id, path) = 0
-- PostgreSQL 14+ has native CYCLE detection:
--   WITH RECURSIVE t AS (...) CYCLE id SET is_cycle USING path

-- Tracking DEPTH is a common follow-up - just carry a counter:
SELECT employee_id, 1 AS lvl ...
UNION ALL
SELECT e.employee_id, s.lvl + 1 ...

-- Real DE uses: org charts, BOM explosions, folder trees, category
-- hierarchies, dependency/DAG resolution, graph reachability.
```

## Common Mistakes

- Forgetting the `RECURSIVE` keyword in MySQL/PostgreSQL (syntax error).
- Failing to exclude employee 1, who is their own manager and would otherwise recurse forever or appear in the output.
- Using a fixed chain of self joins and missing employees deeper than the chain.
- Using `UNION` instead of `UNION ALL` without realising it changes iteration semantics.
