# Angular and Node.js · engineering roadmap

[Resume the current lesson](Level-01-Web-and-Language-Foundations/Phase-01-Lesson-01-HTTP-and-the-browser.md) · [Current level](Level-01-Web-and-Language-Foundations/00-Level-Guide.md)

## What you are building

A browser turns HTML, CSS and JavaScript into an interactive application. TypeScript checks contracts before execution. Angular coordinates templates, navigation, forms, state and dependency injection. RxJS models asynchronous sequences. Node.js runs server-side JavaScript and Express maps HTTP to application logic. PostgreSQL protects durable relationships and transactions. Tests, telemetry and release procedures connect those layers to user outcomes.

By the end, trace a click through rendering, HTTP, authorization, storage and recovery. Explain design choices under interview questioning, debug a slow or inconsistent workflow and present reproducible evidence from a personal project.

## Progress

| Measure | Current state |
|---|---|
| Current level | 01 · Web and Language Foundations |
| Phase | 01 · Web platform |
| Lesson | 01 · HTTP and the browser · 🟡 In Progress |
| Lessons | 0 completed · 58 pending including the current lesson · 0% |
| Lesson assignments | 0 / 58 |
| Projects | 0 / 6 |
| Interview readiness | Unassessed · 0 / 6 level reviews |
| Revision required | None flagged yet |

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

Use the level checkboxes for lesson completion, the lesson checklist for practical evidence and the project list below for delivery. Keep these counts independent. Overall completion = completed lessons ÷ 58 × 100. Mark a weak topic 🔄 with a reason and a retest date.

Only this exact chat message advances the current lesson:

> I am done with the current step and completed understanding it, please proceed to next step

When it arrives, record the lesson status, guide checkbox, counts and resume link. Update assignments and interview readiness only from actual evidence. Add clarifications to the relevant section of the existing lesson. Preserve personal notes. The first Previous and final Next links return here.

## Setup and sequence

Start with a browser and an editor. Use the numbered phases in order. Predict the example, test it, break one assumption and explain the result aloud. Each guide links every lesson. The time budget includes focused reading and implementation. Allow extra time for unfamiliar tooling, optional reading and repeat interviews.

**291 focused hours** · about 29–30 weeks at 10 hours per week or 19–20 weeks at 15. These are planning estimates, not deadlines.

