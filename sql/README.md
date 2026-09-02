# SQL

SQL practice and interview preparation, part of the [data-engineering-journey](../) repo.

**100 LeetCode SQL problems**, one file per question, each with the problem, schema, a worked example with input/output, the approach, one or more solutions, the syntax worth memorising for interviews, and the mistakes people actually make.

## Contents

| Folder | What it is |
|---|---|
| [leetcode-top-50/](leetcode-top-50/) | **Questions 1–50.** The fundamentals: SELECT, joins, aggregation, `CASE`, window functions, strings, ranking. Start here. |
| [leetcode-advanced-50/](leetcode-advanced-50/) | **Questions 51–100.** Recursive CTEs, window frames, gaps and islands, pivoting, cohort analysis, graph queries. |
| [leetcode-sql-100/](leetcode-sql-100/) | Day-wise practice sets (day-1 … day-11), questions first and answers below. |

## Start here

| | |
|---|---|
| [Top 50 index](leetcode-top-50/README.md) | All 50 grouped by concept, plus the ten traps that decide most SQL interviews |
| [Top 50 cheatsheet](leetcode-top-50/SYNTAX-CHEATSHEET.md) | Clause execution order, NULL semantics, joins, aggregation, ranking, dialect table |
| [Advanced 50 index](leetcode-advanced-50/README.md) | Questions 51–100 by concept, plus ten advanced traps |
| [Advanced 50 cheatsheet](leetcode-advanced-50/SYNTAX-CHEATSHEET.md) | Window frames, recursive CTEs, spines, pivots, cohorts, medians, regex |

## Suggested path

1. Work through the **Top 50 in order** — the concepts build on each other.
2. Read each question's **Problem**, **Schema** and **Example**, write your own query, *then* compare.
3. Read the **Interview Syntax to Remember** and **Common Mistakes** sections **even when your answer was right** — that is where most of the value is.
4. Move to the **Advanced 50**. It references the Top 50 throughout and assumes that ground is covered.
5. Use `leetcode-sql-100/` for extra reps.

Before an interview, re-read the two cheatsheets and the traps lists rather than re-solving problems.

## Coverage

Across the 100: basic and conditional filtering, `NULL` semantics, every join type including range and anti-joins, aggregation and `HAVING`, group-level conditions (only/never/all), set operators, the full window function surface (ranking, offset, frames, partitioned aggregates), recursive CTEs, gaps and islands, pivot and unpivot, cohort and retention analysis, relational division, undirected graph queries, median without a `MEDIAN` function, date arithmetic and bucketing, string functions and regex, and DML.

## Notes

Queries are written in **MySQL** dialect (LeetCode's default), with PostgreSQL, SQL Server and Oracle differences called out inline wherever they matter.
