# 02.02.02 · Inputs outputs and projection

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Templates-binding-and-control-flow.md) · [Next Lesson](Phase-02-Lesson-03-Signals-computed-state-and-effects.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · Medium interview priority

**Prerequisite** — [Templates binding and control flow](Phase-02-Lesson-01-Templates-binding-and-control-flow.md)

## The problem

A reusable card should display a title while its parent controls deletion.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

A signal input exposes a read-only value to the child.

An output emits a typed event to a parent listener. Angular custom outputs do not bubble through the DOM. Projection uses ng-content to place markup authored in the parent. Expressions in projected markup keep their declaration context.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {Component,input,output} from '@angular/core';
@Component({selector:'desk-card',template:'<h2>{{title()}}</h2><ng-content/><button (click)="chosen.emit()">Choose</button>'})
export class Card {
  title = input.required<string>();
  chosen = output<void>();
}
```

### Predict, then check

Import Card into the parent and use `<desk-card [title]="t.title" (chosen)="select(t.id)">Urgent</desk-card>` inside a loop. The child knows how to present the action. The parent knows which record changes.

## Troubleshooting drill

A missing required input is caught by template checking. Mutating a shared input object still changes the parent's object. Use an event carrying intent and replace state at the owner.

## Practical assignment · Typed triage board

Add a second projection slot selected by [actions]. Render two cards with different actions. Confirm one click changes only the intended selection and no service is needed.

## Interview rehearsal

**When would you inject a service instead?**

**30 seconds** — I use explicit inputs and outputs for a local contract. Shared state spanning distant branches can justify a narrowly scoped service with a clear lifetime.

**Two-minute answer outline** — A child can emit a selection without knowing how the parent stores it. Projected actions still evaluate expressions against the parent, which lets the same card serve several workflows.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would keep the card independent of navigation and persistence. A feature container translates its events into operations. I would test the reusable component contract and separately test whether the parent performs the intended action.

**Interviewer follow-up** — Can an ancestor listen directly to a grandchild output through DOM bubbling?

## Reading path

- **🔴 Mandatory reading** · [Accepting data with input properties](https://angular.dev/guide/components/inputs) · 15 min
  - Focus on required inputs. For interviews, be ready to define child contracts.

- **🟡 Recommended reading** · [Custom events with outputs](https://angular.dev/guide/components/outputs) · 12 min
  - Focus on emitting events. For interviews, be ready to express intent.

- **🟢 Advanced and optional reading** · [Content projection with ng-content](https://angular.dev/guide/components/content-projection) · 20 min
  - Focus on slots. For interviews, be ready to place parent content.

## Quick revision and self-check

> A signal input exposes a read-only value to the child. I use explicit inputs and outputs for a local contract. Shared state spanning distant branches can justify a narrowly scoped service with a clear lifetime.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Templates-binding-and-control-flow.md) · [Next Lesson](Phase-02-Lesson-03-Signals-computed-state-and-effects.md)
