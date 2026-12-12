[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-02-LINQ-execution-and-grouping.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md)

# 15 · Unit tests and test doubles

**Level 02 / Phase 04 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | LINQ execution and grouping |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**What makes a regression test trustworthy?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A unit test exercises observable behavior with controlled inputs. A stub supplies a result, a fake implements simplified behavior and a mock can verify an interaction. Use an interaction assertion only if that interaction is part of the contract.

## How it works

Arrange an isolated case → act once → assert the outcome → deliberately break the rule to confirm the test detects it. A theory repeats one invariant for several rows.


## Prediction and implementation

Create a test project with dotnet new xunit. Replace the sample test file and run dotnet test. Predict the outcome before reading the explanation.

```csharp
using Xunit;
public class QuantityTests
{
    [Theory]
    [InlineData(0,false)]
    [InlineData(1,true)]
    [InlineData(101,false)]
    public void AcceptsBoundedQuantity(int n, bool expected)
        => Assert.Equal(expected, n is >= 1 and <= 100);
}
```

**Expected behavior** — In a dotnet new xunit project, dotnet test runs three theory cases. Extract the predicate into production code and call it from the test to ensure the real implementation is exercised.

## Production scenario and troubleshooting

A test duplicating the production formula can share its bug. Use explicit examples from requirements. Inject time or a clock for expiry tests and avoid order-dependent static fixtures.

## Practical assignment

Add 100 and negative one. Mutate <= to < in production and show exactly the upper-bound case fails. Restore it and include the passing test summary.

## Interview rehearsal and assessment

**Opening question** — What makes a regression test trustworthy?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What if a test passes alone but fails in a suite?

**Sample answer** — Look for shared static state, clock assumptions and reused databases. Give each case unique data and repeat under different scheduling before disabling parallelism.

## Reading plan

### 🔴 Mandatory Reading

[Unit testing C# in .NET using dotnet test and xUnit](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-csharp-with-xunit) · 12 min for selected material

Focus on **Create a test**. Use the terminology to answer in an interview — What makes a regression test trustworthy?

### 🟡 Recommended Reading

[Unit testing best practices for .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices) · 10 min for selected material

Focus on **Avoid coding logic in unit tests**. Connect the reading to this follow-up in an interview — What if a test passes alone but fails in a suite?

### 🟢 Advanced and Optional Reading

[Interfaces - define behavior for multiple types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces) · 15 min for selected material

Focus on **Explicit implementation**. Use the source to evaluate this design concern in an interview — A test duplicating the production formula can share its bug.

## Quick revision

- A unit test exercises observable behavior with controlled inputs.
- In a dotnet new xunit project, dotnet test runs three theory cases.
- A test duplicating the production formula can share its bug.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-02-LINQ-execution-and-grouping.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md)
