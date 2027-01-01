# 06.01.03 · Resilient UI and integration evidence

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Vertical-slice-and-data-model.md) · [Next Lesson](Phase-01-Lesson-04-Release-rehearsal-and-portfolio-review.md)

**⬜ Not Started** · Advanced synthesis · 10 h including practice · High interview priority

**Prerequisite** — [Vertical slice and data model](Phase-01-Lesson-02-Vertical-slice-and-data-model.md)

## The problem

A double-click, delayed reply and stale tab can leave the UI claiming a ticket is closed when it is open.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

Separate server-confirmed state from an in-flight intent.

Disable duplicate submission while pending. On conflict refetch and present the latest record alongside the user's draft. On ambiguous network failure reconcile by operation key. Keep status announcements accessible. Never infer successful persistence from an optimistic animation.

## Worked example

Use a strict TypeScript scratch file. The example models the relevant contract independently of a full application.

```ts
type Save = {kind:'idle'} | {kind:'sending';key:string} |
 {kind:'conflict';latest:number} | {kind:'uncertain';key:string};
function message(s:Save){
 switch(s.kind){
 case 'idle':return 'Ready';
 case 'sending':return 'Saving';
 case 'conflict':return 'Review version '+s.latest;
 case 'uncertain':return 'Checking result';
 }
}
```

### Predict, then check

A conflict carries the version needed for comparison. An uncertain result retains the key for reconciliation. Type narrowing prevents reading latest from a sending state. The server response remains authoritative.

## Troubleshooting drill

A finally handler from an old request can clear a new pending flag. Associate updates with operation IDs. Inspect a trace connecting intent, request and committed version. Avoid storing private drafts indefinitely.

## Practical assignment · DeskOps capstone

Wire the Angular console to the API. Use a two-context browser test to create a conflict. Simulate a lost reply, retry with the same key and assert one audit and one notification effect. Capture a redacted trace, accessible error screenshot and passing report.

## Interview rehearsal

**Would you use optimistic updates?**

**30 seconds** — For reversible actions with cheap reconciliation I may show a provisional result. For consequential closure I prefer immediate pending feedback and a confirmed final state. In either case I explicitly handle an unknown outcome.

**Two-minute answer outline** — I distinguish a confirmed conflict from an unknown result. A conflict needs reconciliation with newer data. An uncertain result needs a lookup or retry under the original key.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would drive two browser contexts against a real database, interrupt one response after commit and correlate the UI with history. I would verify accessible feedback, preserved drafts and a single durable effect.

**Interviewer follow-up** — How would you prevent a stale finally block from clearing a newer save?

## Reading path

- **🔴 Mandatory reading** · [Angular HTTP testing](https://angular.dev/guide/http/testing) · 15 min
  - Focus on expectOne and flush. For interviews, be ready to simulate a response.

- **🟡 Recommended reading** · [Best Practices](https://playwright.dev/docs/best-practices) · 12 min
  - Focus on isolation and locators. For interviews, be ready to avoid flaky tests.

- **🟢 Advanced and optional reading** · [Angular RxJS interop](https://angular.dev/ecosystem/rxjs-interop) · 20 min
  - Focus on toSignal. For interviews, be ready to own a subscription.

## Quick revision and self-check

> Separate server-confirmed state from an in-flight intent. For reversible actions with cheap reconciliation I may show a provisional result. For consequential closure I prefer immediate pending feedback and a confirmed final state. In either case I explicitly handle an unknown outcome.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Vertical-slice-and-data-model.md) · [Next Lesson](Phase-01-Lesson-04-Release-rehearsal-and-portfolio-review.md)
