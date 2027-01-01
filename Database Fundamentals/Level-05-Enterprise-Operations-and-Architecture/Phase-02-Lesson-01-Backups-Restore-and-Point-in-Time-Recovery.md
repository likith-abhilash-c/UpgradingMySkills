# 05.02.01 · Backups Restore and Point in Time Recovery

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-02-Replication-Failover-and-Read-Consistency.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Online Changes and Release Safety  
**Phase** — Reliability and recovery

## The question to answer

**How would you recover an accidental deletion at noon?**

Recovery point objective (RPO) limits tolerable data loss. Recovery time objective (RTO) limits service interruption. A logical dump reconstructs objects. Physical point-in-time recovery needs a compatible base backup and continuous log history.

## Learning objectives

- Explain how to distinguish logical export from replay.
- Demonstrate the result below and defend your answer to “Can you restore a Tuesday database from Wednesday's base backup alone?”

## How it works

For a PostgreSQL drill restore an archive into an empty isolated database. For a timestamp target restore a physical base, replay archived WAL to just before the incident, validate and reconcile later valid changes. SQL Server full recovery needs an established log chain and log backups.

```mermaid
flowchart LR
BaseBackup --> Restore --> ReplayWAL --> Validate --> Cutover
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

Switch to a terminal configured for your private server. Confirm the host, port and user first. Use a new working directory and an unused target name.

Predict the outcome before execution.

```powershell
-- Shell commands, PostgreSQL client tools
pg_dump -Fc -d shop_lab -f shop_practice.dump
createdb shop_restore_lab
pg_restore --exit-on-error --no-owner -d shop_restore_lab shop_practice.dump
```

### Check your prediction

Use an unused destination and filename. Compare source and target counts, constraints and the paid total 120 on the clean seed. Record elapsed time including validation.

### Failure modes and trade-offs

A successful backup job cannot prove recoverability. A nightly dump alone may lose nearly a day. Protect encryption keys separately and rehearse restoration of permissions.

## Interview practice

### 30 seconds · How would you recover an accidental deletion at noon?

Recovery point objective (RPO) limits tolerable data loss. Recovery time objective (RTO) limits service interruption.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can you restore a Tuesday database from Wednesday's base backup alone?**

Forward log replay starts from the base state. Recovering Tuesday requires an appropriate earlier base and uninterrupted logs through the target.

### Five minutes · Design review

**Scenario** — Demonstrate a restore and quantify the difference between recovery and availability.

**Sample design answer** — If a bad update replicated at noon I would isolate a restore target and recover just before the change. I would replay legitimate later orders only after reconciliation. I would measure lost work separately from time until safe traffic resumes.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A successful backup job cannot prove recoverability. |
| 3–4 min | Compare a second approach using what you learned about base backups and recovery targets. |
| 4–5 min | Say how you would choose a log backup strategy and identify one result that would change your decision. |

## Independent assignment

Design for a five-minute RPO and thirty-minute RTO. Map backup cadence, log shipping delay, restore throughput and validation time to each target.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

For a 30-minute RTO reserve five minutes for detection, fifteen for restore, five for replay and five for validation and routing. A 90 GB base needs roughly 100 MB/s over fifteen minutes before overhead. A five-minute RPO requires verified recoverable log age within five minutes.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 25.1. SQL Dump](https://www.postgresql.org/docs/current/backup-dump.html) · 8 min

Focus on **dump and restore examples**. For interviews, be ready to distinguish logical export from replay.

### 🟡 Recommended Reading

[PostgreSQL 19: 25.3. Continuous Archiving and Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html) · 12 min

Focus on **base backups and recovery targets**. For interviews, be ready to list required recovery artifacts.

### 🟢 Advanced and Optional Reading

[Recovery Models (SQL Server) - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server) · 18 min

Focus on **recovery model comparison**. For interviews, be ready to choose a log backup strategy.

## Revision and progress

**Recall cue** — Can you restore a Tuesday database from Wednesday's base backup alone?  
**Key point** — Forward log replay starts from the base state.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-02-Replication-Failover-and-Read-Consistency.md)
