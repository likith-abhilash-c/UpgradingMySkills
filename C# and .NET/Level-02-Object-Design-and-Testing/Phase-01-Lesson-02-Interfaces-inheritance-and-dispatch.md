[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-01-Encapsulation-and-invariants.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-01-Records-immutability-and-keys.md)

# 10 · Interfaces inheritance and dispatch

**Level 02 / Phase 01 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Encapsulation and invariants |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**How does a caller choose a shipping algorithm?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

An interface names a capability. An abstract base can share implementation and state. Composition supplies a collaborator to an object. Substitution requires implementations to preserve the caller’s behavioral expectations.

## How it works

Compile against a contract → provide a concrete instance → invoke the implementation selected for that instance. An override participates in virtual dispatch. A hidden member selected through a base variable can behave differently.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
IRate rate = new Flat();
Console.WriteLine(rate.Cost(3));
interface IRate { decimal Cost(int units); }
sealed class Flat : IRate
{
    public decimal Cost(int units) => 5m;
}
```

**Expected behavior** — 5. The variable exposes only the interface surface. The concrete object supplies the method body.

## Production scenario and troubleshooting

A carrier subclass that throws for every valid domestic order violates a shared domestic contract. Split capabilities or select a policy before calling. Strategy objects isolate variation but add indirection.

## Practical assignment

Implement PerItem charging 2 per unit. Run both implementations against the same positive-input contract and explain why a caller should never need a type check.

## Interview rehearsal and assessment

**Opening question** — How does a caller choose a shipping algorithm?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Why use a sealed implementation?

**Sample answer** — It closes an inheritance extension point and protects assumptions about behavior. Clients can still substitute a different implementation of the interface. Prefer this when inheritance semantics are undefined.

## Reading plan

### 🔴 Mandatory Reading

[Interfaces - define behavior for multiple types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces) · 12 min for selected material

Focus on **Interface inheritance**. Use the terminology to answer in an interview — How does a caller choose a shipping algorithm?

### 🟡 Recommended Reading

[Polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · 10 min for selected material

Focus on **Access base class virtual members from derived classes**. Connect the reading to this follow-up in an interview — Why use a sealed implementation?

### 🟢 Advanced and Optional Reading

[Inheritance - derive types to create more specialized behavior](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance) · 15 min for selected material

Focus on **Interfaces**. Use the source to evaluate this design concern in an interview — A carrier subclass that throws for every valid domestic order violates a shared domestic contract.

## Quick revision

- An interface names a capability.
- 5.
- A carrier subclass that throws for every valid domestic order violates a shared domestic contract.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-01-Encapsulation-and-invariants.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-01-Records-immutability-and-keys.md)
