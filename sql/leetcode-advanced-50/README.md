# LeetCode SQL — Advanced 50 (Questions 51–100)

The second half of the 100. These are the problems expected at **Data Engineer (2–4 yrs), Senior Data Analyst, Analytics Engineer and BI Engineer** level.

Same format as the [Top 50](../leetcode-top-50/README.md): each file has the problem, schema, a worked example with input/output, the approach, one or more solutions, the syntax worth memorising, and the mistakes people actually make.

> **Prerequisite:** finish the [Top 50](../leetcode-top-50/README.md) first. These files reference it constantly (e.g. "the rate idiom from Q14", "the island key from Q50") and assume that ground is covered.

---

## A note on the source list

The 50-question advanced list this was built from had **21 questions already covered in the Top 50**. Rewriting them here would have produced duplicate files and taught nothing new, so 51–100 are **50 distinct problems**: the 29 genuinely new ones, plus 21 chosen to close the gaps that list left open — **recursive CTEs, pivoting/unpivoting and cohort analysis** were named as must-master concepts but barely appeared in it.

Nothing is lost. The [mapping table](#mapping-from-the-original-advanced-list) at the bottom points every one of the original 50 to its file.

---

## The 50

### Rates, ratios and multi-key joins (51–58)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 51 | [Trips and Users](51-trips-and-users.md) | 262 | Hard | Same dimension joined twice (role-playing) |
| 52 | [Tree Node](52-tree-node.md) | 608 | Medium | `CASE` ordering + `EXISTS` on a self-reference |
| 53 | [Median Employee Salary](53-median-employee-salary.md) | 569 | Hard | Median per group, odd and even in one test |
| 54 | [Nth Highest Salary](54-nth-highest-salary.md) | 177 | Medium | Parameterised Nth inside a function |
| 55 | [Game Play Analysis III](55-game-play-analysis-iii.md) | 534 | Medium | Running total per entity |
| 56 | [User Activity for the Past 30 Days II](56-user-activity-for-the-past-30-days-ii.md) | 1142 | Easy | Ratio of two distinct counts |
| 57 | [Monthly Transactions II](57-monthly-transactions-ii.md) | 1205 | Medium | Normalise two event types, each with its own date |
| 58 | [Reported Posts II](58-reported-posts-ii.md) | 1132 | Medium | Average of daily ratios |

### Spines, series and recursive generation (59–63)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 59 | [Active Users](59-active-users.md) | 1454 | Medium | Consecutive-day streaks (date islands) |
| 60 | [Hopper Company Queries I](60-hopper-company-queries-i.md) | 1635 | Hard | Recursive month spine + cumulative headcount |
| 61 | [Hopper Company Queries III](61-hopper-company-queries-iii.md) | 1651 | Hard | **Forward-looking** window frame |
| 62 | [Find the Start and End Number of Continuous Ranges](62-find-the-start-and-end-number-of-continuous-ranges.md) | 1285 | Medium | Island boundaries via `MIN`/`MAX` |
| 63 | [Find Median Given Frequency of Numbers](63-find-median-given-frequency-of-numbers.md) | 571 | Hard | Median over a frequency table |

### Group-level conditions and strings (64–71)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 64 | [Sales Analysis III](64-sales-analysis-iii.md) | 1084 | Easy | **"Only"** = `HAVING`, not `WHERE` |
| 65 | [Customer Placing the Largest Number of Orders](65-customer-placing-the-largest-number-of-orders.md) | 586 | Easy | Top-1 and the tie follow-up |
| 66 | [Find Users With Valid E-Mails](66-find-users-with-valid-emails.md) | 1517 | Easy | Anchored regular expressions |
| 67 | [Calculate Special Bonus](67-calculate-special-bonus.md) | 1873 | Easy | `CASE` + collation/case-sensitivity |
| 68 | [Employees Earning More Than Their Managers](68-employees-earning-more-than-their-managers.md) | 181 | Easy | Self join, child → parent |
| 69 | [Customers Who Never Order](69-customers-who-never-order.md) | 183 | Easy | Anti-join, all three ways |
| 70 | [Number of Calls Between Two Persons](70-number-of-calls-between-two-persons.md) | 1699 | Medium | `LEAST`/`GREATEST` pair normalisation |
| 71 | [Capital Gain/Loss](71-capital-gain-loss.md) | 1393 | Medium | Signed conditional aggregation |

### The `ON`-vs-`WHERE` rule and frames (72–79)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 72 | [Market Analysis I](72-market-analysis-i.md) | 1158 | Medium | **Filter in `ON`, not `WHERE`, on a `LEFT JOIN`** |
| 73 | [Market Analysis II](73-market-analysis-ii.md) | 1159 | Hard | Nth per group + `NULL` doing the fallback |
| 74 | [Group Sold Products By The Date](74-group-sold-products-by-the-date.md) | 1484 | Easy | String aggregation across dialects |
| 75 | [Find Cumulative Salary of an Employee](75-find-cumulative-salary-of-an-employee.md) | 579 | Hard | **`RANGE` vs `ROWS`** frames |
| 76 | [Find the Quiet Students in All Exams](76-find-the-quiet-students-in-all-exams.md) | 1412 | Hard | "Never the extreme" — double ranking |
| 77 | [Find Trending Hashtags](77-find-trending-hashtags.md) | 3087 | Medium | Token extraction from free text |
| 78 | [Find Bursty Behavior](78-find-bursty-behavior.md) | 3089 | Medium | Rolling 7-day peak vs a baseline |
| 79 | [Find Overbooked Employees](79-find-overbooked-employees.md) | 3611 | Medium | Week bucketing + counting qualifying periods |

### Recursive CTEs (80–84)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 80 | [All People Report to the Given Manager](80-all-people-report-to-the-given-manager.md) | 1270 | Medium | **Walking a hierarchy** to any depth |
| 81 | [Find the Missing IDs](81-find-the-missing-ids.md) | 1613 | Hard | Recursive CTE as a number generator |
| 82 | [Find the Subtasks That Did Not Execute](82-find-the-subtasks-that-did-not-execute.md) | 1767 | Hard | Variable-length series **per row** |
| 83 | [Total Sales Amount by Year](83-total-sales-amount-by-year.md) | 1384 | Hard | Splitting a date range across years |
| 84 | [Number of Transactions per Visit](84-number-of-transactions-per-visit.md) | 1336 | Hard | Histogram with empty buckets |

### Pivoting and cohort analysis (85–89)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 85 | [Students Report By Geography](85-students-report-by-geography.md) | 618 | Hard | **Pivot** with a synthetic row key |
| 86 | [Product's Price for Each Store](86-products-price-for-each-store.md) | 1777 | Easy | Pivot with a natural row key |
| 87 | [Rearrange Products Table](87-rearrange-products-table.md) | 1795 | Easy | **Unpivot** — wide to long |
| 88 | [Game Play Analysis V](88-game-play-analysis-v.md) | 1097 | Hard | **Cohort retention** by install date |
| 89 | [Report Contiguous Dates](89-report-contiguous-dates.md) | 1225 | Hard | Islands across two tables, with a label |

### Ranking, graphs and window edge cases (90–100)

| # | Question | LC | Difficulty | Key idea |
|---|---|---|---|---|
| 90 | [Get the Second Most Recent Activity](90-get-the-second-most-recent-activity.md) | 1369 | Hard | Nth per group **with a fallback** |
| 91 | [Running Total for Different Genders](91-running-total-for-different-genders.md) | 1308 | Medium | Running total per category |
| 92 | [Tournament Winners](92-tournament-winners.md) | 1194 | Hard | Unpivot both sides, then tie-broken top-1 |
| 93 | [Team Scores in Football Tournament](93-team-scores-in-football-tournament.md) | 1212 | Medium | Points from both sides of a fixture |
| 94 | [Article Views II](94-article-views-ii.md) | 1149 | Medium | Composite `GROUP BY` (per user **per day**) |
| 95 | [Page Recommendations](95-page-recommendations.md) | 1264 | Medium | Friend-of-a-friend over an undirected graph |
| 96 | [Leetcodify Similar Friends](96-leetcodify-similar-friends.md) | 1919 | Hard | Co-occurrence via composite self join |
| 97 | [Biggest Window Between Visits](97-biggest-window-between-visits.md) | 1709 | Medium | `LEAD` with a **default** for the last row |
| 98 | [The Most Frequently Ordered Products for Each Customer](98-most-frequently-ordered-products-for-each-customer.md) | 1596 | Medium | Top-N per group keeping ties |
| 99 | [First and Last Call On the Same Day](99-first-and-last-call-on-the-same-day.md) | 1972 | Hard | **The `LAST_VALUE` frame trap** |
| 100 | [Project Employees III](100-project-employees-iii.md) | 1077 | Medium | `RANK` vs `ROW_NUMBER`, one last time |

---

## Concept coverage

| Concept | Questions |
|---|---|
| Recursive CTEs | 60, 61, 80, 81, 82, 84 |
| Gaps and islands | 59, 62, 89 |
| Window frames (`ROWS` / `RANGE`) | 61, 75, 78, 99 |
| Running totals & rolling windows | 55, 61, 63, 75, 91 |
| Ranking (`RANK` / `DENSE_RANK` / `ROW_NUMBER`) | 53, 54, 73, 76, 90, 92, 98, 100 |
| `LAG` / `LEAD` / `FIRST_VALUE` / `LAST_VALUE` | 97, 99 |
| Cohort & retention analysis | 88 |
| Pivot / unpivot | 85, 86, 87 |
| Group-level conditions (only / never / all) | 64, 76 |
| Undirected graphs & pair normalisation | 70, 95, 96 |
| Unpivoting two-sided facts | 57, 87, 92, 93, 99 |
| Anti-joins | 69, 81, 82 |
| Spines & empty buckets | 60, 61, 81, 82, 83, 84 |
| Date arithmetic & bucketing | 57, 59, 77, 78, 79, 83, 97 |
| Strings & regex | 66, 74, 77 |
| Median & percentiles | 53, 63 |
| Two-stage aggregation | 58, 79, 84, 98 |

---

## The ten advanced traps

Beyond the ten in the [Top 50 README](../leetcode-top-50/README.md#the-ten-traps-that-decide-most-interviews):

1. **`LAST_VALUE` with the default frame returns the current row**, not the partition's last. It needs `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`. → Q99
2. **A `WHERE` filter on the right table of a `LEFT JOIN` silently makes it an `INNER JOIN`.** Put it in `ON`. → Q72, Q73
3. **`ROWS` counts rows; `RANGE` counts values.** With gaps in a sequence they give different answers. → Q75, Q61
4. **"Only / never / always" are `HAVING` conditions**, not `WHERE` filters. → Q64, Q76
5. **Filter before you window.** Ranking or numbering before the filter corrupts island keys and as-of lookups. → Q59, Q89
6. **`GROUP BY` cannot invent buckets that have no rows.** Generate a spine. → Q60, Q81, Q84
7. **Undirected relationships need both directions.** A one-sided read silently loses half the graph. → Q70, Q95
8. **`SUM` over zero rows is `NULL`; `COUNT` is `0`.** → Q93
9. **Average of ratios ≠ ratio of sums.** Read which one the question wants. → Q58
10. **Recursive CTEs need a termination guard**, and cycles in the data will hang or hit the depth cap. → Q80

---

## Mapping from the original advanced list

Every question from the source list, and where it lives.

| Original # | Question | File |
|---|---|---|
| 1 | Trips and Users | [Q51](51-trips-and-users.md) |
| 2 | Human Traffic of Stadium | [Q50](../leetcode-top-50/50-human-traffic-of-stadium.md) |
| 3 | Tree Node | [Q52](52-tree-node.md) |
| 4 | Exchange Seats | [Q38](../leetcode-top-50/38-exchange-seats.md) |
| 5 | Median Employee Salary | [Q53](53-median-employee-salary.md) |
| 6 | Department Top Three Salaries | [Q44](../leetcode-top-50/44-department-top-three-salaries.md) |
| 7 | Consecutive Numbers | [Q33](../leetcode-top-50/33-consecutive-numbers.md) |
| 8 | Rank Scores | [Q49](../leetcode-top-50/49-rank-scores.md) |
| 9 | Nth Highest Salary | [Q54](54-nth-highest-salary.md) |
| 10 | Second Highest Salary | [Q48](../leetcode-top-50/48-second-highest-salary.md) |
| 11 | Managers with at Least 5 Direct Reports | [Q13](../leetcode-top-50/13-managers-with-at-least-5-direct-reports.md) |
| 12 | Friend Requests II | [Q41](../leetcode-top-50/41-friend-requests-ii-who-has-the-most-friends.md) |
| 13 | Restaurant Growth | [Q40](../leetcode-top-50/40-restaurant-growth.md) |
| 14 | Investments in 2016 | [Q42](../leetcode-top-50/42-investments-in-2016.md) |
| 15 | Movie Rating | [Q39](../leetcode-top-50/39-movie-rating.md) |
| 16 | Product Price at a Given Date | [Q34](../leetcode-top-50/34-product-price-at-a-given-date.md) |
| 17 | Immediate Food Delivery II | [Q21](../leetcode-top-50/21-immediate-food-delivery-ii.md) |
| 18 | Game Play Analysis III | [Q55](55-game-play-analysis-iii.md) |
| 19 | Game Play Analysis IV | [Q22](../leetcode-top-50/22-game-play-analysis-iv.md) |
| 20 | User Activity for the Past 30 Days II | [Q56](56-user-activity-for-the-past-30-days-ii.md) |
| 21 | Monthly Transactions II | [Q57](57-monthly-transactions-ii.md) |
| 22 | Reported Posts II | [Q58](58-reported-posts-ii.md) |
| 23 | Active Users | [Q59](59-active-users.md) |
| 24 | Hopper Company Queries I | [Q60](60-hopper-company-queries-i.md) |
| 25 | Hopper Company Queries III | [Q61](61-hopper-company-queries-iii.md) |
| 26 | Monthly Transactions I | [Q20](../leetcode-top-50/20-monthly-transactions-i.md) |
| 27 | Customers Who Bought All Products | [Q29](../leetcode-top-50/29-customers-who-bought-all-products.md) |
| 28 | Product Sales Analysis III | [Q25](../leetcode-top-50/25-product-sales-analysis-iii.md) |
| 29 | The Number of Employees Which Report to Each Employee | [Q30](../leetcode-top-50/30-the-number-of-employees-which-report-to-each-employee.md) |
| 30 | Primary Department for Each Employee | [Q31](../leetcode-top-50/31-primary-department-for-each-employee.md) |
| 31 | Find the Start and End Number of Continuous Ranges | [Q62](62-find-the-start-and-end-number-of-continuous-ranges.md) |
| 32 | Find Median Given Frequency of Numbers | [Q63](63-find-median-given-frequency-of-numbers.md) |
| 33 | Sales Analysis III | [Q64](64-sales-analysis-iii.md) |
| 34 | Customer Placing the Largest Number of Orders | [Q65](65-customer-placing-the-largest-number-of-orders.md) |
| 35 | Find Users With Valid E-Mails | [Q66](66-find-users-with-valid-emails.md) |
| 36 | Calculate Special Bonus | [Q67](67-calculate-special-bonus.md) |
| 37 | Employees Earning More Than Their Managers | [Q68](68-employees-earning-more-than-their-managers.md) |
| 38 | Customers Who Never Order | [Q69](69-customers-who-never-order.md) |
| 39 | Rising Temperature | [Q09](../leetcode-top-50/09-rising-temperature.md) |
| 40 | Last Person to Fit in the Bus | [Q35](../leetcode-top-50/35-last-person-to-fit-in-the-bus.md) |
| 41 | Number of Calls Between Two Persons | [Q70](70-number-of-calls-between-two-persons.md) |
| 42 | Capital Gain/Loss | [Q71](71-capital-gain-loss.md) |
| 43 | Market Analysis I | [Q72](72-market-analysis-i.md) |
| 44 | Market Analysis II | [Q73](73-market-analysis-ii.md) |
| 45 | Group Sold Products By The Date | [Q74](74-group-sold-products-by-the-date.md) |
| 46 | Find Cumulative Salary of an Employee | [Q75](75-find-cumulative-salary-of-an-employee.md) |
| 47 | Find the Quiet Students in All Exams | [Q76](76-find-the-quiet-students-in-all-exams.md) |
| 48 | Find Trending Hashtags | [Q77](77-find-trending-hashtags.md) |
| 49 | Find Bursty Behavior | [Q78](78-find-bursty-behavior.md) |
| 50 | Find Overbooked Employees | [Q79](79-find-overbooked-employees.md) |

**Added to fill 80–100** (covering recursive CTEs, pivoting and cohort analysis): Q80–Q100 above.

---

## Where to go after this

You now have 100 problems covering essentially every SQL pattern that appears in Data Engineering interviews. What is genuinely *not* here, and is worth learning next:

- **Query optimisation** — reading `EXPLAIN` plans, index design, partition pruning, join strategies (hash vs merge vs nested loop)
- **Warehouse modelling** — star schemas, SCD Type 2, fact grain, incremental/idempotent loads (much of it already in [`Datawarehouse/`](../../Datawarehouse/))
- **Engine-specific SQL** — Spark SQL, BigQuery, Snowflake: `QUALIFY`, array/struct handling, `LATERAL VIEW EXPLODE`
- **Practising out loud.** At this point the bottleneck is rarely writing the query — it is narrating the approach, naming the trade-off, and volunteering the edge case before being asked.
