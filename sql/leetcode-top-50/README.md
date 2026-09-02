# LeetCode SQL — Top 50

The 50 questions that cover the SQL concepts asked in Data Engineering, Data Analyst and BI Engineer interviews.

Each question lives in its own file with the **problem statement, table schemas, a worked example with input/output, the approach, one or more solutions, the syntax worth memorising, and the mistakes people actually make**.

Also here: **[SYNTAX-CHEATSHEET.md](SYNTAX-CHEATSHEET.md)** — every syntax note from all 50 files, consolidated for a last-minute revision pass.

---

## How to use this

1. Read the **Problem**, **Schema** and **Example** sections only.
2. Write your own query before scrolling.
3. Compare against **Solution**, then read **Interview Syntax to Remember** and **Common Mistakes** even when you got it right — that is where most of the value is.

If you can solve all 50 without looking, your SQL fundamentals are solid.

---

## The 50

### Basic SELECT / WHERE (1–5)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 01 | [Recyclable and Low Fat Products](01-recyclable-and-low-fat-products.md) | 1757 | Easy | `WHERE` + `AND` |
| 02 | [Find Customer Referee](02-find-customer-referee.md) | 584 | Easy | `NULL` is not `!=` |
| 03 | [Big Countries](03-big-countries.md) | 595 | Easy | `OR`, projection order |
| 04 | [Article Views I](04-article-views-i.md) | 1148 | Easy | `DISTINCT`, clause execution order |
| 05 | [Invalid Tweets](05-invalid-tweets.md) | 1683 | Easy | `CHAR_LENGTH` vs `LENGTH` |

### Joins (6–20)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 06 | [Replace Employee ID With The Unique Identifier](06-replace-employee-id-with-the-unique-identifier.md) | 1378 | Easy | `LEFT JOIN` |
| 07 | [Product Sales Analysis I](07-product-sales-analysis-i.md) | 1068 | Easy | Fact → dimension lookup |
| 08 | [Customer Who Visited but Did Not Make Any Transactions](08-customer-who-visited-but-did-not-make-any-transactions.md) | 1581 | Easy | Anti-join |
| 09 | [Rising Temperature](09-rising-temperature.md) | 197 | Easy | Self join on a date offset |
| 10 | [Average Time of Process per Machine](10-average-time-of-process-per-machine.md) | 1661 | Easy | Self join on status |
| 11 | [Employee Bonus](11-employee-bonus.md) | 577 | Easy | `LEFT JOIN` + `NULL` filter |
| 12 | [Students and Examinations](12-students-and-examinations.md) | 1280 | Easy | `CROSS JOIN` grid, `COUNT(col)` vs `COUNT(*)` |
| 13 | [Managers with at Least 5 Direct Reports](13-managers-with-at-least-5-direct-reports.md) | 570 | Medium | `HAVING` vs `WHERE` |
| 14 | [Confirmation Rate](14-confirmation-rate.md) | 1934 | Medium | `AVG(CASE ...)` as a rate |
| 15 | [Not Boring Movies](15-not-boring-movies.md) | 620 | Easy | Modulo + `ORDER BY DESC` |
| 16 | [Average Selling Price](16-average-selling-price.md) | 1251 | Easy | Range join, weighted average |
| 17 | [Project Employees I](17-project-employees-i.md) | 1075 | Easy | `AVG` + `ROUND` |
| 18 | [Percentage of Users Attended a Contest](18-percentage-of-users-attended-a-contest.md) | 1633 | Easy | Scalar subquery denominator |
| 19 | [Queries Quality and Percentage](19-queries-quality-and-percentage.md) | 1211 | Easy | Avg of ratios vs ratio of sums |
| 20 | [Monthly Transactions I](20-monthly-transactions-i.md) | 1193 | Medium | Date truncation + conditional aggregation |

### Aggregations (21–30)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 21 | [Immediate Food Delivery II](21-immediate-food-delivery-ii.md) | 1174 | Medium | First row per group |
| 22 | [Game Play Analysis IV](22-game-play-analysis-iv.md) | 550 | Medium | Day-1 retention |
| 23 | [Number of Unique Subjects Taught by Each Teacher](23-number-of-unique-subjects-taught-by-each-teacher.md) | 2356 | Easy | `COUNT(DISTINCT ...)` |
| 24 | [User Activity for the Past 30 Days I](24-user-activity-for-the-past-30-days-i.md) | 1141 | Easy | Rolling date window, DAU |
| 25 | [Product Sales Analysis III](25-product-sales-analysis-iii.md) | 1070 | Medium | First per group, keeping ties |
| 26 | [Classes More Than 5 Students](26-classes-more-than-5-students.md) | 596 | Easy | `GROUP BY` + `HAVING` |
| 27 | [Find Followers Count](27-find-followers-count.md) | 1729 | Easy | `GROUP BY` + `COUNT` |
| 28 | [Biggest Single Number](28-biggest-single-number.md) | 619 | Easy | `NULL` vs no rows |
| 29 | [Customers Who Bought All Products](29-customers-who-bought-all-products.md) | 1045 | Medium | Relational division |
| 30 | [The Number of Employees Which Report to Each Employee](30-the-number-of-employees-which-report-to-each-employee.md) | 1731 | Easy | Self join + rounding traps |

