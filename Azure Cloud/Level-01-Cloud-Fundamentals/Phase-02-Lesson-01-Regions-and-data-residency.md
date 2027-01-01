[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md) · [Next lesson →](Phase-02-Lesson-02-Availability-zones-and-redundancy.md)

# 03 · Regions and data residency

Level 01 · Phase 02 · Placement and failure domains  
⬜ Not started · 2 hours including practice · Beginner · Interview priority **High**

**Before starting** — [Service models and shared responsibility](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md)

## Engineering problem

Mumbai customers report slow checkout. Is the geographically closest region always best?

**Learning objective** — Justify a region using latency, geography and service support. Demonstrate your answer with the exercise below.

## How it works

A geography groups regions for placement and residency considerations. A region contains datacenters connected by low latency networks. Each service has its own regional availability, quotas and replication options. A resource group location stores management metadata and does not pin every member there.

```mermaid
flowchart TD
    0["Customer"]
    0 --> 1["regional frontend"]
    1 --> 2["application"]
    2 --> 3["primary database"]
    3 --> 4["optional remote copy"]
```

**Trace in words** — Customer → regional frontend → application → primary database → optional remote copy

## Decision and trade-offs

A nearby frontend helps only the client leg. Five sequential database calls across a 70 ms link consume about 350 ms in network time alone. A regional pair does not automatically replicate application state.



## Practical assignment

Draw two layouts with 25 ms client latency and five database round trips of either 2 or 70 ms. Set a 250 ms budget. List where orders, backups and diagnostic logs reside. Mark any residency approval you have yet to obtain.



<details>
<summary>Check your result and explain any difference</summary>

Network estimates are 35 and 375 ms before processing. Reject the second layout for this budget. Verify SKU availability and backup destinations before committing to the first.

</details>

## Interview practice

### 30 seconds · What decides the placement of an order API?

I filter locations by residency and supported features first. Then I measure the whole request, including repeated database calls. I check placement of backups separately because data can leave the primary location through recovery settings.

### Two minutes · What if the nearest region lacks the required database tier?

Evaluate a supported region for the entire synchronous path or reduce round trips. Measure actual percentiles from customer networks. Keep regulated data within approved locations even during failover.

**Expand the answer.** A nearby frontend helps only the client leg. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I filter locations by residency and supported features first.
- **Minutes 2–3** — Walk from **Customer** to **optional remote copy**. Pause at **application** and describe the effect of its failure or omission.
- **Minute 4** — Network estimates are 35 and 375 ms before processing.
- **Minute 5** — Keep regulated data within approved locations even during failover. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What are Azure regions?](https://learn.microsoft.com/en-us/azure/reliability/regions-overview) · 15 min for selected material

Focus on **Choosing Azure regions**. Interview goal — Justify a region using latency, geography and service support.

### 🟡 Recommended reading

[What are availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) · 12 min for selected material

Focus on **Datacenters and availability zones**. Interview goal — Distinguish zonal placement from zone redundancy.

### 🟢 Advanced and optional reading

[Architecture strategies for disaster recovery](https://learn.microsoft.com/en-us/azure/well-architected/reliability/disaster-recovery) · 20 min for selected material

Focus on **Prioritize by business impact**. Interview goal — Define recovery thresholds and activation criteria.

## Revision and evidence

**Recall without notes** — What decides the placement of an order API? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md) · [Next lesson →](Phase-02-Lesson-02-Availability-zones-and-redundancy.md)
