# 47 · Relational schema and invariants

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-and-architecture-decisions.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-03-Transactional-ingestion-and-replay.md)

**Level 06 · Phase 01 · Design and storage**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [46 · Requirements and architecture decisions](Phase-01-Lesson-01-Requirements-and-architecture-decisions.md).

## Learning objective

Be ready to answer **Why allow two digests for one commit?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

Separate transport identity from artifact identity. Many deliveries can refer to one artifact. An artifact can have distinct observations, including a failed check followed by a passing retry. Append observations instead of overwriting an earlier result. A composite key supports scoped lookups.

```text
repository and commit → artifact → many check observations keyed by delivery
```

### Connect the database

After saving schema.sql, create init_db.py alongside it. Run python init_db.py from that directory. The connection creates ledger.db if it is absent. Each question mark binds a value separately from SQL text.

```python
from pathlib import Path
import sqlite3
db = sqlite3.connect("ledger.db")
db.executescript(Path("schema.sql").read_text())
print(db.execute("SELECT count(*) FROM observation WHERE repo=?", (7,)).fetchone())
db.close()
```

A new database prints (0,). In a service, derive the authorized repository from verified identity and policy before passing it into the query.

## Worked example

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE IF NOT EXISTS artifact (
 repo INTEGER NOT NULL, sha TEXT NOT NULL, digest TEXT NOT NULL,
 PRIMARY KEY(repo,sha,digest));
CREATE TABLE IF NOT EXISTS observation (
 delivery TEXT PRIMARY KEY NOT NULL, repo INTEGER NOT NULL,
 sha TEXT NOT NULL, digest TEXT NOT NULL,
 result TEXT NOT NULL CHECK(result IN ('pass','fail')),
 FOREIGN KEY(repo,sha,digest) REFERENCES artifact(repo,sha,digest));
CREATE INDEX IF NOT EXISTS by_commit ON observation(repo,sha);
```

### Hands-on assignment

Save as schema.sql. Initialize a disposable SQLite database using Python sqlite3 and executescript. Insert a parent and two observations for distinct deliveries. Attempt an orphan and an invalid result. Confirm both fail with enforcement enabled and examine EXPLAIN QUERY PLAN for a scoped lookup.

### Troubleshooting

SQLite foreign key enforcement is connection-specific. Enable it before starting a transaction on each connection. If tests pass unexpectedly inspect PRAGMA foreign_keys and make sure they exercise a new database.

## Interview practice

**30 seconds · Why allow two digests for one commit?**

Different platforms or toolchains can produce different bytes. The ledger should record the distinction. A policy can flag surprising divergence and require an explicit promotion decision.

**Two minutes · A failed build is retried successfully. Should the first row be replaced?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Keep both observations under distinct delivery IDs. For a production current-state view add an authoritative run ID, attempt number and event time. The minimal schema cannot infer latest success from insertion order, especially with delayed deliveries.

</details>

**Five minutes · Design follow-up**

Prove that two repositories sharing a source hash cannot accidentally inherit each other’s evidence. Trace keys, authorization and replay.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [sqlite3 — DB-API 2.0 interface for SQLite databases — Python 3.15.3 documentation](https://docs.python.org/3/library/sqlite3.html) · 10 min
  - Focus on Connection.backup, transaction control and parameter binding. Use the documented behavior to answer “Why allow two digests for one commit?”
- **🟡 Recommended reading** · [SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html) · 8 min
  - Focus on enabling enforcement and composite foreign keys. Identify the assumption in this case that the reference helps test — A failed build is retried successfully. Should the first row be replaced?
- **🟢 Advanced and optional reading** · [EXPLAIN QUERY PLAN](https://sqlite.org/eqp.html) · 12 min
  - Focus on table and index scans. Find one limit or prerequisite relevant to Relational schema and invariants and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Handling webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-webhook-deliveries) · 12 min
  - Focus on Introduction and Setup. Find one limit or prerequisite relevant to Relational schema and invariants and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) · 12 min
  - Focus on Overview and SLSA levels for artifact attestations. Find one limit or prerequisite relevant to Relational schema and invariants and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Best practices for using the REST API](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api) · 12 min
  - Focus on Avoid polling and Make authenticated requests. Find one limit or prerequisite relevant to Relational schema and invariants and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Different platforms or toolchains can produce different bytes.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-and-architecture-decisions.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-03-Transactional-ingestion-and-replay.md)
