# SQL Interview Syntax Cheatsheet

Every syntax note from the 50 question files, consolidated. Use this for a final revision pass the night before an interview — each section links back to the question that teaches it.

---

## 1. Clause execution order

The single most useful thing to have memorised. It explains most "why doesn't this work" moments.

```sql
-- Written order:
SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT

-- Execution order:
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
```

Consequences worth stating out loud in an interview:

- `ORDER BY` **can** use a `SELECT` alias. `WHERE` **cannot**.
- `WHERE` cannot see aggregates; `HAVING` can.
- Window functions are computed with `SELECT`, so `WHERE` cannot filter on them — nest in a subquery or CTE.

→ Q04, Q13, Q21

---

## 2. NULL semantics

```sql
WHERE col IS NULL          -- correct
WHERE col IS NOT NULL      -- correct
WHERE col = NULL           -- always UNKNOWN -> returns nothing

-- Three-valued logic: TRUE / FALSE / UNKNOWN.
-- WHERE keeps only TRUE. UNKNOWN is discarded exactly like FALSE.

COALESCE(a, b, c)   -- first non-NULL (ANSI, n args)
IFNULL(a, b)        -- MySQL, 2 args
NVL(a, b)           -- Oracle
ISNULL(a, b)        -- SQL Server
NULLIF(a, b)        -- NULL when a = b, else a  (great for divide-by-zero)
```

Three rules that catch people:

- `col <> 2` silently drops NULL rows. Add `OR col IS NULL`. → Q02
- A `WHERE` predicate on the right table of a `LEFT JOIN` degrades it to an `INNER JOIN`. → Q11
- `NOT IN (subquery)` returns **zero rows** if the subquery yields any NULL. Use `NOT EXISTS`. → Q08, Q37

Distinguish the two NULLs after an outer join: `e.manager_id IS NULL` ("never had one") is not `m.employee_id IS NULL` ("the join found nothing"). → Q37

---

## 3. Joins

```sql
INNER JOIN   -- matching rows only (JOIN with no qualifier means this)
LEFT JOIN    -- all left rows; unmatched right columns become NULL
RIGHT JOIN   -- all right rows (rare - flip the tables and use LEFT)
FULL JOIN    -- all rows both sides (not in MySQL; emulate with UNION)
CROSS JOIN   -- cartesian product, no ON clause
```

- The table you must not lose rows from goes on the **left**. → Q06
- `ON` filters **before** the join; `WHERE` filters **after**. For anti-joins the `IS NULL` test must be in `WHERE`. → Q08
- `ON` accepts any boolean, not just equality — range joins are how you look up a value valid over a period. → Q16
- Self joins: alias the same table twice, and give the aliases meaning (`m`/`r`, not `e1`/`e2`). → Q09, Q13, Q30, Q33

**Anti-join, three ways:**

```sql
NOT EXISTS (SELECT 1 FROM B WHERE B.k = A.k)   -- safest, NULL-proof
LEFT JOIN B ON A.k = B.k WHERE B.k IS NULL     -- classic, well optimised
NOT IN (SELECT k FROM B)                       -- breaks on NULLs
```

**Dense grid:** `CROSS JOIN` the dimensions, then `LEFT JOIN` the sparse facts. This is how you get zero rows to appear. → Q12, Q36

---

## 4. Aggregation

```sql
COUNT(*)              -- all rows, NULLs included
COUNT(col)            -- non-NULL values only
COUNT(DISTINCT col)
SUM / AVG / MIN / MAX -- all IGNORE NULLs
```

- After a `LEFT JOIN`, `COUNT(*)` returns 1 for an unmatched row; `COUNT(right.col)` returns 0. This one distinction decides several problems. → Q12, Q14
- `GROUP BY` must list every non-aggregated `SELECT` column (MySQL is lax; nothing else is).
- `GROUP BY` treats all NULLs as **one** group.
- An aggregate with **no** `GROUP BY` returns exactly one row, even over an empty table. With `GROUP BY`, an empty input returns zero rows. → Q28, Q48

