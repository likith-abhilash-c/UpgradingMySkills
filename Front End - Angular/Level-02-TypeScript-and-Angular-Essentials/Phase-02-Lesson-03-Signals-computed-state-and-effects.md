# 02.02.03 · Signals computed state and effects

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Inputs-outputs-and-projection.md) · [Next Lesson](Phase-02-Lesson-04-Services-and-hierarchical-injection.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [Inputs outputs and projection](Phase-02-Lesson-02-Inputs-outputs-and-projection.md)

## The problem

The open count drifts after reassignment and filtering.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

A writable signal stores a current value.

Calling it during a reactive computation records a dependency. computed derives a cached value lazily and tracks only signals read on the executed branch. Changing a dependency invalidates the result. Default equality follows Object.is. An effect is for synchronization with an external system and needs an appropriate injection context.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {signal,computed} from '@angular/core';
const rows = signal([{id:1,open:true}]);
const count = computed(() => rows().filter(t => t.open).length);
console.log(count());
rows.update(xs => xs.map(t => ({...t,open:false})));
console.log(count());
```

### Predict, then check

The reads yield 1 then 0. The replacement array invalidates the computed result. Several consumers can share the same cached result between changes.

## Troubleshooting drill

Pushing into rows() bypasses the signal setter. Setting the same reference also suppresses notification. Check identities and move derivation out of effects to avoid feedback loops.

## Practical assignment · Typed triage board

Add a query signal and a computed filtered list. Verify clearing the query restores all rows. Log recomputation counts during repeated reads and a single update.

## Interview rehearsal

**Can signals replace every observable?**

**30 seconds** — A signal is convenient for a synchronous current value. Streams model time, cancellation, completion and errors. I convert at a boundary where the view needs a snapshot.

**Two-minute answer outline** — A computed value gets invalidated when a dependency changes and recomputes on demand. If the current branch never reads a signal, changing that signal need not invalidate that branch.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would keep source rows and filters writable and derive counts. Network cancellation stays in the stream layer. I would test rapid query changes, then profile expensive derivations before adding another cache.

**Interviewer follow-up** — What if an update returns the same array reference?

## Reading path

- **🔴 Mandatory reading** · [Signals](https://angular.dev/guide/signals) · 15 min
  - Focus on computed dependencies. For interviews, be ready to trace invalidation.

- **🟡 Recommended reading** · [Angular RxJS interop](https://angular.dev/ecosystem/rxjs-interop) · 12 min
  - Focus on toSignal. For interviews, be ready to own a subscription.

- **🟢 Advanced and optional reading** · [Skipping component subtrees](https://angular.dev/best-practices/skipping-subtrees) · 20 min
  - Focus on event scenarios. For interviews, be ready to predict checked views.

## Quick revision and self-check

> A writable signal stores a current value. A signal is convenient for a synchronous current value. Streams model time, cancellation, completion and errors. I convert at a boundary where the view needs a snapshot.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Inputs-outputs-and-projection.md) · [Next Lesson](Phase-02-Lesson-04-Services-and-hierarchical-injection.md)
