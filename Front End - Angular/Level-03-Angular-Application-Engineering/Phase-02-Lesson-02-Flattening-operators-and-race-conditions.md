# 03.02.02 · Flattening operators and race conditions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md) · [Next Lesson](Phase-02-Lesson-03-HttpClient-and-interceptors.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Observables subscriptions and teardown](Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md)

## The problem

A slow search for a overwrites a faster search for ab.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

A higher-order stream emits inner streams.

switchMap replaces the active subscription, concatMap queues work, mergeMap permits overlap and exhaustMap ignores arrivals during active work. debounceTime waits for quiet. distinctUntilChanged compares consecutive values. Place recoverable error handling inside the inner request to keep listening.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {of,timer,switchMap,map} from 'rxjs';
of('a','ab').pipe(
 switchMap(q => timer(q.length === 1 ? 50 : 5).pipe(map(()=>q)))
).subscribe(console.log);
```

### Predict, then check

Only ab arrives. With mergeMap both arrive in completion order. concatMap emits a then ab and exhaustMap only a. These predictions rely on the outer values arriving synchronously.

## Troubleshooting drill

A debounce before switchMap leaves the previous request active during the quiet period. For immediate cancellation switch on each raw value and put the timer inside. Never assume cancellation reverses a write.

## Practical assignment · Search and editing console

Build a query stream with trimming, deduplication and a 250 ms delay. Simulate an inner error followed by success. Test ordered saves and double-click suppression separately.

## Interview rehearsal

**How would you load two independent panels?**

**30 seconds** — forkJoin suits finite requests when both final results are needed. combineLatest recomputes after each source has emitted. Isolate errors for independently recoverable panels.

**Two-minute answer outline** — I match the operator to what may be lost. Obsolete searches can be canceled, accepted edits must be ordered and duplicate clicks may be ignored only while the first submission is active.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would trace raw input, debounce, cancellation, response and view commit. I would model delays deterministically and prove a failed inner request does not terminate future searches. Writes also need server-side deduplication.

**Interviewer follow-up** — What happens if a queued inner stream never completes?

## Reading path

- **🔴 Mandatory reading** · [RxJS 7 operators guide](https://github.com/ReactiveX/rxjs/blob/7.x/docs_app/content/guide/operators.md) · 15 min
  - Focus on higher-order observables. For interviews, be ready to choose a concurrency policy.

- **🟡 Recommended reading** · [RxJS 7 observable guide](https://github.com/ReactiveX/rxjs/blob/7.x/docs_app/content/guide/observable.md) · 12 min
  - Focus on subscription and disposal. For interviews, be ready to identify producer lifetime.

- **🟢 Advanced and optional reading** · [Making requests](https://angular.dev/guide/http/making-requests) · 20 min
  - Focus on request observables. For interviews, be ready to identify when work starts.

## Quick revision and self-check

> A higher-order stream emits inner streams. forkJoin suits finite requests when both final results are needed. combineLatest recomputes after each source has emitted. Isolate errors for independently recoverable panels.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md) · [Next Lesson](Phase-02-Lesson-03-HttpClient-and-interceptors.md)
