# 02.03.01 · Expressions Strings and Dates

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-02-Views-and-Common-Table-Expressions.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **Core**

**Prerequisite** — Subqueries EXISTS and Set Operations  
**Phase** — Reporting features

## The question to answer

**Why can cleanup inside a filter make lookup expensive?**

CASE classifies rows, TRIM removes surrounding spaces and a range predicate can expose the original indexed value to the optimizer.

## Learning objectives

- Explain how to separate missing values from defaults.
- Demonstrate the result below and defend your answer to “Where does a CASE branch belong for a missing value?”

## How it works

Keep raw input for audit. Normalize into validated columns once where possible. Compare timestamps against boundaries in the stored time basis. A business day in a named zone can span 23 or 25 hours.

## Guided lab

### Starting data

Use a fresh, private practice database for this exercise. Run this once if the tables are absent. For repeat practice use a fresh copy. Shared-session experiments need both connections pointing to the **same committed tables**. One row represents one order in a single currency.

```sql
CREATE TABLE customers_lab(id int PRIMARY KEY);
CREATE TABLE orders_lab(
 id int PRIMARY KEY,
 customer_id int NOT NULL REFERENCES customers_lab(id),
 amount decimal(12,2) NOT NULL CHECK(amount>=0),
 state varchar(12) NOT NULL,
 placed date NOT NULL
);
INSERT INTO customers_lab(id) VALUES (1),(2),(3);
INSERT INTO orders_lab(id,customer_id,amount,state,placed) VALUES
 (1,1,40,'paid','20260101'),
 (2,1,40,'pending','20260102'),
 (3,2,80,'paid','20260103'),
 (4,2,20,'cancelled','20260104');
```

Predict the outcome before execution.

```sql
SELECT id,UPPER(TRIM(state)) AS label,CASE WHEN amount>=50 THEN 'large' ELSE 'small' END AS tier FROM orders_lab WHERE placed>='20260101' AND placed<'20260201' ORDER BY id;
```

### Check your prediction

All four rows qualify. Only ID 3 is large. Test exactly 50 and check the inclusive branch.

### Failure modes and trade-offs

Casting every timestamp to text can change comparisons and prevent an efficient range lookup. Case sensitivity depends on collation and operator.

## Interview practice

### 30 seconds · Why can cleanup inside a filter make lookup expensive?

CASE classifies rows, TRIM removes surrounding spaces and a range predicate can expose the original indexed value to the optimizer. 

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Where does a CASE branch belong for a missing value?**

Test IS NULL before the numeric branches. Otherwise an unknown comparison falls through and a missing amount may be labeled small.

### Five minutes · Design review

**Scenario** — Build a reusable reporting interface with clear date and grain contracts.

**Sample design answer** — Support needs current detail while finance may accept yesterday's snapshot. I would share a definition of paid status, expose the refresh time and reconcile the snapshot against the same cutoff. A live query run later is a poor comparison.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Casting every timestamp to text can change comparisons and prevent an efficient range lookup. |
| 3–4 min | Compare a second approach using what you learned about trimming and case conversion. |
| 4–5 min | Say how you would choose report boundaries and identify one result that would change your decision. |

## Independent assignment

Design validation for blank, NULL and mixed-case labels. Decide if an unknown label should be rejected or quarantined.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

`NULLIF(UPPER(TRIM(state)),'')` maps spaces and empty input to NULL while standardizing case. Accept only known statuses after normalization. Send invalid records to a restricted staging queue with a reason and source ID.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 9.19. Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html) · 8 min

Focus on **CASE and COALESCE**. For interviews, be ready to separate missing values from defaults.

### 🟡 Recommended Reading

[PostgreSQL 19: 9.4. String Functions and Operators](https://www.postgresql.org/docs/current/functions-string.html) · 12 min

Focus on **trimming and case conversion**. For interviews, be ready to define a normalization rule.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 9.9. Date/Time Functions and Operators](https://www.postgresql.org/docs/current/functions-datetime.html) · 18 min

Focus on **date arithmetic and time zones**. For interviews, be ready to choose report boundaries.

## Revision and progress

**Recall cue** — Where does a CASE branch belong for a missing value?  
**Key point** — Test IS NULL before the numeric branches.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-02-Views-and-Common-Table-Expressions.md)
