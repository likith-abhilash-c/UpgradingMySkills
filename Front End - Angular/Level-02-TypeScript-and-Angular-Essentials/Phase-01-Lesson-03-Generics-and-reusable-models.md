# 02.01.03 · Generics and reusable models

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-TypeScript-contracts-and-narrowing.md) · [Next Lesson](Phase-01-Lesson-04-Angular-CLI-and-bootstrap.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [TypeScript contracts and narrowing](Phase-01-Lesson-02-TypeScript-contracts-and-narrowing.md)

## The problem

Several list screens copy pagination logic and lose item types.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

A generic parameter expresses a relationship across inputs and outputs.

A constraint states the minimum capabilities a function needs. keyof produces known keys, indexed access retrieves value types and mapped utilities such as Pick and Partial transform shapes. Readonly is a compile-time restriction and generally shallow.

## Worked example

Use a strict TypeScript scratch file. The example models the relevant contract independently of a full application.

```ts
type Page<T> = { items: readonly T[]; total: number };
function field<T, K extends keyof T>(x:T, key:K): T[K] {
  return x[key];
}
const id = field({id:7,title:'Fix'}, 'id');
```

### Predict, then check

id is inferred as number. Requesting an unknown key fails compilation. Page`<Ticket>` retains ticket fields without duplicating the envelope.

## Troubleshooting drill

Partial`<Ticket>` permits ID changes and empty updates. Limit editable keys and enforce required changes at runtime. Avoid a generic if no type relationship is preserved.

## Practical assignment · Typed triage board

Create Page`<T>`, a mapPage`<T,U>` preserving total and an edit DTO using Partial and Pick. Compile an invalid field name with an expected-error assertion. Test mapping an empty page.

## Interview rehearsal

**Why prefer T to any here?**

**30 seconds** — T retains the caller's type through the function. any loses that relationship and allows unsafe operations inside and outside the function.

**Two-minute answer outline** — The key constraint prevents misspelled properties and the indexed return type keeps id numeric. A return type of unknown would force every caller to recover information the compiler already has.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would use a reusable page envelope for common pagination semantics while keeping feature-specific decoders separate. A generic abstraction earns its place when adding a second concrete model requires no unsafe casts.

**Interviewer follow-up** — How would you limit updates to editable fields?

## Reading path

- **🔴 Mandatory reading** · [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html) · 15 min
  - Focus on constraints. For interviews, be ready to preserve relationships between types.

- **🟡 Recommended reading** · [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) · 12 min
  - Focus on functions and object types. For interviews, be ready to express a data contract.

- **🟢 Advanced and optional reading** · [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · 20 min
  - Focus on guards and control flow. For interviews, be ready to refine unknown values.

## Quick revision and self-check

> A generic parameter expresses a relationship across inputs and outputs. T retains the caller's type through the function. any loses that relationship and allows unsafe operations inside and outside the function.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-TypeScript-contracts-and-narrowing.md) · [Next Lesson](Phase-01-Lesson-04-Angular-CLI-and-bootstrap.md)
