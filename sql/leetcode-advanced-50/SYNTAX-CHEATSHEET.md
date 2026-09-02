# Advanced SQL Syntax Cheatsheet

The syntax notes from questions 51–100, consolidated. Assumes the [Top 50 cheatsheet](../leetcode-top-50/SYNTAX-CHEATSHEET.md) — clause execution order, NULL semantics, joins, basic aggregation, and the ranking-function table are all there and not repeated here.

---

## 1. Window frames — the part everyone gets wrong

```sql
FUNC() OVER (
    PARTITION BY col
    ORDER BY col
    ROWS | RANGE BETWEEN <start> AND <end>
)

-- Frame bounds:
UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING
```

**The default frame when you write `ORDER BY` and no frame clause:**

```sql
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

That default is responsible for two distinct bugs:

**`ROWS` vs `RANGE`** — `ROWS` counts physical rows, `RANGE` counts *values* of the `ORDER BY` column. → Q75

```sql
-- Employee has months 1,2,3,4,7. Evaluated at month 7:
ROWS  BETWEEN 2 PRECEDING AND CURRENT ROW   -- months 3,4,7  (3 rows back)
RANGE BETWEEN 2 PRECEDING AND CURRENT ROW   -- months 5,6,7  (values 5..7)
```

Rule: *"last N rows"* → `ROWS`. *"last N days/months, gaps count as zero"* → `RANGE`.

`RANGE` also means **ties (peer rows) are all included at once** — so with duplicate `ORDER BY` values a "running total" jumps in blocks instead of row by row. → Q55, Q91

**The `LAST_VALUE` trap** — the single most-asked window gotcha. → Q99

```sql
LAST_VALUE(x)  OVER (PARTITION BY k ORDER BY t)   -- WRONG: returns the CURRENT row
LAST_VALUE(x)  OVER (PARTITION BY k ORDER BY t
                     ROWS BETWEEN UNBOUNDED PRECEDING
                              AND UNBOUNDED FOLLOWING)   -- correct
FIRST_VALUE(x) OVER (PARTITION BY k ORDER BY t)   -- always fine
```

`FIRST_VALUE` is safe because the frame always starts at `UNBOUNDED PRECEDING`. That asymmetry is exactly why `LAST_VALUE` catches people. Safer alternative: `FIRST_VALUE(x) OVER (... ORDER BY t DESC)`.

**Forward-looking frames** exist too. → Q61

```sql
AVG(x) OVER (ORDER BY m ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING)  -- m, m+1, m+2
AVG(x) OVER (ORDER BY m ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)  -- centred
```

Pick the direction from the requested output label: month = *first* month of the window → look forward; month = *last* → look backward.

**Named windows**, to avoid repeating a long spec (MySQL 8+, PostgreSQL, Oracle; not SQL Server):

```sql
SELECT FIRST_VALUE(x) OVER w, LAST_VALUE(x) OVER w
FROM t
WINDOW w AS (PARTITION BY k ORDER BY t ROWS BETWEEN ... AND ...);
```

Ranking functions ignore frame clauses entirely.

---

## 2. Offset functions

```sql
LAG (col, offset, default) OVER (PARTITION BY ... ORDER BY ...)
LEAD(col, offset, default) OVER (...)
```

The **third argument** is the default when the neighbour does not exist. It is not cosmetic — without it the boundary row is `NULL`, and an aggregate that skips `NULL`s will drop that entity from your output entirely. → Q97

```sql
LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date)
```

Gap analysis, the reusable shape:

```sql
DATEDIFF(LEAD(dt) OVER (PARTITION BY k ORDER BY dt), dt)   -- gap to next
MAX(...) -- longest gap    MIN(...) -- shortest    AVG(...) -- mean inter-event time
```

`LAG`/`LEAD` move by **row**, never by date. Across a gap they compare non-adjacent dates, so guard with an explicit date check when that matters. → Q09, Q33

Other window functions worth naming: `NTILE(n)`, `PERCENT_RANK()`, `CUME_DIST()`, `NTH_VALUE(x, n)`.

---

## 3. Recursive CTEs

The skeleton — learn it verbatim:

```sql
WITH RECURSIVE cte AS (
    SELECT <seed>                                    -- ANCHOR
    UNION ALL
    SELECT <step> FROM base JOIN cte ON <link>
    WHERE <TERMINATION GUARD>                        -- STEP
)
SELECT * FROM cte;
```

Rules that trip people up:

- `RECURSIVE` is **required** in MySQL 8+ and PostgreSQL; SQL Server uses plain `WITH`.
- The recursive arm must reference the CTE **exactly once**.
- Termination is when the step yields **zero new rows** — the guard is not optional.
- MySQL caps at `cte_max_recursion_depth` (default **1000**); PostgreSQL has no cap, so a cycle runs forever.
- Declare `RECURSIVE` on the **outermost** `WITH` in MySQL. When in doubt, hoist it to the top level. → Q84

**The three things recursive CTEs are actually for:**

```sql
-- 1. Walk a hierarchy (org chart, BOM, folder tree, DAG)          -> Q80
SELECT employee_id FROM Employees WHERE manager_id = 1
UNION ALL
SELECT e.employee_id FROM Employees e JOIN cte s ON e.manager_id = s.employee_id

