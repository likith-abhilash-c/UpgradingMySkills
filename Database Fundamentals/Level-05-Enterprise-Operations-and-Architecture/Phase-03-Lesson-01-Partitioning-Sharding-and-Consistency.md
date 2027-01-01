# 05.03.01 · Partitioning Sharding and Consistency

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-02-Caching-CQRS-and-Read-Models.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Project 05 Recovery Game Day  
**Phase** — Scale and distributed workflows

## The question to answer

**When does a large table need a second database server?**

Partitioning divides a logical table into smaller physical pieces. Sharding distributes ownership across database nodes. A shard router maps keys to locations and must support movement and recovery.

## Learning objectives

- Explain how to test routing at a boundary.
- Demonstrate the result below and defend your answer to “How would you handle a celebrity tenant?”

## How it works

Range partitioning supports retention and pruning. Hash distribution can spread many keys while leaving a single large tenant hot. During a network partition a service preserving linearizable decisions may reject requests. Accepting independent writes requires a conflict policy.

```mermaid
flowchart LR
Router --> ShardA
Router --> ShardB
```

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL
CREATE TABLE sales_p(d date,id int,PRIMARY KEY(d,id)) PARTITION BY RANGE(d);
CREATE TABLE jan_p PARTITION OF sales_p FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
EXPLAIN SELECT * FROM sales_p WHERE d='2026-01-10';
```

### Check your prediction

Expect the January child in the plan. Try inserting February 1 with no February partition. Routing fails. The composite key permits a repeated ID on another date.

### Failure modes and trade-offs

Local unique checks may fail to enforce a global business key. A badly chosen shard key makes common reports fan out. Partitioning alone supplies no extra server.

## Interview practice

### 30 seconds · When does a large table need a second database server?

Partitioning divides a logical table into smaller physical pieces. Sharding distributes ownership across database nodes.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How would you handle a celebrity tenant?**

Measure its workload separately. Move it to dedicated capacity or subdivide its data around operations that can remain local. Document any newly distributed constraints.

### Five minutes · Design review

**Scenario** — Trace one order across partitions, replicas, cache and asynchronous consumers.

**Sample design answer** — I would keep stock decisions on one authoritative path and let the dashboard lag. The relay may redeliver after a crash, so the consumer needs a durable receipt. I would alarm on the oldest pending event and expose projection age.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Local unique checks may fail to enforce a global business key. |
| 3–4 min | Compare a second approach using what you learned about routing and shard selection. |
| 4–5 min | Say how you would plan data movement and identify one result that would change your decision. |

## Independent assignment

Design a tenant move with snapshot, incremental catch-up, routing cutover and ownership validation. Explain which side may sell the last unit during a network split.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

At cutover stop old ownership, apply remaining changes, compare keys and switch an authoritative routing version. Reject writes from stale routes. A partitioned writer that cannot prove ownership should refuse the last-unit reservation.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 5.13. Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html) · 8 min

Focus on **range bounds and pruning**. For interviews, be ready to test routing at a boundary.

### 🟡 Recommended Reading

[Sharding Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding) · 12 min

Focus on **routing and shard selection**. For interviews, be ready to identify a hot partition.

### 🟢 Advanced and Optional Reading

[Data partitioning recommendations for reliability - Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/architecture/best-practices/data-partitioning) · 18 min

Focus on **partition strategy and rebalancing**. For interviews, be ready to plan data movement.

## Revision and progress

**Recall cue** — How would you handle a celebrity tenant?  
**Key point** — Measure its workload separately.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-02-Caching-CQRS-and-Read-Models.md)
