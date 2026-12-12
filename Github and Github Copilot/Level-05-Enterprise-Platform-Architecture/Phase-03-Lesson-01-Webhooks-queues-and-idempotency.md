# 43 · Webhooks queues and idempotency

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-03-REST-pagination-and-GitHub-Apps.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-02-Copilot-policies-seats-and-data-handling.md)

**Level 05 · Phase 03 · Platform reliability and AI governance**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [42 · REST pagination and GitHub Apps](Phase-02-Lesson-03-REST-pagination-and-GitHub-Apps.md).

## Learning objective

Be ready to answer **Does a unique delivery ID guarantee exactly one external effect?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

A webhook delivers an event to a receiver. Verify the signature against the original bytes before trusting the payload. Persist a unique delivery record and work item atomically before acknowledging. A worker can retry safely when external effects also use stable business keys.

```text
GitHub → verified receiver → durable inbox → worker → state store → reconciliation
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["GitHub"] --> N1
  N1["verified receiver"] --> N2
  N2["durable inbox"] --> N3
  N3["worker"] --> N4
  N4["state store"] --> N5
  N5["reconciliation"]
```

## Worked example

```python
import hashlib, hmac
def valid(body: bytes, header: str, secret: bytes) -> bool:
    expected = "sha256=" + hmac.new(secret, body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header)
```

### Hands-on assignment

Use only a synthetic secret and payload. Compute a matching test signature and assert a changed byte fails. Insert the same delivery ID twice into a table with a unique key. Simulate worker failure after acknowledgement and retry from storage. Account for out-of-order events by rereading authoritative state.

### Troubleshooting

Parsing and reserializing JSON changes the signed bytes. Check original body preservation. For missed deliveries inspect delivery history and plan explicit redelivery or reconciliation. Do not assume automatic retries from GitHub.

## Interview practice

**30 seconds · Does a unique delivery ID guarantee exactly one external effect?**

No. A worker can finish an external write and crash before marking success. Use an idempotent destination key or reconcile before retrying. Distinct events can also describe the same business change.

**Two minutes · The database committed a delivery but the HTTP response timed out. What happens on redelivery?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

The receiver sees the existing durable delivery key and returns a successful acknowledgement for matching data. Work must already be durable or recoverable. A different payload for the same key needs investigation rather than silent replacement.

</details>

**Five minutes · Design follow-up**

Plan a limited AI rollout with auditable integrations. Which measures and failure signals would cause you to pause expansion?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Handling webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-webhook-deliveries) · 10 min
  - Focus on Introduction and Setup. Use the documented behavior to answer “Does a unique delivery ID guarantee exactly one external effect?”
- **🟡 Recommended reading** · [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) · 8 min
  - Focus on About validating webhook deliveries and Creating a secret token. Identify the assumption in this case that the reference helps test — The database committed a delivery but the HTTP response timed out. What happens on redelivery?
- **🟢 Advanced and optional reading** · [Handling failed webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries) · 12 min
  - Focus on About webhook delivery failures and Handling delivery failures. Find one limit or prerequisite relevant to Webhooks queues and idempotency and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [hmac — Keyed-Hashing for Message Authentication — Python 3.15.3 documentation](https://docs.python.org/3/library/hmac.html) · 12 min
  - Focus on new and compare_digest. Find one limit or prerequisite relevant to Webhooks queues and idempotency and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A worker can finish an external write and crash before marking success.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-03-REST-pagination-and-GitHub-Apps.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-02-Copilot-policies-seats-and-data-handling.md)
