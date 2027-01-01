# 03.02.03 · HttpClient and interceptors

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Flattening-operators-and-race-conditions.md) · [Next Lesson](Phase-02-Lesson-04-State-ownership-and-NgRx.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Flattening operators and race conditions](Phase-02-Lesson-02-Flattening-operators-and-race-conditions.md)

## The problem

Every call needs consistent headers and useful failure handling.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

Register provideHttpClient with functional interceptors.

HttpClient returns cold observables. Subscribing sends a request, so duplicate subscriptions can duplicate work. Interceptors form an ordered chain. Requests and headers are mostly immutable. Clone for modifications and avoid mutating shared bodies. A generic response type is a compile-time expectation.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {HttpInterceptorFn,provideHttpClient,withInterceptors} from '@angular/common/http';
const client: HttpInterceptorFn = (req,next) =>
 req.url.startsWith('/api/')
 ? next(req.clone({setHeaders:{'X-Client':'desk'}})) : next(req);
export const http = provideHttpClient(withInterceptors([client]));
```

### Predict, then check

Add http to application providers. A relative /api/tickets call carries the client label. Other paths pass unchanged. In an injected service call inject(HttpClient).get`<unknown>`('/api/tickets') and validate before use.

## Troubleshooting drill

Repeated calls can come from multiple AsyncPipe instances or repeated toSignal creation. Count subscriptions before adding caching. Keep credentials scoped to validated trusted destinations and avoid logging tokens.

## Practical assignment · Search and editing console

Implement list and save methods. Distinguish validation, forbidden, conflict and offline states. Test the header on a local API path and its absence on other URLs. Confirm one call per intended action.

## Interview rehearsal

**Where should retry live?**

**30 seconds** — Only where the operation's repeatability and latency budget are known. A blanket interceptor can replay unsafe writes and multiply retries across layers.

**Two-minute answer outline** — I register the interceptor chain once and clone the request to change headers. I verify the actual outgoing request because testing only the service return value can miss duplicate traffic.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would scope metadata to trusted API destinations, centralize transport concerns and keep feature-specific errors near the caller. I would test excluded URLs, retries and authentication failure without logging sensitive headers.

**Interviewer follow-up** — Why can two subscribers trigger two GET requests?

## Reading path

- **🔴 Mandatory reading** · [Making requests](https://angular.dev/guide/http/making-requests) · 15 min
  - Focus on request observables. For interviews, be ready to identify when work starts.

- **🟡 Recommended reading** · [Intercepting requests and responses](https://angular.dev/guide/http/interceptors) · 12 min
  - Focus on request cloning. For interviews, be ready to modify headers safely.

- **🟢 Advanced and optional reading** · [Angular HTTP testing](https://angular.dev/guide/http/testing) · 20 min
  - Focus on expectOne and flush. For interviews, be ready to simulate a response.

## Quick revision and self-check

> Register provideHttpClient with functional interceptors. Only where the operation's repeatability and latency budget are known. A blanket interceptor can replay unsafe writes and multiply retries across layers.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Flattening-operators-and-race-conditions.md) · [Next Lesson](Phase-02-Lesson-04-State-ownership-and-NgRx.md)
