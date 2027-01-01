# 05.01.03 · Online Changes and Release Safety

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-02-Multi-Tenancy-and-Row-Security.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-01-Backups-Restore-and-Point-in-Time-Recovery.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **Core**

**Prerequisite** — Multi Tenancy and Row Security  
**Phase** — Access control and releases

## The question to answer

**Can an index be built while traffic continues?**

Online operations reduce some blocking while still consuming CPU, I/O and synchronization time. PostgreSQL concurrent creation trades a longer multi-stage build for continued writes.

## Learning objectives

- Explain how to plan recovery from an invalid index.
- Demonstrate the result below and defend your answer to “Why separate index rollout from application release?”

## How it works

Check conflicting transactions and storage headroom. Build outside a transaction block. The engine performs multiple phases including scans and waits for relevant transactions. Verify validity and the query plan before deploying dependent code.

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

Select and execute each statement individually in autocommit mode.

Predict the outcome before execution.

```sql
-- PostgreSQL, execute separately without BEGIN
CREATE INDEX CONCURRENTLY rollout_lab ON orders_lab(placed);
SELECT indisvalid FROM pg_index WHERE indexrelid='rollout_lab'::regclass;
```

### Check your prediction

Expect true after success. Run a date query and inspect the plan. A valid index can remain unused on a small table.

### Failure modes and trade-offs

An interrupted build can leave an invalid object with maintenance cost. Inspect catalog state before retry. SQL Server online options vary by edition and operation.

## Interview practice

### 30 seconds · Can an index be built while traffic continues?

Online operations reduce some blocking while still consuming CPU, I/O and synchronization time. PostgreSQL concurrent creation trades a longer multi-stage build for continued writes.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why separate index rollout from application release?**

The build can fail or take longer than expected. A separate validation gate lets the old code continue serving while operators resolve the build.

### Five minutes · Design review

**Scenario** — Define a permission matrix and rehearse a compatible deployment.

**Sample design answer** — I would test the release using an ordinary service identity. A passing owner test can conceal a missing policy. Before rollout I would alternate tenants on one reused connection and verify both read and write isolation.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. An interrupted build can leave an invalid object with maintenance cost. |
| 3–4 min | Compare a second approach using what you learned about validation and lock modes. |
| 4–5 min | Say how you would identify an active blocker and identify one result that would change your decision. |

## Independent assignment

Write a release checklist including lock budget, cancellation threshold, compatibility test and rollback. Test on a fresh copy.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Example rollout budget for the lab is a two-second lock wait and a ten-minute build. On breach stop the build, inspect validity and keep old readers active. Record how to remove only an invalid practice index before repeating.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) · 8 min

Focus on **concurrent builds and caveats**. For interviews, be ready to plan recovery from an invalid index.

### 🟡 Recommended Reading

[PostgreSQL 19: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) · 12 min

Focus on **validation and lock modes**. For interviews, be ready to estimate rollout risk.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 27.2. The Cumulative Statistics System](https://www.postgresql.org/docs/current/monitoring-stats.html) · 18 min

Focus on **pg_stat_activity and waits**. For interviews, be ready to identify an active blocker.

## Revision and progress

**Recall cue** — Why separate index rollout from application release?  
**Key point** — The build can fail or take longer than expected.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-02-Multi-Tenancy-and-Row-Security.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-01-Backups-Restore-and-Point-in-Time-Recovery.md)