```sql
WHERE   -- filters ROWS,   before grouping, no aggregates
HAVING  -- filters GROUPS, after grouping,  aggregates allowed
```

**Conditional aggregation** — pivot rows into columns:

```sql
SUM(CASE WHEN cond THEN val ELSE 0 END)
COUNT(CASE WHEN cond THEN 1 END)        -- ELSE NULL implicit, not counted
AVG(CASE WHEN cond THEN 1 ELSE 0 END)   -- a RATE, 0.0 to 1.0
AVG(CASE WHEN cond THEN 1 ELSE 0 END) * 100   -- a percentage
```

Dropping `ELSE 0` from the `AVG` form makes every rate `1.0`. → Q14, Q19, Q20

**Averages that are not interchangeable:**

```sql
AVG(a / b)         -- average of per-row ratios
SUM(a) / SUM(b)    -- weighted average / ratio of sums
```

→ Q16, Q19

**Relational division** — "related to *every*":

```sql
GROUP BY x HAVING COUNT(DISTINCT y) = (SELECT COUNT(*) FROM Y)
```

→ Q29

---

## 5. Numbers and rounding

```sql
ROUND(x, 2)      TRUNCATE(x, 2)      CEIL(x)      FLOOR(x)
x % 2            MOD(x, 2)
```

- **Integer division truncates** in PostgreSQL, SQL Server and Oracle. Force decimals with `* 1.0` or `CAST(x AS DECIMAL)`. → Q18, Q19
- **Half-value rounding is engine-specific.** Floats may round half-to-even (38.5 → 38). Multiply by `1.0` or cast to DECIMAL for exact arithmetic. → Q30
- Negative modulo: `-3 % 2 = -1` in MySQL/PostgreSQL. Portable odd test is `ABS(x) % 2 = 1`. → Q15

---

## 6. Strings

```sql
CHAR_LENGTH(s)   -- characters (ANSI; MySQL, PostgreSQL)
LENGTH(s)        -- BYTES in MySQL, characters in PostgreSQL/Oracle
LEN(s)           -- SQL Server, ignores trailing spaces

SUBSTRING(s, start, len)   -- 1-BASED indexing, not 0
LEFT(s, n) / RIGHT(s, n)
UPPER(s) / LOWER(s) / INITCAP(s)   -- INITCAP is PostgreSQL/Oracle only
TRIM / LTRIM / RTRIM / REPLACE(s, from, to)

CONCAT(a, b, c)    -- MySQL, PostgreSQL, SQL Server 2012+
a || b             -- ANSI: PostgreSQL, Oracle, SQLite
a + b              -- SQL Server
CONCAT_WS(sep, ...)-- skips NULLs; plain CONCAT returns NULL if any arg is NULL
```

**Pattern matching:**

```sql
LIKE 'abc%'    -- starts with   (sargable, can use an index)
LIKE '%abc'    -- ends with
LIKE '%abc%'   -- contains      (NOT sargable)
_              -- exactly one character
ESCAPE '!'     -- LIKE '100!%' ESCAPE '!' matches a literal %

col REGEXP 'p'   -- MySQL      col ~ 'p'   -- PostgreSQL
```

Case sensitivity comes from the **collation**: MySQL's default is insensitive, PostgreSQL's `LIKE` is sensitive (use `ILIKE`). → Q05, Q45, Q46

---

## 7. Dates

```sql
-- Arithmetic
DATE_ADD(d, INTERVAL 1 DAY) / DATE_SUB(d, INTERVAL 30 DAY)  -- MySQL
DATEDIFF(d1, d2)                                            -- MySQL: d1 - d2 in days
DATEDIFF(DAY, d1, d2)                                       -- SQL Server: ARGS REVERSED
d + INTERVAL '1 day'                                        -- PostgreSQL
DATEADD(DAY, -30, d)                                        -- SQL Server

-- Bucketing
DATE_FORMAT(d, '%Y-%m')   -- MySQL      -> '2019-01'
TO_CHAR(d, 'YYYY-MM')     -- PostgreSQL / Oracle
DATE_TRUNC('month', d)    -- PostgreSQL -> a real DATE, still sortable
FORMAT(d, 'yyyy-MM')      -- SQL Server
```

