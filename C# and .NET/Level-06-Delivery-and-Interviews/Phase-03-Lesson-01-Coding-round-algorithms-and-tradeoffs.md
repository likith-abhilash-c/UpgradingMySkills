[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-02-Capacity-planning-and-reliability-objectives.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-02-Production-incident-interview.md)

# 45 · Coding round algorithms and tradeoffs

**Level 06 / Phase 03 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Capacity planning and reliability objectives |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**How would you find two order amounts that sum to a target?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A complement lookup exchanges memory for speed. At position i the dictionary contains only earlier values and their first positions. This invariant prevents using the same element twice. Sorting with two pointers is an alternative when original positions can be tracked.

## How it works

Read amount → calculate target minus amount in a wider type → search previous amounts → return a pair or store the current index. Expected linear time and linear extra space follow from expected constant-time hash operations.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
static (int,int)? Find(int[] xs, int target)
{
    var seen = new Dictionary<long,int>();
    for (int i=0; i<xs.Length; i++)
    {
        if (seen.TryGetValue((long)target-xs[i], out int j)) return (j,i);
        seen.TryAdd(xs[i],i);
    }
    return null;
}
Console.WriteLine(Find([3,3],6));
```

**Expected behavior** — (0, 1). A single 3 returns null. Converting before subtraction avoids signed 32-bit overflow. The first solution by ending position wins.

## Production scenario and troubleshooting

Clarify whether duplicate pairs, negative numbers and stable indices matter. A streaming solution with unlimited history has unbounded memory. A sliding window changes which answers are valid.

## Practical assignment

Solve without notes in 20 minutes. Test empty, duplicate, negative and extreme values against a nested-loop oracle. Then implement binary search on sorted IDs and breadth-first traversal of dependency links with a visited set.

## Interview rehearsal and assessment

**Opening question** — How would you find two order amounts that sum to a target?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How would you test a solution when outputs are nonunique?

**Sample answer** — Check distinct valid indices and the sum, then compare existence with a simple oracle. Require exact indices only when the problem defines a tie-breaking rule.

## Reading plan

### 🔴 Mandatory Reading

[Dictionary&lt;TKey,TValue&gt; Class](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-11.0) · 12 min for selected material

Focus on **Remarks**. Use the terminology to answer in an interview — How would you find two order amounts that sum to a target?

### 🟡 Recommended Reading

[Selecting a Collection Class](https://learn.microsoft.com/en-us/dotnet/standard/collections/selecting-a-collection-class) · 10 min for selected material

Focus on **Collection selection criteria in the introduction**. Connect the reading to this follow-up in an interview — How would you test a solution when outputs are nonunique?

### 🟢 Advanced and Optional Reading

[Generic types and methods](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics) · 15 min for selected material

Focus on **Dictionary initialization**. Use the source to evaluate this design concern in an interview — Clarify whether duplicate pairs, negative numbers and stable indices matter.

## Quick revision

- A complement lookup exchanges memory for speed.
- (0, 1).
- Clarify whether duplicate pairs, negative numbers and stable indices matter.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-02-Capacity-planning-and-reliability-objectives.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-02-Production-incident-interview.md)
