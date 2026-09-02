# 38. Exchange Seats

| | |
|---|---|
| **LeetCode** | [#626](https://leetcode.com/problems/exchange-seats/) |
| **Difficulty** | Medium |
| **Concept** | `CASE` on parity + `LEAD`/`LAG` |

---

## Problem

Swap the seat ids of **every two consecutive students**. If the number of students is odd, the last one keeps their seat. Return the result ordered by `id`.

## Schema

**Seat**

| Column | Type |
|---|---|
| id | int (PK, continuous increment) |
| student | varchar |

## Example

**Input — Seat**

| id | student |
|---|---|
| 1 | Abbot |
| 2 | Doris |
| 3 | Emerson |
| 4 | Green |
| 5 | Jeames |

**Output**

| id | student |
|---|---|
| 1 | Doris |
| 2 | Abbot |
| 3 | Green |
| 4 | Emerson |
| 5 | Jeames |

**Explanation:** (1,2) swap, (3,4) swap, and 5 stays because there is no partner.

## Approach

Rather than moving students, **recompute the id** each student should map to, then sort by it:

- Odd id → `id + 1` (pair up with the next seat) — unless it is the final odd seat, which stays.
- Even id → `id - 1`.

The "last odd seat stays" rule needs the total count, obtained with a scalar subquery or a window aggregate.

## Solution

```sql
SELECT CASE
           WHEN id % 2 = 1 AND id = (SELECT MAX(id) FROM Seat) THEN id
           WHEN id % 2 = 1 THEN id + 1
           ELSE id - 1
       END AS id,
       student
FROM Seat
ORDER BY id;
```

**Alternative — `LEAD`/`LAG`, which reads as the actual swap:**

```sql
SELECT id,
       COALESCE(
           CASE WHEN id % 2 = 1
                THEN LEAD(student) OVER (ORDER BY id)
                ELSE LAG(student)  OVER (ORDER BY id)
           END,
           student
       ) AS student
FROM Seat
ORDER BY id;
```

Here `COALESCE` elegantly handles the odd tail: `LEAD` returns `NULL` past the last row, so the student falls back to themselves.

## Interview Syntax to Remember

```sql
-- Branch order in CASE matters. The most specific condition (the final
-- odd seat) MUST come before the general odd-seat branch, because
-- evaluation stops at the first match.

-- LEAD/LAG return NULL at the partition edges. COALESCE to a default:
COALESCE(LEAD(x) OVER (ORDER BY id), x)
-- or use the third argument, which is the same thing more compactly:
LEAD(x, 1, x) OVER (ORDER BY id)

-- Parity arithmetic for pairing:
id + (CASE WHEN id % 2 = 1 THEN 1 ELSE -1 END)   -- swap neighbours
(id + 1) / 2                                     -- pair number, integer division

-- Note the aliased column `id` is reused in ORDER BY. MySQL resolves the
-- alias (sorting by the NEW id, which is what we want). To be unambiguous
-- across engines, wrap in a subquery and sort outside.
```

## Common Mistakes

- Handling the odd tail with `id + 1` and producing a seat number that does not exist.
- Putting the `MAX(id)` branch after the generic odd branch, so it never fires.
- Forgetting `ORDER BY`, which leaves rows in their original (now mislabelled) order.
