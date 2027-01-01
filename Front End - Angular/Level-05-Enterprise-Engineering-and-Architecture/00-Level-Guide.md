# Level 05 · Enterprise Engineering and Architecture

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md)

**Advanced** · 78 hours · 0 / 13 completed · ⬜ Not Started

**Prerequisites** — Levels 01–04 and a working ticket API.

## Learning objective

Make explicit decisions about rendering, trust, consistency, delivery and operational cost.

## Project · Production readiness lab

Demonstrate tenant isolation, measure a performance change and rehearse rollback in a local environment.

```text
Browser -> origin -> API policy -> domain -> DB + outbox -> relay
```

Develop the project incrementally through the assignments below. Keep a runnable checkpoint at each phase boundary.

**Acceptance test** — Use synthetic tenants. Record a baseline, isolate a slow dependency and rehearse a compatible rollback.

## Phase 01 · Rendering and scale

- [ ] [01 · Change detection OnPush and zoneless Angular](Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [02 · Deferred views and Web Vitals](Phase-01-Lesson-02-Deferred-views-and-Web-Vitals.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [03 · SSR prerendering and hydration](Phase-01-Lesson-03-SSR-prerendering-and-hydration.md) · ⬜ Not Started · 6 h · Medium interview priority
- [ ] [04 · Accessible design systems and localization](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md) · ⬜ Not Started · 6 h · Medium interview priority

**Phase demonstration** — Extract messages with ng extract-i18n in a localization-ready app. Test a long translation, RTL layout, keyboard use and zoom. Package a badge and a button with documented inputs and CSS custom properties.

## Phase 02 · Trust boundaries

- [ ] [01 · Identity sessions and authorization](Phase-02-Lesson-01-Identity-sessions-and-authorization.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [02 · XSS CSRF and CORS](Phase-02-Lesson-02-XSS-CSRF-and-CORS.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [03 · Tenant isolation and policy tests](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md) · ⬜ Not Started · 6 h · High interview priority

**Phase demonstration** — Seed two tenants with the same local ticket ID. Alternate reads through a one-connection pool. Verify foreign data never appears and cross-tenant inserts fail. Repeat for export and cached results.

## Phase 03 · Architecture and operations

- [ ] [01 · Feature boundaries and modular monoliths](Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [02 · Caching validators and freshness](Phase-03-Lesson-02-Caching-validators-and-freshness.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [03 · Retries idempotency and deadlines](Phase-03-Lesson-03-Retries-idempotency-and-deadlines.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [04 · Outbox queues and live updates](Phase-03-Lesson-04-Outbox-queues-and-live-updates.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [05 · Observability and incident response](Phase-03-Lesson-05-Observability-and-incident-response.md) · ⬜ Not Started · 6 h · High interview priority
- [ ] [06 · Containers CI and safe rollout](Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md) · ⬜ Not Started · 6 h · High interview priority

**Phase demonstration** — Complete the readiness lab. In CI run npm ci, type checks, tests, production build and browser smoke tests. Start a local stack, verify deep links, stage an additive migration, roll back the app and prove both versions read the schema.

## Interview readiness · unassessed

- [ ] How do you evolve shared components safely? [Review the answer](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md)
- [ ] Where else can tenant information leak? [Review the answer](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md)
- [ ] How would you roll out a breaking column rename? [Review the answer](Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md)

- [ ] Demonstrate the project acceptance test and explain one failed approach.
- [ ] Explain what you owned, what a teammate would review and what remains untested.

Score each question 0 for unable, 1 for a definition or 2 for a correct explanation with evidence. Revisit any score below 2 before the mock round. Track project completion separately in the master index.

[Master Index](../00-Start-Here.md)
