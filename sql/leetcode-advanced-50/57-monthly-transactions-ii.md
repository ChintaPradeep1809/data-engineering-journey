# 57. Monthly Transactions II

| | |
|---|---|
| **LeetCode** | [#1205](https://leetcode.com/problems/monthly-transactions-ii/) |
| **Difficulty** | Medium |
| **Concept** | `UNION ALL` to normalise two event types, then conditional aggregation |

---

## Problem

For each month and country, report the number of **approved** transactions and their total amount, plus the number of **chargebacks** and their total amount. Exclude rows where every value is zero.

## Schema

**Transactions**

| Column | Type | Notes |
|---|---|---|
| id | int (PK) | |
| country | varchar | |
| state | enum | `'approved'` or `'declined'` |
| amount | int | |
| trans_date | date | |

**Chargebacks**

| Column | Type | Notes |
|---|---|---|
| trans_id | int | FK to Transactions.id |
| trans_date | date | **the chargeback date, not the transaction date** |

## Example

**Input — Transactions**

| id | country | state | amount | trans_date |
|---|---|---|---|---|
| 101 | US | approved | 1000 | 2019-05-18 |
| 102 | US | declined | 2000 | 2019-05-19 |
| 103 | US | approved | 3000 | 2019-06-10 |
| 104 | US | declined | 4000 | 2019-06-13 |
| 105 | US | approved | 5000 | 2019-06-15 |

**Input — Chargebacks**

| trans_id | trans_date |
|---|---|
| 102 | 2019-05-29 |
| 101 | 2019-06-30 |
| 105 | 2019-09-18 |

**Output**

| month | country | approved_count | approved_amount | chargeback_count | chargeback_amount |
|---|---|---|---|---|---|
| 2019-05 | US | 1 | 1000 | 1 | 2000 |
| 2019-06 | US | 2 | 8000 | 1 | 1000 |
| 2019-09 | US | 0 | 0 | 1 | 5000 |

## Approach

The crucial insight: **a chargeback is bucketed by its own date, not the original transaction's date.** Transaction 101 happened in May but was charged back in June, so it contributes approved-amount to May *and* chargeback-amount to June. That is why 2019-09 exists as a row at all despite having no transactions.

So the two event types cannot simply be joined — they must be **normalised into one event stream** with `UNION ALL`, each carrying its own date, and then bucketed together. This "melt two tables into a common event shape, then pivot" is a genuinely important warehouse pattern.

Chargebacks reuse the original amount, so join back to `Transactions` to fetch it.

## Solution

```sql
WITH events AS (
    SELECT country, state, amount, trans_date
    FROM Transactions

    UNION ALL

    SELECT t.country, 'chargeback' AS state, t.amount, c.trans_date
    FROM Chargebacks c
    JOIN Transactions t ON t.id = c.trans_id
)
SELECT DATE_FORMAT(trans_date, '%Y-%m') AS month,
       country,
       SUM(CASE WHEN state = 'approved'   THEN 1 ELSE 0 END) AS approved_count,
       SUM(CASE WHEN state = 'approved'   THEN amount ELSE 0 END) AS approved_amount,
       SUM(CASE WHEN state = 'chargeback' THEN 1 ELSE 0 END) AS chargeback_count,
       SUM(CASE WHEN state = 'chargeback' THEN amount ELSE 0 END) AS chargeback_amount
FROM events
GROUP BY month, country
HAVING approved_count > 0 OR chargeback_count > 0
ORDER BY month, country;
```

## Interview Syntax to Remember

```sql
-- Normalising heterogeneous events into one stream. The shape to remember:
SELECT key, 'type_a' AS event_type, amount, date_a FROM table_a
UNION ALL
SELECT key, 'type_b' AS event_type, amount, date_b FROM table_b
-- then GROUP BY the bucket and pivot with conditional aggregation.

-- UNION ALL, never UNION: a declined transaction and its chargeback carry
-- identical amounts and countries, and UNION would silently merge them.

-- A literal in the SELECT list becomes a discriminator column:
SELECT country, 'chargeback' AS state, ...

-- Each event carries ITS OWN date. This is the entire difficulty: a
-- chargeback lands in the month it happened, not the month of the sale.
-- Same idea as effective-dating in a warehouse fact table.

-- HAVING can filter on a SELECT alias in MySQL (unlike WHERE):
HAVING approved_count > 0 OR chargeback_count > 0
-- Portable form repeats the aggregate:
HAVING SUM(CASE WHEN state='approved' THEN 1 ELSE 0 END) > 0 OR ...
```

## Common Mistakes

- Joining `Chargebacks` to `Transactions` and grouping by `Transactions.trans_date`, which puts chargebacks in the wrong month and loses the 2019-09 row entirely.
- Using `UNION` instead of `UNION ALL`.
- Forgetting the `HAVING`, so months with all-zero measures appear.
- Counting chargebacks against the declined state — a chargeback is its own event type, independent of approved/declined.
