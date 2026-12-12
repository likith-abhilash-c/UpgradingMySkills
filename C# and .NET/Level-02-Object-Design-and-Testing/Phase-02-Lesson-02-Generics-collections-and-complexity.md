[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-01-Records-immutability-and-keys.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-01-Delegates-lambdas-and-events.md)

# 12 · Generics collections and complexity

**Level 02 / Phase 02 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Records immutability and keys |
| Time including practice | 3 hours |
| Difficulty | Developing |
| Interview importance | High |

## Learning objective

**How do you find the first duplicate in one pass?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A generic type parameter lets one algorithm operate on many types while retaining compile-time checks. List<T> supports indexed access, Queue<T> preserves arrival order, Stack<T> reverses it and HashSet<T> tests membership.

## How it works

Visit each item → compute its hash → compare candidates with the equality comparer → stop when Add returns false. Expected time is linear across n inputs with up to n stored keys. Collisions can degrade lookup.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
static bool Repeated<T>(IEnumerable<T> items)
{
    var seen = new HashSet<T>();
    foreach (var x in items) if (!seen.Add(x)) return true;
    return false;
}
Console.WriteLine(Repeated(new[] {3,7,3}));
```

**Expected behavior** — True on the third element. A nested scan can take quadratic time but needs little additional storage.

## Production scenario and troubleshooting

Case-sensitive defaults can miss duplicate external codes. Supply a comparer consistent with the business key. Use a Dictionary when a key must carry a count or position.

## Practical assignment

Return the earliest repeated SKU and its second index. Test empty, unique and mixed-case data. Extend to a frequency table with TryGetValue. Explain the memory bound for an unbounded stream.

## Interview rehearsal and assessment

**Opening question** — How do you find the first duplicate in one pass?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can I sort instead of building a set?

**Sample answer** — Sorting places duplicates together and allows an adjacent scan. It usually costs O(n log n), may change order and requires an original-index strategy if the earliest repeat matters. Generic constraints such as where T : notnull document admissible keys.

## Reading plan

### 🔴 Mandatory Reading

[Selecting a Collection Class](https://learn.microsoft.com/en-us/dotnet/standard/collections/selecting-a-collection-class) · 12 min for selected material

Focus on **Collection selection criteria in the introduction**. Use the terminology to answer in an interview — How do you find the first duplicate in one pass?

### 🟡 Recommended Reading

[Generic types and methods](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics) · 10 min for selected material

Focus on **Generic collections**. Connect the reading to this follow-up in an interview — Can I sort instead of building a set?

### 🟢 Advanced and Optional Reading

[Dictionary&lt;TKey,TValue&gt; Class](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-11.0) · 15 min for selected material

Focus on **Remarks**. Use the source to evaluate this design concern in an interview — Case-sensitive defaults can miss duplicate external codes.

## Quick revision

- A generic type parameter lets one algorithm operate on many types while retaining compile-time checks.
- True on the third element.
- Case-sensitive defaults can miss duplicate external codes.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-02-Lesson-01-Records-immutability-and-keys.md) · [Next Lesson →](../Level-02-Object-Design-and-Testing/Phase-03-Lesson-01-Delegates-lambdas-and-events.md)
