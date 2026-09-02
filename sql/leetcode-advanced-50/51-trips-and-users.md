# 51. Trips and Users

| | |
|---|---|
| **LeetCode** | [#262](https://leetcode.com/problems/trips-and-users/) |
| **Difficulty** | Hard |
| **Concept** | Double join to the same dimension + rate via `AVG` |

---

## Problem

Find the **cancellation rate** of requests with unbanned users (**both client and driver must be unbanned**) for each day between `2013-10-01` and `2013-10-03`, for days with at least one trip. Round to 2 decimals.

Cancellation rate = cancelled requests ÷ total requests.

## Schema

**Trips**

| Column | Type | Notes |
|---|---|---|
| id | int (PK) | |
| client_id | int | FK to Users.users_id |
| driver_id | int | FK to Users.users_id |
| city_id | int | |
| status | enum | `'completed'`, `'cancelled_by_driver'`, `'cancelled_by_client'` |
| request_at | varchar | the date |

**Users**

| Column | Type | Notes |
|---|---|---|
| users_id | int (PK) | |
| banned | enum | `'Yes'` / `'No'` |
| role | enum | `'client'`, `'driver'`, `'partner'` |

## Example

**Output**

| Day | Cancellation Rate |
|---|---|
| 2013-10-01 | 0.33 |
| 2013-10-02 | 0.00 |
| 2013-10-03 | 0.50 |

**Explanation:** trips involving the banned client are removed *before* the rate is computed, which changes both the numerator and the denominator.

## Approach

The defining feature: `Trips` has **two** foreign keys into `Users`, so the dimension must be joined **twice** under different aliases — once as the client, once as the driver. Both must be unbanned.

Once the banned rows are gone, the rate is the `AVG` of a 0/1 flag (the Q14 idiom): "cancelled" is simply `status <> 'completed'`, which covers both cancellation variants without listing them.

## Solution

```sql
SELECT t.request_at AS Day,
       ROUND(AVG(t.status <> 'completed'), 2) AS 'Cancellation Rate'
FROM Trips t
JOIN Users c ON t.client_id = c.users_id AND c.banned = 'No'
JOIN Users d ON t.driver_id = d.users_id AND d.banned = 'No'
WHERE t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
```

**Portable version** (MySQL treats a boolean as 1/0; other engines need an explicit `CASE`):

```sql
SELECT t.request_at AS Day,
       ROUND(AVG(CASE WHEN t.status <> 'completed' THEN 1.0 ELSE 0 END), 2)
           AS "Cancellation Rate"
FROM Trips t
JOIN Users c ON t.client_id = c.users_id AND c.banned = 'No'
JOIN Users d ON t.driver_id = d.users_id AND d.banned = 'No'
WHERE t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
```

## Interview Syntax to Remember

```sql
-- Joining the SAME dimension twice via two different foreign keys.
-- This is the "role-playing dimension" pattern from warehouse modelling
-- (think dim_date joined as order_date AND ship_date).
JOIN Users c ON t.client_id = c.users_id
JOIN Users d ON t.driver_id = d.users_id

-- Put the banned filter in the ON clause, not WHERE. With INNER JOIN the
-- result is identical, but writing it in ON states "this is part of the
-- match" and keeps the query correct if it ever becomes a LEFT JOIN.

-- MySQL evaluates a comparison to 1 or 0, so these are equivalent there:
AVG(status <> 'completed')
AVG(CASE WHEN status <> 'completed' THEN 1 ELSE 0 END)   -- portable
SUM(status <> 'completed') / COUNT(*)

-- Using <> 'completed' rather than IN ('cancelled_by_driver',
-- 'cancelled_by_client') is more robust: a new cancellation status
-- added later is still counted.

-- Aliases needing quotes (space in the name):
AS 'Cancellation Rate'   -- MySQL      AS "Cancellation Rate"  -- ANSI
```

## Common Mistakes

- Joining `Users` only once and checking only the client's ban status.
- Filtering banned users **after** aggregating, which leaves the denominator wrong.
- Listing cancellation statuses explicitly and missing one.
- Forgetting that the rate is per **day**, not overall.
