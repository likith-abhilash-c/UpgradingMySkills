[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-02-Lesson-01-Regions-and-data-residency.md) · [Next lesson →](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md)

# 04 · Availability zones and redundancy

Level 01 · Phase 02 · Placement and failure domains  
⬜ Not started · 2 hours including practice · Beginner · Interview priority **Essential**

**Before starting** — [Regions and data residency](Phase-02-Lesson-01-Regions-and-data-residency.md)

## Engineering problem

Three web servers share one building. How many failures can the service tolerate?

**Learning objective** — Distinguish zonal placement from zone redundancy. Demonstrate your answer with the exercise below.

## How it works

Zones are groups of physically separate datacenters within a region with independent infrastructure. A zonal instance is placed in a selected zone. A zone-redundant offering distributes supported components across zones. The exact failover behavior belongs to the service and tier.

```mermaid
flowchart TD
    0["Request router"]
    0 --> 1["healthy zones"]
    1 --> 2["replicated state"]
    2 --> 3["response"]
```

**Trace in words** — Request router → healthy zones → replicated state → response

## Decision and trade-offs

Multiple processes help during process crashes. Separate zones reduce correlated infrastructure failures. Regional recovery requires another design. Replicas can also copy accidental deletes, so recovery points still matter.



## Practical assignment

Place three 80 request-per-second workers across three zones. Remove the busiest zone at 180 requests per second. Repeat with two workers per zone. Include a single-zone database in both sketches and trace a write.



<details>
<summary>Check your result and explain any difference</summary>

Two survivors handle 160 and fall short by 20. Four survivors handle 320. Either layout still fails writes if the only database disappears. Add a supported redundant tier and retest client reconnection.

</details>

## Interview practice

### 30 seconds · Is three replicas a resilience guarantee?

Only if the remaining replicas can handle demand and dependencies survive the same failure. I would map failure domains and test a zone loss at peak traffic before claiming availability.

### Two minutes · Why can a zone-redundant service still return errors?

In-flight connections can break while the service changes endpoints or roles. Correlate failures by zone, validate health probes and retry safe operations within a deadline. Preserve identical access restrictions on surviving paths.

**Expand the answer.** Multiple processes help during process crashes. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Only if the remaining replicas can handle demand and dependencies survive the same failure.
- **Minutes 2–3** — Walk from **Request router** to **response**. Pause at **replicated state** and describe the effect of its failure or omission.
- **Minute 4** — Two survivors handle 160 and fall short by 20.
- **Minute 5** — Preserve identical access restrictions on surviving paths. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What are availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) · 15 min for selected material

Focus on **Datacenters and availability zones**. Interview goal — Distinguish zonal placement from zone redundancy.

### 🟡 Recommended reading

[Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) · 12 min for selected material

Focus on **Zone-redundant storage**. Interview goal — State which copy survives a zone or regional loss.

### 🟢 Advanced and optional reading

[Baseline highly available zone-redundant web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/baseline-zone-redundant) · 20 min for selected material

Focus on **Architecture**. Interview goal — Identify private paths and redundancy in a production web design.

## Revision and evidence

**Recall without notes** — Is three replicas a resilience guarantee? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-02-Lesson-01-Regions-and-data-residency.md) · [Next lesson →](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md)
