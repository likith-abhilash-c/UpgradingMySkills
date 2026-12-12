[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-02-Interfaces-inheritance-and-dispatch.md)

# 09 · Encapsulation and invariants

**Level 02 / Phase 01 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Project 1 Order quote CLI |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**Where should a stock rule live?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A class groups state with behavior. An invariant is a condition that must hold after construction and every public operation. A private setter limits callers while a constructor establishes the initial state.

## How it works

Create a valid instance → check the requested transition → change state only on success → return a decision. A read-only public view still allows controlled changes inside the class.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
var bin = new Bin();
Console.WriteLine(bin.Take(3));
Console.WriteLine(bin.Left);
sealed class Bin
{
    public int Left { get; private set; } = 2;
    public bool Take(int n)
    {
        if (n <= 0 || n > Left) return false;
        Left -= n; return true;
    }
}
```

**Expected behavior** — False then 2. A rejected transition preserves the original state. Each new instance owns a separate balance.

## Production scenario and troubleshooting

A public setter lets a mapper bypass the rule. This guard protects sequential calls on one object. Concurrent writers in separate processes still need database protection.

## Practical assignment

Add a constructor that rejects negative initial balances and implement Restock with checked addition. Prove a failed withdrawal leaves the balance unchanged.

## Interview rehearsal and assessment

**Opening question** — Where should a stock rule live?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Does a private setter make the object immutable?

**Sample answer** — Its own methods can still change it. Exposing a mutable child list can also bypass validation. Return an immutable snapshot when callers must never observe later changes.

## Reading plan

### 🔴 Mandatory Reading

[Overview of object oriented techniques in C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/) · 12 min for selected material

Focus on **Encapsulation**. Use the terminology to answer in an interview — Where should a stock rule live?

### 🟡 Recommended Reading

[Methods (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods) · 10 min for selected material

Focus on **Return values**. Connect the reading to this follow-up in an interview — Does a private setter make the object immutable?

### 🟢 Advanced and Optional Reading

[Inheritance - derive types to create more specialized behavior](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance) · 15 min for selected material

Focus on **Derived class hiding of base class members**. Use the source to evaluate this design concern in an interview — A public setter lets a mapper bypass the rule.

## Quick revision

- A class groups state with behavior.
- False then 2.
- A public setter lets a mapper bypass the rule.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-02-Interfaces-inheritance-and-dispatch.md)
