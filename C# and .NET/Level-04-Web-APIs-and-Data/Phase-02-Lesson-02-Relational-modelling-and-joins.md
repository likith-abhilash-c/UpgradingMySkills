[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-01-Identity-policies-and-resource-access.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-01-EF-Core-mapping-and-migrations.md)

# 28 · Relational modelling and joins

**Level 04 / Phase 02 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Identity policies and resource access |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why did a report double its revenue?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A primary key identifies a row and a foreign key references a parent. An order has many lines. A join emits one row per matching combination. The grain of a report is the business unit represented by one output row.

## How it works

Start at order grain → join lines → group by order ID → sum quantity times unit price. A left join keeps orders without lines. A right-side filter in WHERE can discard those null-extended rows.


## Prediction and implementation

Use an isolated SQL Server lab. Supply the named tables and parameters where referenced. Predict the outcome before reading the explanation.

```sql
WITH Orders AS (SELECT 1 Id UNION ALL SELECT 2),
Lines AS (SELECT 1 OrderId, 2 Qty, 10 Price UNION ALL SELECT 1, 1, 5)
SELECT o.Id, COALESCE(SUM(l.Qty*l.Price),0) AS Total
FROM Orders o LEFT JOIN Lines l ON l.OrderId=o.Id
GROUP BY o.Id ORDER BY o.Id;
```

**Expected behavior** — The rows are (1,25) and (2,0). COUNT(*) would count the null-extended row for order 2. COUNT(l.OrderId) gives zero there.

## Production scenario and troubleshooting

Joining both payments and lines before aggregation multiplies combinations. Aggregate each child relation first. Enforce valid relationships in storage and use parameterized commands for external values.

## Practical assignment

Add two payments for order 1. Demonstrate the inflated line total of 50, then fix it with separate grouped subqueries. Draw keys for Orders, Lines and Payments and choose decimal precision.

## Interview rehearsal and assessment

**Opening question** — Why did a report double its revenue?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How would you find orders without lines?

**Sample answer** — Use NOT EXISTS with a correlated lookup on OrderId. It expresses absence directly and avoids the null behavior of NOT IN when its result contains a null.

## Reading plan

### 🔴 Mandatory Reading

[Joins (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins?view=sql-server-ver17) · 12 min for selected material

Focus on **Null values and joins**. Use the terminology to answer in an interview — Why did a report double its revenue?

### 🟡 Recommended Reading

[Introduction to relationships](https://learn.microsoft.com/en-us/ef/core/modeling/relationships) · 10 min for selected material

Focus on **Relationships in relational databases**. Connect the reading to this follow-up in an interview — How would you find orders without lines?

### 🟢 Advanced and Optional Reading

[Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver17) · 15 min for selected material

Focus on **Index sort order design guidelines**. Use the source to evaluate this design concern in an interview — Joining both payments and lines before aggregation multiplies combinations.

## Quick revision

- A primary key identifies a row and a foreign key references a parent.
- The rows are (1,25) and (2,0).
- Joining both payments and lines before aggregation multiplies combinations.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-01-Identity-policies-and-resource-access.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-03-Lesson-01-EF-Core-mapping-and-migrations.md)
