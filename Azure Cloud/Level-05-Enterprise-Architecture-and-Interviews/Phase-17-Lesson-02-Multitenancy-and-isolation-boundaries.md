[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md) · [Next lesson →](Phase-18-Lesson-01-Transactional-outbox-and-replay.md)

# 34 · Multitenancy and isolation boundaries

Level 05 · Phase 17 · Enterprise governance  
⬜ Not started · 5 hours including practice · Advanced design · Interview priority **High**

**Before starting** — [Landing zones and Azure Policy](Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md)

## Engineering problem

One enterprise customer requires isolation while smaller customers share the platform. How do you avoid separate codebases?

**Learning objective** — Identify customer boundaries and explore a tenancy decision in the series. Demonstrate your answer with the exercise below.

## How it works

A tenant here means a customer boundary in the product. It may differ from an Entra directory. A trusted membership mapping connects authenticated principals to permitted customers. Every data path, cache key, queue operation and support action must preserve that context.

```mermaid
flowchart TD
    0["Verified identity"]
    0 --> 1["membership check"]
    1 --> 2["tenant placement lookup"]
    2 --> 3["shared or dedicated stamp"]
    3 --> 4["scoped storage"]
```

**Trace in words** — Verified identity → membership check → tenant placement lookup → shared or dedicated stamp → scoped storage

## Decision and trade-offs

A stamp is a repeatable deployment serving a subset of customers. Shared resources improve utilization and can create noisy neighbors. Dedicated databases simplify some isolation needs but multiply migration and monitoring work.



## Practical assignment

Model tenants A and B both with order 42. Use a composite primary key and derive tenant context from trusted membership. Move B to a dedicated database through a placement table. Test API, cache, worker and export paths with foreign and missing context.

```sql
CREATE TABLE TenantOrders (
  tenantId int NOT NULL, orderId bigint NOT NULL, status varchar(30) NOT NULL,
  PRIMARY KEY(tenantId, orderId)
);
-- Bind both parameters. Obtain @tenant from the verified membership.
SELECT status FROM TenantOrders WHERE tenantId=@tenant AND orderId=@id;
```

<details>
<summary>Check your result and explain any difference</summary>

A request authorized only for A never returns B data. Missing context fails closed. During migration check counts and versions, isolate writes during cutover and retain a rollback path. Measure latency and throughput per tenant.

</details>

## Interview practice

### 30 seconds · Does a database per tenant guarantee isolation?

It narrows the data boundary, but a routing or credential mistake can still reach the wrong database. I verify membership before selecting the connection and test exports and asynchronous workers too.

### Two minutes · Can a tenant ID supplied in a header be trusted?

Treat it as a selection request and verify membership before routing. Audit privileged support access. Use separate quotas or placements when one customer's bursts degrade others.

**Expand the answer.** A stamp is a repeatable deployment serving a subset of customers. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It narrows the data boundary, but a routing or credential mistake can still reach the wrong database.
- **Minutes 2–3** — Walk from **Verified identity** to **scoped storage**. Pause at **tenant placement lookup** and describe the effect of its failure or omission.
- **Minute 4** — A request authorized only for A never returns B data.
- **Minute 5** — Use separate quotas or placements when one customer's bursts degrade others. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Architect multitenant solutions on Azure](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview) · 15 min for selected material

Focus on **What's in this series?**. Interview goal — Identify customer boundaries and explore a tenancy decision in the series.

### 🟡 Recommended reading

[Baseline highly available zone-redundant web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/baseline-zone-redundant) · 12 min for selected material

Focus on **Architecture**. Interview goal — Identify private paths and redundancy in a production web design.

### 🟢 Advanced and optional reading

[Partitioning and horizontal scaling in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning) · 20 min for selected material

Focus on **Logical partitions**. Interview goal — Predict routing and skew for a candidate key.

## Revision and evidence

**Recall without notes** — Does a database per tenant guarantee isolation? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md) · [Next lesson →](Phase-18-Lesson-01-Transactional-outbox-and-replay.md)
