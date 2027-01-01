# 05.02.03 · Project 05 Recovery Game Day

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-02-Replication-Failover-and-Read-Consistency.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-01-Partitioning-Sharding-and-Consistency.md)

**⬜ Not Started** · 6 h · Advanced · Interview priority **High**

**Prerequisite** — Replication Failover and Read Consistency  
**Phase** — Reliability and recovery

## The question to answer

**What evidence would convince you a recovery plan works?**

A game day is a controlled rehearsal with a declared failure, owner, timeline and exit conditions. Recovery includes correct business state and safe traffic restoration.

## Learning objectives

- Explain how to plan an isolated verification.
- Demonstrate the result below and defend your answer to “When does the recovery clock stop?”

## How it works

On synthetic data record a baseline and create a logical backup. Add a known new row after backup. Simulate loss by pointing a disposable test client at an empty alternate database. Restore into a third database and reconcile missing work.

```mermaid
flowchart LR
Snapshot --> IsolatedRestore --> Compare --> Decide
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
SELECT state,COUNT(*) AS rows_seen,SUM(amount) AS value_seen FROM orders_lab GROUP BY state ORDER BY state;
```

### Check your prediction

Baseline is cancelled 1/20, paid 2/120 and pending 1/40. A later paid row worth 15 raises paid to 135. The backup still restores 120. Report that gap.

### Failure modes and trade-offs

Counts can agree while individual values differ. Compare keys in both directions, financial sums and denied permissions. Never overwrite the source during the drill.

## Interview practice

### 30 seconds · What evidence would convince you a recovery plan works?

A game day is a controlled rehearsal with a declared failure, owner, timeline and exit conditions. Recovery includes correct business state and safe traffic restoration.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**When does the recovery clock stop?**

Use the agreed service objective. Include validated application queries and safe routing if the objective is restored customer service. A process merely starting is insufficient.

### Five minutes · Design review

**Scenario** — Demonstrate a restore and quantify the difference between recovery and availability.

**Sample design answer** — If a bad update replicated at noon I would isolate a restore target and recover just before the change. I would replay legitimate later orders only after reconciliation. I would measure lost work separately from time until safe traffic resumes.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Counts can agree while individual values differ. |
| 3–4 min | Compare a second approach using what you learned about functional health checks. |
| 4–5 min | Say how you would list required recovery artifacts and identify one result that would change your decision. |

## Project deliverables and acceptance

Deliver a dated runbook, protected archive inventory, measured RTO, missing IDs and corrective action. Fail the drill if validation or access tests fail.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

An archive created at 09:00 followed by a 09:04 order and a 09:06 failure leaves six minutes of potential exposure and one known missing order. If service returns at 09:26 elapsed recovery is twenty minutes. State separately whether each objective passed.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) · 8 min

Focus on **archive selection and error handling**. For interviews, be ready to plan an isolated verification.

### 🟡 Recommended Reading

[Health Endpoint Monitoring Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/health-endpoint-monitoring) · 12 min

Focus on **functional health checks**. For interviews, be ready to prove service recovery.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 25.3. Continuous Archiving and Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html) · 18 min

Focus on **base backups and recovery targets**. For interviews, be ready to list required recovery artifacts.

## Revision and progress

**Recall cue** — When does the recovery clock stop?  
**Key point** — Use the agreed service objective.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-02-Replication-Failover-and-Read-Consistency.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-01-Partitioning-Sharding-and-Consistency.md)
