[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-01-Methods-and-parameter-passing.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-01-Files-disposal-and-JSON.md)

# 06 · Nullability and failure contracts

**Level 01 / Phase 03 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Methods and parameter passing |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**Does a non-nullable declaration prevent runtime nulls?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Nullable reference annotations guide compiler flow analysis. A missing answer, an invalid request and a failed dependency have different meanings. A nullable value type such as int? represents absence using Nullable<T>.

## How it works

Check for null → narrow the variable’s possible states → access safely. The conditional access operator short-circuits and coalescing supplies a fallback. The null-forgiving operator suppresses a warning without inserting a check.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
string? name = null;
Console.WriteLine(name?.Trim().Length ?? -1);
name = "  ";
Console.WriteLine(name?.Trim().Length ?? -1);
```

**Expected behavior** — −1 then 0. Missing and blank remain distinguishable. An empty string does not trigger the fallback.

## Production scenario and troubleshooting

A deserializer or older library may violate annotations. Validate external input before constructing domain objects. Use exceptions for exceptional failures and preserve the original stack with throw; inside a catch.

## Practical assignment

Write a label formatter that rejects null or whitespace but trims a valid name. Compare a guard with name!.Length on null and locate the failure in the stack trace.

## Interview rehearsal and assessment

**Opening question** — Does a non-nullable declaration prevent runtime nulls?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — When should I wrap an exception?

**Sample answer** — Add context at a meaningful boundary and retain the original as InnerException. If no useful context or recovery is possible, let it propagate. Translate it once at the application boundary.

## Reading plan

### 🔴 Mandatory Reading

[Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/null-safety/nullable-reference-types) · 12 min for selected material

Focus on **Nullable context**. Use the terminology to answer in an interview — Does a non-nullable declaration prevent runtime nulls?

### 🟡 Recommended Reading

[Best practices for exceptions](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions) · 10 min for selected material

Focus on **Handle common conditions to avoid exceptions**. Connect the reading to this follow-up in an interview — When should I wrap an exception?

### 🟢 Advanced and Optional Reading

[Built-in reference types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types) · 15 min for selected material

Focus on **The object type**. Use the source to evaluate this design concern in an interview — A deserializer or older library may violate annotations.

## Quick revision

- Nullable reference annotations guide compiler flow analysis.
- −1 then 0.
- A deserializer or older library may violate annotations.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-01-Methods-and-parameter-passing.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-01-Files-disposal-and-JSON.md)
