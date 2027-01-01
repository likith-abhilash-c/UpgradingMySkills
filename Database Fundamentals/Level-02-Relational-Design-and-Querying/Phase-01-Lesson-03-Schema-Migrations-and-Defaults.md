# 02.01.03 · Schema Migrations and Defaults

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-02-Functional-Dependencies-and-Normalization.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-01-Inner-Outer-and-Cross-Joins.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — Functional Dependencies and Normalization  
**Phase** — Modeling and schema evolution

## The question to answer

**How can old and new application versions share a schema during release?**

Expand, migrate and contract separates additive changes from removal. A default supplies omitted values on insert. It cannot infer historical truth.

## Learning objectives

- Explain how to sequence an additive migration.
- Demonstrate the result below and defend your answer to “What if old writers keep inserting NULL?”

## How it works

Add a nullable column first. Deploy compatible writers, backfill in restartable key ranges, compare counts and switch readers. Enforce constraints after older writers retire. Defer column removal through the rollback window.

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
ALTER TABLE orders_lab ADD currency char(3);
UPDATE orders_lab SET currency='INR' WHERE id BETWEEN 1 AND 4 AND currency IS NULL;
SELECT COUNT(*) FROM orders_lab WHERE currency IS NULL;
```

### Check your prediction

Assume the four seed orders are INR. Expect zero gaps. Repeat only the update and observe zero changed rows.

### Failure modes and trade-offs

An additive change can still take a schema lock. INSERT without column lists and SELECT * consumers can break. Estimate log growth and test lock duration on a realistic copy.

## Interview practice

### 30 seconds · How can old and new application versions share a schema during release?

Expand, migrate and contract separates additive changes from removal. A default supplies omitted values on insert.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if old writers keep inserting NULL?**

Count gaps while both versions run. Introduce a compatible default only if correct, retire old writers, repeat the backfill and validate again before enforcing non-nullability.

### Five minutes · Design review

**Scenario** — Draw a conceptual model, annotate optionality and migrate one attribute safely.

**Sample design answer** — I would preserve the agreed price on each line while referencing the product catalog for its current description. During a schema change I would compare reconstructed receipts across old and new reads before retiring the old column.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. An additive change can still take a schema lock. |
| 3–4 min | Compare a second approach using what you learned about validation and lock modes. |
| 4–5 min | Say how you would assess the impact of a schema change and identify one result that would change your decision. |

## Independent assignment

Plan a pause after the first two IDs. Resume and document how to roll application code back without losing new values.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Backfill IDs 1–2 first. Count two remaining gaps, then update IDs 3–4 with the same IS NULL guard. Reverting the reader is safe while the old fields still exist. Preserve the new currency data for the next deployment.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 5.8. Modifying Tables](https://www.postgresql.org/docs/current/ddl-alter.html) · 8 min

Focus on **adding columns and changing defaults**. For interviews, be ready to sequence an additive migration.

### 🟡 Recommended Reading

[PostgreSQL 19: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) · 12 min

Focus on **validation and lock modes**. For interviews, be ready to estimate rollout risk.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 5.16. Dependency Tracking](https://www.postgresql.org/docs/current/ddl-depend.html) · 18 min

Focus on **dependent objects**. For interviews, be ready to assess the impact of a schema change.

## Revision and progress

**Recall cue** — What if old writers keep inserting NULL?  
**Key point** — Count gaps while both versions run.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-02-Functional-Dependencies-and-Normalization.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-01-Inner-Outer-and-Cross-Joins.md)
