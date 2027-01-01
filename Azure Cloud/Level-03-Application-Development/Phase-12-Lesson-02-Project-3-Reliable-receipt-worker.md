[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-12-Lesson-01-API-Management-and-token-validation.md) · [Next lesson →](../Level-04-Deployment-and-Operations/Phase-13-Lesson-01-Container-Apps-and-revisions.md)

# 24 · Project 3 Reliable receipt worker

Level 03 · Phase 12 · API integration  
⬜ Not started · 12 hours including practice · Intermediate · Interview priority **High**

**Before starting** — [API Management and token validation](Phase-12-Lesson-01-API-Management-and-token-validation.md)

## Engineering problem

Checkout must acknowledge accepted work quickly and let a user check receipt progress after disconnecting.

**Learning objective** — Design an accepted response and a status endpoint. Demonstrate your answer with the exercise below.

## How it works

An asynchronous API records durable intent, returns 202 with a status location and lets a worker finish. A stable request key lets retries discover the original operation. A status resource distinguishes pending, succeeded and failed outcomes. A 202 response by itself proves no eventual success.

```mermaid
flowchart TD
    0["POST order"]
    0 --> 1["durable job"]
    1 --> 2["202 and status URL"]
    2 --> 3["worker"]
    3 --> 4["receipt"]
    4 --> 5["status GET"]
```

**Trace in words** — POST order → durable job → 202 and status URL → worker → receipt → status GET

## Decision and trade-offs

Polling is easy to recover after a disconnect but generates load. Supply a delay hint. A webhook avoids repeated polling but adds delivery, authentication and retry obligations. Start with a database job table to avoid two independent commits.

### Contract to implement

| Request | Required response |
|---|---|
| POST /jobs with stable key | 202 and Location pointing to the job |
| GET while waiting | 200 with pending state and retry guidance |
| GET after processing | 200 with receipt reference |
| GET by unauthorized tenant | No data and a consistent denial |

Use a fresh database per test. Keep the tenant identity outside the user-controlled job ID. The sample key combines two trusted test constants. Production code should store separate typed columns. Replace the inline loop with a separate process and close the request before running it.

## Practical assignment

Run the local SQLite model twice using the same database. Extend it with GET /jobs/{id} in the earlier web app. Require a tenant check. Stop after the first commit and restart. Replace the simulated worker with a queue consumer only after documenting how publication can recover.

```python
import sqlite3
db = sqlite3.connect("jobs.db")
db.executescript("""
CREATE TABLE IF NOT EXISTS jobs(id TEXT PRIMARY KEY, state TEXT);
CREATE TABLE IF NOT EXISTS receipts(id TEXT PRIMARY KEY, body TEXT);
""")
key = "A:42"
with db:
    db.execute("INSERT OR IGNORE INTO jobs VALUES(?, 'pending')",(key,))
# Stop here to simulate an interrupted handoff.
with db:
    for (k,) in db.execute("SELECT id FROM jobs WHERE state='pending'").fetchall():
        db.execute("INSERT OR IGNORE INTO receipts VALUES(?,?)",(k,"issued"))
        db.execute("UPDATE jobs SET state='done' WHERE id=?",(k,))
print(db.execute("SELECT * FROM jobs").fetchall())
print(db.execute("SELECT count(*) FROM receipts").fetchone())
db.close()
```

<details>
<summary>Check your result and explain any difference</summary>

Accept one job and one receipt after repeated requests, a visible pending state after interruption and no cross-tenant reads. Save a test transcript and state diagram. The local model assumes one worker and a database-only effect.

</details>

## Interview practice

### 30 seconds · When should the API return 202?

After it has durably accepted work and can expose a way to check progress. I return the same operation for repeated submissions and distinguish terminal failures from work still in progress.

### Two minutes · How would you know a worker is stuck?

Measure oldest pending age and completed jobs per interval. Compare arrivals with service capacity. For competing workers add atomic claims with expiring leases and conditional completion. Keep the same business key across replays.

**Expand the answer.** Polling is easy to recover after a disconnect but generates load. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — After it has durably accepted work and can expose a way to check progress.
- **Minutes 2–3** — Walk from **POST order** to **status GET**. Pause at **worker** and describe the effect of its failure or omission.
- **Minute 4** — Accept one job and one receipt after repeated requests, a visible pending state after interruption and no cross-tenant reads.
- **Minute 5** — Keep the same business key across replays. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Asynchronous Request-Reply pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply) · 15 min for selected material

Focus on **Context and problem**. Interview goal — Design an accepted response and a status endpoint.

### 🟡 Recommended reading

[Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · 12 min for selected material

Focus on **Context and problem**. Interview goal — Explain how backlog absorbs a bounded traffic spike.

### 🟢 Advanced and optional reading

[Choose between Azure Event Grid, Event Hubs, and Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/compare-messaging-services) · 20 min for selected material

Focus on **Choose a candidate service**. Interview goal — Choose commands, notifications or stream ingestion.

## Revision and evidence

**Recall without notes** — When should the API return 202? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-12-Lesson-01-API-Management-and-token-validation.md) · [Next lesson →](../Level-04-Deployment-and-Operations/Phase-13-Lesson-01-Container-Apps-and-revisions.md)
