# 71. Capital Gain/Loss

| | |
|---|---|
| **LeetCode** | [#1393](https://leetcode.com/problems/capital-gainloss/) |
| **Difficulty** | Medium |
| **Concept** | Signed conditional aggregation |

---

## Problem

Report the **capital gain/loss** for each stock — the total profit or loss after buying and selling it, possibly many times.

## Schema

**Stocks**

| Column | Type | Notes |
|---|---|---|
| stock_name | varchar | |
| operation | enum | `'Sell'` or `'Buy'` |
| operation_day | int | |
| price | int | |

> `(stock_name, operation_day)` is the primary key. Each `'Buy'` is always followed by a matching `'Sell'` on a later day.

## Example

**Input — Stocks**

| stock_name | operation | operation_day | price |
|---|---|---|---|
| Leetcode | Buy | 1 | 1000 |
| Corona Masks | Buy | 2 | 10 |
| Leetcode | Sell | 5 | 9000 |
| Handbags | Buy | 17 | 30000 |
| Corona Masks | Sell | 3 | 1010 |
| Corona Masks | Buy | 4 | 1000 |
| Corona Masks | Sell | 5 | 500 |
| Corona Masks | Buy | 6 | 1000 |
| Handbags | Sell | 29 | 7000 |
| Corona Masks | Sell | 10 | 10000 |

**Output**

| stock_name | capital_gain_loss |
|---|---|
| Corona Masks | 9500 |
| Leetcode | 8000 |
| Handbags | -23000 |

**Explanation:** Corona Masks: `(1010-10) + (500-1000) + (10000-1000) = 1000 - 500 + 9000 = 9500`.

## Approach

The neat realisation: **you never need to pair the buys with the sells**. Profit is just *total money received* minus *total money spent*, and the problem guarantees every buy has a matching sell.

So one signed `SUM` does it — add the sells, subtract the buys. No self join, no window function, no ordering by day.

## Solution

```sql
SELECT stock_name,
       SUM(CASE WHEN operation = 'Sell' THEN price ELSE -price END) AS capital_gain_loss
FROM Stocks
GROUP BY stock_name;
```

**Alternative — two explicit sums, if the sign trick feels too clever to explain:**

```sql
SELECT stock_name,
       SUM(CASE WHEN operation = 'Sell' THEN price ELSE 0 END)
     - SUM(CASE WHEN operation = 'Buy'  THEN price ELSE 0 END) AS capital_gain_loss
FROM Stocks
GROUP BY stock_name;
```

## Interview Syntax to Remember

```sql
-- SIGNED conditional aggregation - fold a debit/credit ledger in one pass:
SUM(CASE WHEN type = 'credit' THEN amt ELSE -amt END)

-- The ELSE branch can be an EXPRESSION, not just a constant. That is what
-- collapses two sums into one:
SUM(CASE WHEN op = 'Sell' THEN price ELSE -price END)
  ==  SUM(CASE WHEN op='Sell' THEN price ELSE 0 END)
    - SUM(CASE WHEN op='Buy'  THEN price ELSE 0 END)

-- Recognise when ORDER DOES NOT MATTER. Buy/sell pairing looks like it
-- needs LAG or a self join on operation_day - it does not, because
-- addition is commutative and every buy is guaranteed a sell.
-- Spotting that a set-based sum replaces row-pairing is the real skill,
-- and it is the difference between an O(n) scan and an O(n log n) join.

-- When WOULD you need the pairing? If the question asked for profit per
-- TRADE, or the best/worst single trade, or holding duration. Then:
LAG(price) OVER (PARTITION BY stock_name ORDER BY operation_day)

-- MySQL shorthand for the same thing (less portable):
SUM(IF(operation = 'Sell', price, -price))
```

## Common Mistakes

- Building a self join to pair each buy with its sell — correct but far more work, and it needs careful handling of repeated cycles on the same stock.
- Using `ELSE 0` in a single `SUM` and forgetting to subtract the buys, giving gross revenue rather than profit.
- Assuming losses need special handling; the signed sum produces negatives naturally (Handbags: −23000).
