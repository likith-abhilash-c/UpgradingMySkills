[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-19-Lesson-02-Well-Architected-design-review.md) · [Next lesson →](Phase-20-Lesson-02-System-design-and-mock-interviews.md)

# 39 · Project 5 Resilient order platform

Level 05 · Phase 20 · Portfolio and interviews  
⬜ Not started · 36 hours including practice · Advanced design · Interview priority **Essential**

**Before starting** — [Well Architected design review](Phase-19-Lesson-02-Well-Architected-design-review.md)

## Engineering problem

Build a portfolio system where a shopper can submit once, disconnect and recover the same order and receipt after a worker crash.

**Learning objective** — Identify private paths and redundancy in a production web design. Demonstrate your answer with the exercise below.

## How it works

Use a modular HTTP application first. Keep the order and outbox in one database transaction. A relay forwards events to a queue and a worker writes a deterministic private receipt. Store job state separately from the immutable business key. Authenticate callers and derive tenant membership before any lookup.

```mermaid
flowchart TD
    0["Client"]
    0 --> 1["authenticated API"]
    1 --> 2["SQL orders and outbox"]
    2 --> 3["relay"]
    3 --> 4["Service Bus"]
    4 --> 5["worker"]
    5 --> 6["private blob"]
```

**Trace in words** — Client → authenticated API → SQL orders and outbox → relay → Service Bus → worker → private blob

## Decision and trade-offs

A managed web host and separate worker let intake and processing scale independently. A single synchronized deployment is simpler for small loads. Split further only when measurements show a bottleneck or team ownership requires it.

### Build contract and release gates

1. Accept POST /orders with an Idempotency-Key and a validated body. Derive tenant from authorized membership. Hash a canonical representation with SHA-256. In one transaction insert the order and event. On key conflict fetch the committed record, compare the hash and return the original location or 409 for changed content.
2. Return 202 with Location /orders/{key}. Authorize every GET using both columns. Persist enough order detail to regenerate a receipt. Add OrderLines with tenant, key, line number, SKU, quantity and unit price in minor units. Snapshot price inside the transaction.
3. Let a relay claim pending rows with a bounded lease, send the event ID and mark completion only after broker confirmation. Simulate death just after send. Create the blob conditionally at a deterministic key. On conflict verify its expected digest before marking the order ready. Settle after durable status update.
4. Test locally with SQLite and a simulated queue. For Azure use App Service, Azure SQL Database, Service Bus, a worker and private Blob Storage. Grant separate identities only their required actions. Instrument one correlation ID through every hop. Keep payloads out of logs.
5. Deploy a test environment from versioned Bicep, preview changes, smoke-test and stage a compatible update. Run a controlled lab test at 20 submissions per second for five minutes. Example targets are p95 acceptance below 500 ms and 99 percent of receipts ready within 60 seconds. Count all 6000 attempted submissions and report failures separately. Stop if costs or errors exceed your lab limit.
6. Restore a separate copy and compare tenant totals, unique keys, pending events and blob digests. Document recovery time, data gap and unresolved inconsistencies. Review resources before cleanup.

| Injected condition | Expected observable evidence |
|---|---|
| Ten concurrent identical requests | One order and one logical creation event |
| Lost response after commit | Same authorized location on retry |
| Broker unavailable | Pending age increases, accepted rows survive |
| Worker crashes after upload | Matching receipt reused on replay |
| Caller changes tenant identifier | No foreign metadata or file |
| Payload changes under a used key | Conflict without a second order |

Use a disposable dataset. The SQL below is the core schema, to be extended with line items, leases and receipt metadata.

## Practical assignment

Implement the contract and tests below. Begin locally then use an isolated Azure environment for the hosted version. Deliver a diagram, schema, versioned infrastructure, automated tests, a deployment log, a cost estimate, telemetry and a recovery report. Label simulated evidence explicitly.

```sql
CREATE TABLE Orders(
 tenantId int NOT NULL, requestKey varchar(80) NOT NULL,
 payloadHash binary(32) NOT NULL, state varchar(24) NOT NULL,
 PRIMARY KEY(tenantId,requestKey)
);
CREATE TABLE Outbox(
 eventId uniqueidentifier PRIMARY KEY, tenantId int NOT NULL,
 requestKey varchar(80) NOT NULL, createdAt datetime2 NOT NULL,
 sentAt datetime2 NULL,
 FOREIGN KEY(tenantId,requestKey) REFERENCES Orders(tenantId,requestKey)
);
CREATE INDEX Pending ON Outbox(createdAt) WHERE sentAt IS NULL;
```

<details>
<summary>Check your result and explain any difference</summary>

Pass when repeated submissions return the original order, a changed payload under the same key is rejected, a worker restart produces one visible receipt and a second tenant cannot read it. Demonstrate restore and reconcile totals before claiming recovery.

</details>

## Interview practice

### 30 seconds · Where is the most important commit in this design?

The order and its pending event must become durable together before acceptance. Later boundaries can replay. I use a stable tenant-scoped request key and independently verify one visible receipt after a crash.

### Two minutes · How would you defend this design in a senior interview?

Trace one write through each commit and failure boundary. Show a measured latency distribution and injected failure. Explain the operational cost of the relay and which requirement would justify a simpler synchronous design.

**Expand the answer.** A managed web host and separate worker let intake and processing scale independently. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — The order and its pending event must become durable together before acceptance.
- **Minutes 2–3** — Walk from **Client** to **private blob**. Pause at **relay** and describe the effect of its failure or omission.
- **Minute 4** — Pass when repeated submissions return the original order, a changed payload under the same key is rejected, a worker restart produces one visible receipt and a second tenant cannot read it.
- **Minute 5** — Explain the operational cost of the relay and which requirement would justify a simpler synchronous design. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Baseline highly available zone-redundant web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/baseline-zone-redundant) · 15 min for selected material

Focus on **Architecture**. Interview goal — Identify private paths and redundancy in a production web design.

### 🟡 Recommended reading

[Implement the Transactional Outbox pattern by using Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos) · 12 min for selected material

Focus on **Transactional batches**. Interview goal — Locate the commit boundary and explain duplicate publication.

### 🟢 Advanced and optional reading

[Architecture strategies for disaster recovery](https://learn.microsoft.com/en-us/azure/well-architected/reliability/disaster-recovery) · 20 min for selected material

Focus on **Prioritize by business impact**. Interview goal — Define recovery thresholds and activation criteria.

## Revision and evidence

**Recall without notes** — Where is the most important commit in this design? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-19-Lesson-02-Well-Architected-design-review.md) · [Next lesson →](Phase-20-Lesson-02-System-design-and-mock-interviews.md)
