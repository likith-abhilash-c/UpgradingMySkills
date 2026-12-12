[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-02-Interfaces-inheritance-and-dispatch.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-02-Generics-collections-and-complexity.md)

# 11 · Records immutability and keys

**Level 02 / Phase 02 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Interfaces inheritance and dispatch |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**Will two independently constructed keys match?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A record class supplies value-oriented equality based on its members and runtime type. A positional record class normally exposes init-only properties. A with expression makes a shallow copy with selected changes.

## How it works

Construct two instances → compare members → use matching hashes for equal keys → clone and change one member. Equality of a nested member follows that member’s own semantics.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
var a = new Key("east", 7);
var b = new Key("east", 7);
Console.WriteLine(a == b);
Console.WriteLine(ReferenceEquals(a,b));
Console.WriteLine(a with { Id = 8 });
record Key(string Region, int Id);
```

**Expected behavior** — True, False, then a formatted Key with Id 8. The original still contains 7. Arrays as record members normally compare by reference.

## Production scenario and troubleshooting

Changing fields involved in hashing can make a stored key unreachable by lookup. Prefer immutable scalar identifiers. Generated ToString can expose sensitive values in logs.

## Practical assignment

Compare two records containing separate equal-looking arrays, then mutate an array after a with copy. Show both copies observe the mutation and propose a defensive copy.

## Interview rehearsal and assessment

**Opening question** — Will two independently constructed keys match?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Are two equal hashes proof of equality?

**Sample answer** — No. A hash narrows candidates. The comparer resolves collisions. Equal keys must hash consistently and remain stable while stored.

## Reading plan

### 🔴 Mandatory Reading

[C# record types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records) · 12 min for selected material

Focus on **Positional records and deconstruction**. Use the terminology to answer in an interview — Will two independently constructed keys match?

### 🟡 Recommended Reading

[Dictionary&lt;TKey,TValue&gt; Class](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-11.0) · 10 min for selected material

Focus on **Remarks**. Connect the reading to this follow-up in an interview — Are two equal hashes proof of equality?

### 🟢 Advanced and Optional Reading

[Built-in reference types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types) · 15 min for selected material

Focus on **The object type**. Use the source to evaluate this design concern in an interview — Changing fields involved in hashing can make a stored key unreachable by lookup.

## Quick revision

- A record class supplies value-oriented equality based on its members and runtime type.
- True, False, then a formatted Key with Id 8.
- Changing fields involved in hashing can make a stored key unreachable by lookup.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-02-Interfaces-inheritance-and-dispatch.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-02-Generics-collections-and-complexity.md)
