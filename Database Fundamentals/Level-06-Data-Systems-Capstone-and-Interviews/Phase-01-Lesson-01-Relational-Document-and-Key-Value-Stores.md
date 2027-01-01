# 06.01.01 · Relational Document and Key Value Stores

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-02-OLTP-OLAP-and-Star-Schemas.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **Core**

**Prerequisite** — Outbox CDC and Sagas  
**Phase** — Choosing a data model

## The question to answer

**Should a product catalog move to a document database?**

Choose around access patterns, integrity boundaries and operating cost. Relational tables support joins and constraints. Documents group fields read together. Key-value stores optimize named lookups. Graph stores suit repeated relationship traversals.

## Learning objectives

- Explain how to map storage to access patterns.
- Demonstrate the result below and defend your answer to “When would a document model be awkward?”

## How it works

Keep order identity and money typed. Allow varying product attributes in validated JSON. Embed data when it changes together and stays bounded. Reference shared, independently changing entities. PostgreSQL jsonb supports containment and specialized indexes.

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL
CREATE TABLE catalog_lab(id int PRIMARY KEY, attrs jsonb);
INSERT INTO catalog_lab VALUES(1,'{"size":"M","color":"red"}');
SELECT id FROM catalog_lab WHERE attrs @> '{"color":"red"}';
```

### Check your prediction

Expect 1. Insert a document without color. Compare attrs->>'color' IS NULL with the key existence operator attrs ? 'color' for missing and JSON null.

### Failure modes and trade-offs

Schema flexibility moves validation to another boundary. Unbounded arrays grow write cost. A second datastore adds backup, reconciliation and operational work.

## Interview practice

### 30 seconds · Should a product catalog move to a document database?

Choose around access patterns, integrity boundaries and operating cost. Relational tables support joins and constraints.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**When would a document model be awkward?**

Frequently updated shared entities embedded in many documents require fan-out correction. A reference or relational table may reduce inconsistency.

### Five minutes · Design review

**Scenario** — Write a storage decision record and reconcile a small analytical mart.

**Sample design answer** — I would retain a normalized operational source, move historical summaries into a fact model and reconcile every load by business key. Late cancellations need explicit handling. I would demonstrate the error by cancelling an already imported order.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Schema flexibility moves validation to another boundary. |
| 3–4 min | Compare a second approach using what you learned about jsonb containment and indexing. |
| 4–5 min | Say how you would define document boundaries and identify one result that would change your decision. |

## Independent assignment

Choose storage for inventory, product specifications, session tokens and a referral graph. Compare a single-engine solution with specialized stores.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use relational constraints for stock, JSON for flexible specifications and a time-bounded store for sessions if measured latency warrants it. A small referral tree can use recursion before adding graph infrastructure. Document who owns backup and deletion across every copy.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Understand Data Models - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/data-store-overview) · 8 min

Focus on **relational and nonrelational models**. For interviews, be ready to map storage to access patterns.

### 🟡 Recommended Reading

[PostgreSQL 19: 8.14. JSON Types](https://www.postgresql.org/docs/current/datatype-json.html) · 12 min

Focus on **jsonb containment and indexing**. For interviews, be ready to choose document lookup operators.

### 🟢 Advanced and Optional Reading

[Data Modeling in MongoDB - Database Manual - MongoDB Docs](https://www.mongodb.com/docs/manual/data-modeling/) · 18 min

Focus on **embedding and references**. For interviews, be ready to define document boundaries.

## Revision and progress

**Recall cue** — When would a document model be awkward?  
**Key point** — Frequently updated shared entities embedded in many documents require fan-out correction.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-02-OLTP-OLAP-and-Star-Schemas.md)
