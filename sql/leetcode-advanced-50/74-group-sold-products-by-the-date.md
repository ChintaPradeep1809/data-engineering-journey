# 74. Group Sold Products By The Date

| | |
|---|---|
| **LeetCode** | [#1484](https://leetcode.com/problems/group-sold-products-by-the-date/) |
| **Difficulty** | Easy |
| **Concept** | String aggregation (`GROUP_CONCAT` / `STRING_AGG`) |

---

## Problem

For each date, report the **number of distinct products** sold and their **names, comma-separated and sorted alphabetically**. Order the result by `sell_date`.

## Schema

**Activities**

| Column | Type |
|---|---|
| sell_date | date |
| product | varchar |

> No primary key — the same product can be sold more than once on a date.

## Example

**Input — Activities**

| sell_date | product |
|---|---|
| 2020-05-30 | Headphone |
| 2020-06-01 | Pencil |
| 2020-06-02 | Mask |
| 2020-05-30 | Basketball |
| 2020-06-01 | Bible |
| 2020-06-02 | Mask |
| 2020-05-30 | T-Shirt |

**Output**

| sell_date | num_sold | products |
|---|---|---|
| 2020-05-30 | 3 | Basketball,Headphone,T-Shirt |
| 2020-06-01 | 2 | Bible,Pencil |
| 2020-06-02 | 1 | Mask |

**Explanation:** on 06-02 the Mask appears twice but counts once and is listed once.

## Approach

Collapse a group of rows into a single delimited string — the one everyday task that has **no ANSI-standard spelling**, which is why it shows up in interviews.

Both the count and the concatenation need `DISTINCT` (the duplicate Mask), and the names must be sorted inside the aggregate, not outside.

## Solution

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(DISTINCT product ORDER BY product SEPARATOR ',') AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

**PostgreSQL:**

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       STRING_AGG(DISTINCT product, ',' ORDER BY product) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

**SQL Server 2017+:**

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       STRING_AGG(product, ',') WITHIN GROUP (ORDER BY product) AS products
FROM (SELECT DISTINCT sell_date, product FROM Activities) t
GROUP BY sell_date
ORDER BY sell_date;
```

## Interview Syntax to Remember

```sql
-- String aggregation by dialect - the classic "no standard" function:
GROUP_CONCAT(DISTINCT col ORDER BY col SEPARATOR ',')      -- MySQL
STRING_AGG(DISTINCT col, ',' ORDER BY col)                 -- PostgreSQL
STRING_AGG(col, ',') WITHIN GROUP (ORDER BY col)           -- SQL Server 2017+
LISTAGG(col, ',') WITHIN GROUP (ORDER BY col)              -- Oracle, Snowflake
ARRAY_AGG(col ORDER BY col)                                -- returns an array
COLLECT_LIST(col) / CONCAT_WS(',', ...)                    -- Spark SQL

-- Note SQL Server's STRING_AGG does NOT accept DISTINCT - deduplicate in a
-- subquery first, as above. This asymmetry is a favourite gotcha.

-- The ORDER BY lives INSIDE the aggregate and controls element order.
-- An outer ORDER BY sorts the result ROWS - a completely different thing.
-- Both appear in this query and they do not interact.

-- MySQL truncates GROUP_CONCAT at group_concat_max_len (default 1024
-- BYTES) SILENTLY - no error, just a clipped string. In production:
SET SESSION group_concat_max_len = 1000000;
-- Knowing this limit exists is a strong signal of real MySQL experience.

-- Default separator is ',' in MySQL, so SEPARATOR ',' is optional here -
-- but being explicit is better practice.
```

## Common Mistakes

- Omitting `DISTINCT`, listing `Mask,Mask` and counting 2.
- Sorting outside the aggregate and getting products in arbitrary order.
- Assuming `GROUP_CONCAT` exists in PostgreSQL or SQL Server.
- Hitting the silent 1024-byte truncation on a large group in production.