-- 2. Generate a fixed series (a spine)                            -> Q60, Q81
SELECT 1 AS n UNION ALL SELECT n + 1 FROM cte WHERE n < 100

-- 3. Generate a VARIABLE-length series per row                    -> Q82
SELECT task_id, subtasks_count AS sub FROM Tasks          -- anchor from a TABLE
UNION ALL
SELECT task_id, sub - 1 FROM cte WHERE sub > 1            -- count DOWN
```

Counting *down* from a per-row limit avoids re-joining the base table in the recursive arm.

**Cycle safety** — carry a path, or use native detection:

```sql
..., CONCAT(path, '>', e.id) AS path
WHERE FIND_IN_SET(e.id, path) = 0
-- PostgreSQL 14+:  WITH RECURSIVE t AS (...) CYCLE id SET is_cycle USING path
```

**Generating a series elsewhere:** `generate_series(1, n)` (PostgreSQL), `CONNECT BY LEVEL <= n` (Oracle), a tally table (SQL Server). Production warehouses usually keep a permanent `numbers` / `dim_date` table so this is a join, not a recursion.

---

## 4. Spines — making empty buckets appear

`GROUP BY` can only emit buckets that exist in the data. If the answer requires a zero row, the buckets must come from somewhere else. This is the same lesson in five disguises:

| Missing thing | Where | Spine source |
|---|---|---|
| Empty categories | Q36 | `UNION ALL` of literals |
| Months with no rides | Q60, Q61 | Recursive 1..12 |
| Missing ids | Q81 | Recursive 1..max |
| Subtasks never run | Q82 | Recursive, per-row length |
| Histogram bucket with 0 visits | Q84 | Recursive 0..max |
| Years a period spans | Q83 | Year list + overlap join |

The shape is always: **build the full domain → `LEFT JOIN` the facts → `COUNT(fact_column)`**, never `COUNT(*)`.

```sql
FROM spine s
LEFT JOIN facts f ON f.bucket = s.bucket
GROUP BY s.bucket
-- COUNT(f.id) -> 0 for empty buckets;  COUNT(*) -> 1. This never stops mattering.
```

---

## 5. Gaps and islands

Islands are runs of consecutive rows. Every variant reduces to *manufacture a key that is constant inside a run*, then `GROUP BY` it.

```sql
-- Integer sequence:
id - ROW_NUMBER() OVER (ORDER BY id)                                    -- Q50, Q62

-- Date sequence:
DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (PARTITION BY k ORDER BY dt) DAY) -- Q59

-- Runs partitioned by a STATE (so a state change breaks the run):
DATE_SUB(dt, INTERVAL ROW_NUMBER() OVER (PARTITION BY state ORDER BY dt) DAY)  -- Q89

-- Runs defined by a VALUE CHANGE rather than a sequence:
SUM(CASE WHEN val <> prev_val THEN 1 ELSE 0 END) OVER (ORDER BY t)
```

Then everything is ordinary aggregation:

```sql
GROUP BY grp HAVING COUNT(*) >= n   -- runs of at least n      (Q50, Q59)
SELECT MIN(dt), MAX(dt) GROUP BY grp -- run boundaries          (Q62)
GROUP BY state, grp                  -- boundaries + label      (Q89)
```

**Two rules:** deduplicate the input first (a repeated date corrupts the key), and **filter before numbering** — filtering afterwards shifts every row number and silently merges or splits runs.

The `grp` value itself is meaningless — never output it.

---

## 6. Pivot and unpivot

**Pivot (long → wide)** — no operator needed, and this form is portable: → Q85, Q86

```sql
SELECT row_key,
       MAX(CASE WHEN k = 'a' THEN v END) AS a,     -- text: MAX/MIN, no ELSE
       SUM(CASE WHEN k = 'b' THEN amt ELSE 0 END) AS b   -- numeric: SUM
