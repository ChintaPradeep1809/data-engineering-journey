# 53. Median Employee Salary

| | |
|---|---|
| **LeetCode** | [#569](https://leetcode.com/problems/median-employee-salary/) |
| **Difficulty** | Hard |
| **Concept** | Median per group without a `MEDIAN` function |

---

## Problem

Find the rows containing the **median salary of each company**. Break ties in the ordering by employee id. Return the rows in any order.

## Schema

**Employee**

| Column | Type |
|---|---|
| id | int (PK) |
| company | varchar |
| salary | int |

## Example

**Input — Employee** (abridged)

| id | company | salary |
|---|---|---|
| 1 | A | 2341 |
| 2 | A | 341 |
| 3 | A | 15 |
| 4 | A | 15314 |
| 5 | A | 451 |
| 6 | A | 513 |
| 7 | B | 15 |
| 8 | B | 13 |
| 9 | B | 1154 |
| 10 | B | 1345 |
| 11 | B | 1221 |
| 12 | B | 234 |
| 13 | C | 2345 |
| 14 | C | 2645 |
| 15 | C | 2645 |
| 16 | C | 2652 |
| 17 | C | 65 |

**Output**

| id | company | salary |
|---|---|---|
| 5 | A | 451 |
| 6 | A | 513 |
| 12 | B | 234 |
| 9 | B | 1154 |
| 14 | C | 2645 |

**Explanation:** companies A and B have **6** employees each — an even count, so the median is the middle **two** rows. Company C has 5 — an odd count, so a single middle row.

## Approach

MySQL has no `MEDIAN` aggregate, so this is built from row numbers. The trick that handles odd and even counts in **one** expression:

```
rn >= n/2  AND  rn <= n/2 + 1
```

- **Odd** n = 5: `2.5 <= rn <= 3.5` → only row 3. ✅
- **Even** n = 6: `3 <= rn <= 4` → rows 3 and 4. ✅

Writing separate odd/even branches is the common but clumsy alternative.

## Solution

```sql
WITH ranked AS (
    SELECT id, company, salary,
           ROW_NUMBER() OVER (PARTITION BY company ORDER BY salary, id) AS rn,
           COUNT(*)    OVER (PARTITION BY company)                      AS n
    FROM Employee
)
SELECT id, company, salary
FROM ranked
WHERE rn >= n / 2.0
  AND rn <= n / 2.0 + 1;
```

**Alternative — symmetric double ranking, which reads as "as far from the top as from the bottom":**

```sql
WITH ranked AS (
    SELECT id, company, salary,
           ROW_NUMBER() OVER (PARTITION BY company ORDER BY salary ASC,  id ASC)  AS asc_rn,
           ROW_NUMBER() OVER (PARTITION BY company ORDER BY salary DESC, id DESC) AS desc_rn
    FROM Employee
)
SELECT id, company, salary
FROM ranked
WHERE asc_rn BETWEEN desc_rn - 1 AND desc_rn + 1;
```

## Interview Syntax to Remember

```sql
-- The median-by-group formula. Memorise it; it covers odd AND even:
WHERE rn >= n/2.0 AND rn <= n/2.0 + 1
-- Use 2.0 not 2: integer division would floor n/2 and break the odd case.

-- Ranking and group size computed in the SAME pass, different windows:
ROW_NUMBER() OVER (PARTITION BY company ORDER BY salary, id)  -- position
COUNT(*)     OVER (PARTITION BY company)                      -- group size
-- An aggregate window with no ORDER BY spans the whole partition.

-- Always add a deterministic tie-break to ORDER BY inside ROW_NUMBER.
-- ORDER BY salary alone gives arbitrary ordering among equal salaries,
-- so the "median row" would vary between runs. ORDER BY salary, id is stable.

-- Engines that DO have percentile functions (know these exist):
PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary)  -- interpolated
PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY salary)  -- an actual row value
-- PostgreSQL, Oracle, SQL Server, Snowflake, BigQuery. Not MySQL.
-- Saying "in Postgres I'd use PERCENTILE_CONT" is a strong interview signal.
```

## Common Mistakes

- Using integer division (`n / 2`), which floors and returns the wrong row for odd-sized groups.
- Omitting the `id` tie-break, giving nondeterministic output on duplicate salaries (company C has two employees at 2645).
- Handling only the odd case and returning one row where two are required.
