# 06.03.02 · Production Debugging Interview

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-01-SQL-Coding-and-Output-Prediction.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-03-System-Design-and-Experience-Interview.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — SQL Coding and Output Prediction  
**Phase** — Technical interview circuit

## The question to answer

**What would you do in the first ten minutes after a release slows checkout?**

Protect users, establish scope and compare evidence before changing the database. Separate a saturation symptom from its cause. Prioritize a reversible mitigation.

## Learning objectives

- Explain how to identify an active blocker.
- Demonstrate the result below and defend your answer to “How would you communicate uncertainty during an incident?”

## How it works

Suppose p95 rises from 120 to 1800 ms, CPU stays at 30 percent and pool wait grows. Check active blockers, transaction age, request concurrency and recent deployment changes. An open transaction can hold locks, prolong leases and exhaust pool capacity.

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL
SELECT pid,state,now()-xact_start AS age,pg_blocking_pids(pid) AS blockers FROM pg_stat_activity WHERE datname=current_database() AND xact_start IS NOT NULL ORDER BY xact_start;
```

### Check your prediction

On a quiet database the current statement may be the only active transaction. Reproduce a blocked update in a lab. Match the waiting session to its blocker and verify recovery after release.

### Failure modes and trade-offs

Increasing the pool can amplify demand. Do not terminate a session based on age alone. Establish ownership, rollback cost and operational authorization.

## Interview practice

### 30 seconds · What would you do in the first ten minutes after a release slows checkout?

Protect users, establish scope and compare evidence before changing the database. Separate a saturation symptom from its cause.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How would you communicate uncertainty during an incident?**

Report the observed impact, evidence supporting the current hypothesis, mitigation owner and next check time. Keep unverified root-cause claims separate.

### Five minutes · Design review

**Scenario** — Complete timed SQL, incident and design interviews with an evidence-based self-review.

**Sample design answer** — I would state which facts I observed, which assumptions I introduced and how I could falsify my diagnosis. In a portfolio review I would show the data generator and the failed test before the fix. For employer work I would describe only my own contribution.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Increasing the pool can amplify demand. |
| 3–4 min | Compare a second approach using what you learned about regressed queries and plan history. |
| 4–5 min | Say how you would choose an actionable signal and identify one result that would change your decision. |

## Independent assignment

Give a ten-minute incident response with minute marks. Then change the evidence to zero blockers and rising logical reads. Explain how plan history changes your hypothesis.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Minutes 0–2 establish customer impact. At 2–5 compare pool waits and blocking. At 5–8 test a reversible mitigation with the service owner. At 8–10 verify throughput and errors. With no blockers and elevated reads compare plan history and cardinality instead.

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

[Best Practices for Monitoring and Diagnostics - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/best-practices/monitoring) · 18 min

Focus on **telemetry and diagnostics**. For interviews, be ready to choose an actionable signal.

## Revision and progress

**Recall cue** — How would you communicate uncertainty during an incident?  
**Key point** — Report the observed impact, evidence supporting the current hypothesis, mitigation owner and next check time.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-01-SQL-Coding-and-Output-Prediction.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-03-System-Design-and-Experience-Interview.md)
