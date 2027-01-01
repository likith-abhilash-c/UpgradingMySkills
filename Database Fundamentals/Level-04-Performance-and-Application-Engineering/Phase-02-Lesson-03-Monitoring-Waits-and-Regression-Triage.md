# 04.02.03 · Monitoring Waits and Regression Triage

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-02-Statistics-Skew-and-Plan-Reuse.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-01-Parameters-Permissions-and-Injection-Prevention.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Statistics Skew and Plan Reuse  
**Phase** — Execution plans and diagnostics

## The question to answer

**What do you check first when checkout latency triples?**

Start with the affected interval and operation. Distinguish time queued for a connection, time waiting in the engine, CPU work and client transfer. A percentile describes a distribution, not a particular query.

## Learning objectives

- Explain how to identify an active blocker.
- Demonstrate the result below and defend your answer to “Why check the request rate?”

## How it works

Compare request rate, p95, error rate and resource saturation against a similar baseline. Inspect active waits, blocking chains and query fingerprints. PostgreSQL pg_stat_statements needs prior configuration. SQL Server Query Store can preserve historical plan and runtime comparisons.

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL
SELECT pid,state,wait_event_type,wait_event,pg_blocking_pids(pid) AS blockers FROM pg_stat_activity WHERE datname=current_database() AND pid<>pg_backend_pid();
```

### Check your prediction

An idle lab can return nothing. Hold an update open in A and request the same row in B. Inspect from C and expect A among B's blockers. Roll back A then B.

### Failure modes and trade-offs

An idle session can hold an open transaction. A high cumulative total can indicate frequency. Normalize by calls and interval before blaming a slow statement.

## Interview practice

### 30 seconds · What do you check first when checkout latency triples?

Start with the affected interval and operation. Distinguish time queued for a connection, time waiting in the engine, CPU work and client transfer.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why check the request rate?**

Total database time can double simply because calls doubled. Compare duration per call, throughput and the distribution of slow requests.

### Five minutes · Design review

**Scenario** — Write an incident report with a baseline, competing hypotheses and measured results.

**Sample design answer** — I would line up the release time with plan history and request mix. If only one large account slowed, I would compare estimated and actual rows for that account and a typical one. If all requests wait on one writer, I would investigate transaction age first.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. An idle session can hold an open transaction. |
| 3–4 min | Compare a second approach using what you learned about regressed queries and plan history. |
| 4–5 min | Say how you would separate frequency from slow execution and identify one result that would change your decision. |

## Independent assignment

Write a timeline for a plan regression versus a lock queue. Give a reversible mitigation and a signal proving recovery.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A blocker hypothesis predicts waiting sessions sharing a blocker and improvement after its transaction completes. A plan hypothesis predicts changed reads or CPU per call for the same query family. If both rise, find which change began first and verify one reversible change at a time.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 27.2. The Cumulative Statistics System](https://www.postgresql.org/docs/current/monitoring-stats.html) · 8 min

Focus on **pg_stat_activity and waits**. For interviews, be ready to identify an active blocker.

### 🟡 Recommended Reading

[Monitor Performance by Using the Query Store - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store) · 12 min

Focus on **regressed queries and plan history**. For interviews, be ready to test a regression hypothesis.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: F.34. pg_stat_statements — track statistics of SQL planning and execution](https://www.postgresql.org/docs/current/pgstatstatements.html) · 18 min

Focus on **calls and execution time**. For interviews, be ready to separate frequency from slow execution.

## Revision and progress

**Recall cue** — Why check the request rate?  
**Key point** — Total database time can double simply because calls doubled.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-02-Statistics-Skew-and-Plan-Reuse.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-01-Parameters-Permissions-and-Injection-Prevention.md)
