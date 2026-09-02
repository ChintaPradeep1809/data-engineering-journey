# 03. Big Countries

| | |
|---|---|
| **LeetCode** | [#595](https://leetcode.com/problems/big-countries/) |
| **Difficulty** | Easy |
| **Concept** | `WHERE` + `OR`, projection order |

---

## Problem

A country is **big** if its area is at least 3,000,000 km² **or** its population is at least 25,000,000. Report the name, population and area of each big country.

## Schema

**World**

| Column | Type |
|---|---|
| name | varchar (PK) |
| continent | varchar |
| area | int |
| population | int |
| gdp | bigint |

## Example

**Input — World**

| name | continent | area | population | gdp |
|---|---|---|---|---|
| Afghanistan | Asia | 652230 | 25500100 | 20343000000 |
| Albania | Europe | 28748 | 2831741 | 12960000000 |
| Algeria | Africa | 2381741 | 37100000 | 188681000000 |
| Andorra | Europe | 468 | 78115 | 3712000000 |
| Angola | Africa | 1246700 | 20609294 | 100990000000 |

**Output**

| name | population | area |
|---|---|---|
| Afghanistan | 25500100 | 652230 |
| Algeria | 37100000 | 2381741 |

**Explanation:** Afghanistan and Algeria clear the population bar; neither clears the area bar, but `OR` only needs one.

## Approach

Straight filter with `OR`. Note the requested output column **order** differs from the table order — the `SELECT` list controls it.

## Solution

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
   OR population >= 25000000;
```

**Alternative — `UNION` form.** Occasionally asked because each branch can use its own index instead of forcing a full scan for the `OR`:

```sql
SELECT name, population, area FROM World WHERE area >= 3000000
UNION
SELECT name, population, area FROM World WHERE population >= 25000000;
```

## Interview Syntax to Remember

```sql
-- Column order in SELECT defines output order, independent of table definition
SELECT name, population, area

-- UNION     -> removes duplicates (implicit DISTINCT, pays for a sort)
-- UNION ALL -> keeps duplicates, faster; use when branches are disjoint
-- Here UNION (not UNION ALL) is required: a country satisfying both
-- predicates would otherwise appear twice.
```

## Common Mistakes

- Using `AND` instead of `OR` — the word "or" in the statement is the whole test.
- Returning columns in table order rather than the requested order.
- Using `UNION ALL` in the alternative form and duplicating countries that match both conditions.
