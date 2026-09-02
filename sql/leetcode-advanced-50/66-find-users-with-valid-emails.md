# 66. Find Users With Valid E-Mails

| | |
|---|---|
| **LeetCode** | [#1517](https://leetcode.com/problems/find-users-with-valid-e-mails/) |
| **Difficulty** | Easy |
| **Concept** | Regular expressions in SQL |

---

## Problem

Find the users with **valid** emails. A valid email:

- has a **prefix name** and a domain `@leetcode.com`
- the prefix name **starts with a letter**
- the prefix may then contain letters, digits, underscore `_`, period `.` and dash `-`

## Schema

**Users**

| Column | Type |
|---|---|
| user_id | int (PK) |
| name | varchar |
| mail | varchar |

## Example

**Input — Users**

| user_id | name | mail |
|---|---|---|
| 1 | Winston | winston@leetcode.com |
| 2 | Jonathan | jonathanisgreat |
| 3 | Annabelle | bella-@leetcode.com |
| 4 | Sally | sally.come@leetcode.com |
| 5 | Marwan | quarz#2@leetcode.com |
| 6 | David | david69@gmail.com |
| 7 | Shapiro | .shapo@leetcode.com |

**Output**

| user_id | name | mail |
|---|---|---|
| 1 | Winston | winston@leetcode.com |
| 3 | Annabelle | bella-@leetcode.com |
| 4 | Sally | sally.come@leetcode.com |

**Explanation:** row 2 has no domain. Row 5 contains `#`. Row 6 has the wrong domain. Row 7 starts with `.` rather than a letter.

## Approach

A single anchored regular expression. Three parts to get right:

1. **Anchors.** `^` and `$` force the pattern to match the *whole* string. Without them, `quarz#2@leetcode.com` matches on its tail and passes.
2. **First character** must be a letter: `[A-Za-z]`.
3. **Remaining prefix characters**: `[A-Za-z0-9_.\-]*`. The dash must be escaped or placed last inside the class, otherwise it reads as a range.

The literal `.` in `@leetcode.com` should be escaped too — unescaped it matches any character, so `@leetcodeXcom` would pass.

## Solution

```sql
SELECT user_id, name, mail
FROM Users
WHERE mail REGEXP '^[A-Za-z][A-Za-z0-9_.\\-]*@leetcode\\.com$';
```

**PostgreSQL:**

```sql
SELECT user_id, name, mail
FROM Users
WHERE mail ~ '^[A-Za-z][A-Za-z0-9_.\-]*@leetcode\.com$';
```

## Interview Syntax to Remember

```sql
-- Regex operators by dialect:
col REGEXP 'pat'        -- MySQL (RLIKE is a synonym)
col ~ 'pat'             -- PostgreSQL, case sensitive
col ~* 'pat'            -- PostgreSQL, case insensitive
REGEXP_LIKE(col, 'pat') -- Oracle, and MySQL 8+
-- SQL Server has NO regex - fall back to LIKE with character classes.

-- Core regex vocabulary:
^        start of string        $        end of string
[abc]    any one of a, b, c     [^abc]   any one NOT of them
[a-z]    range                  .        any single character
*        0 or more              +        1 or more        ?  0 or 1
{2,5}    between 2 and 5        |        alternation      \\  escape

-- The two escaping traps in one query:
--   \\.  -> a LITERAL dot. Bare . matches ANY character, so '@leetcodeXcom'
--           would pass a pattern written '@leetcode.com'
--   \\-  -> a LITERAL dash inside [ ]. Unescaped and mid-class it means a
--           RANGE. Alternatively put it last: [A-Za-z0-9_.-]
-- MySQL string literals consume one backslash, hence the DOUBLE backslash.

-- ANCHOR your patterns. REGEXP matches a SUBSTRING by default, so an
-- unanchored pattern accepts garbage on either side. ^...$ is almost
-- always what you actually mean.

-- Performance: regex is never index-assisted. On a large table, prefilter
-- with a sargable predicate first, e.g. mail LIKE '%@leetcode.com'.
```

## Common Mistakes

- Omitting `^` and `$`, letting invalid addresses match on a substring.
- Leaving the dot in `leetcode.com` unescaped.
- Placing the dash mid-class unescaped, creating an unintended character range (or a syntax error).
- Using `LIKE` and finding it cannot express "starts with a letter".
