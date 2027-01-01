# 01.02.04 · Collections and interview algorithms

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-Objects-prototypes-and-immutable-updates.md) · [Next Lesson](Phase-02-Lesson-05-Event-loop-promises-and-async-await.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [Objects prototypes and immutable updates](Phase-02-Lesson-03-Objects-prototypes-and-immutable-updates.md)

## The problem

A queue merges overlapping pages with duplicate IDs.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

Arrays preserve order.

map transforms each item, filter selects a subset and reduce carries an accumulator. A Map associates a key with one value and preserves first insertion order. Set tracks membership. Repeated linear searches inside a loop can grow quadratically. A hash-backed index usually trades linear extra memory for expected linear processing.

## Worked example

Use a modern browser console or a scratch JavaScript module.

```js
const rows = [{id:2,v:1},{id:1,v:1},{id:2,v:3}];
const index = new Map(rows.map(r => [r.id,r]));
console.log([...index.values()].map(r => r.v));
```

### Predict, then check

The values are 3 and 1. Replacing key 2 keeps its position. Last arrival wins even when an older version arrives late.

## Troubleshooting drill

Numeric 2 and string '2' are different keys. Inspect the wire format. Normalize once and define how ties and missing IDs behave.

## Practical assignment · Ticket inbox

Implement newestById in one pass comparing v. Test reversed pages, equal versions and empty input. Then implement a two-pointer merge for sorted pages and explain its space cost.

## Interview rehearsal

**How would you find the first unique ticket label?**

**30 seconds** — Count labels in a Map then scan original order for count one. Two passes are typically linear with space proportional to distinct labels.

**Two-minute answer outline** — I make the merge policy explicit before coding. First occurrence sets order while the greatest version wins content. That avoids making network arrival order part of business logic.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would define a canonical ID type at ingestion, bound the client cache and test duplicate IDs across page boundaries. If pages are guaranteed sorted, a merge scan can avoid a separate lookup index.

**Interviewer follow-up** — How would you handle equal versions with different contents?

## Reading path

- **🔴 Mandatory reading** · [Map - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) · 15 min
  - Focus on key equality and order. For interviews, be ready to predict replacement.

- **🟡 Recommended reading** · [Keyed collections - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Keyed_collections) · 12 min
  - Focus on Map and Set. For interviews, be ready to compare membership operations.

- **🟢 Advanced and optional reading** · [Working with objects - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects) · 20 min
  - Focus on properties and inheritance. For interviews, be ready to distinguish own and shared state.

## Quick revision and self-check

> Arrays preserve order. Count labels in a Map then scan original order for count one. Two passes are typically linear with space proportional to distinct labels.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-Objects-prototypes-and-immutable-updates.md) · [Next Lesson](Phase-02-Lesson-05-Event-loop-promises-and-async-await.md)
