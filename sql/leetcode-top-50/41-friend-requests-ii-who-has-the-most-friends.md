# 41. Friend Requests II: Who Has the Most Friends

| | |
|---|---|
| **LeetCode** | [#602](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/) |
| **Difficulty** | Medium |
| **Concept** | Unpivoting a bidirectional edge with `UNION ALL` |

---

## Problem

Find the person with the most friends, and how many friends they have. The test cases guarantee a unique winner.

## Schema

**RequestAccepted**

| Column | Type |
|---|---|
| requester_id | int |
| accepter_id | int |
| accept_date | date |

> `(requester_id, accepter_id)` is the primary key. Each row is one accepted friendship.

## Example

**Input — RequestAccepted**

| requester_id | accepter_id | accept_date |
|---|---|---|
| 1 | 2 | 2016-06-03 |
| 1 | 3 | 2016-06-08 |
| 2 | 3 | 2016-06-08 |
| 3 | 4 | 2016-06-09 |

**Output**

| id | num |
|---|---|
| 3 | 3 |

**Explanation:** person 3 is friends with 1, 2 and 4 → three friends. Person 1 has two, person 2 has two, person 4 has one.

## Approach

Friendship is **symmetric** but the table stores it asymmetrically — a person can appear in either column. The trick is to **unpivot** the two columns into a single list of people, so each friendship contributes one row to each participant. Then it is an ordinary group-and-count.

`UNION ALL` is essential here, not `UNION`: two different friendships involving the same person are separate facts and must both be counted.

## Solution

```sql
SELECT id, COUNT(*) AS num
FROM (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id  AS id FROM RequestAccepted
) t
GROUP BY id
ORDER BY num DESC
LIMIT 1;
```

## Interview Syntax to Remember

```sql
-- Unpivot columns into rows with UNION ALL. The general shape:
SELECT k, col_a AS v FROM t
UNION ALL
SELECT k, col_b AS v FROM t;

-- UNION ALL vs UNION here is a CORRECTNESS issue, not a performance one.
-- UNION would deduplicate, collapsing person 3's separate friendships
-- with 1, 2 and 4 into a single row and returning a count of 1.
-- Rule: use UNION ALL unless you have a specific reason to deduplicate.

-- Symmetric/undirected relationships are a recurring interview theme.
-- The two standard handling patterns:
--   1. UNION ALL both endpoints  (counting per person, as here)
--   2. Normalise each edge with LEAST/GREATEST so (a,b) and (b,a) collapse:
--      SELECT DISTINCT LEAST(a,b) AS lo, GREATEST(a,b) AS hi FROM edges
--      -- use this when you need each FRIENDSHIP once, not each PERSON

-- Derived table alias `t` is mandatory in MySQL.
```

## Common Mistakes

- Counting only `requester_id`, which misses everyone who was on the receiving end.
- Using `UNION` instead of `UNION ALL` — the most damaging error on this problem.
- Adding a tie-break that the spec does not ask for. Here uniqueness is guaranteed, but in a real system `LIMIT 1` on a tie is nondeterministic, and saying so is a good interview instinct.
