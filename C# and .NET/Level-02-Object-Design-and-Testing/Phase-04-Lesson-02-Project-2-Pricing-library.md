[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-01-Unit-tests-and-test-doubles.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md)

# 16 · Project 2 Pricing library

**Level 02 / Phase 04 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Unit tests and test doubles |
| Time including practice | 8 hours |
| Difficulty | Developing |
| Interview importance | Portfolio and design round |

## Learning objective

**How would you introduce multiple discount policies safely?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A checkout library must price a basket for regular and member customers. Keep policy selection outside arithmetic. A small interface supports a strategy per policy while a single calculator owns rounding.

## How it works

Validated lines → subtotal → policy → validate discount range → round net total once. Keep the unit price supplied by a trusted catalogue and reject negative quantities before calculation.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
Console.WriteLine(Net(25m, new Member()));
static decimal Net(decimal gross, IDiscount rule)
{
    var d = rule.Amount(gross);
    if (d < 0 || d > gross) throw new ArgumentOutOfRangeException();
    return decimal.Round(gross-d, 2, MidpointRounding.ToEven);
}
interface IDiscount { decimal Amount(decimal gross); }
sealed class Member : IDiscount
{
    public decimal Amount(decimal gross) => gross * .10m;
}
```

**Expected behavior** — The member pays 22.50. A policy returning more than the basket total fails before any payment request.

## Production scenario and troubleshooting

A long conditional may be simpler for two permanently fixed rules. Separate strategies help when policies change independently. Keep transport and database dependencies out of this library.

## Practical assignment

Deliver a class library, CLI adapter and xUnit suite. Require regular 25, member 22.50, a zero basket and rejection of an excessive discount. Add a third policy without modifying Net. Include a policy comparison table.

## Interview rehearsal and assessment

**Opening question** — How would you introduce multiple discount policies safely?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How should two discounts combine?

**Sample answer** — Specify order and basis first. On 100, subtracting 10 then 20 percent yields 72. Reversing the order yields 70. Encode the agreed ordering in an acceptance test.

## Reading plan

### 🔴 Mandatory Reading

[Interfaces - define behavior for multiple types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces) · 12 min for selected material

Focus on **Declare an interface**. Use the terminology to answer in an interview — How would you introduce multiple discount policies safely?

### 🟡 Recommended Reading

[Unit testing best practices for .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices) · 10 min for selected material

Focus on **Avoid multiple Act tasks**. Connect the reading to this follow-up in an interview — How should two discounts combine?

### 🟢 Advanced and Optional Reading

[Unit testing C# in .NET using dotnet test and xUnit](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-csharp-with-xunit) · 15 min for selected material

Focus on **Create the solution**. Use the source to evaluate this design concern in an interview — A long conditional may be simpler for two permanently fixed rules.

## Quick revision

- A checkout library must price a basket for regular and member customers.
- The member pays 22.50.
- A long conditional may be simpler for two permanently fixed rules.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-01-Unit-tests-and-test-doubles.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md)
