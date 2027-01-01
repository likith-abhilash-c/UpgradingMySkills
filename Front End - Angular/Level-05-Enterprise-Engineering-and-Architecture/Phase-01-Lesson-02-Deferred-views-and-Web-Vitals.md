# 05.01.02 · Deferred views and Web Vitals

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md) · [Next Lesson](Phase-01-Lesson-03-SSR-prerendering-and-hydration.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Change detection OnPush and zoneless Angular](Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md)

## The problem

An infrequently opened report inflates first-load JavaScript.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Route splitting separates navigation boundaries.

@defer creates a loading boundary inside a view for eligible dependencies. Direct dependencies must be standalone and avoid eager references in that file for effective splitting. LCP measures major content rendering, INP interaction responsiveness and CLS unexpected movement. Compare field percentiles with controlled lab traces.

## Worked example

Use this fragment in an Angular component template with the fields described below.

```html
@defer (on viewport) {
  <desk-report />
} @placeholder {
  <div style="min-height:18rem">Report area</div>
} @loading { <p>Loading report…</p> }
@error { <p>Report unavailable</p> }
```

### Predict, then check

Import a standalone report component used only inside this block. A single placeholder root supplies the viewport trigger. When it enters view Angular loads dependencies. Reserve comparable space across states.

## Troubleshooting drill

A chunk may already be loaded through another import. Inspect production network initiators with cache disabled. Deferring the main above-fold heading can hurt LCP. Loading UI should avoid layout shifts.

## Practical assignment · Production readiness lab

Record initial JS bytes, LCP and first report interaction before and after splitting. Run at least five controlled loads. Simulate a failed chunk and provide a usable recovery path.

## Interview rehearsal

**When would you prefetch?**

**30 seconds** — When the feature is likely to be used and bandwidth permits. Prefetch can hide latency while still delaying rendering. I check wasted bytes on low-end devices.

**Two-minute answer outline** — A deferred view can reduce startup work but introduce a later network wait. I compare the cold start and first report opening because improving one can worsen the other.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would reserve layout space and choose a trigger using feature usage. I would inspect actual chunks, monitor field percentiles and test a user arriving on a slow connection with a failed chunk.

**Interviewer follow-up** — Why might the deferred dependency still appear in the initial bundle?

## Reading path

- **🔴 Mandatory reading** · [Deferred loading with @defer](https://angular.dev/guide/templates/defer) · 15 min
  - Focus on triggers and placeholders. For interviews, be ready to verify code splitting.

- **🟡 Recommended reading** · [Web Vitals  |  Articles  |  web.dev](https://web.dev/articles/vitals) · 12 min
  - Focus on metric definitions. For interviews, be ready to choose performance evidence.

- **🟢 Advanced and optional reading** · [Route Loading Strategies](https://angular.dev/guide/routing/loading-strategies) · 20 min
  - Focus on lazy routes. For interviews, be ready to split navigation work.

## Quick revision and self-check

> Route splitting separates navigation boundaries. When the feature is likely to be used and bandwidth permits. Prefetch can hide latency while still delaying rendering. I check wasted bytes on low-end devices.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md) · [Next Lesson](Phase-01-Lesson-03-SSR-prerendering-and-hydration.md)
