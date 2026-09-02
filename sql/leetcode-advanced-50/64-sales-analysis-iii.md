# 64. Sales Analysis III

| | |
|---|---|
| **LeetCode** | [#1084](https://leetcode.com/problems/sales-analysis-iii/) |
| **Difficulty** | Easy |
| **Concept** | "Only ever" conditions — `HAVING` over `MIN`/`MAX` |

---

## Problem

Report the products that were sold **only** in the first quarter of 2019 — that is, between `2019-01-01` and `2019-03-31` **inclusive** — and never outside it.

## Schema

**Product**

| Column | Type |
|---|---|
| product_id | int (PK) |
| product_name | varchar |
| unit_price | int |

**Sales**

| Column | Type |
|---|---|
| seller_id | int |
| product_id | int |
| buyer_id | int |
| sale_date | date |
| quantity | int |
| price | int |

## Example

**Input — Sales**

| seller_id | product_id | buyer_id | sale_date | quantity | price |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 2019-01-21 | 2 | 2000 |
| 1 | 2 | 2 | 2019-02-17 | 1 | 800 |
| 2 | 2 | 3 | 2019-06-02 | 1 | 800 |
| 3 | 3 | 4 | 2019-05-13 | 2 | 2800 |

**Input — Product**

| product_id | product_name | unit_price |
|---|---|---|
| 1 | S8 | 1000 |
| 2 | G4 | 800 |
| 3 | iPhone | 1400 |

**Output**

| product_id | product_name |
|---|---|
| 1 | S8 |

**Explanation:** product 1 sold only in January → qualifies. Product 2 sold in February **and** June → disqualified. Product 3 sold only in May → disqualified.

## Approach

The word **"only"** is the whole problem, and it is a very common interview trap. Filtering rows with `WHERE sale_date BETWEEN ...` finds products sold **at least once** in Q1 — product 2 would wrongly pass, because its February row survives the filter while its June row is simply discarded.

The correct framing is a condition on the **entire group**: every sale must fall inside the window. Two equivalent ways to say that:

- `MIN(sale_date) >= start AND MAX(sale_date) <= end`
- `NOT EXISTS` a sale outside the window

## Solution

```sql
SELECT p.product_id, p.product_name
FROM Sales s
JOIN Product p ON p.product_id = s.product_id
GROUP BY p.product_id, p.product_name
HAVING MIN(s.sale_date) >= '2019-01-01'
   AND MAX(s.sale_date) <= '2019-03-31';
```

**Alternative — `NOT EXISTS`, which states "only" most directly:**

```sql
SELECT p.product_id, p.product_name
FROM Product p
WHERE EXISTS (SELECT 1 FROM Sales s WHERE s.product_id = p.product_id)
  AND NOT EXISTS (
      SELECT 1 FROM Sales s
      WHERE s.product_id = p.product_id
        AND (s.sale_date < '2019-01-01' OR s.sale_date > '2019-03-31')
  );
```

## Interview Syntax to Remember

```sql
-- "ONLY / ALWAYS / NEVER" are GROUP-level conditions, not row filters.
-- Row filter  -> WHERE  -> answers "at least one"
-- Group filter-> HAVING -> answers "only / all"

HAVING MIN(d) >= start AND MAX(d) <= end     -- every row inside the window
HAVING COUNT(*) = SUM(cond)                  -- every row satisfies cond
HAVING SUM(CASE WHEN NOT cond THEN 1 ELSE 0 END) = 0   -- no row violates cond

-- Same family as Q29 (bought ALL products) and Q76 (NEVER top or bottom).
-- Recognising "only/all/never" as a HAVING problem is the transferable skill.

-- MIN/MAX work on dates and strings, not just numbers:
MIN(sale_date)   -- earliest      MAX(sale_date)  -- latest

-- BETWEEN on DATE columns is safe (inclusive both ends). On DATETIME it is
-- NOT - '2019-03-31' means midnight, so same-day afternoon sales are lost.
-- Half-open is the habit to build:  >= '2019-01-01' AND < '2019-04-01'
```

## Common Mistakes

- Using `WHERE sale_date BETWEEN '2019-01-01' AND '2019-03-31'`, which returns products sold *at least once* in Q1 and wrongly includes product 2. This is the intended trap.
- Adding a `WHERE` window filter *and* the `HAVING` — the `WHERE` removes the out-of-range rows before `MIN`/`MAX` ever see them, defeating the check.
- Forgetting products with no sales at all should not appear (the join handles this).
