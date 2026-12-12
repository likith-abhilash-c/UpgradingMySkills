[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-01-Money-conversions-and-strings.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-01-Methods-and-parameter-passing.md)

# 04 · Decisions loops and arrays

**Level 01 / Phase 02 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Money conversions and strings |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**How do you avoid charging invalid quantities?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

An array has fixed length and zero-based indices. A guard clause handles exceptional inputs early. A switch expression maps patterns to values in source order. A loop carries state between elements.

## How it works

Start total at zero → inspect each quantity → skip invalid entries → add a line amount. After each iteration the total must equal the accepted prefix sum.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
int[] quantities = [2, 0, -1, 3];
int total = 0;
foreach (int q in quantities)
{
    if (q <= 0) continue;
    total += q * 10;
}
Console.WriteLine(total);
```

**Expected behavior** — 50. Replacing continue with break stops at zero and yields 20. One pass costs linear time and constant auxiliary space.

## Production scenario and troubleshooting

Silently skipping a corrupt financial line may hide an undercharge. Choose explicit rejection for checkout and collect rejected row numbers for import reports. A for loop must use i < Length.

## Practical assignment

Implement a switch with arms for negative, zero and positive quantities. Report two accepted and two rejected rows. Test an empty array and use checked arithmetic for overflow.

## Interview rehearsal and assessment

**Opening question** — How do you avoid charging invalid quantities?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What happens if a collection changes inside foreach?

**Sample answer** — A List enumerator generally detects structural changes and throws on advancement. Iterate a snapshot or collect removals separately. An indexed array loop has a different contract.

## Reading plan

### 🔴 Mandatory Reading

[Selection statements -if,if-else, andswitch](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements) · 12 min for selected material

Focus on **The switch statement**. Use the terminology to answer in an interview — How do you avoid charging invalid quantities?

### 🟡 Recommended Reading

[Iteration statements -for,foreach,do, andwhile](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements) · 10 min for selected material

Focus on **The foreach statement**. Connect the reading to this follow-up in an interview — What happens if a collection changes inside foreach?

### 🟢 Advanced and Optional Reading

[A tour of the C# language](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/overview) · 15 min for selected material

Focus on **Familiar C# features**. Use the source to evaluate this design concern in an interview — Silently skipping a corrupt financial line may hide an undercharge.

## Quick revision

- An array has fixed length and zero-based indices.
- 50.
- Silently skipping a corrupt financial line may hide an undercharge.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-01-Money-conversions-and-strings.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-01-Methods-and-parameter-passing.md)