FROM t GROUP BY row_key;
```

Omit `ELSE` for text pivots: `ELSE NULL` is implicit and `MAX` skips `NULL`s, which is exactly what collapses the group. Adding `ELSE 0` or `ELSE ''` breaks it, and turns a required `null` cell into a `0`.

The `GROUP BY` key defines an output **row**. If there is no natural key, invent one:

```sql
ROW_NUMBER() OVER (PARTITION BY category ORDER BY name)   -- synthetic row index (Q85)
```

**Unpivot (wide → long)** — `UNION ALL`, one branch per column: → Q87

```sql
SELECT id, 'col_a' AS key, col_a AS val FROM t WHERE col_a IS NOT NULL
UNION ALL
SELECT id, 'col_b',        col_b        FROM t WHERE col_b IS NOT NULL;
```

Column names and types come from the **first** branch only.

**Native operators** (all restrictive): `PIVOT`/`UNPIVOT` (SQL Server, Oracle), `crosstab()` (PostgreSQL + tablefunc), `stack()` (Spark). PostgreSQL's idiomatic unpivot is `CROSS JOIN LATERAL (VALUES ...)`.

**SQL cannot produce a variable number of columns** from data — a dynamic pivot requires generating SQL text. That is the correct answer to "what if a new category is added?"

---

## 7. Cohort and retention analysis

The template. Swap the offset for D7/D30, or the measure for revenue. → Q88, Q22

```sql
WITH cohort AS (
    SELECT id, MIN(dt) AS cohort_dt FROM events GROUP BY id      -- 1. assign cohort
)
SELECT c.cohort_dt,
       COUNT(*) AS cohort_size,
       ROUND(AVG(CASE WHEN e.dt IS NOT NULL THEN 1 ELSE 0 END), 2) AS retention
FROM cohort c
LEFT JOIN events e                                               -- 2. retention event
       ON e.id = c.id
      AND e.dt = DATE_ADD(c.cohort_dt, INTERVAL 1 DAY)
GROUP BY c.cohort_dt;                                            -- 3. aggregate
```

The `LEFT JOIN` is load-bearing: an `INNER JOIN` drops non-returning users and every cohort reports 1.00. **Always sanity-check that a cohort can score 0.00.**

Vocabulary interviewers use: *install/signup date* = the cohort key; *days since install* = the age axis. A full cohort **grid** cross-joins cohorts to a day-offset spine, then left-joins events.

---

## 8. Group-level conditions — "only", "never", "all"

These are `HAVING` problems, not `WHERE` problems. A `WHERE` filter answers *"at least one"*; the group condition answers *"only / all / never"*.

```sql
HAVING MIN(d) >= start AND MAX(d) <= end                  -- every row inside a window (Q64)
HAVING SUM(CASE WHEN violates THEN 1 ELSE 0 END) = 0      -- never violates            (Q76)
HAVING COUNT(*) = SUM(CASE WHEN holds THEN 1 ELSE 0 END)  -- always holds
HAVING COUNT(DISTINCT y) = (SELECT COUNT(*) FROM Y)       -- has ALL of them           (Q29)
```

Critically: **do not also filter in `WHERE`.** Removing the offending rows before aggregation defeats the whole check.

MySQL shorthand seen in published solutions — `HAVING SUM(flag = 1) = 0` — works because booleans are 1/0, but it is MySQL-only.

---

## 9. Undirected graphs and two-sided facts

Three patterns, chosen by what you need *per*:

```sql
-- Per PERSON: unpivot both endpoints                                    (Q41, Q92, Q93)
SELECT first_player AS p, first_score AS s FROM Matches
UNION ALL
SELECT second_player,     second_score     FROM Matches;

-- Per PAIR: normalise with LEAST/GREATEST                               (Q70)
GROUP BY LEAST(a, b), GREATEST(a, b)

