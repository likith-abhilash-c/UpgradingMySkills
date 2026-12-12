[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-01-Lesson-01-SOLID-and-modular-boundaries.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-02-Lesson-01-HTTP-clients-timeouts-and-retries.md)

# 34 · Domain models aggregates and CQRS

**Level 05 / Phase 01 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | SOLID and modular boundaries |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**Which changes must commit together?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A bounded context defines the vocabulary in which a model is valid. An entity has identity, a value object expresses a descriptive value and an aggregate root controls changes within a consistency boundary. CQRS separates write decisions from read representations.

## How it works

Command → load aggregate → enforce transition → persist state → update query model. Commands express intent and may fail. Queries return data without changing business state. Both paths can share a database.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
var order = new Order();
Console.WriteLine(order.Confirm());
Console.WriteLine(order.Confirm());
sealed class Order
{
    public bool Confirmed { get; private set; }
    public bool Confirm()
    {
        if (Confirmed) return false;
        Confirmed = true; return true;
    }
}
```

**Expected behavior** — True then False. The second attempt creates no new transition. Persistence must still handle two different instances confirming the same stored order.

## Production scenario and troubleshooting

A separate read store may lag after confirmation. Return the committed version to the client or route immediate reads to the authoritative store. Event sourcing is an independent choice about the source of truth.

## Practical assignment

Add Draft, Confirmed and Cancelled states. Define a transition table and test every cell. Design a summary projection and show how a version check rejects an older update.

## Interview rehearsal and assessment

**Opening question** — Which changes must commit together?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Why avoid one aggregate containing every order for a customer?

**Sample answer** — Unrelated edits would compete on the same boundary and loading costs would grow. Keep only state required for an immediate invariant and coordinate other changes explicitly.

## Reading plan

### 🔴 Mandatory Reading

[Design a DDD-oriented microservice](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice) · 12 min for selected material

Focus on **The domain model layer**. Use the terminology to answer in an interview — Which changes must commit together?

### 🟡 Recommended Reading

[Command Query Responsibility Segregation (CQRS) pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) · 10 min for selected material

Focus on **Separate read models and write models**. Connect the reading to this follow-up in an interview — Why avoid one aggregate containing every order for a customer?

### 🟢 Advanced and Optional Reading

[Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles) · 15 min for selected material

Focus on **Common design principles**. Use the source to evaluate this design concern in an interview — A separate read store may lag after confirmation.

## Quick revision

- A bounded context defines the vocabulary in which a model is valid.
- True then False.
- A separate read store may lag after confirmation.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-01-Lesson-01-SOLID-and-modular-boundaries.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-02-Lesson-01-HTTP-clients-timeouts-and-retries.md)
