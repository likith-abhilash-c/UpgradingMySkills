# 51 · Failure drills and disaster recovery

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-02-Pipeline-integration-and-staged-deployment.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-01-Git-debugging-interview-lab.md)

**Level 06 · Phase 02 · Verification and delivery**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [50 · Pipeline integration and staged deployment](Phase-02-Lesson-02-Pipeline-integration-and-staged-deployment.md).

## Learning objective

Be ready to answer **What if the replay source expired?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

Recovery point objective limits acceptable data loss. Recovery time objective limits service interruption. Source recovery and ledger data recovery are separate. A consistent SQLite backup plus a replayable input log allows recovery beyond the backup checkpoint when events remain available.

```text
consistent backup → restore to new path → integrity check → replay → reconcile → reopen
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["consistent backup"] --> N1
  N1["restore to new path"] --> N2
  N2["integrity check"] --> N3
  N3["replay"] --> N4
  N4["reconcile"] --> N5
  N5["reopen"]
```

## Worked example

```python
import sqlite3
src = sqlite3.connect("file:ledger.db?mode=ro", uri=True)
dst = sqlite3.connect("restore-demo.db")
try:
    src.backup(dst)
    print(dst.execute("PRAGMA integrity_check").fetchone())
    print(dst.execute("SELECT count(*) FROM observation").fetchone())
finally:
    dst.close()
    src.close()
```

### Hands-on assignment

Use the populated lab database and a new destination. Set a lab RPO of five minutes and RTO of fifteen. After backup record three new events in a synthetic journal and the original. Restore separately and replay those three twice. Compare complete ordered rows, stop the timer and document gaps.

### Troubleshooting

Integrity check returning ok cannot identify logically absent records. Compare with an independent journal and last accepted delivery. Never overwrite a live database during a rehearsal. Review backup access and retention.

## Interview practice

**30 seconds · What if the replay source expired?**

Quantify the missing interval, keep uncertain releases marked unverified, reconcile from trusted build records and escalate the objective breach. Do not infer successful checks from artifact existence.

**Two minutes · Restoring took eight minutes and lost twelve minutes of data. Which objective failed?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

The fifteen-minute recovery time target passed. The five-minute recovery point target failed by seven minutes. Improve backup frequency or retained replay coverage and retest with an independent timeline of acknowledged events.

</details>

**Five minutes · Design follow-up**

Demonstrate a recovery rehearsal in which the latest build is unusable. Distinguish the code rollback from data recovery and verification.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [sqlite3 — DB-API 2.0 interface for SQLite databases — Python 3.15.3 documentation](https://docs.python.org/3/library/sqlite3.html) · 10 min
  - Focus on Connection.backup, transaction control and parameter binding. Use the documented behavior to answer “What if the replay source expired?”
- **🟡 Recommended reading** · [Handling failed webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries) · 8 min
  - Focus on About webhook delivery failures and Handling delivery failures. Identify the assumption in this case that the reference helps test — Restoring took eight minutes and lost twelve minutes of data. Which objective failed?
- **🟢 Advanced and optional reading** · [Git - git-bundle Documentation](https://git-scm.com/docs/git-bundle) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Failure drills and disaster recovery and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Reviewing the audit log for your organization](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) · 12 min
  - Focus on Accessing the organization's audit log via the web interface and Searching the audit log. Find one limit or prerequisite relevant to Failure drills and disaster recovery and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Quantify the missing interval, keep uncertain releases marked unverified, reconcile from trusted build records and escalate the objective breach.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-02-Pipeline-integration-and-staged-deployment.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-01-Git-debugging-interview-lab.md)
