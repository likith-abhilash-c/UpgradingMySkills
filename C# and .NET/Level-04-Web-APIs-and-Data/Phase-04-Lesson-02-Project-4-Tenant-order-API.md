[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-01-Transactions-and-optimistic-concurrency.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-01-Lesson-01-SOLID-and-modular-boundaries.md)

# 32 · Project 4 Tenant order API

**Level 04 / Phase 04 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Transactions and optimistic concurrency |
| Time including practice | 18 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | Portfolio and design round |

## Learning objective

**How do you prove an API is safe to retry?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A client submits an order with a stable request key. Persist the tenant, key, canonical request fingerprint and resulting order reference together. An identical retry returns the existing result. Different content under one key is a conflict.

## How it works

Authenticated POST → validate → insert unique request record and order in one transaction → commit → return 201 with Location. On a duplicate, use a fresh unit of work to read the winner and compare fingerprints.


## Prediction and implementation

Use an isolated SQL Server lab. Supply the named tables and parameters where referenced. Predict the outcome before reading the explanation.

```sql
CREATE TABLE Requests (
 TenantId int NOT NULL, RequestKey varchar(80) NOT NULL,
 BodyHash binary(32) NOT NULL, OrderId bigint NOT NULL,
 PRIMARY KEY (TenantId, RequestKey)
);
```

**Expected behavior** — The composite key allows different tenants to reuse the same key. It rejects a second row within one tenant. Define case and collation semantics and add a foreign key to the actual Orders table.

## Production scenario and troubleshooting

A preliminary existence check races under concurrent requests. Use a unique constraint as the final arbiter. A test provider that ignores relational constraints cannot prove this contract.

## Practical assignment

Deliver POST and GET endpoints with OpenAPI, migrations and WebApplicationFactory tests on isolated SQL Server. Send ten concurrent identical requests and prove one order. Require 409 on changed content, tenant isolation and a clean database rebuild.

## Interview rehearsal and assessment

**Opening question** — How do you prove an API is safe to retry?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What if an idempotency record expires?

**Sample answer** — A delayed replay can create a second order. Publish a retention window covering realistic retries and enforce any longer-lived business uniqueness rule independently.

## Reading plan

### 🔴 Mandatory Reading

[Integration tests in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-11.0) · 12 min for selected material

Focus on **Basic tests with the default WebApplicationFactory**. Use the terminology to answer in an interview — How do you prove an API is safe to retry?

### 🟡 Recommended Reading

[Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy) · 10 min for selected material

Focus on **Different types of test doubles**. Connect the reading to this follow-up in an interview — What if an idempotency record expires?

### 🟢 Advanced and Optional Reading

[Best practices for RESTful web API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) · 15 min for selected material

Focus on **RESTful web API design concepts**. Use the source to evaluate this design concern in an interview — A preliminary existence check races under concurrent requests.

## Quick revision

- A client submits an order with a stable request key.
- The composite key allows different tenants to reuse the same key.
- A preliminary existence check races under concurrent requests.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-01-Transactions-and-optimistic-concurrency.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-01-Lesson-01-SOLID-and-modular-boundaries.md)
