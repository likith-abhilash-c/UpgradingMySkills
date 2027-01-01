# 03.02.04 · State ownership and NgRx

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-HttpClient-and-interceptors.md) · [Next Lesson](Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [HttpClient and interceptors](Phase-02-Lesson-03-HttpClient-and-interceptors.md)

## The problem

A detail pane and badge disagree after a save fails.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

Keep transient input local, share feature state in a service and consider a store for complex cross-feature transitions.

In NgRx an action describes an event. A pure reducer computes the next state. Selectors derive read models. Effects isolate asynchronous operations and dispatch outcomes. Normalizing by ID avoids editing several copies of a record.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
type State = {pending:boolean; error:string|null};
type Action = {type:'save'|'saved'|'failed'};
function reduce(s:State,a:Action):State {
 switch(a.type){
 case 'save':return {pending:true,error:null};
 case 'saved':return {pending:false,error:null};
 case 'failed':return {pending:false,error:'Retry'};
 default:return s;
 }
}
```

### Predict, then check

This plain TypeScript reducer models one outstanding save. Applying save then failed leaves pending false and a retry message. In a store register transitions with createReducer and on, and expose a selector for pending.

## Troubleshooting drill

A single global pending flag fails with concurrent saves. Key requests by entity and request ID. Ignore obsolete outcomes. Avoid feedback loops where an effect emits its own triggering action.

## Practical assignment · Search and editing console

Model select, save, success and rollback in a signal service. Reimplement one slice with NgRx actions, reducer, selector and effect in a compatible workspace. Compare tests and code volume.

## Interview rehearsal

**When is a store excessive?**

**30 seconds** — One local form with few transitions is easier to reason about locally. I introduce a store when coordinated events, auditability and derived views justify indirection.

**Two-minute answer outline** — I draw state transitions before choosing storage. For one save, a reducer is easy to test. With overlapping saves I need identity on the event and a policy for stale results.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would normalize entities, derive badges through selectors and isolate network work in effects. I would compare that approach with a feature service using the number of coordinated workflows and the team's debugging needs.

**Interviewer follow-up** — Should a reducer call HttpClient?

## Reading path

- **🔴 Mandatory reading** · [NgRx Store](https://ngrx.io/guide/store) · 15 min
  - Focus on actions and selectors. For interviews, be ready to model state transitions.

- **🟡 Recommended reading** · [NgRx Effects](https://ngrx.io/guide/effects) · 12 min
  - Focus on side effects. For interviews, be ready to isolate asynchronous work.

- **🟢 Advanced and optional reading** · [Signals](https://angular.dev/guide/signals) · 20 min
  - Focus on computed dependencies. For interviews, be ready to trace invalidation.

## Quick revision and self-check

> Keep transient input local, share feature state in a service and consider a store for complex cross-feature transitions. One local form with few transitions is easier to reason about locally. I introduce a store when coordinated events, auditability and derived views justify indirection.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-HttpClient-and-interceptors.md) · [Next Lesson](Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md)
