# 06.03.03 · System Design and Experience Interview

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-02-Production-Debugging-Interview.md) · [Next Lesson](../00-Start-Here.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Production Debugging Interview  
**Phase** — Technical interview circuit

## The question to answer

**How would you defend a database architecture as traffic grows tenfold?**

Start with workload, invariants and failure tolerance. A credible design connects each added component to a measured constraint and names the new failure mode it creates.

## Learning objectives

- Explain how to identify a hot partition.
- Demonstrate the result below and defend your answer to “What if you have never owned a production database?”

## How it works

At 1000 checkouts per second and 20 ms average connection hold time, average concurrent database leases are about 20 under steady load. This estimate excludes bursts and queueing. A hot SKU may serialize writes even when spare CPU exists. Keep one authoritative reservation path and scale stale-tolerant reads separately.

```mermaid
flowchart LR
Checkout --> Writer --> Replica --> Reports
Writer --> Events --> Projection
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

Predict the outcome before execution.

```sql
SELECT customer_id,COUNT(*) AS demand FROM orders_lab GROUP BY customer_id ORDER BY demand DESC,customer_id;
```

### Check your prediction

Both active buyers have two orders. This sample shows no buyer skew and cannot justify sharding. Repeat with the performance fixture grouped by buyer and quantify the hottest share.

### Failure modes and trade-offs

Replica count cannot remove contention on a single authoritative row. Sharding by buyer can complicate stock ownership. Never describe a classroom benchmark as employer traffic.

## Interview practice

### 30 seconds · How would you defend a database architecture as traffic grows tenfold?

Start with workload, invariants and failure tolerance. A credible design connects each added component to a measured constraint and names the new failure mode it creates.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if you have never owned a production database?**

Say exactly which application queries or reviews you contributed to. Describe the failure you reproduced in a lab and what you would measure in production with the responsible team.

### Five minutes · Design review

**Scenario** — Complete timed SQL, incident and design interviews with an evidence-based self-review.

**Sample design answer** — I would state which facts I observed, which assumptions I introduced and how I could falsify my diagnosis. In a portfolio review I would show the data generator and the failed test before the fix. For employer work I would describe only my own contribution.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Replica count cannot remove contention on a single authoritative row. |
| 3–4 min | Compare a second approach using what you learned about separate read and write stores. |
| 4–5 min | Say how you would design a compensation path and identify one result that would change your decision. |

## Independent assignment

Run a 45-minute mock covering requirements, schema, capacity, failure handling and trade-offs. Present one verified work contribution and one separate portfolio experiment. Record three unanswered follow-ups.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use five minutes for requirements, ten for data ownership, ten for capacity, ten for failure handling and ten for alternatives and questions. A tenfold load forecast is a hypothesis. Demonstrate which part of the design reaches its limit first in a controlled experiment.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Sharding Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding) · 8 min

Focus on **routing and shard selection**. For interviews, be ready to identify a hot partition.

### 🟡 Recommended Reading

[CQRS Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) · 12 min

Focus on **separate read and write stores**. For interviews, be ready to describe projection lag.

### 🟢 Advanced and Optional Reading

[Saga Design Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) · 18 min

Focus on **choreography and orchestration**. For interviews, be ready to design a compensation path.

## Revision and progress

**Recall cue** — What if you have never owned a production database?  
**Key point** — Say exactly which application queries or reviews you contributed to.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-02-Production-Debugging-Interview.md) · [Next Lesson](../00-Start-Here.md)