-- Neighbours of ONE node: union both directions                        (Q95)
SELECT user2_id FROM Friendship WHERE user1_id = 1
UNION
SELECT user1_id FROM Friendship WHERE user2_id = 1
```

For co-occurrence, self join on the composite key with `<` on the ids: → Q96

```sql
ON a.song_id = b.song_id AND a.day = b.day AND a.user_id < b.user_id
-- `<` removes self-pairs AND emits each pair once. `<>` would double the output.
```

`UNION ALL` vs `UNION` here is a **correctness** decision, not a performance one — deduplicating a person's separate relationships collapses genuine facts.

`LEAST`/`GREATEST` return `NULL` if any argument is `NULL` in MySQL and PostgreSQL, which silently destroys groups.

---

## 10. Dates, weeks and ranges

**Week bucketing** — the Monday/Sunday trap: → Q79

```sql
WEEK(d, 0)      -- MySQL: weeks start SUNDAY (the DEFAULT)
WEEK(d, 1)      -- MySQL: weeks start MONDAY
WEEKOFYEAR(d)   -- MySQL: ISO-8601, same as WEEK(d, 3)
YEARWEEK(d, 1)  -- year + week together - safest
DATE_TRUNC('week', d)   -- PostgreSQL: always Monday, returns a DATE
DATEPART(ISO_WEEK, d)   -- SQL Server
```

**Always pair the week with the year.** `GROUP BY WEEK(d)` merges week 23 of 2023 with week 23 of 2024. ISO week 1 is the week containing the first Thursday, so 1 January can fall in week 52 of the *previous* year — `YEARWEEK` handles that; manual `YEAR()` + `WEEK()` does not.

**Clipping a range to a bucket** — the core of range allocation: → Q83

```sql
GREATEST(period_start, bucket_start)   -- overlap start
LEAST(period_end,      bucket_end)     -- overlap end
DATEDIFF(clipped_end, clipped_start) + 1   -- INCLUSIVE day count
```

The `+1` is where billing and tenure calculations go wrong: Jan 1 to Jan 1 is `DATEDIFF` 0 but **one** day.

**The overlap test** — two ranges overlap iff:

```sql
a_start <= b_end AND b_start <= a_end
```

Never hardcode 365: 2020 and 2024 are leap years, and February 2024 has 29 days. Half-open ranges are leap-proof: `>= '2024-02-01' AND < '2024-03-01'`.

**Sargability:** `WHERE d >= '2019-01-01' AND d < '2020-01-01'` can use an index; `WHERE YEAR(d) = 2019` cannot.

---

## 11. Median and percentiles

MySQL has no `MEDIAN`. Build it from row numbers: → Q53

```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY g ORDER BY v, id) AS rn,
              COUNT(*)     OVER (PARTITION BY g)                AS n
    FROM t
)
SELECT * FROM ranked WHERE rn >= n/2.0 AND rn <= n/2.0 + 1;
```

That one condition covers **odd and even** group sizes. Use `2.0`, not `2` — integer division floors and breaks the odd case. Always add a deterministic tie-break (`ORDER BY v, id`) or the "median row" varies between runs.

Over a **frequency table**, use symmetric cumulative sums instead — never decompress: → Q63

```sql
SUM(f) OVER (ORDER BY num ASC)  >= total/2.0
AND SUM(f) OVER (ORDER BY num DESC) >= total/2.0
```

Engines that do have percentiles (PostgreSQL, Oracle, SQL Server, Snowflake, BigQuery):

```sql
PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY v)   -- interpolated
PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY v)   -- an actual row value
```

---

## 12. Strings and regex

```sql
-- MySQL's delimiter extractor - genuinely useful:
SUBSTRING_INDEX(s, delim, n)      -- n>0: before the nth from LEFT
                                  -- n<0: after  the nth from RIGHT
SUBSTRING_INDEX(SUBSTRING_INDEX(s, '#', -1), ' ', 1)   -- extract a middle token (Q77)
-- Returns the WHOLE string if the delimiter is absent - no NULL, no error.

