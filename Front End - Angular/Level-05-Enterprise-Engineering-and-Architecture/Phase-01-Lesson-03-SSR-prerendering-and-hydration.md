# 05.01.03 · SSR prerendering and hydration

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Deferred-views-and-Web-Vitals.md) · [Next Lesson](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md)

**⬜ Not Started** · Advanced · 6 h including practice · Medium interview priority

**Prerequisite** — [Deferred views and Web Vitals](Phase-01-Lesson-02-Deferred-views-and-Web-Vitals.md)

## The problem

Public help pages need fast first content while private tickets must stay private.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

CSR builds the view in the browser.

SSR renders per request. Prerendering builds HTML ahead of requests. Hydration reuses server DOM and attaches client behavior. Server and client must agree about structure. Server code lacks normal browser globals and request-specific data must not live in a shared process singleton.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {RenderMode,ServerRoute} from '@angular/ssr';
export const serverRoutes:ServerRoute[]=[
 {path:'help',renderMode:RenderMode.Prerender},
 {path:'tickets/**',renderMode:RenderMode.Client},
 {path:'**',renderMode:RenderMode.Server}
];
```

### Predict, then check

In an SSR-enabled project register the routes through provideServerRendering(withRoutes(serverRoutes)) in server config. Help can be built once. Ticket data loads via authenticated requests. Verify exact /tickets matching too.

## Troubleshooting drill

Direct DOM manipulation or random initial IDs can cause hydration mismatch. Compare response HTML with the parsed DOM, check invalid nesting and delay browser-only work with afterNextRender. Avoid shared caching of personalized HTML.

## Practical assignment · Production readiness lab

Enable SSR in a scratch branch with ng add @angular/ssr. Compare view source, first interaction and API call counts. Confirm no user data appears in public HTML, transfer state or shared cache entries.

## Interview rehearsal

**Why keep part of an app client-rendered?**

**30 seconds** — A private interactive dashboard may gain little from server HTML while adding server cost and data isolation concerns. I choose per route using measured first content and correctness.

**Two-minute answer outline** — Server rendering delivers initial HTML. Hydration expects a compatible DOM when the browser takes over. A timestamp formatted differently in two environments can create disagreement.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would inventory routes by personalization and freshness. I would prerender stable help pages, keep private data request-scoped and verify the HTML, cache headers and transferred data with two distinct sessions.

**Interviewer follow-up** — How do you isolate a hydration error caused by an invalid HTML structure?

## Reading path

- **🔴 Mandatory reading** · [Server-side and hybrid-rendering](https://angular.dev/guide/ssr) · 15 min
  - Focus on render modes. For interviews, be ready to choose per route.

- **🟡 Recommended reading** · [Hydration](https://angular.dev/guide/hydration) · 12 min
  - Focus on DOM constraints. For interviews, be ready to diagnose mismatches.

- **🟢 Advanced and optional reading** · [Using DOM APIs](https://angular.dev/guide/components/dom-apis) · 20 min
  - Focus on render callbacks. For interviews, be ready to schedule browser work.

## Quick revision and self-check

> CSR builds the view in the browser. A private interactive dashboard may gain little from server HTML while adding server cost and data isolation concerns. I choose per route using measured first content and correctness.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Deferred-views-and-Web-Vitals.md) · [Next Lesson](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md)
