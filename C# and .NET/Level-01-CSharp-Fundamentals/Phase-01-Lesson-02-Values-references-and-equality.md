[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-01-Lesson-01-From-source-to-a-running-program.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-01-Money-conversions-and-strings.md)

# 02 · Values references and equality

**Level 01 / Phase 01 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | From source to a running program |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**What exactly is copied by assignment?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A variable holds a value. For a class that value is a reference to an object. A struct assignment copies its fields, including any references. Storage location alone cannot distinguish the two categories.

## How it works

Create one array → copy its reference → overwrite one shared element → reassign the second variable. Reassignment redirects one variable while mutation is visible through both.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
int[] a = [4];
var b = a;
b[0]++;
b = [9];
Console.WriteLine($"{a[0]} {b[0]}");
```

**Expected behavior** — 5 9. An array is a reference type even when every element is an integer. var infers a fixed type at compile time.

## Production scenario and troubleshooting

Copying an order with a shared list can change the original invoice. A shallow clone duplicates the outer container only. Boxing a value into object makes a boxed copy and may allocate.

## Practical assignment

Repeat with two int variables and then with b = (int[])a.Clone() before incrementing. Predict 4 for the original in both variants and explain the nested-array exception.

## Interview rehearsal and assessment

**Opening question** — What exactly is copied by assignment?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Are strings reference types even though edits look isolated?

**Sample answer** — Yes. Concatenation produces a new value and assigns a new reference. A mutable buffer such as StringBuilder can amortize repeated construction. Measure allocation before replacing a simple interpolation.

## Reading plan

### 🔴 Mandatory Reading

[Value types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types) · 12 min for selected material

Focus on **Built-in value types**. Use the terminology to answer in an interview — What exactly is copied by assignment?

### 🟡 Recommended Reading

[Built-in reference types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types) · 10 min for selected material

Focus on **The object type**. Connect the reading to this follow-up in an interview — Are strings reference types even though edits look isolated?

### 🟢 Advanced and Optional Reading

[Method parameters and modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters) · 15 min for selected material

Focus on **Safe context of references and values**. Use the source to evaluate this design concern in an interview — Copying an order with a shared list can change the original invoice.

## Quick revision

- A variable holds a value.
- 5 9.
- Copying an order with a shared list can change the original invoice.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-01-Lesson-01-From-source-to-a-running-program.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-01-Money-conversions-and-strings.md)
