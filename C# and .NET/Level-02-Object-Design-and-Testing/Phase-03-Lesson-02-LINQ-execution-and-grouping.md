[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-01-Delegates-lambdas-and-events.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-01-Unit-tests-and-test-doubles.md)

# 14 · LINQ execution and grouping

**Level 02 / Phase 03 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Delegates lambdas and events |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**When does a query actually read data?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

LINQ operators compose transformations. IEnumerable<T> supports iteration. Where filters, Select projects, GroupBy partitions and terminal operations consume results. Many operators defer work, though sorting must buffer data to produce ordered output.

## How it works

Build iterator → change source → enumerate with ToArray → change source again → enumerate the original query. A materialized array freezes membership at enumeration time.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
var xs = new List<int> {1,2};
var q = xs.Where(x => x > 1);
xs.Add(3);
var snapshot = q.ToArray();
xs.Clear();
Console.WriteLine($"{snapshot.Length} {q.Count()}");
```

**Expected behavior** — 2 0. The query holds a route back to the list. ToArray copied the matching values. Count enumerates the filtered source again.

## Production scenario and troubleshooting

Repeated enumeration can reissue expensive work. IQueryable providers may translate expression trees to SQL and reject unsupported methods. Inspect execution before adding ToList everywhere.

## Practical assignment

Group lines by SKU, sum quantities and sort by total descending with SKU as a tie-breaker. Check A2, B1, A3 yields A5 then B1. Instrument a predicate to count executions.

## Interview rehearsal and assessment

**Opening question** — When does a query actually read data?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Why can an extension method fail in an EF query?

**Sample answer** — Extension syntax resolves to a static method. A provider translates known expression nodes. A custom helper in a predicate may have no SQL translation. Narrow the data before deliberate client execution.

## Reading plan

### 🔴 Mandatory Reading

[Introduction to LINQ Queries in C#](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries) · 12 min for selected material

Focus on **Deferred**. Use the terminology to answer in an interview — When does a query actually read data?

### 🟡 Recommended Reading

[Standard query operators overview](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/) · 10 min for selected material

Focus on **Data transformations with LINQ**. Connect the reading to this follow-up in an interview — Why can an extension method fail in an EF query?

### 🟢 Advanced and Optional Reading

[Querying Data](https://learn.microsoft.com/en-us/ef/core/querying/) · 15 min for selected material

Focus on **Loading all data**. Use the source to evaluate this design concern in an interview — Repeated enumeration can reissue expensive work.

## Quick revision

- LINQ operators compose transformations.
- 2 0.
- Repeated enumeration can reissue expensive work.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-01-Delegates-lambdas-and-events.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-01-Unit-tests-and-test-doubles.md)