- `BETWEEN` is **inclusive** both ends. For timestamps prefer a half-open range: `>= start AND < next_start`. → Q16
- An inclusive N-day window is `>= end - (N-1) days`, or `> end - N days`. Off-by-one lives here. → Q24
- **Sargability:** `WHERE d >= '2020-02-01' AND d < '2020-03-01'` uses an index; `WHERE MONTH(d) = 2` does not. → Q39
- DAU/WAU/MAU is always `COUNT(DISTINCT user_id)`, never `COUNT(*)`. → Q24

---

## 8. Set operators

```sql
UNION       -- combine + deduplicate (implicit DISTINCT, costs a sort)
UNION ALL   -- combine, keep duplicates - faster, and often REQUIRED
INTERSECT   -- rows in both
EXCEPT      -- in the first not the second (MINUS in Oracle)
```

- Default to `UNION ALL`. Using `UNION` where duplicates are meaningful is a **correctness** bug, not a performance one. → Q41
- Each branch needs **parentheses** to carry its own `ORDER BY`/`LIMIT`; otherwise they apply to the combined result. → Q39
- Unpivot columns into rows: `SELECT a FROM t UNION ALL SELECT b FROM t`. → Q41
- Build a small inline spine with `SELECT 'x' UNION ALL SELECT 'y'`. → Q36

---

## 9. Subqueries and CTEs

```sql
-- Scalar subquery: one row, one column; legal anywhere a value is
(SELECT COUNT(*) FROM Users)

-- Uncorrelated -> evaluated once.  Correlated -> once per outer row.

-- Derived table: needs an alias in MySQL
FROM (SELECT ...) t

-- CTE, generally preferred for readability; they chain
WITH a AS (...), b AS (SELECT ... FROM a) SELECT ... FROM b;

-- Row-value (tuple) comparison - MySQL/PostgreSQL, not SQL Server
WHERE (customer_id, order_date) IN (SELECT customer_id, MIN(order_date) ...)

-- EXISTS = semi-join, stops at the first match, NULL-safe
-- IN      = fine for small lists; NOT IN breaks on NULLs
```

MySQL **error 1093** — you cannot read the table you are updating/deleting from in a direct subquery. Wrap it in a derived table to materialise it first. → Q47

---

## 10. Window functions

```sql
FUNC() OVER (
    PARTITION BY col      -- optional; omit for one global partition
    ORDER BY col DESC     -- required for ranking and offset functions
    ROWS BETWEEN ... AND ...   -- frame; aggregates only
)
```

**Ranking — on values 90, 85, 85, 70:**

| Function | Result | Use when |
|---|---|---|
| `ROW_NUMBER()` | 1, 2, 3, 4 | you want exactly **one** row per group |
| `RANK()` | 1, 2, 2, **4** | ties share a rank, gaps are fine |
| `DENSE_RANK()` | 1, 2, 2, **3** | **top N distinct values** |

"Top 3 unique salaries" needs `DENSE_RANK` — `RANK` would push the 4th distinct value out of range. → Q44, Q49

**Offset:**

```sql
LAG(col, offset, default)  OVER (PARTITION BY ... ORDER BY ...)
LEAD(col, offset, default) OVER (...)
-- NULL at the partition edges; COALESCE or use the 3rd argument
```

`LAG` takes the previous **row**, which is not the previous **day**. Guard with a date check when gaps are possible. → Q09, Q33, Q38

**Frames:**

```sql
SUM(x) OVER (ORDER BY d)                                    -- running total
SUM(x) OVER (ORDER BY d ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)  -- 7-row window
COUNT(*) OVER (PARTITION BY k)                              -- group size on every row

-- Frame vocabulary:
UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING
```

