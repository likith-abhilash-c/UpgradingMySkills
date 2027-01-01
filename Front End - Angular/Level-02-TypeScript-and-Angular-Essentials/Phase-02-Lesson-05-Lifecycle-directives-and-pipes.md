# 02.02.05 · Lifecycle directives and pipes

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-04-Services-and-hierarchical-injection.md) · [Next Lesson](../Level-03-Angular-Application-Engineering/Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [Services and hierarchical injection](Phase-02-Lesson-04-Services-and-hierarchical-injection.md)

## The problem

A row starts a timer on every check and slows the board.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

Construction establishes dependencies.

Initial input changes precede ngOnInit. Content hooks concern projected content and view hooks concern the component template. afterNextRender schedules work after rendering. Destruction releases resources. An attribute directive adds behavior to a host. A pure pipe transforms a value when primitive values or object references change.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {Directive,DestroyRef,inject,signal} from '@angular/core';
@Directive({selector:'[deskAge]',host:{'[attr.data-age]':'age()'}})
export class Age {
  age = signal(0);
  constructor(){
    const id = setInterval(() => this.age.update(n => n+1),1000);
    inject(DestroyRef).onDestroy(() => clearInterval(id));
  }
}
```

### Predict, then check

Import Age and apply deskAge to one element. Its data-age attribute increments roughly once per second while mounted. Removing it clears the timer. For elapsed time in production derive from timestamps because timers drift.

## Troubleshooting drill

Many row timers multiply wakeups. Use one shared clock and a pure formatting pipe. Avoid changing checked state inside after-view checks. Inspect teardown by repeatedly toggling @if.

## Practical assignment · Typed triage board

Finish the triage board. Add a pure priority label pipe and one shared clock. Toggle the board off and confirm no callbacks remain. Test independent drafts, selection and counts after reorder.

## Interview rehearsal

**When is a view query available?**

**30 seconds** — A view child depends on rendered children. A conditional child may be absent. Read a signal query reactively or use the appropriate view hook, handling absence explicitly.

**Two-minute answer outline** — Initialization and cleanup belong to the same lifetime. A directive created per row also creates work per row. Destroying it must release the work even when the parent remains mounted.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would replace per-row timers with one clock per visible board and derive labels from timestamps. I would verify that removing the board returns callback counts to baseline and that hidden rows consume no update work.

**Interviewer follow-up** — Why might a pure pipe miss a nested change?

## Reading path

- **🔴 Mandatory reading** · [Component lifecycle](https://angular.dev/guide/components/lifecycle) · 15 min
  - Focus on initialization and destruction. For interviews, be ready to time resource cleanup.

- **🟡 Recommended reading** · [Attribute directives](https://angular.dev/guide/directives/attribute-directives) · 12 min
  - Focus on host behavior. For interviews, be ready to reuse an interaction.

- **🟢 Advanced and optional reading** · [Pipes](https://angular.dev/guide/templates/pipes) · 20 min
  - Focus on pure transforms. For interviews, be ready to predict recomputation.

- **🟢 Advanced and optional reading** · [Referencing component children with queries](https://angular.dev/guide/components/queries) · 15 min
  - Focus on view queries. For interviews, be ready to handle missing children.

## Quick revision and self-check

> Construction establishes dependencies. A view child depends on rendered children. A conditional child may be absent. Read a signal query reactively or use the appropriate view hook, handling absence explicitly.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-04-Services-and-hierarchical-injection.md) · [Next Lesson](../Level-03-Angular-Application-Engineering/Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md)
