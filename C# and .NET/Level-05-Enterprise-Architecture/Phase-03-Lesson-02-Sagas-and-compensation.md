[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-03-Lesson-01-Durable-messages-outbox-and-deduplication.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-04-Lesson-01-Observability-and-incident-diagnosis.md)

# 38 · Sagas and compensation

**Level 05 / Phase 03 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Durable messages outbox and deduplication |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**Can cancellation undo a distributed checkout?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A saga coordinates local transactions across independently owned stores. Compensation is a new business action that offsets an earlier effect. Orchestration uses an explicit coordinator. Choreography uses event reactions across participants.

## How it works

Reserve stock → authorize payment → request shipment. On definitive payment rejection release the reservation. On an unknown outcome query the payment provider with the original operation ID before deciding.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
static string Next(string state, string result) => (state, result) switch
{
    ("Reserved","Declined") => "Release",
    ("Reserved","TimedOut") => "Reconcile",
    ("Reserved","Authorized") => "Ship",
    _ => "Review"
};
Console.WriteLine(Next("Reserved","TimedOut"));
```

**Expected behavior** — Reconcile. A timeout describes what the caller observed. The remote system may have accepted, rejected or never received the operation.

## Production scenario and troubleshooting

A shipment may already be irreversible. Persist progress, make compensation repeatable and route exhausted retries to human review. Track stuck states with age thresholds rather than assuming eventual success.

## Practical assignment

Draw happy, declined, delayed and duplicate responses. Deliver the same release command twice and assert stock returns once. Describe how to recover if compensation itself fails.

## Interview rehearsal and assessment

**Opening question** — Can cancellation undo a distributed checkout?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How do you handle a late payment success after cancellation?

**Sample answer** — Retain correlation IDs and state history. Start a compensating void or refund according to provider state. If settlement is uncertain, route to reconciliation and preserve an audit event.

## Reading plan

### 🔴 Mandatory Reading

[Saga distributed transactions pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) · 12 min for selected material

Focus on **Potential data anomalies in sagas**. Use the terminology to answer in an interview — Can cancellation undo a distributed checkout?

### 🟡 Recommended Reading

[Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction) · 10 min for selected material

Focus on **Context and problem**. Connect the reading to this follow-up in an interview — How do you handle a late payment success after cancellation?

### 🟢 Advanced and Optional Reading

[Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · 15 min for selected material

Focus on **Context and problem**. Use the source to evaluate this design concern in an interview — A shipment may already be irreversible.

## Quick revision

- A saga coordinates local transactions across independently owned stores.
- Reconcile.
- A shipment may already be irreversible.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-03-Lesson-01-Durable-messages-outbox-and-deduplication.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-04-Lesson-01-Observability-and-incident-diagnosis.md)
