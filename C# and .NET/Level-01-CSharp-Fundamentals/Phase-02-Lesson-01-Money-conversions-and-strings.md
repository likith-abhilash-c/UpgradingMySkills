[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-01-Lesson-02-Values-references-and-equality.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-02-Decisions-loops-and-arrays.md)

# 03 · Money conversions and strings

**Level 01 / Phase 02 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Values references and equality |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**Why can a discount vanish before multiplication?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

An operator chooses arithmetic from its operand types. Integer division truncates toward zero. decimal represents common base-ten fractions directly, while double trades decimal fidelity for range and speed. Strings are immutable sequences of UTF-16 code units.

## How it works

Evaluate division → promote for multiplication → round at the business boundary. The m suffix changes the literal type before division. Formatting a number changes its display only.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
decimal price = 99m;
Console.WriteLine(price * (15 / 100));
Console.WriteLine(price * (15m / 100));
```

**Expected behavior** — Zero then 14.85 in a culture using a decimal point. Casting the first quotient after division still gives zero.

## Production scenario and troubleshooting

Invoice totals drift when each service rounds at a different stage. Agree on currency, precision and midpoint rule. Compare machine identifiers with an explicit ordinal comparison rather than linguistic sorting.

## Practical assignment

Calculate the net price 84.15. Demonstrate how ToEven and AwayFromZero differ for 2.345m at two places. Parse a machine price with invariant culture and reject malformed input.

## Interview rehearsal and assessment

**Opening question** — Why can a discount vanish before multiplication?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Would decimal make currency conversion exact?

**Sample answer** — A repeating ratio still needs rounding. Define the exchange-rate timestamp, accounting precision and residual allocation rule. Store currency with each amount and avoid adding different currencies.

## Reading plan

### 🔴 Mandatory Reading

[Floating-point numeric types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types) · 12 min for selected material

Focus on **Conversions**. Use the terminology to answer in an interview — Why can a discount vanish before multiplication?

### 🟡 Recommended Reading

[Best practices for comparing strings in .NET](https://learn.microsoft.com/en-us/dotnet/standard/base-types/best-practices-strings) · 10 min for selected material

Focus on **String operations that use the invariant culture**. Connect the reading to this follow-up in an interview — Would decimal make currency conversion exact?

### 🟢 Advanced and Optional Reading

[Value types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types) · 15 min for selected material

Focus on **Built-in value types**. Use the source to evaluate this design concern in an interview — Invoice totals drift when each service rounds at a different stage.

## Quick revision

- An operator chooses arithmetic from its operand types.
- Zero then 14.85 in a culture using a decimal point.
- Invoice totals drift when each service rounds at a different stage.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-01-Lesson-02-Values-references-and-equality.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-02-Decisions-loops-and-arrays.md)
