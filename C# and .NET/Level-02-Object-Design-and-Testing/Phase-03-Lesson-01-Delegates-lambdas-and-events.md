[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-02-Generics-collections-and-complexity.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-02-LINQ-execution-and-grouping.md)

# 13 · Delegates lambdas and events

**Level 02 / Phase 03 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Generics collections and complexity |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**Why does a callback see a later value?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A delegate is a typed callable. Func returns a value and Action returns void. A lambda can capture a local variable in a closure. An event restricts who may raise a notification while exposing subscription.

## How it works

Create delegate → retain captured variable → modify variable → invoke. A multicast delegate invokes subscribers in order during ordinary synchronous invocation. An unhandled exception interrupts delivery.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
decimal fee = 2m;
Func<decimal,decimal> quote = x => x + fee;
fee = 5m;
Console.WriteLine(quote(10m));
```

**Expected behavior** — 15. Capturing a variable keeps its storage available. A separate snapshot local initialized before the change would yield 12 if left unchanged.

## Production scenario and troubleshooting

A long-lived publisher can retain subscribers through delegates. Keep the handler reference to unsubscribe. In-process events offer no durable delivery after process failure.

## Practical assignment

Implement an OrderPlaced event with two named handlers. Subscribe both, raise once, remove one and raise again. Expect three calls. Test a throwing first handler and document your policy.

## Interview rehearsal and assessment

**Opening question** — Why does a callback see a later value?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can two identical-looking lambdas unsubscribe each other?

**Sample answer** — Do not rely on identity across separate lambda expressions. Store the delegate instance at registration and remove that instance during cleanup.

## Reading plan

### 🔴 Mandatory Reading

[Introduction to delegates and events in C#](https://learn.microsoft.com/en-us/dotnet/csharp/delegates-overview) · 12 min for selected material

Focus on **Language Design Goals for Delegates**. Use the terminology to answer in an interview — Why does a callback see a later value?

### 🟡 Recommended Reading

[Lambda expressions and anonymous functions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) · 10 min for selected material

Focus on **Expression lambdas**. Connect the reading to this follow-up in an interview — Can two identical-looking lambdas unsubscribe each other?

### 🟢 Advanced and Optional Reading

[Introduction to events](https://learn.microsoft.com/en-us/dotnet/csharp/events-overview) · 15 min for selected material

Focus on **Language support for events**. Use the source to evaluate this design concern in an interview — A long-lived publisher can retain subscribers through delegates.

## Quick revision

- A delegate is a typed callable.
- 15.
- A long-lived publisher can retain subscribers through delegates.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-02-Generics-collections-and-complexity.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-02-LINQ-execution-and-grouping.md)
