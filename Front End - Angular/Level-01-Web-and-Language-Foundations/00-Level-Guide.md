# Level 01 · Web and Language Foundations

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-HTTP-and-the-browser.md)

**Beginner** · 30 hours · 0 / 10 completed · 🟡 In Progress

**Prerequisites** — Browser and editor only.

## Learning objective

Build an accessible ticket inbox from browser primitives and explain what executes where.

## Project · Ticket inbox

A keyboard user can filter a local ticket list and recover from an unavailable data source.

```text
Document request -> HTML -> DOM and scripts -> data request -> list or recovery
```

Develop the project incrementally through the assignments below. Keep a runnable checkpoint at each phase boundary.

**Acceptance test** — Use the keyboard only, then simulate a malformed response. Preserve the search term and expose retry.

## Phase 01 · Web platform

- [ ] [01 · HTTP and the browser](Phase-01-Lesson-01-HTTP-and-the-browser.md) · 🟡 In Progress · 3 h · High interview priority
- [ ] [02 · Semantic HTML and accessible forms](Phase-01-Lesson-02-Semantic-HTML-and-accessible-forms.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [03 · CSS cascade and responsive layout](Phase-01-Lesson-03-CSS-cascade-and-responsive-layout.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [04 · DOM events and delegation](Phase-01-Lesson-04-DOM-events-and-delegation.md) · ⬜ Not Started · 3 h · High interview priority

**Phase demonstration** — Insert a second button using createElement and textContent. Verify both keyboard activation and nested clicks log exactly once. Click whitespace and expect silence.

## Phase 02 · JavaScript runtime

- [ ] [01 · Values scope and coercion](Phase-02-Lesson-01-Values-scope-and-coercion.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [02 · Functions closures and this](Phase-02-Lesson-02-Functions-closures-and-this.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [03 · Objects prototypes and immutable updates](Phase-02-Lesson-03-Objects-prototypes-and-immutable-updates.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [04 · Collections and interview algorithms](Phase-02-Lesson-04-Collections-and-interview-algorithms.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [05 · Event loop promises and async await](Phase-02-Lesson-05-Event-loop-promises-and-async-await.md) · ⬜ Not Started · 3 h · High interview priority
- [ ] [06 · Fetch JSON and error boundaries](Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md) · ⬜ Not Started · 3 h · High interview priority

**Phase demonstration** — Finish the inbox with loading, empty, populated and error views. Use data URLs for [], malformed JSON and two rows. Render with textContent. Add a retry control and cancel superseded requests.

## Interview readiness · unassessed

- [ ] Can every event be delegated this way? [Review the answer](Phase-01-Lesson-04-DOM-events-and-delegation.md)
- [ ] How do you avoid a late result replacing a newer search? [Review the answer](Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md)

- [ ] Demonstrate the project acceptance test and explain one failed approach.
- [ ] Explain what you owned, what a teammate would review and what remains untested.

Score each question 0 for unable, 1 for a definition or 2 for a correct explanation with evidence. Revisit any score below 2 before the mock round. Track project completion separately in the master index.

[Master Index](../00-Start-Here.md)
