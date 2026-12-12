[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-02-Relational-modelling-and-joins.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-02-Query-plans-indexes-and-pagination.md)

# 29 · EF Core mapping and migrations

**Level 04 / Phase 03 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Relational modelling and joins |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**What turns a changed property into an UPDATE?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A DbContext represents a short unit of work. Its model maps CLR types to tables. Tracking queries keep entity identity and original values. Migrations record model changes as schema operations independently of business writes.

## How it works

Configure provider → load tracked order → change quantity → detect changes during SaveChangesAsync → issue parameterized command → accept changes after success. A migration compares the model to its snapshot when scaffolded.


## Prediction and implementation

Integration fragment. Supply the surrounding application services, model and imports described here. Predict the outcome before reading the explanation.

```csharp
var order = await db.Orders.SingleAsync(x => x.Id == id, ct);
order.Quantity += 1;
await db.SaveChangesAsync(ct);
// In the terminal after configuring a design-time context
// dotnet ef migrations add InitialOrders
// dotnet ef migrations script --idempotent
```

**Expected behavior** — A matching tracked order is updated. SingleAsync throws if no row matches. A no-tracking result changed in memory alone produces no tracked update.

## Production scenario and troubleshooting

A rename can scaffold as drop and add. Review generated SQL against a disposable database with data. Avoid shared concurrent use of one context. Keep provider, design package and tools compatible.

## Practical assignment

Create Order and OrderLine with a required foreign key. Configure Microsoft.EntityFrameworkCore.SqlServer, Design and dotnet-ef 11.x. Apply a reviewed migration locally, insert two lines and verify the relationship from a fresh context.

## Interview rehearsal and assessment

**Opening question** — What turns a changed property into an UPDATE?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can two queries return the same entity instance?

**Sample answer** — Tracking queries in one context use an identity map. A fresh context has a different map. A long-lived context may therefore expose stale in-memory state.

## Reading plan

### 🔴 Mandatory Reading

[Change Tracking in EF Core](https://learn.microsoft.com/en-us/ef/core/change-tracking/) · 12 min for selected material

Focus on **Query then insert, update, and delete**. Use the terminology to answer in an interview — What turns a changed property into an UPDATE?

### 🟡 Recommended Reading

[Migrations Overview](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/) · 10 min for selected material

Focus on **Create your database and schema**. Connect the reading to this follow-up in an interview — Can two queries return the same entity instance?

### 🟢 Advanced and Optional Reading

[Introduction to relationships](https://learn.microsoft.com/en-us/ef/core/modeling/relationships) · 15 min for selected material

Focus on **Mapping relationships in EF Core**. Use the source to evaluate this design concern in an interview — A rename can scaffold as drop and add.

## Quick revision

- A DbContext represents a short unit of work.
- A matching tracked order is updated.
- A rename can scaffold as drop and add.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-02-Relational-modelling-and-joins.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-02-Query-plans-indexes-and-pagination.md)
