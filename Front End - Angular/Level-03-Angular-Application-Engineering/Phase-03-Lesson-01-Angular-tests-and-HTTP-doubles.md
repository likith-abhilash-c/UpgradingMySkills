# 03.03.01 · Angular tests and HTTP doubles

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-04-State-ownership-and-NgRx.md) · [Next Lesson](Phase-03-Lesson-02-Browser-automation-and-accessibility.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [State ownership and NgRx](Phase-02-Lesson-04-State-ownership-and-NgRx.md)

## The problem

A green service test misses duplicate browser calls.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

A unit test isolates a calculation.

TestBed creates an Angular injection environment. A fixture exposes component and DOM. HTTP testing replaces the network backend, so tests can inspect requests and flush controlled responses. A DOM assertion checks binding behavior beyond class state. End-to-end tests cover actual integration separately.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {TestBed} from '@angular/core/testing';
import {HttpClient,provideHttpClient} from '@angular/common/http';
import {HttpTestingController,provideHttpClientTesting} from '@angular/common/http/testing';
import {expect,it} from 'vitest';
it('loads once',()=>{
 TestBed.configureTestingModule({providers:[provideHttpClient(),provideHttpClientTesting()]});
 const api=TestBed.inject(HttpTestingController);
 let result:unknown;
 TestBed.inject(HttpClient).get('/api/tickets').subscribe(x=>result=x);
 api.expectOne('/api/tickets').flush([]);
 expect(result).toEqual([]);
 api.verify();
});
```

### Predict, then check

Run in a CLI Vitest spec with ng test. The subscription starts the request. expectOne rejects duplicates. flush supplies the body and verify finds outstanding unmatched requests.

## Troubleshooting drill

Provider order matters because the test backend overrides the real backend. A spy returning of([]) cannot prove URL or verb. In older Jasmine/Karma suites adapt assertions and runner setup.

## Practical assignment · Search and editing console

Add a server error response and verify a retry button via fixture.nativeElement. Dispatch a real input event, wait for stabilization and check visible text. Prove the test fails when subscribing twice.

## Interview rehearsal

**Why avoid asserting private methods?**

**30 seconds** — A refactor can preserve user behavior while changing internals. I test observable contracts and reserve interaction assertions for meaningful boundaries such as one write.

**Two-minute answer outline** — I test one request through the real service and a fake backend. That checks serialization and response handling together. A DOM test adds evidence that the user sees the resulting state.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would keep edge cases in cheap unit tests, transport mapping in HTTP tests and a small set of full browser journeys. I would intentionally break a request to confirm that the correct layer fails.

**Interviewer follow-up** — What can a mocked backend never establish about the deployed API?

## Reading path

- **🔴 Mandatory reading** · [Testing](https://angular.dev/guide/testing) · 15 min
  - Focus on test setup. For interviews, be ready to choose a runner.

- **🟡 Recommended reading** · [Angular HTTP testing](https://angular.dev/guide/http/testing) · 12 min
  - Focus on expectOne and flush. For interviews, be ready to simulate a response.

- **🟢 Advanced and optional reading** · [Basics of testing components](https://angular.dev/guide/testing/components-basics) · 20 min
  - Focus on fixture and DOM. For interviews, be ready to assert visible behavior.

- **🟢 Advanced and optional reading** · [Migrating from Karma to Vitest](https://angular.dev/guide/testing/migrating-to-vitest) · 15 min
  - Focus on runner migration. For interviews, be ready to adapt older tests.

## Quick revision and self-check

> A unit test isolates a calculation. A refactor can preserve user behavior while changing internals. I test observable contracts and reserve interaction assertions for meaningful boundaries such as one write.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-04-State-ownership-and-NgRx.md) · [Next Lesson](Phase-03-Lesson-02-Browser-automation-and-accessibility.md)
