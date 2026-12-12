[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-01-EF-Core-mapping-and-migrations.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-01-Transactions-and-optimistic-concurrency.md)

# 30 · Query plans indexes and pagination

**Level 04 / Phase 03 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | EF Core mapping and migrations |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why is the second page slow despite a small result?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

IQueryable builds an expression tree that a provider can translate. A projection limits columns. Offset paging may read and discard earlier rows. Keyset paging continues after a stable unique sort key. An index orders keys to reduce search work for suitable predicates.

## How it works

Filter by tenant and last seen ID → order by ID → select DTO fields → take a bounded page → execute. A composite index on TenantId then Id aligns with the equality prefix and ordered range.


## Prediction and implementation

Integration fragment. Supply the surrounding application services, model and imports described here. Predict the outcome before reading the explanation.

```csharp
var page = await db.Orders.AsNoTracking()
    .Where(o => o.TenantId == tenant && o.Id > lastId)
    .OrderBy(o => o.Id).Select(o => new { o.Id, o.Quantity })
    .Take(50).ToListAsync(ct);
```

**Expected behavior** — At most 50 rows in increasing ID order. Use the final returned ID as the next cursor. A scalar projection already avoids entity tracking. Ordering on a nonunique timestamp alone risks gaps.

## Production scenario and troubleshooting

Lazy loading per row creates N+1 commands. Inspect generated SQL, command counts and actual plans. Extra indexes cost storage and write maintenance. Cursors do not grant tenant access.

## Practical assignment

Seed skewed tenant sizes. Compare offset and cursor pagination with logical reads. Capture the plan before and after a composite index. Prove there are no repeats across three pages on fixed data.

## Interview rehearsal and assessment

**Opening question** — Why is the second page slow despite a small result?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Why might SQL ignore an index?

**Sample answer** — A large matching fraction, expensive key lookups, stale statistics or expressions on the indexed column can favor a scan. Inspect actual rows and reads before forcing an access path.

## Reading plan

### 🔴 Mandatory Reading

[Efficient Querying](https://learn.microsoft.com/en-us/ef/core/performance/efficient-querying) · 12 min for selected material

Focus on **Use indexes properly**. Use the terminology to answer in an interview — Why is the second page slow despite a small result?

### 🟡 Recommended Reading

[Indexes](https://learn.microsoft.com/en-us/ef/core/modeling/indexes) · 10 min for selected material

Focus on **Index naming and multiple indexes**. Connect the reading to this follow-up in an interview — Why might SQL ignore an index?

### 🟢 Advanced and Optional Reading

[Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver17) · 15 min for selected material

Focus on **Use included columns in nonclustered indexes**. Use the source to evaluate this design concern in an interview — Lazy loading per row creates N+1 commands.

## Quick revision

- IQueryable builds an expression tree that a provider can translate.
- At most 50 rows in increasing ID order.
- Lazy loading per row creates N+1 commands.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-01-EF-Core-mapping-and-migrations.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-01-Transactions-and-optimistic-concurrency.md)
