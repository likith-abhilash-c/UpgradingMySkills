[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md) · [Next lesson →](Phase-18-Lesson-02-Saga-design-and-compensation.md)

# 35 · Transactional outbox and replay

Level 05 · Phase 18 · Distributed business workflows  
⬜ Not started · 5 hours including practice · Advanced design · Interview priority **Essential**

**Before starting** — [Multitenancy and isolation boundaries](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md)

## Engineering problem

The order committed but its message never reached the broker. How do you close the gap?

**Learning objective** — Locate the commit boundary and explain duplicate publication. Demonstrate your answer with the exercise below.

## How it works

A dual write crosses independent systems. A transactional outbox persists the order and an event in one local commit. A relay later publishes pending events and records progress. With Cosmos DB transactional batches, related writes must share the supported logical partition boundary.

```mermaid
flowchart TD
    0["Local order and event commit"]
    0 --> 1["relay"]
    1 --> 2["broker"]
    2 --> 3["consumer inbox"]
    3 --> 4["business effect"]
```

**Trace in words** — Local order and event commit → relay → broker → consumer inbox → business effect

## Decision and trade-offs

Publishing first risks a phantom event if the database rolls back. Publishing second without a durable record risks silent loss. An outbox trades immediate visibility for recovery and can publish duplicates after a crash.



## Practical assignment

Write a crash table for before commit, after commit, after publish and after marking sent. Run the example twice. Add an inbox keyed by consumer and event ID. Commit the inbox insert with the receipt effect. Track oldest unpublished event age.

```python
import sqlite3
c=sqlite3.connect("relay.db")
c.executescript("""
CREATE TABLE IF NOT EXISTS orders(id TEXT PRIMARY KEY);
CREATE TABLE IF NOT EXISTS outbox(event TEXT PRIMARY KEY, sent INTEGER);
CREATE TABLE IF NOT EXISTS inbox(event TEXT PRIMARY KEY);
CREATE TABLE IF NOT EXISTS effects(event TEXT);
""")
with c:
    c.execute("INSERT OR IGNORE INTO orders VALUES('o1')")
    c.execute("INSERT OR IGNORE INTO outbox VALUES('o1.created',0)")
for event,sent in c.execute("SELECT * FROM outbox WHERE sent=0").fetchall():
    for delivery in range(2):  # Simulate duplicate delivery
        with c:
            if c.execute("INSERT OR IGNORE INTO inbox VALUES(?)",(event,)).rowcount:
                c.execute("INSERT INTO effects VALUES(?)",(event,))
    with c:
        c.execute("UPDATE outbox SET sent=1 WHERE event=?",(event,))
print(c.execute("SELECT * FROM effects").fetchall())
c.close()
```

<details>
<summary>Check your result and explain any difference</summary>

Before commit neither row survives. After commit the relay can recover. After publish a retry may duplicate delivery. A committed inbox prevents repeated local effects. A sent marker alone says nothing about downstream success.

</details>

## Interview practice

### 30 seconds · Does an outbox guarantee exactly once delivery?

It makes business data and the intention to publish atomic. The relay can publish twice if acknowledgement is lost. A stable event identifier and a transactional consumer protect the local effect.

### Two minutes · How do you preserve per-order ordering?

Carry an aggregate version and route related messages consistently. Handle gaps and duplicates explicitly. Batch relay reads with bounded concurrency, restrict payload contents and retain replay evidence according to policy.

**Expand the answer.** Publishing first risks a phantom event if the database rolls back. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It makes business data and the intention to publish atomic.
- **Minutes 2–3** — Walk from **Local order and event commit** to **business effect**. Pause at **broker** and describe the effect of its failure or omission.
- **Minute 4** — Before commit neither row survives.
- **Minute 5** — Batch relay reads with bounded concurrency, restrict payload contents and retain replay evidence according to policy. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Implement the Transactional Outbox pattern by using Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos) · 15 min for selected material

Focus on **Transactional batches**. Interview goal — Locate the commit boundary and explain duplicate publication.

### 🟡 Recommended reading

[BEGIN TRANSACTION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/begin-transaction-transact-sql?view=sql-server-ver17) · 12 min for selected material

Focus on **Syntax**. Interview goal — Trace transaction boundaries and rollback behavior.

### 🟢 Advanced and optional reading

[Message transfers, locks, and settlement](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement) · 20 min for selected material

Focus on **PeekLock**. Interview goal — Explain why an acknowledged business effect can be delivered again.

## Revision and evidence

**Recall without notes** — Does an outbox guarantee exactly once delivery? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md) · [Next lesson →](Phase-18-Lesson-02-Saga-design-and-compensation.md)
