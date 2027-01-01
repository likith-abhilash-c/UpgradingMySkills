# 05.01.01 · Change detection OnPush and zoneless Angular

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Node-js-APIs-and-PostgreSQL/Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md) · [Next Lesson](Phase-01-Lesson-02-Deferred-views-and-Web-Vitals.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Transactions concurrency and query plans](../Level-04-Node-js-APIs-and-PostgreSQL/Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md)

## The problem

A badge updates only after an unrelated click.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Angular checks bindings in eligible views and applies changed values to the DOM.

OnPush allows clean subtrees to be skipped. New bound input values, handled events, marked views and signal notifications can schedule work. A signal read in a template registers that view as a consumer. Zoneless scheduling relies on Angular notifications. Older Zone.js applications may trigger broader checks after patched async APIs.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {Component,ChangeDetectionStrategy,signal} from '@angular/core';
@Component({selector:'desk-count',changeDetection:ChangeDetectionStrategy.OnPush,
 template:'<button (click)="inc()">{{total()}}</button>'})
export class Count {
 total=signal(0);
 inc(){this.total.update(n=>n+1)}
}
```

### Predict, then check

The template reads total. Clicking increments it and Angular refreshes the view. Explicit OnPush documents the strategy across versions. A plain field changed by an external callback may need markForCheck.

## Troubleshooting drill

Mutating a nested input can appear to work because a local event also caused a check. Reproduce from an external callback. Compare reference identities and use Angular DevTools to inspect which views were checked.

## Practical assignment · Production readiness lab

Profile a 500-row board before and after stable keys, immutable updates and a computed filter. Record event duration and checks. Compare a signal update with an unmarked field in a zoneless workspace.

## Interview rehearsal

**Is detectChanges the universal fix?**

**30 seconds** — It forces a local check now. I first repair missing notifications and data ownership. markForCheck schedules participation in a later check and is often easier to compose.

**Two-minute answer outline** — I first identify how Angular learned about the change. A signal update can notify a template reader. A mutation that retains the same reference may appear to work only because a click caused another check.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would trace data ownership and rendering separately, profile a representative interaction and compare a correct immutable update against a forced refresh. I would keep the change that preserves correctness with less unnecessary work.

**Interviewer follow-up** — Does OnPush prevent every check when inputs are unchanged?

## Reading path

- **🔴 Mandatory reading** · [Skipping component subtrees](https://angular.dev/best-practices/skipping-subtrees) · 15 min
  - Focus on event scenarios. For interviews, be ready to predict checked views.

- **🟡 Recommended reading** · [Zoneless](https://angular.dev/guide/zoneless) · 12 min
  - Focus on notification requirements. For interviews, be ready to identify missed updates.

- **🟢 Advanced and optional reading** · [Performance](https://angular.dev/best-practices/runtime-performance) · 20 min
  - Focus on profiling. For interviews, be ready to isolate expensive checks.

## Quick revision and self-check

> Angular checks bindings in eligible views and applies changed values to the DOM. It forces a local check now. I first repair missing notifications and data ownership. markForCheck schedules participation in a later check and is often easier to compose.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Node-js-APIs-and-PostgreSQL/Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md) · [Next Lesson](Phase-01-Lesson-02-Deferred-views-and-Web-Vitals.md)
