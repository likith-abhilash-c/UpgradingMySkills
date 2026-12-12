[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-02-Query-plans-indexes-and-pagination.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md)

# 31 · Transactions and optimistic concurrency

**Level 04 / Phase 04 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Query plans indexes and pagination |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**How do you prevent two buyers taking the last unit?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A transaction groups database changes for atomic commit. Isolation controls interactions among concurrent operations. An optimistic token adds the original version to an update predicate. Zero matching rows can indicate a conflicting change.

## How it works

Two sessions read version 4 → first updates stock and version → second update with original version affects zero rows → reload and re-evaluate the business decision. EF reports a concurrency conflict for a tracked token mismatch.


## Prediction and implementation

Use an isolated SQL Server lab. Supply the named tables and parameters where referenced. Predict the outcome before reading the explanation.

```sql
-- Assume Id is unique and Version is an application-managed integer
UPDATE Stock SET Available = Available-1, Version = Version+1
WHERE Id=@id AND Version=@expected AND Available>0;
SELECT @@ROWCOUNT AS Reserved;
```

**Expected behavior** — With one available unit and the same expected version, only the first successful update returns 1. A zero may mean missing row, stale version or insufficient stock.

## Production scenario and troubleshooting

A single SaveChanges call normally uses a transaction when supported. An external payment cannot roll back with SQL. Avoid holding database locks while calling remote services. Replaying a stale decision can oversell.

## Practical assignment

Use two independent contexts and a concurrency token. Force both to read before either writes. Assert one success, one rejected reservation and a final balance of zero. Map a genuine state conflict to 409.

## Interview rehearsal and assessment

**Opening question** — How do you prevent two buyers taking the last unit?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Is a deadlock the same as an optimistic conflict?

**Sample answer** — A deadlock is a cycle of waits and the database selects a victim. A stale token fails an update predicate. Retry a safe whole transaction for a transient deadlock, but re-evaluate business intent for a stale token.

## Reading plan

### 🔴 Mandatory Reading

[Handling Concurrency Conflicts](https://learn.microsoft.com/en-us/ef/core/saving/concurrency) · 12 min for selected material

Focus on **Optimistic concurrency**. Use the terminology to answer in an interview — How do you prevent two buyers taking the last unit?

### 🟡 Recommended Reading

[Using Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions) · 10 min for selected material

Focus on **Controlling automatic transactions**. Connect the reading to this follow-up in an interview — Is a deadlock the same as an optimistic conflict?

### 🟢 Advanced and Optional Reading

[Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy) · 15 min for selected material

Focus on **Testing against the database may be easier than it seems**. Use the source to evaluate this design concern in an interview — A single SaveChanges call normally uses a transaction when supported.

## Quick revision

- A transaction groups database changes for atomic commit.
- With one available unit and the same expected version, only the first successful update returns 1.
- A single SaveChanges call normally uses a transaction when supported.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-02-Query-plans-indexes-and-pagination.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md)
