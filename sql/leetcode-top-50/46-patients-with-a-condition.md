# 46. Patients With a Condition

| | |
|---|---|
| **LeetCode** | [#1527](https://leetcode.com/problems/patients-with-a-condition/) |
| **Difficulty** | Easy |
| **Concept** | `LIKE` pattern matching on a delimited list |

---

## Problem

Find patients who have **Type I Diabetes**. The `conditions` column holds space-separated condition codes, and Type I Diabetes codes always start with the prefix `DIAB1`.

## Schema

**Patients**

| Column | Type | Notes |
|---|---|---|
| patient_id | int (PK) | |
| patient_name | varchar | |
| conditions | varchar | space-separated codes, may be empty |

## Example

**Input — Patients**

| patient_id | patient_name | conditions |
|---|---|---|
| 1 | Daniel | YFEV COUGH |
| 2 | Alice | |
| 3 | Bob | DIAB100 MYOP |
| 4 | George | ACNE DIAB100 |
| 5 | Alain | DIAB201 |

**Output**

| patient_id | patient_name | conditions |
|---|---|---|
| 3 | Bob | DIAB100 MYOP |
| 4 | George | ACNE DIAB100 |

**Explanation:** Bob's code starts the string; George's appears mid-string after a space. Alain's `DIAB201` merely *contains* no `DIAB1` prefix — it must not match.

## Approach

The prefix can appear in two positions: at the very start of the string, or immediately after a space. A naive `LIKE '%DIAB1%'` is wrong because it would also match a code such as `XDIAB100` where `DIAB1` is not a prefix at all.

So two patterns, joined with `OR`.

## Solution

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

**Alternative — regex, more precise about the word boundary:**

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions REGEXP '\\bDIAB1';
```

## Interview Syntax to Remember

```sql
-- LIKE wildcards - only two, and this is the whole vocabulary:
%    -- any sequence of characters, including none
_    -- exactly one character
LIKE 'DIAB1%'    -- starts with
LIKE '%DIAB1'    -- ends with
LIKE '%DIAB1%'   -- contains anywhere  <- too loose for this problem
ESCAPE '!'       -- to match a literal % or _ :  LIKE '100!%' ESCAPE '!'

-- Performance: a leading % makes LIKE non-sargable (no index seek).
-- 'DIAB1%' CAN use an index; '%DIAB1%' cannot. Worth saying aloud.

-- Regex, by dialect:
col REGEXP 'pat'      -- MySQL
col RLIKE 'pat'       -- MySQL alias
col ~ 'pat'           -- PostgreSQL (case sensitive), ~* insensitive
REGEXP_LIKE(col,'pat')-- Oracle

-- Case sensitivity depends on COLLATION, not on LIKE itself. MySQL's
-- default collation is case-INsensitive; PostgreSQL LIKE is case-SENSITIVE
-- (use ILIKE there).

-- Design note worth raising: storing a delimited list in one column
-- violates first normal form. The clean model is a patient_conditions
-- child table, which would turn this into a trivial join.
```

## Common Mistakes

- Using only `LIKE '%DIAB1%'`, which over-matches codes where `DIAB1` is a substring rather than a prefix.
- Using only `LIKE 'DIAB1%'`, which misses George's mid-string code.
- Forgetting the space in `'% DIAB1%'` and reintroducing the over-match.
