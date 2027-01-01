# 04.03.03 · Project 04 Performance Investigation

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-02-Connection-Pools-ORM-and-N-Plus-One.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md)

**⬜ Not Started** · 8 h · Advanced · Interview priority **High**

**Prerequisite** — Connection Pools ORM and N Plus One  
**Phase** — Application integration

## The question to answer

**How do you demonstrate that an optimization is worth deploying?**

A benchmark controls dataset, workload, environment and measurement method. Compare distributions and write costs as well as a single fast lookup.

## Learning objectives

- Explain how to design a repeatable workload.
- Demonstrate the result below and defend your answer to “When would you reject a faster read plan?”

## How it works

Create a separate PostgreSQL table. Give one buyer most orders. Measure the latest ten IDs for both popular and rare buyers, add a matching index and repeat with the same request mix. Keep cold and warm runs separate.

```mermaid
flowchart LR
Fixture --> Baseline --> AddIndex --> Replay --> Compare
```

## Guided lab

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
-- PostgreSQL
CREATE TABLE load_lab AS SELECT i AS id,CASE WHEN i<=99000 THEN 1 ELSE i END AS buyer FROM generate_series(1,100000) AS g(i);
ANALYZE load_lab;
EXPLAIN (ANALYZE,BUFFERS) SELECT id FROM load_lab WHERE buyer=99999 ORDER BY id DESC LIMIT 10;
CREATE INDEX load_path ON load_lab(buyer,id DESC);
```

### Check your prediction

Repeat EXPLAIN after creation. Buyer 99999 has one row. Buyer 1 returns IDs 99000 through 98991 descending. Keep the outputs identical across plans.

### Failure modes and trade-offs

A tiny sample cannot establish a production p99. Compare at least 100 timed runs per variant for a lab p95 and disclose cache state. Avoid shared production load tests.

## Interview practice

### 30 seconds · How do you demonstrate that an optimization is worth deploying?

A benchmark controls dataset, workload, environment and measurement method. Compare distributions and write costs as well as a single fast lookup.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**When would you reject a faster read plan?**

If maintenance makes the dominant write workload exceed its service budget, or the measured benefit disappears at the representative mix, the net change may be harmful.

### Five minutes · Design review

**Scenario** — Review a data access change for input handling, connection lifetime and latency.

**Sample design answer** — I would trace a complete page load, counting queries and time waiting for a connection. If one query per child dominates, I would batch the keys, preserve authorization filters and compare both response bytes and tail latency.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A tiny sample cannot establish a production p99. |
| 3–4 min | Compare a second approach using what you learned about scan nodes, loops and actual execution. |
| 4–5 min | Say how you would identify the row locator and identify one result that would change your decision. |

## Project deliverables and acceptance

Submit plans, timing data, index bytes, write comparison and rollback SQL. Choose a latency target before testing. Reject a change that breaks result equivalence.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Repeat comparable queries and compare p95, buffer reads and insert throughput. For 100 sorted samples the nearest-rank p95 is observation 95. A rollback on the isolated PostgreSQL copy is DROP INDEX load_path. Retain the source table and rerun the original plan.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: pgbench](https://www.postgresql.org/docs/current/pgbench.html) · 8 min

Focus on **custom scripts and reporting**. For interviews, be ready to design a repeatable workload.

### 🟡 Recommended Reading

[PostgreSQL 19: 14.1. Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · 12 min

Focus on **scan nodes, loops and actual execution**. For interviews, be ready to compare estimates with observations.

### 🟢 Advanced and Optional Reading

[Index Architecture and Design Guide - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) · 18 min

Focus on **clustered and nonclustered structures**. For interviews, be ready to identify the row locator.

## Revision and progress

**Recall cue** — When would you reject a faster read plan?  
**Key point** — If maintenance makes the dominant write workload exceed its service budget, or the measured benefit disappears at the representative mix, the net change may be harmful.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-02-Connection-Pools-ORM-and-N-Plus-One.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md)