SPLIT_PART(s, delim, n)           -- PostgreSQL
REGEXP_SUBSTR(s, pat)             -- MySQL 8+, Oracle, Snowflake
```

**String aggregation** — no standard spelling: → Q74

```sql
GROUP_CONCAT(DISTINCT c ORDER BY c SEPARATOR ',')  -- MySQL
STRING_AGG(DISTINCT c, ',' ORDER BY c)             -- PostgreSQL
STRING_AGG(c, ',') WITHIN GROUP (ORDER BY c)       -- SQL Server 2017+ (NO DISTINCT)
LISTAGG(c, ',') WITHIN GROUP (ORDER BY c)          -- Oracle, Snowflake
```

MySQL **silently truncates** `GROUP_CONCAT` at `group_concat_max_len` (default 1024 bytes). No error, just a clipped string.

**Regex** — anchor everything: → Q66

```sql
col REGEXP 'pat'   -- MySQL      col ~ 'pat'  -- PostgreSQL (~* insensitive)
'^[A-Za-z][A-Za-z0-9_.\\-]*@leetcode\\.com$'
--  ^...$  anchors; without them a substring match lets garbage through
--  \\.    a LITERAL dot; bare . matches ANY character
--  \\-    a literal dash inside [ ]; unescaped mid-class it means a RANGE
```

Case sensitivity comes from the **collation**: MySQL's default is case-insensitive (`LIKE 'M%'` matches `meir`); PostgreSQL's `LIKE` is case-sensitive. Force it in MySQL with `LIKE BINARY` or an explicit `COLLATE`.

Regex is never index-assisted — prefilter with a sargable `LIKE` on large tables.

---

## 13. Aggregation patterns

**Two-stage aggregation.** SQL cannot nest aggregates (`AVG(COUNT(*))` is a syntax error), so a CTE is structural, not stylistic: → Q58, Q79, Q84, Q98

```sql
WITH per_period AS (SELECT k, period, SUM(x) AS v FROM t GROUP BY k, period)
SELECT k, COUNT(*) FROM per_period WHERE v > threshold GROUP BY k HAVING COUNT(*) >= 2;
```

**Average of ratios ≠ ratio of sums.** The wording decides it: → Q19, Q58

```sql
AVG(a / b)                 -- each ROW (or DAY) weighted equally
SUM(a) / SUM(b)            -- each UNIT weighted equally
```

**Signed conditional aggregation** — fold a ledger in one pass. The `ELSE` branch can be an expression: → Q71

```sql
SUM(CASE WHEN op = 'Sell' THEN price ELSE -price END)
```

**`SUM` over zero rows is `NULL`; `COUNT` is `0`.** Guard with `IFNULL(SUM(x), 0)`. → Q93

**Multiple independent groupings in one pass** — the thing `GROUP BY` cannot do: → Q42

```sql
COUNT(*) OVER (PARTITION BY a)   -- how many share a
COUNT(*) OVER (PARTITION BY b)   -- how many share b, same pass
```

---

## 14. `ON` vs `WHERE` — the rule worth tattooing

```sql
-- ON    -> which rows MATCH   (during the join)
-- WHERE -> which rows SURVIVE (after the join)

LEFT JOIN Orders o ON o.buyer_id = u.id AND YEAR(o.order_date) = 2019   -- keeps all users
LEFT JOIN Orders o ON o.buyer_id = u.id  WHERE YEAR(o.order_date) = 2019 -- INNER JOIN
```

Any `WHERE` predicate on the right table of a `LEFT JOIN` destroys the outer-ness. The one deliberate exception is the anti-join (`WHERE right.key IS NULL`).

This applies to rank filters too — `AND s.rn = 2` belongs in `ON`, not `WHERE`, when non-matching rows must survive. → Q72, Q73

Once a join chain is outer, **every subsequent join must also be `LEFT`**, or one `INNER` collapses the whole thing. → Q61

---

## 15. Nth-per-group, in full

| Requirement | Tool |
|---|---|
| Exactly one row per group | `ROW_NUMBER() = 1` + a tie-break key |
| All rows tied at the top | `RANK() = 1` |
| Top N *distinct values* | `DENSE_RANK() <= N` |
| Nth, else fall back to the only row | `ROW_NUMBER() = N OR COUNT(*) OVER (...) = 1` |
| Nth, else nothing (label as 'no') | `LEFT JOIN ... AND rn = N`, let `NULL` fall through |

```sql
-- Fallback in one pass (Q90):
ROW_NUMBER() OVER (PARTITION BY k ORDER BY d DESC) AS rn,
COUNT(*)     OVER (PARTITION BY k)                 AS cnt
... WHERE rn = 2 OR cnt = 1

-- Tie-break inside the window's ORDER BY (Q92) - not a separate step:
ROW_NUMBER() OVER (PARTITION BY g ORDER BY total DESC, player_id ASC)
```

Read the problem for the signal: *"return all of them if tied"* → `RANK`. *"the test cases guarantee a unique answer"* → `LIMIT 1`/`ROW_NUMBER` is fine, and the tie follow-up is coming.

Window functions cannot appear in `WHERE` (they run after it), so ranking always needs a CTE or subquery.

---

## 16. Things to say out loud in an interview

Not syntax, but these carry weight:

- *"I'd use `NOT EXISTS` over `NOT IN` — `NOT IN` returns zero rows if the subquery yields a `NULL`."*
- *"`LAST_VALUE` needs an explicit frame, otherwise it returns the current row."*
- *"That filter has to go in `ON`, not `WHERE`, or the `LEFT JOIN` becomes an `INNER JOIN`."*
- *"This is gaps-and-islands — I'll subtract a row number to build the run key."*
- *"Ties matter here, so `RANK`, not `ROW_NUMBER`."*
- *"`YEAR(d) = 2019` isn't sargable; I'd write a half-open range so the index is usable."*
- *"In Postgres I'd reach for `PERCENTILE_CONT`; MySQL has no median, so I'll build it from row numbers."*
- *"I'd verify a cohort can actually score 0% — an inner join here would silently report 100% retention."*
- *"Before running that `DELETE`, I'd run the `WHERE` clause as a `SELECT` first."*
