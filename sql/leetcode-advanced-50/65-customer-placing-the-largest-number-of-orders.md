# 65. Customer Placing the Largest Number of Orders

| | |
|---|---|
| **LeetCode** | [#586](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/) |
| **Difficulty** | Easy |
| **Concept** | Top-1 by count, and what to do about ties |

---

## Problem

Find the `customer_number` for the customer who has placed the **largest number of orders**.

The test data guarantees exactly one such customer.

## Schema

**Orders**

| Column | Type |
|---|---|
| order_number | int (PK) |
| customer_number | int |

## Example

**Input — Orders**

| order_number | customer_number |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 3 |

**Output**

| customer_number |
|---|
| 3 |

**Explanation:** customer 3 placed 2 orders; customers 1 and 2 placed 1 each.

## Approach

Group, count, sort descending, take one. Trivially easy — but the **follow-up is guaranteed**: *what if two customers tie for the most orders?*

`LIMIT 1` picks an arbitrary winner. The tie-safe answer uses `RANK()`, or a `HAVING` comparison against the maximum count. Volunteering that distinction is what turns this into a good answer.

## Solution

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC
LIMIT 1;
```

**Tie-safe — returns every customer tied at the top:**

```sql
WITH counts AS (
    SELECT customer_number, COUNT(*) AS cnt
    FROM Orders
    GROUP BY customer_number
)
SELECT customer_number
FROM counts
WHERE cnt = (SELECT MAX(cnt) FROM counts);
```

**Tie-safe with a window function:**

```sql
SELECT customer_number
FROM (
    SELECT customer_number,
           RANK() OVER (ORDER BY COUNT(*) DESC) AS rnk
    FROM Orders
    GROUP BY customer_number
) t
WHERE rnk = 1;
```

## Interview Syntax to Remember

```sql
-- ORDER BY can use an aggregate that is not in the SELECT list:
SELECT customer_number FROM Orders
GROUP BY customer_number ORDER BY COUNT(*) DESC LIMIT 1;

-- Window functions may be applied ON TOP of aggregates in the same query.
-- The RANK sees the post-GROUP BY rows, so COUNT(*) inside OVER is legal:
RANK() OVER (ORDER BY COUNT(*) DESC)      -- with GROUP BY customer_number
-- Execution order: GROUP BY -> aggregates -> window functions -> ORDER BY.

-- The three answers to "top 1", and when each is right:
LIMIT 1                                  -- one arbitrary winner on a tie
RANK() = 1                               -- all tied winners
ROW_NUMBER() = 1                         -- exactly one, deterministic if you
                                         -- add a tie-break to the ORDER BY

-- Whenever a problem says "the test cases guarantee a unique answer", it
-- is signalling that LIMIT 1 is acceptable AND inviting the follow-up.
-- Say: "LIMIT 1 works given the guarantee; without it I'd use RANK()."
```

## Common Mistakes

- Using `MAX(COUNT(*))` — nesting aggregates directly is a syntax error. Aggregate once in a subquery or CTE, then aggregate that.
- Selecting `COUNT(*)` in the output when only `customer_number` was requested.
- Assuming `LIMIT 1` is safe on real data, where ties are common.