### CASE WHEN & self joins (31–37)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 31 | [Primary Department for Each Employee](31-primary-department-for-each-employee.md) | 1789 | Easy | `UNION ALL` of two cases |
| 32 | [Triangle Judgement](32-triangle-judgement.md) | 610 | Easy | `CASE` in `SELECT` |
| 33 | [Consecutive Numbers](33-consecutive-numbers.md) | 180 | Medium | Three-way self join / `LAG` |
| 34 | [Product Price at a Given Date](34-product-price-at-a-given-date.md) | 1164 | Medium | As-of lookup + default |
| 35 | [Last Person to Fit in the Bus](35-last-person-to-fit-in-the-bus.md) | 1204 | Medium | Running total |
| 36 | [Count Salary Categories](36-count-salary-categories.md) | 1907 | Medium | Forcing zero-count buckets |
| 37 | [Employees Whose Manager Left the Company](37-employees-whose-manager-left-the-company.md) | 1978 | Easy | Self anti-join, two kinds of `NULL` |

### Window functions (38–44)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 38 | [Exchange Seats](38-exchange-seats.md) | 626 | Medium | Parity `CASE` + `LEAD`/`LAG` |
| 39 | [Movie Rating](39-movie-rating.md) | 1341 | Medium | Two top-1 queries, `UNION ALL` |
| 40 | [Restaurant Growth](40-restaurant-growth.md) | 1321 | Medium | 7-day moving average, `ROWS` frame |
| 41 | [Friend Requests II: Who Has the Most Friends](41-friend-requests-ii-who-has-the-most-friends.md) | 602 | Medium | Unpivot a symmetric edge |
| 42 | [Investments in 2016](42-investments-in-2016.md) | 585 | Medium | Two partitions in one pass |
| 43 | [Department Highest Salary](43-department-highest-salary.md) | 184 | Medium | Max per group with ties |
| 44 | [Department Top Three Salaries](44-department-top-three-salaries.md) | 185 | **Hard** | `DENSE_RANK` vs `RANK` |

### Strings, cleanup, ranking, advanced (45–50)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 45 | [Fix Names in a Table](45-fix-names-in-a-table.md) | 1667 | Easy | `UPPER`/`LOWER`/`SUBSTRING`/`CONCAT` |
| 46 | [Patients With a Condition](46-patients-with-a-condition.md) | 1527 | Easy | `LIKE` prefix matching |
| 47 | [Delete Duplicate Emails](47-delete-duplicate-emails.md) | 196 | Easy | `DELETE` with a self join |
| 48 | [Second Highest Salary](48-second-highest-salary.md) | 176 | Medium | Nth highest, `null` when absent |
| 49 | [Rank Scores](49-rank-scores.md) | 178 | Medium | `DENSE_RANK` |
| 50 | [Human Traffic of Stadium](50-human-traffic-of-stadium.md) | 601 | **Hard** | Gaps and islands |

---

## Concept coverage

| Concept | Questions |
|---|---|
| Basic `SELECT` / `WHERE` | 1–5 |
| `NULL` semantics | 2, 11, 28, 34, 37 |
| Joins (inner, left, cross, self, range) | 6–20, 30, 33, 37 |
| Anti-joins / `NOT EXISTS` | 8, 29, 34, 37 |
| Aggregations & `HAVING` | 13, 21–30 |
| Conditional aggregation (`CASE` in aggregates) | 10, 14, 19, 20, 36 |
| `CASE WHEN` | 31–36, 38 |
| Set operators (`UNION` / `UNION ALL`) | 3, 31, 34, 36, 39, 41 |
| Window — ranking | 21, 25, 43, 44, 49 |
| Window — offset (`LAG` / `LEAD`) | 9, 33, 38 |
| Window — frames (running / moving) | 35, 40 |
| Window — partitioned aggregates | 31, 42, 50 |
| Date handling | 9, 16, 20, 22, 24, 34, 39, 40 |
| String functions | 5, 45, 46 |
| DML (`DELETE`) | 47 |
| Gaps and islands | 33, 50 |

---

## The ten traps that decide most interviews

1. **`NULL` breaks `!=`.** `col != 2` drops NULL rows. → Q02, Q11
2. **`COUNT(*)` vs `COUNT(col)`.** After a `LEFT JOIN`, only `COUNT(col)` can return 0. → Q12
3. **A `WHERE` on the right table turns a `LEFT JOIN` into an `INNER JOIN`.** → Q11
4. **`ROW_NUMBER` / `RANK` / `DENSE_RANK` are not interchangeable.** → Q25, Q43, Q44, Q49
5. **Window functions cannot be used in `WHERE`** — nest them in a subquery or CTE. → Q21, Q44
6. **Integer division truncates.** Multiply by `1.0` or cast. → Q18, Q19
7. **`GROUP BY` cannot invent groups that have no rows.** → Q36
8. **An aggregate with no `GROUP BY` returns one `NULL` row; `LIMIT 1` returns none.** → Q28, Q48
9. **`NOT IN` returns nothing if the subquery yields a `NULL`.** Use `NOT EXISTS`. → Q08, Q37
10. **An N-day window is `N-1 PRECEDING`.** → Q24, Q40

---

## Next

**Advanced 50** — deeper window functions, recursive CTEs, cohort and funnel analysis, sessionisation, pivots, and query optimisation.
