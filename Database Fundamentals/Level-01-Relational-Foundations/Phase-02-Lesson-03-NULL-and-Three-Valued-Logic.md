# 01.02.03 · NULL and Three Valued Logic

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-02-Keys-Constraints-and-Relationships.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-01-CRUD-and-Safe-Changes.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **High**

**Prerequisite** — Keys Constraints and Relationships  
**Phase** — Tables and integrity

## The question to answer

**Why does a filter lose rows with missing amounts?**

NULL marks absence of a known value. An ordinary comparison with NULL yields UNKNOWN. WHERE retains only TRUE.

## Learning objectives

- Explain how to reason about unknown results.
- Demonstrate the result below and defend your answer to “Does NULL equal another NULL in GROUP BY?”

## How it works

Think of an unanswered survey question. Neither yes nor no describes it. NOT UNKNOWN remains UNKNOWN. IS NULL tests absence directly. COALESCE selects the first non-null alternative and can change business meaning.

## Guided lab

Predict the outcome before execution.

```sql
SELECT id FROM (VALUES(1,0),(2,NULL),(3,7)) AS x(id,n) WHERE n <> 0;
```

### Check your prediction

Only 3 passes. Add OR n IS NULL to include 2. Compare with COALESCE(n,0) <> 0.

### Failure modes and trade-offs

Replacing missing values before computing an average changes the denominator. Keep raw and displayed values separate.

## Interview practice

### 30 seconds · Why does a filter lose rows with missing amounts?

NULL marks absence of a known value. An ordinary comparison with NULL yields UNKNOWN.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Does NULL equal another NULL in GROUP BY?**

Ordinary equality returns UNKNOWN. Grouping collects null grouping keys together. Two missing observations can therefore share a group without comparing equal.

### Five minutes · Design review

**Scenario** — Model customers and orders including a rejected orphan and a missing value.

**Sample design answer** — I would accept an order only for an existing buyer and record price in an exact type. A missing price and a zero price need different treatment. My negative tests would use an orphan buyer and an omitted price, then check that neither left a partial order.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Replacing missing values before computing an average changes the denominator. |
| 3–4 min | Compare a second approach using what you learned about CASE and COALESCE. |
| 4–5 min | Say how you would predict intermediate cardinality and identify one result that would change your decision. |

## Independent assignment

Write a CASE expression that labels missing, zero and positive values distinctly. Check one row per label.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use `CASE WHEN n IS NULL THEN 'missing' WHEN n=0 THEN 'zero' WHEN n>0 THEN 'positive' ELSE 'negative' END`. Expected labels by ID are zero, missing and positive. Test a negative input so the fallback has a defined meaning.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 9.2. Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html) · 8 min

Focus on **null predicates**. For interviews, be ready to reason about unknown results.

### 🟡 Recommended Reading

[PostgreSQL 19: 9.19. Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html) · 12 min

Focus on **CASE and COALESCE**. For interviews, be ready to separate missing values from defaults.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 7.2. Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html) · 18 min

Focus on **joined tables, WHERE and grouping**. For interviews, be ready to predict intermediate cardinality.

## Revision and progress

**Recall cue** — Does NULL equal another NULL in GROUP BY?  
**Key point** — Ordinary equality returns UNKNOWN.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-02-Keys-Constraints-and-Relationships.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-01-CRUD-and-Safe-Changes.md)
