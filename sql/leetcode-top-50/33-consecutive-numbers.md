# 33. Consecutive Numbers

| | |
|---|---|
| **LeetCode** | [#180](https://leetcode.com/problems/consecutive-numbers/) |
| **Difficulty** | Medium |
| **Concept** | Three-way self join / `LAG` over consecutive rows |

---

## Problem

Find all numbers that appear **at least three times consecutively**.

## Schema

**Logs**

| Column | Type |
|---|---|
| id | int (PK, autoincrement) |
| num | varchar |

## Example

**Input — Logs**

| id | num |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 1 |
| 6 | 2 |
| 7 | 2 |

**Output**

| ConsecutiveNums |
|---|
| 1 |

**Explanation:** 1 appears three times in a row at ids 1–3. The number 2 only ever appears twice consecutively.

## Approach

Two idiomatic routes:

1. **Three-way self join** on `id`, `id+1`, `id+2` — the pre-window-function classic. It relies on ids being contiguous, which the problem guarantees.
2. **`LAG` twice** — compare each row with the two before it. This is the modern form and does not depend on id arithmetic, only on ordering.

## Solution

```sql
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM Logs l1
JOIN Logs l2 ON l2.id = l1.id + 1 AND l2.num = l1.num
JOIN Logs l3 ON l3.id = l1.id + 2 AND l3.num = l1.num;
```

**Alternative — window functions:**

```sql
SELECT DISTINCT num AS ConsecutiveNums
FROM (
    SELECT num,
           LAG(num, 1) OVER (ORDER BY id) AS prev1,
           LAG(num, 2) OVER (ORDER BY id) AS prev2
    FROM Logs
) t
WHERE num = prev1
  AND num = prev2;
```

## Interview Syntax to Remember

```sql
-- LAG / LEAD with an explicit offset - this is the generalisable tool.
-- Need "4 in a row"? Add LAG(num, 3). The self join needs another JOIN.
LAG(col, offset, default)  OVER (PARTITION BY ... ORDER BY ...)
LEAD(col, offset, default) OVER (PARTITION BY ... ORDER BY ...)

-- DISTINCT is required in both forms: a run of four consecutive values
-- produces two overlapping windows and would report the number twice.

-- The self join assumes CONTIGUOUS ids. State that assumption out loud -
-- after any DELETE, autoincrement ids have gaps and the join silently
-- misses runs. LAG is correct either way, which is a strong point to make.

-- Related follow-up: "find the LENGTH of each run" -> the gaps-and-islands
-- pattern, ROW_NUMBER() minus a second ROW_NUMBER() to build a group key.
```

## Common Mistakes

- Omitting `DISTINCT` and returning duplicates for long runs.
- Comparing only `l1.id = l2.id + 1` without also matching `num` — the join must pin both.
- Assuming id contiguity without saying so; if the interviewer mentions deletions, switch to `LAG`.
