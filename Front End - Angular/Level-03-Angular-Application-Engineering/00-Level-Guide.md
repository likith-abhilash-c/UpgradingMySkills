# Level 03 · Angular Application Engineering

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md)

**Intermediate** · 50 hours · 0 / 10 completed · ⬜ Not Started

**Prerequisites** — Level 02 board, typed models and injection.

## Learning objective

Build a routed editor with predictable asynchronous behavior and automated checks.

## Project · Search and editing console

A deep link opens the right ticket. Invalid writes are blocked, stale results never win and a failed search can recover.

```text
URL -> router -> editor -> query stream -> HTTP -> validated view state
```

Develop the project incrementally through the assignments below. Keep a runnable checkpoint at each phase boundary.

**Acceptance test** — Exercise fast typing, validation pending, 404 and retry. Check the URL, visible status and number of writes.

## Phase 01 · Navigation and forms

- [ ] [01 · Routes lazy loading and parameters](Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [02 · Guards resolvers and unsaved changes](Phase-01-Lesson-02-Guards-resolvers-and-unsaved-changes.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [03 · Typed reactive forms](Phase-01-Lesson-03-Typed-reactive-forms.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [04 · Validation and asynchronous checks](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md) · ⬜ Not Started · 5 h · High interview priority

**Phase demonstration** — Test equal dates, reversed dates and missing values. Add an asynchronous reference check on blur returning a completing observable or promise. Simulate an outage and provide retry.

## Phase 02 · Reactive data and state

- [ ] [01 · Observables subscriptions and teardown](Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [02 · Flattening operators and race conditions](Phase-02-Lesson-02-Flattening-operators-and-race-conditions.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [03 · HttpClient and interceptors](Phase-02-Lesson-03-HttpClient-and-interceptors.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [04 · State ownership and NgRx](Phase-02-Lesson-04-State-ownership-and-NgRx.md) · ⬜ Not Started · 5 h · High interview priority

**Phase demonstration** — Model select, save, success and rollback in a signal service. Reimplement one slice with NgRx actions, reducer, selector and effect in a compatible workspace. Compare tests and code volume.

## Phase 03 · Component and integration tests

- [ ] [01 · Angular tests and HTTP doubles](Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [02 · Browser automation and accessibility](Phase-03-Lesson-02-Browser-automation-and-accessibility.md) · ⬜ Not Started · 5 h · High interview priority

**Phase demonstration** — Finish the console. Seed two search responses in reverse order. Exercise invalid save, retry, route refresh and keyboard traversal. Run the suite three times from clean state with no arbitrary sleeps.

## Interview readiness · unassessed

- [ ] Can a uniqueness validator guarantee uniqueness? [Review the answer](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md)
- [ ] When is a store excessive? [Review the answer](Phase-02-Lesson-04-State-ownership-and-NgRx.md)
- [ ] What belongs in end-to-end coverage? [Review the answer](Phase-03-Lesson-02-Browser-automation-and-accessibility.md)

- [ ] Demonstrate the project acceptance test and explain one failed approach.
- [ ] Explain what you owned, what a teammate would review and what remains untested.

Score each question 0 for unable, 1 for a definition or 2 for a correct explanation with evidence. Revisit any score below 2 before the mock round. Track project completion separately in the master index.

[Master Index](../00-Start-Here.md)
