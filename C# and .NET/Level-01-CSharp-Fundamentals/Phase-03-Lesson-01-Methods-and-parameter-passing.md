[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-02-Decisions-loops-and-arrays.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-02-Nullability-and-failure-contracts.md)

# 05 · Methods and parameter passing

**Level 01 / Phase 03 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Decisions loops and arrays |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**Can a method change the caller’s variable?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A signature specifies a name and parameter contract. By default arguments are passed by value, including references. ref aliases an initialized caller variable. out requires the method to assign a value on every normal return. A return value makes data flow visible.

## How it works

Evaluate argument → initialize parameter → execute body → return control. A local function can capture outer variables unless declared static.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
static int AddFee(int amount) => amount + 5;
static void Reset(ref int x) => x = 0;
int n = 20;
Console.WriteLine(AddFee(n));
Console.WriteLine(n);
Reset(ref n);
Console.WriteLine(n);
```

**Expected behavior** — 25, 20, 0. AddFee computes a new value. Reset writes into the original storage location.

## Production scenario and troubleshooting

A pricing helper that updates global state is hard to replay. Keep arithmetic pure and put external writes in the caller. Overloads differing only by return type cannot be selected by argument list.

## Practical assignment

Write TryQuantity(string text, out int q) using int.TryParse and a positive check. Verify 3 succeeds, zero and abc fail. Never use q as accepted data after false.

## Interview rehearsal and assessment

**Opening question** — Can a method change the caller’s variable?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can a method mutate a List without ref?

**Sample answer** — Yes. The copied reference points at the same list. Calling Add changes that object. Assigning a new list to the parameter leaves the caller’s variable unchanged.

## Reading plan

### 🔴 Mandatory Reading

[Methods (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods) · 12 min for selected material

Focus on **Method parameters vs. arguments**. Use the terminology to answer in an interview — Can a method change the caller’s variable?

### 🟡 Recommended Reading

[Method parameters and modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters) · 10 min for selected material

Focus on **ref parameter modifier**. Connect the reading to this follow-up in an interview — Can a method mutate a List without ref?

### 🟢 Advanced and Optional Reading

[Iteration statements -for,foreach,do, andwhile](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements) · 15 min for selected material

Focus on **The foreach statement**. Use the source to evaluate this design concern in an interview — A pricing helper that updates global state is hard to replay.

## Quick revision

- A signature specifies a name and parameter contract.
- 25, 20, 0.
- A pricing helper that updates global state is hard to replay.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-02-Lesson-02-Decisions-loops-and-arrays.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-02-Nullability-and-failure-contracts.md)
