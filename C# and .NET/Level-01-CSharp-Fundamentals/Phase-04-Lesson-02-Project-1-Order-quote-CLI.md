[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-01-Files-disposal-and-JSON.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-01-Encapsulation-and-invariants.md)

# 08 · Project 1 Order quote CLI

**Level 01 / Phase 04 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Files disposal and JSON |
| Time including practice | 5 hours |
| Difficulty | Beginner |
| Interview importance | Portfolio and design round |

## Learning objective

**How would you keep quoting reproducible?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A command-line quote tool accepts quantities and a fixed unit price. Separate text parsing, validation, calculation and display so that terminal behavior never changes pricing. Reject the whole request if any item is invalid.

## How it works

Arguments → TryParse each token → check bounds → accumulate decimal total → format once → exit with a process status. Delay output until every token passes.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
if (args.Length == 0) return 2;
decimal total = 0;
foreach (var s in args)
{
    if (!int.TryParse(s, out int q) || q is < 1 or > 100) return 2;
    total += q * 12.50m;
}
Console.WriteLine(FormattableString.Invariant($"{total:F2}"));
return 0;
```

**Expected behavior** — dotnet run -- 2 3 prints 62.50. For 2 bad the process exits with 2 without printing a partial amount. Inspect $LASTEXITCODE in PowerShell.

## Production scenario and troubleshooting

A batch importer can mistake a human-readable error for an amount. Send diagnostics to Console.Error, reserve stdout for data and document the exit contract. Never store payment credentials.

## Practical assignment

Deliver a console project with a README, sample inputs and a JSON receipt in a new test directory. Prove 1 and 100 pass, 0 and 101 fail, bad input leaves no receipt and the same valid input produces identical totals.

## Interview rehearsal and assessment

**Opening question** — How would you keep quoting reproducible?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What if the next client expects comma decimals?

**Sample answer** — Keep the machine contract invariant and provide a separate localized presentation. Changing the existing output silently breaks scripts. Version the format if a new contract is needed.

## Reading plan

### 🔴 Mandatory Reading

[dotnet command](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet) · 12 min for selected material

Focus on **Description**. Use the terminology to answer in an interview — How would you keep quoting reproducible?

### 🟡 Recommended Reading

[How to write .NET objects as JSON (serialize)](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/how-to) · 10 min for selected material

Focus on **Serialization behavior**. Connect the reading to this follow-up in an interview — What if the next client expects comma decimals?

### 🟢 Advanced and Optional Reading

[Best practices for exceptions](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions) · 15 min for selected material

Focus on **Handle common conditions to avoid exceptions**. Use the source to evaluate this design concern in an interview — A batch importer can mistake a human-readable error for an amount.

## Quick revision

- A command-line quote tool accepts quantities and a fixed unit price.
- dotnet run -- 2 3 prints 62.50.
- A batch importer can mistake a human-readable error for an amount.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-01-Files-disposal-and-JSON.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-01-Lesson-01-Encapsulation-and-invariants.md)