- Levels 01–02 use DevTools, VS Code, Git, npm, strict TypeScript and Angular CLI. Keep exercises separate from the Markdown folder.
- The course targets the [Angular 22 compatibility row](https://angular.dev/reference/versions), TypeScript 6.0.x and compatible RxJS 7.x. Use the latest supported patch of Node 24 LTS at least 24.15.0 within that major. Node 22.14.0 observed during setup is below the Angular 22 minimum. Check [Node release status](https://nodejs.org/en/about/previous-releases) and [Angular support policy](https://angular.dev/reference/releases) before installing. Use CLI-generated dependency ranges and commit the lockfile. No installation is needed for lesson one.
- Use standalone components, built-in template control flow, signals and typed reactive forms. Recognize older NgModule, structural directive, Zone.js and Jasmine/Karma code during maintenance. For new motion use CSS with animate.enter and animate.leave. Verify peer compatibility before adding NgRx. Avoid preview APIs in the core project.
- Levels 03–04 add Vitest, Playwright, Node's test runner, Express 5, PostgreSQL and pg. Node API references follow the current docs. Check version badges against your installed LTS.
- Levels 05–06 add Docker Compose, GitHub Actions and trace inspection. Use disposable local data and synthetic users. Keep company code, tokens and customer details out of the portfolio.

## Complete roadmap

### 01 · [Web and Language Foundations](Level-01-Web-and-Language-Foundations/00-Level-Guide.md)

Build an accessible ticket inbox from browser primitives and explain what executes where.

Beginner · 30 h · 10 lessons · Requires Browser and editor only.

- Phase 01 · [Web platform](Level-01-Web-and-Language-Foundations/Phase-01-Lesson-01-HTTP-and-the-browser.md) · 12 h
- Phase 02 · [JavaScript runtime](Level-01-Web-and-Language-Foundations/Phase-02-Lesson-01-Values-scope-and-coercion.md) · 18 h

### 02 · [TypeScript and Angular Essentials](Level-02-TypeScript-and-Angular-Essentials/00-Level-Guide.md)

Turn the inbox into a typed component tree with a reproducible build.

Beginner to intermediate · 36 h · 9 lessons · Requires Level 01 inbox and async JavaScript.

- Phase 01 · [Toolchain and types](Level-02-TypeScript-and-Angular-Essentials/Phase-01-Lesson-01-Git-npm-and-modules.md) · 16 h
- Phase 02 · [Component design](Level-02-TypeScript-and-Angular-Essentials/Phase-02-Lesson-01-Templates-binding-and-control-flow.md) · 20 h

### 03 · [Angular Application Engineering](Level-03-Angular-Application-Engineering/00-Level-Guide.md)

Build a routed editor with predictable asynchronous behavior and automated checks.

Intermediate · 50 h · 10 lessons · Requires Level 02 board, typed models and injection.

- Phase 01 · [Navigation and forms](Level-03-Angular-Application-Engineering/Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md) · 20 h
- Phase 02 · [Reactive data and state](Level-03-Angular-Application-Engineering/Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md) · 20 h
- Phase 03 · [Component and integration tests](Level-03-Angular-Application-Engineering/Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md) · 10 h

### 04 · [Node.js APIs and PostgreSQL](Level-04-Node-js-APIs-and-PostgreSQL/00-Level-Guide.md)

Implement and test a persistent ticket API with explicit failure semantics.

Intermediate to advanced · 45 h · 9 lessons · Requires Level 03 HTTP contracts and JavaScript promises.

- Phase 01 · [Node runtime](Level-04-Node-js-APIs-and-PostgreSQL/Phase-01-Lesson-01-Node-modules-configuration-and-files.md) · 20 h
- Phase 02 · [API implementation](Level-04-Node-js-APIs-and-PostgreSQL/Phase-02-Lesson-01-Express-routing-middleware-and-validation.md) · 10 h
- Phase 03 · [Relational data](Level-04-Node-js-APIs-and-PostgreSQL/Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md) · 15 h

### 05 · [Enterprise Engineering and Architecture](Level-05-Enterprise-Engineering-and-Architecture/00-Level-Guide.md)

Make explicit decisions about rendering, trust, consistency, delivery and operational cost.

Advanced · 78 h · 13 lessons · Requires Levels 01–04 and a working ticket API.

- Phase 01 · [Rendering and scale](Level-05-Enterprise-Engineering-and-Architecture/Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md) · 24 h
- Phase 02 · [Trust boundaries](Level-05-Enterprise-Engineering-and-Architecture/Phase-02-Lesson-01-Identity-sessions-and-authorization.md) · 18 h
- Phase 03 · [Architecture and operations](Level-05-Enterprise-Engineering-and-Architecture/Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md) · 36 h

### 06 · [Capstone and Interview Preparation](Level-06-Capstone-and-Interview-Preparation/00-Level-Guide.md)

Ship a defensible portfolio system and explain it under interview conditions.

Advanced synthesis · 52 h · 7 lessons · Requires Level 05 readiness lab and evidence from earlier projects.

- Phase 01 · [DeskOps delivery](Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-sizing-and-design-decisions.md) · 40 h
- Phase 02 · [Technical interview rounds](Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-01-JavaScript-and-TypeScript-coding-screen.md) · 12 h

## Project milestones

- [ ] **[Ticket inbox](Level-01-Web-and-Language-Foundations/00-Level-Guide.md)** — A keyboard user can filter a local ticket list and recover from an unavailable data source.
- [ ] **[Typed triage board](Level-02-TypeScript-and-Angular-Essentials/00-Level-Guide.md)** — Agents can select, count and reassign tickets without mutating a sibling view.
- [ ] **[Search and editing console](Level-03-Angular-Application-Engineering/00-Level-Guide.md)** — A deep link opens the right ticket. Invalid writes are blocked, stale results never win and a failed search can recover.
- [ ] **[Ticket service](Level-04-Node-js-APIs-and-PostgreSQL/00-Level-Guide.md)** — Create, list and close tickets with validated inputs, database constraints and a repeatable integration test.
- [ ] **[Production readiness lab](Level-05-Enterprise-Engineering-and-Architecture/00-Level-Guide.md)** — Demonstrate tenant isolation, measure a performance change and rehearse rollback in a local environment.
- [ ] **[DeskOps capstone](Level-06-Capstone-and-Interview-Preparation/00-Level-Guide.md)** — From a clean checkout demonstrate tenant-safe triage, concurrent edits, reliable notifications, a recoverable release and a measured design review.

## Job-switch rehearsal

1. After each lesson, answer the question aloud before consulting the sample. Use 30 seconds for the decision, two minutes for the mechanism and example, then five for the architecture, failure mode and evidence.
2. At each phase boundary, redo one exercise without notes and explain a wrong prediction. Revisit weak topics after one day, one week and one month.
3. Each week alternate a timed coding problem with a debugging exercise. State input constraints, complexity, edge cases and how you verified the fix.
4. Keep an evidence log in the relevant lesson. Distinguish work you owned, contributions you shared, decisions you observed and portfolio exercises. Never turn a training target into a production achievement.
5. Finish with a design round and three honest experience stories. Explain user impact, your exact action, verification and what you would improve. If no metric was collected, describe the observable result and how you would measure it next time.

## Capstone architecture

```mermaid
flowchart LR
  U[Agent] --> UI[Angular console]
  UI --> API[Node and Express]
  API --> A[Session and tenant policy]
  A --> S[Ticket service]
  S --> DB[(PostgreSQL)]
  DB --> R[Outbox relay]
  R --> N[Notification consumer]
  N --> UI
```

Keep the current record, history and publication intent in one transaction. Treat a live event as a reason to refresh authorized state. The final project guide and delivery lessons contain the workload, schema, failure drills and release criteria.
