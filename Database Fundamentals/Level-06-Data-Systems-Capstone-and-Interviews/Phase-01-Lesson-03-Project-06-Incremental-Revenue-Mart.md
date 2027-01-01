# 06.01.03 · Project 06 Incremental Revenue Mart

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-02-OLTP-OLAP-and-Star-Schemas.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-01-Project-07A-Domain-and-API-Design.md)

**⬜ Not Started** · 8 h · Advanced · Interview priority **Core**

**Prerequisite** — OLTP OLAP and Star Schemas  
**Phase** — Choosing a data model

## The question to answer

**How do you reload a failed batch without counting revenue twice?**

An incremental load processes new or changed source records. A watermark records a completed boundary. A staging relation isolates validation. A unique target key makes replacement repeatable.

## Learning objectives

- Explain how to distinguish a new claim from replay.
- Demonstrate the result below and defend your answer to “What if two updates share the checkpoint timestamp?”

## How it works

Extract a consistent interval, stage rows, validate amounts and duplicates, merge into the target and advance the checkpoint only after durable success. Carry update versions so a delayed event cannot overwrite a newer correction.

```mermaid
flowchart LR
Source --> Stage --> Validate --> Merge --> Checkpoint
```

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

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
-- PostgreSQL
CREATE TABLE fact_lab(id int PRIMARY KEY,d date,amount decimal(12,2));
INSERT INTO fact_lab SELECT id,placed,amount FROM orders_lab WHERE state='paid' ON CONFLICT(id) DO UPDATE SET d=excluded.d,amount=excluded.amount;
SELECT SUM(amount) FROM fact_lab;
```

### Check your prediction

Repeat the insert. Total remains 120. Cancel order 1 then rerun. The naive load leaves 120 while source paid revenue is 80. This is the defect to repair.

### Failure modes and trade-offs

A filter on current paid status hides cancellation records. Use tombstones or reprocess affected keys including their new states. A timestamp watermark needs a tie breaker or replay overlap.

## Interview practice

### 30 seconds · How do you reload a failed batch without counting revenue twice?

An incremental load processes new or changed source records. A watermark records a completed boundary.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if two updates share the checkpoint timestamp?**

Use a deterministic secondary key with a consistent extraction boundary, or overlap intervals and deduplicate by version. Handle late arrivals separately.

### Five minutes · Design review

**Scenario** — Write a storage decision record and reconcile a small analytical mart.

**Sample design answer** — I would retain a normalized operational source, move historical summaries into a fact model and reconcile every load by business key. Late cancellations need explicit handling. I would demonstrate the error by cancelling an already imported order.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A filter on current paid status hides cancellation records. |
| 3–4 min | Compare a second approach using what you learned about formats and error handling. |
| 4–5 min | Say how you would preserve historical context and identify one result that would change your decision. |

## Project deliverables and acceptance

Deliver staging checks, a corrected cancellation path, replay tests, source-to-target reconciliation and a freshness metric. Require 80 after cancellation and repeated reload.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Stage all changed IDs including cancelled orders. In one transaction remove facts for staged IDs that lost paid status, upsert current paid records and write the checkpoint. Replaying cancellation of order 1 twice must leave just order 3 worth 80.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: INSERT](https://www.postgresql.org/docs/current/sql-insert.html) · 8 min

Focus on **ON CONFLICT and RETURNING**. For interviews, be ready to distinguish a new claim from replay.

### 🟡 Recommended Reading

[PostgreSQL 19: COPY](https://www.postgresql.org/docs/current/sql-copy.html) · 12 min

Focus on **formats and error handling**. For interviews, be ready to choose a staging import method.

### 🟢 Advanced and Optional Reading

[Understand star schema and the importance for Power BI - Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) · 18 min

Focus on **facts, dimensions and slowly changing attributes**. For interviews, be ready to preserve historical context.

## Revision and progress

**Recall cue** — What if two updates share the checkpoint timestamp?  
**Key point** — Use a deterministic secondary key with a consistent extraction boundary, or overlap intervals and deduplicate by version.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-02-OLTP-OLAP-and-Star-Schemas.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-01-Project-07A-Domain-and-API-Design.md)
