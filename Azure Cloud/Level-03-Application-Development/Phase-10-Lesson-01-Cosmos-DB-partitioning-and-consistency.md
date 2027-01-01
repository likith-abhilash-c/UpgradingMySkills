[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md) · [Next lesson →](Phase-10-Lesson-02-Cache-aside-and-invalidation.md)

# 19 · Cosmos DB partitioning and consistency

Level 03 · Phase 10 · Distributed data  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **Essential**

**Before starting** — [Azure SQL and transactional integrity](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md)

## Engineering problem

A single merchant exhausts throughput while most partitions are quiet. Why?

**Learning objective** — Predict routing and skew for a candidate key. Demonstrate your answer with the exercise below.

## How it works

Items with the same partition key value share a logical partition. Physical partitions host logical partitions and divide throughput. Request units measure work. A point read uses both item ID and partition key. Cross-partition queries can require work across many partitions.

```mermaid
flowchart TD
    0["Request and key"]
    0 --> 1["partition mapping"]
    1 --> 2["replica set"]
    2 --> 3["consistency check"]
    3 --> 4["result"]
```

**Trace in words** — Request and key → partition mapping → replica set → consistency check → result

## Decision and trade-offs

Merchant ID keeps merchant queries together but a large merchant can dominate. Merchant plus bucket spreads load while increasing query fan-out. Session consistency supports read-your-writes within the relevant session. Eventual reads can lag. Stronger guarantees have latency and topology trade-offs.



## Practical assignment

Compare merchant ID and merchant-month for 900 writes today from one merchant and 100 from others. Then distribute that merchant over nine deterministic order buckets. Count partitions touched by a merchant history query and by a known order read.



<details>
<summary>Check your result and explain any difference</summary>

A month suffix does little for a same-day spike. Nine evenly distributed buckets average 100 hot-merchant writes each but history may touch all nine. This does not guarantee nine physical partitions. Inspect normalized usage and throttling by key range.

</details>

## Interview practice

### 30 seconds · Why does partition key choice matter?

It determines which items share a logical partition and which requests can be routed narrowly. I balance write distribution against query fan-out using the busiest tenant and realistic access patterns.

### Two minutes · How do you investigate a stale order immediately after creation?

Check consistency settings and session token propagation across API instances. For 429 responses inspect retry guidance and key skew. Derive tenant scope from trusted identity before constructing keys.

**Expand the answer.** Merchant ID keeps merchant queries together but a large merchant can dominate. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It determines which items share a logical partition and which requests can be routed narrowly.
- **Minutes 2–3** — Walk from **Request and key** to **result**. Pause at **replica set** and describe the effect of its failure or omission.
- **Minute 4** — A month suffix does little for a same-day spike.
- **Minute 5** — Derive tenant scope from trusted identity before constructing keys. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Partitioning and horizontal scaling in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning) · 15 min for selected material

Focus on **Logical partitions**. Interview goal — Predict routing and skew for a candidate key.

### 🟡 Recommended reading

[Consistency levels in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) · 12 min for selected material

Focus on **Guarantees associated with consistency levels**. Interview goal — Explain what a reader may observe after a write.

### 🟢 Advanced and optional reading

[Architect multitenant solutions on Azure](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview) · 20 min for selected material

Focus on **What's in this series?**. Interview goal — Identify customer boundaries and explore a tenancy decision in the series.

## Revision and evidence

**Recall without notes** — Why does partition key choice matter? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md) · [Next lesson →](Phase-10-Lesson-02-Cache-aside-and-invalidation.md)
