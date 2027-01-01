# 03.01.01 · Routes lazy loading and parameters

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-TypeScript-and-Angular-Essentials/Phase-02-Lesson-05-Lifecycle-directives-and-pipes.md) · [Next Lesson](Phase-01-Lesson-02-Guards-resolvers-and-unsaved-changes.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Lifecycle directives and pipes](../Level-02-TypeScript-and-Angular-Essentials/Phase-02-Lesson-05-Lifecycle-directives-and-pipes.md)

## The problem

A bookmarked ticket should open without first visiting the list.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

provideRouter installs a route configuration.

The router matches segments in order, resolves lazy dependencies, runs navigation checks and activates views in an outlet. Specific static paths belong before parameterized paths. A snapshot represents one instant. A reused component can receive new parameter values without reconstruction.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {Routes} from '@angular/router';
export const routes: Routes = [
 {path:'',redirectTo:'tickets',pathMatch:'full'},
 {path:'tickets',loadComponent:()=>import('./list').then(m=>m.List)},
 {path:'tickets/:id',loadComponent:()=>import('./detail').then(m=>m.Detail)},
 {path:'**',redirectTo:'tickets'}
];
```

### Predict, then check

Create standalone List and Detail exports, register provideRouter(routes) and import RouterOutlet in the root. Navigation to /tickets/7 loads Detail. Read inject(ActivatedRoute).paramMap to follow changes.

## Troubleshooting drill

An empty prefix redirect can match every URL. If refresh alone fails, inspect the document request and configure SPA fallback after API and asset routes.

## Practical assignment · Search and editing console

Add /tickets/new before :id and a query parameter for status. Navigate from 7 to 8 and back. Verify the displayed ID updates and the filter survives browser history.

## Interview rehearsal

**When would you avoid lazy loading?**

**30 seconds** — A small immediately visible shell benefits from avoiding another round trip. I split less frequent features and measure cold navigation and cache reuse.

**Two-minute answer outline** — Route matching selects a configuration before component loading. A navigation that only changes the ID can reuse the component, so constructor-only reads can keep the old value.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would represent shareable filters in the URL, derive the data stream from parameter changes and cancel obsolete reads. I would test bookmarks, history traversal and refresh through the production-style web server.

**Interviewer follow-up** — Why must a static new route precede an ID parameter?

## Reading path

- **🔴 Mandatory reading** · [Define routes](https://angular.dev/guide/routing/define-routes) · 15 min
  - Focus on path matching. For interviews, be ready to predict route selection.

- **🟡 Recommended reading** · [Route Loading Strategies](https://angular.dev/guide/routing/loading-strategies) · 12 min
  - Focus on lazy routes. For interviews, be ready to split navigation work.

- **🟢 Advanced and optional reading** · [Read route state](https://angular.dev/guide/routing/read-route-state) · 20 min
  - Focus on route parameters. For interviews, be ready to observe reused views.

## Quick revision and self-check

> provideRouter installs a route configuration. A small immediately visible shell benefits from avoiding another round trip. I split less frequent features and measure cold navigation and cache reuse.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-TypeScript-and-Angular-Essentials/Phase-02-Lesson-05-Lifecycle-directives-and-pipes.md) · [Next Lesson](Phase-01-Lesson-02-Guards-resolvers-and-unsaved-changes.md)
