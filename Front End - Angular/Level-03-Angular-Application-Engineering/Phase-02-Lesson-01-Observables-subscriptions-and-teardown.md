# 03.02.01 · Observables subscriptions and teardown

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md) · [Next Lesson](Phase-02-Lesson-02-Flattening-operators-and-race-conditions.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Validation and asynchronous checks](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md)

## The problem

Opening an editor twice produces duplicate live updates.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

An Observable describes a producer-consumer relationship.

subscribe attaches an observer and returns a subscription. A cold producer can start fresh work per subscriber. A Subject multicasts to current subscribers. BehaviorSubject provides a current value while active. next sends values, error and complete terminate. Unsubscription invokes teardown without promising a completion notification.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {Observable} from 'rxjs';
const events = new Observable<number>(s => {
  s.next(1);
  const id = setInterval(()=>s.next(2),1000);
  return () => clearInterval(id);
});
const sub = events.subscribe(console.log);
sub.unsubscribe();
```

### Predict, then check

The observer receives 1 synchronously. Immediate unsubscribe clears the timer before 2. A second subscription starts another timer. A promise usually represents one eventual outcome.

## Troubleshooting drill

Manual subscriptions to a long-lived source can retain destroyed views. Use AsyncPipe, toSignal once in an injection context or takeUntilDestroyed with the correct DestroyRef. Check subscription and teardown counts.

## Practical assignment · Search and editing console

Add start and stop counters. Subscribe twice and dispose independently. Replace the source with a Subject and compare delivery to a late subscriber. Repeat with a BehaviorSubject.

## Interview rehearsal

**Does unsubscribing always stop remote work?**

**30 seconds** — It detaches the observer and runs the supplied teardown. Cancellation depends on the producer. A server may already have committed a write.

**Two-minute answer outline** — A subscriber can receive the first value before subscribe returns. Cleanup must therefore handle synchronous producers as well as delayed ones. A cold source can repeat its work for each observer.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would make subscription ownership visible at the view boundary. For shared streams I would specify replay, disconnection and error behavior, then count producer starts across repeated screen visits.

**Interviewer follow-up** — Does unsubscribe call the observer's complete callback?

## Reading path

- **🔴 Mandatory reading** · [RxJS 7 observable guide](https://github.com/ReactiveX/rxjs/blob/7.x/docs_app/content/guide/observable.md) · 15 min
  - Focus on subscription and disposal. For interviews, be ready to identify producer lifetime.

- **🟡 Recommended reading** · [Angular RxJS interop](https://angular.dev/ecosystem/rxjs-interop) · 12 min
  - Focus on toSignal. For interviews, be ready to own a subscription.

- **🟢 Advanced and optional reading** · [Using promises - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) · 20 min
  - Focus on chaining and rejection. For interviews, be ready to explain async failure paths.

## Quick revision and self-check

> An Observable describes a producer-consumer relationship. It detaches the observer and runs the supplied teardown. Cancellation depends on the producer. A server may already have committed a write.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md) · [Next Lesson](Phase-02-Lesson-02-Flattening-operators-and-race-conditions.md)
