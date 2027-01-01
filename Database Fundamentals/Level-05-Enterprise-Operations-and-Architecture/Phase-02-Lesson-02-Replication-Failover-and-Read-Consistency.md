# 05.02.02 · Replication Failover and Read Consistency

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-01-Backups-Restore-and-Point-in-Time-Recovery.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Backups Restore and Point in Time Recovery  
**Phase** — Reliability and recovery

## The question to answer

**Why can a just-created order be missing on a replica?**

A replica replays changes behind the writer. Asynchronous acknowledgement can precede replay. Synchronous guarantees depend on whether receipt, durable flush or application is required.

## Learning objectives

- Explain how to explain acknowledgement latency.
- Demonstrate the result below and defend your answer to “What is split brain?”

## How it works

A primary emits log records. A standby receives, persists and replays them. Promotion requires preventing the old primary from accepting writes, switching routing and checking divergent state. Route immediate confirmation reads to the writer or wait for a replay position.

```mermaid
flowchart LR
Writer --> Log --> Standby --> Replay --> Reader
```

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL
SELECT pg_is_in_recovery();
SELECT application_name,state,sync_state,replay_lsn FROM pg_stat_replication;
```

### Check your prediction

A standalone primary normally shows false and no replicas. Draw commit at 10 ms, read at 20 ms and replay at 70 ms. The read may miss the update.

### Failure modes and trade-offs

A replica also replays accidental deletes. Failover does not replace backups. Byte lag alone gives no precise time estimate when write rate varies.

## Interview practice

### 30 seconds · Why can a just-created order be missing on a replica?

A replica replays changes behind the writer. Asynchronous acknowledgement can precede replay.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What is split brain?**

Two nodes both accept authoritative writes after a communication failure. Use coordinated ownership and fencing to prevent the former writer from continuing after promotion.

### Five minutes · Design review

**Scenario** — Demonstrate a restore and quantify the difference between recovery and availability.

**Sample design answer** — If a bad update replicated at noon I would isolate a restore target and recover just before the change. I would replay legitimate later orders only after reconciliation. I would measure lost work separately from time until safe traffic resumes.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A replica also replays accidental deletes. |
| 3–4 min | Compare a second approach using what you learned about availability replicas and failover modes. |
| 4–5 min | Say how you would compare failover and read scaling and identify one result that would change your decision. |

## Independent assignment

Plan a failover drill with fencing, connection renewal, duplicate-safe retry and a measurable data-loss check. Contrast SQL Server availability groups.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Fence the former primary, compare the candidate replay position with the last known commit, promote through the supported control plane and route one test client. Validate read and write access and reconcile ambiguous receipts before restoring the entire connection pool.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 26.2. Log-Shipping Standby Servers](https://www.postgresql.org/docs/current/warm-standby.html) · 8 min

Focus on **streaming and synchronous replication**. For interviews, be ready to explain acknowledgement latency.

### 🟡 Recommended Reading

[What is an Always On Availability Group? - SQL Server Always On](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server) · 12 min

Focus on **availability replicas and failover modes**. For interviews, be ready to identify the failover preconditions.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: Chapter 26. High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html) · 18 min

Focus on **availability alternatives**. For interviews, be ready to compare failover and read scaling.

## Revision and progress

**Recall cue** — What is split brain?  
**Key point** — Two nodes both accept authoritative writes after a communication failure.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-01-Backups-Restore-and-Point-in-Time-Recovery.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md)
