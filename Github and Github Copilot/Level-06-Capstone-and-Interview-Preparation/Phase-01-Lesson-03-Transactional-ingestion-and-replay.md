# 48 · Transactional ingestion and replay

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-02-Relational-schema-and-invariants.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-01-Contract-tests-and-performance-budgets.md)

**Level 06 · Phase 01 · Design and storage**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [47 · Relational schema and invariants](Phase-01-Lesson-02-Relational-schema-and-invariants.md).

## Learning objective

Be ready to answer **What if the process dies immediately after commit?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

A transaction makes artifact creation and observation insertion succeed together. Reusing a delivery ID with different content is a conflict. Retrying identical content is harmless. The example trusts already authenticated normalized inputs and uses a single writer. Network authentication belongs before this function.

```text
validated tuple → begin write → compare existing delivery → commit or rollback
```

## Worked example

```python
# ledger.py
def record(db, delivery, repo, sha, digest, result):
    values = (repo, sha, digest, result)
    with db:
        db.execute("BEGIN IMMEDIATE")
        old = db.execute("SELECT repo,sha,digest,result FROM observation WHERE delivery=?", (delivery,)).fetchone()
        if old is not None:
            return "duplicate" if tuple(old) == values else "conflict"
        db.execute("INSERT INTO artifact VALUES (?,?,?) ON CONFLICT DO NOTHING", values[:3])
        db.execute("INSERT INTO observation VALUES (?,?,?,?,?)", (delivery, *values))
        return "recorded"
```

### Hands-on assignment

Use a fresh idle Python sqlite3 connection with default transaction settings and run schema.sql before calling record. Assert recorded, duplicate and conflict for a repeated ID with a changed result on the third call. Add validation for allowed repository, nonempty IDs and digest format outside the function.

### Troubleshooting

Cannot start a transaction within a transaction means the caller already owns one. Decide which layer controls commits. For database locked measure contention, keep writes short and use bounded retries. A conflict is a data problem, not a retry signal.

## Interview practice

**30 seconds · What if the process dies immediately after commit?**

The client may see an unknown outcome. On retry the same delivery key finds the committed row and returns duplicate. A crash before commit leaves no partial artifact from that transaction.

**Two minutes · A concurrent retry receives database locked. Should it create a fresh ID?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Keep the original delivery ID and retry with a bounded delay after the transaction ends. A new ID would bypass deduplication. If contention persists, measure write duration and move to a suitable multi-writer store before scaling consumers.

</details>

**Five minutes · Design follow-up**

Prove that two repositories sharing a source hash cannot accidentally inherit each other’s evidence. Trace keys, authorization and replay.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [sqlite3 — DB-API 2.0 interface for SQLite databases — Python 3.15.3 documentation](https://docs.python.org/3/library/sqlite3.html) · 10 min
  - Focus on Connection.backup, transaction control and parameter binding. Use the documented behavior to answer “What if the process dies immediately after commit?”
- **🟡 Recommended reading** · [SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html) · 8 min
  - Focus on enabling enforcement and composite foreign keys. Identify the assumption in this case that the reference helps test — A concurrent retry receives database locked. Should it create a fresh ID?
- **🟢 Advanced and optional reading** · [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) · 12 min
  - Focus on About validating webhook deliveries and Creating a secret token. Find one limit or prerequisite relevant to Transactional ingestion and replay and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Handling failed webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries) · 12 min
  - Focus on About webhook delivery failures and Handling delivery failures. Find one limit or prerequisite relevant to Transactional ingestion and replay and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Best practices for creating a GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app) · 12 min
  - Focus on Select the minimum permissions required and Stay under the rate limit. Find one limit or prerequisite relevant to Transactional ingestion and replay and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — The client may see an unknown outcome.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-02-Relational-schema-and-invariants.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-01-Contract-tests-and-performance-budgets.md)
