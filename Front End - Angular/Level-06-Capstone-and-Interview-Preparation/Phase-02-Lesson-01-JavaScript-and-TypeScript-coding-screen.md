# 06.02.01 · JavaScript and TypeScript coding screen

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Release-rehearsal-and-portfolio-review.md) · [Next Lesson](Phase-02-Lesson-02-Angular-and-Node-debugging-interview.md)

**⬜ Not Started** · Advanced synthesis · 4 h including practice · High interview priority

**Prerequisite** — [Release rehearsal and portfolio review](Phase-01-Lesson-04-Release-rehearsal-and-portfolio-review.md)

## The problem

Given overlapping ticket intervals, return the total time during which at least one ticket was active.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

Clarify half-open intervals [start,end), units, invalid values and empty input.

Sort a copy by start, maintain the farthest covered endpoint and add only the uncovered suffix. The invariant is that total equals the union length of the processed prefix. A later interval cannot open an earlier gap after sorting.

## Worked example

Use a strict TypeScript scratch file. The example models the relevant contract independently of a full application.

```ts
function coverage(input:readonly [number,number][]) {
 let end=-Infinity, total=0;
 for(const [a,b] of [...input].sort((x,y)=>x[0]-y[0])) {
  if(!Number.isFinite(a)||!Number.isFinite(b)||b<a) throw Error('interval');
  total+=Math.max(0,b-Math.max(a,end));
  end=Math.max(end,b);
 }
 return total;
}
console.log(coverage([[1,4],[2,3],[6,8]]));
```

### Predict, then check

The answer is 5. The nested interval adds zero. Sorting dominates at typical O(n log n) time and the copy takes O(n) space. Presorted input admits a linear scan. JavaScript does not mandate a specific sorting algorithm.

## Troubleshooting drill

Default sort compares strings. Test starts 2 and 10. Summing raw durations double-counts overlaps. Replacing end with b loses coverage for nested intervals. Verify with randomized small integer cases against a Set of covered units.

## Practical assignment · DeskOps capstone

Take 35 minutes. Solve without looking, prove the invariant, test empty, touching, nested and unsorted data. Follow with a stack-based balanced-brackets problem and breadth-first traversal of nested ticket dependencies using a visited set.

## Interview rehearsal

**How do you handle a streaming variant?**

**30 seconds** — If starts are ordered I retain total and farthest end. Arbitrary arrival can fill old gaps, so I need buffered sorting or an ordered structure of disjoint ranges. I ask about lateness bounds before choosing.

**Two-minute answer outline** — Once intervals are sorted by start, previously covered gaps to the left cannot be filled by a later start. I add only the portion beyond the greater of the current start and the previous maximum end.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would prove the invariant with nested and disjoint examples, test against a simple discrete oracle and explain memory costs. If the input is an ordered stream, I can discard individual intervals after updating the two accumulators.

**Interviewer follow-up** — How would the algorithm change if you also had to return merged intervals?

## Reading path

- **🔴 Mandatory reading** · [Array.prototype.sort() - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) · 15 min
  - Focus on comparator behavior. For interviews, be ready to sort numeric intervals.

- **🟡 Recommended reading** · [Map - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) · 12 min
  - Focus on key equality and order. For interviews, be ready to predict replacement.

- **🟢 Advanced and optional reading** · [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html) · 20 min
  - Focus on constraints. For interviews, be ready to preserve relationships between types.

## Quick revision and self-check

> Clarify half-open intervals [start,end), units, invalid values and empty input. If starts are ordered I retain total and farthest end. Arbitrary arrival can fill old gaps, so I need buffered sorting or an ordered structure of disjoint ranges. I ask about lateness bounds before choosing.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Release-rehearsal-and-portfolio-review.md) · [Next Lesson](Phase-02-Lesson-02-Angular-and-Node-debugging-interview.md)