- An **N-day window is `N-1 PRECEDING`**.
- **`ROWS` vs `RANGE`:** `ROWS` counts physical rows; `RANGE` groups peer rows with equal `ORDER BY` values. The default with a bare `ORDER BY` is `RANGE`, so **ties silently change your running total**. With duplicate dates, pre-aggregate to one row per date first. → Q35, Q40
- Aggregate + `OVER` keeps every row instead of collapsing them — this is what lets you use two different groupings in one pass. → Q42
- Ranking functions ignore frame clauses.

**Others:** `NTILE(n)`, `PERCENT_RANK()`, `CUME_DIST()`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`.

---

## 11. Gaps and islands

The most valuable advanced pattern. Islands are runs of consecutive rows.

```sql
-- Island key for a dense integer sequence (after filtering!):
id - ROW_NUMBER() OVER (ORDER BY id)                            AS grp

-- For dates:
DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (ORDER BY dt) DAY)      AS grp

-- For runs defined by a value change:
SUM(CASE WHEN val <> prev_val THEN 1 ELSE 0 END) OVER (ORDER BY t) AS grp

-- Then it is an ordinary GROUP BY:
--   run length -> COUNT(*)     run bounds -> MIN(dt) / MAX(dt)
```

The filter must be applied **before** the `ROW_NUMBER()`, or the difference is constant everywhere. Real uses: login streaks, uptime windows, sessionisation, contiguous inventory. → Q33, Q50

---

## 12. DML

```sql
DELETE FROM t WHERE ...   -- transactional, rollback-able
TRUNCATE TABLE t          -- DDL, all rows, resets AUTO_INCREMENT, faster
DROP TABLE t              -- removes the table itself
UPDATE t SET c = v WHERE ...

-- Multi-table DELETE - the alias after DELETE says what to remove:
DELETE p1 FROM Person p1 JOIN Person p2 ON ...      -- MySQL / SQL Server
DELETE FROM Person p1 USING Person p2 WHERE ...     -- PostgreSQL
```

Always run the `WHERE` clause as a `SELECT` first. Saying this unprompted reads as production judgement. → Q47

---

## 13. Dialect quick reference

| Need | MySQL | PostgreSQL | SQL Server |
|---|---|---|---|
| Character count | `CHAR_LENGTH` | `LENGTH` | `LEN` |
| Concatenate | `CONCAT` | `\|\|` | `+` |
| Null default | `IFNULL` | `COALESCE` | `ISNULL` |
| Add days | `DATE_ADD(d, INTERVAL 1 DAY)` | `d + INTERVAL '1 day'` | `DATEADD(DAY,1,d)` |
| Month bucket | `DATE_FORMAT(d,'%Y-%m')` | `DATE_TRUNC('month',d)` | `FORMAT(d,'yyyy-MM')` |
| Paging | `LIMIT 1 OFFSET 1` | `LIMIT 1 OFFSET 1` | `OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY` |
| Quote an identifier | `` `rank` `` | `"rank"` | `[rank]` |
| Regex | `REGEXP` | `~` | — |
| Full outer join | not supported | yes | yes |
| Tuple `IN` | yes | yes | no |

---

## 14. Performance vocabulary interviewers listen for

- **Sargable** — the optimiser can use an index. Wrapping a column in a function (`MONTH(d)`, `UPPER(name)`) or leading a `LIKE` with `%` destroys sargability.
- **`UNION ALL` over `UNION`** — skips a deduplicating sort.
- **`EXISTS` over `IN`** — semi-join semantics, stops at the first match, and is NULL-safe.
- **`COUNT(DISTINCT ...)`** needs a hash or sort; approximate with `APPROX_COUNT_DISTINCT` / HLL sketches at scale.
- **Window function over correlated subquery** — one pass instead of one execution per outer row.
- **Filter early** — push predicates into `WHERE` before the `GROUP BY`, not into `HAVING`.
