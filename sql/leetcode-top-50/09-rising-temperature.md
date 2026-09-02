# 09. Rising Temperature

| | |
|---|---|
| **LeetCode** | [#197](https://leetcode.com/problems/rising-temperature/) |
| **Difficulty** | Easy |
| **Concept** | Self join on a date offset / `LAG` |

---

## Problem

Find the ids of dates where the temperature was **higher than the previous day** (yesterday, by calendar date).

## Schema

**Weather**

| Column | Type |
|---|---|
| id | int (PK) |
| recordDate | date |
| temperature | int |

> `recordDate` has unique values, but dates may be non-contiguous.

## Example

**Input — Weather**

| id | recordDate | temperature |
|---|---|---|
| 1 | 2015-01-01 | 10 |
| 2 | 2015-01-02 | 25 |
| 3 | 2015-01-03 | 20 |
| 4 | 2015-01-04 | 30 |

**Output**

| id |
|---|
| 2 |
| 4 |

**Explanation:** on 01-02 the temperature rose from 10 to 25; on 01-04 it rose from 20 to 30. On 01-03 it fell.

## Approach

Join the table to itself, pairing each row with the row exactly one calendar day earlier. The key subtlety: **"previous day" means yesterday's date, not the previous row.** If a date is missing, that row has no comparison and must not appear.

## Solution

```sql
SELECT w.id
FROM Weather w
JOIN Weather p
  ON w.recordDate = DATE_ADD(p.recordDate, INTERVAL 1 DAY)
WHERE w.temperature > p.temperature;
```

**Alternative — `DATEDIFF`, equally common in MySQL:**

```sql
SELECT w.id
FROM Weather w
JOIN Weather p
  ON DATEDIFF(w.recordDate, p.recordDate) = 1
WHERE w.temperature > p.temperature;
```

**Window function version.** Note this is subtly *different*: `LAG` takes the previous **row**, so it must be guarded with a date check to stay correct across gaps.

```sql
SELECT id
FROM (
    SELECT id,
           temperature,
           recordDate,
           LAG(temperature) OVER (ORDER BY recordDate) AS prev_temp,
           LAG(recordDate)  OVER (ORDER BY recordDate) AS prev_date
    FROM Weather
) t
WHERE temperature > prev_temp
  AND DATEDIFF(recordDate, prev_date) = 1;
```

## Interview Syntax to Remember

```sql
-- Date arithmetic by dialect:
DATE_ADD(d, INTERVAL 1 DAY)   -- MySQL
DATEDIFF(d1, d2)              -- MySQL -> d1 minus d2, in DAYS
DATEDIFF(DAY, d1, d2)         -- SQL Server -> note reversed argument order!
d + INTERVAL '1 day'          -- PostgreSQL
d2 - d1                       -- PostgreSQL -> yields an interval

-- Self join: the same table twice, distinguished only by alias
FROM Weather w JOIN Weather p ON ...

-- LAG / LEAD look at neighbouring ROWS, not neighbouring dates
LAG(col, 1, default) OVER (PARTITION BY ... ORDER BY ...)
LEAD(col) OVER (ORDER BY ...)
```

## Common Mistakes

- Comparing `w.id = p.id + 1`. Ids are not guaranteed to follow date order.
- Using bare `LAG` without the date-gap guard, which wrongly compares 01-05 against 01-01 when the days between are missing.
- Reversing the `DATEDIFF` arguments and getting `-1` — the MySQL and SQL Server signatures differ, and this is a favourite gotcha.
