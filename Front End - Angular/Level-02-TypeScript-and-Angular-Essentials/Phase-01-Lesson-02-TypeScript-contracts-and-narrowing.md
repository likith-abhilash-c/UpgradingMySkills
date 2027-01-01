# 02.01.02 · TypeScript contracts and narrowing

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Git-npm-and-modules.md) · [Next Lesson](Phase-01-Lesson-03-Generics-and-reusable-models.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [Git npm and modules](Phase-01-Lesson-01-Git-npm-and-modules.md)

## The problem

A successful response lacks a ticket ID at runtime.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

TypeScript checks assignability structurally.

Interfaces describe object shapes. Type aliases also name unions and intersections. Optional properties may be absent. With strict null checks, code must handle absent values. unknown requires evidence before use. any bypasses checks. Type annotations disappear during compilation, so assertions cannot validate JSON.

## Worked example

Use a strict TypeScript scratch file. The example models the relevant contract independently of a full application.

```ts
interface Ticket { id: number; title: string }
function valid(x: unknown): x is Ticket {
  return typeof x === 'object' && x !== null &&
    'id' in x && typeof x.id === 'number' &&
    'title' in x && typeof x.title === 'string';
}
```

### Predict, then check

Inside if (valid(value)) the compiler permits value.title. The runtime checks justify the predicate for these fields. They still admit NaN and blank titles. Business constraints are a separate decision.

## Troubleshooting drill

A dishonest type predicate compiles. Test it with null, arrays, empty fields and misleading shapes. Avoid casting a response as Ticket to silence errors.

## Practical assignment · Typed triage board

Use the TypeScript playground or local strict compiler. Parse unknown JSON, require a safe positive integer and nonblank title, and return a discriminated union of success and failure. Handle both branches.

## Interview rehearsal

**How does narrowing work?**

**30 seconds** — Control-flow analysis refines possible types using checks such as typeof, equality and discriminant fields. A never assignment can expose an unhandled union member.

**Two-minute answer outline** — I treat a network value as unknown and progressively establish the fields I rely on. TypeScript then helps inside that branch. A type assertion alone would leave the same runtime value untouched.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would decode once in the data adapter and expose a typed result to the UI. I would distinguish an upstream contract change from a legitimate empty result and retain redacted diagnostics for the former.

**Interviewer follow-up** — Can a user-defined type guard be wrong?

## Reading path

- **🔴 Mandatory reading** · [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) · 15 min
  - Focus on functions and object types. For interviews, be ready to express a data contract.

- **🟡 Recommended reading** · [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · 12 min
  - Focus on guards and control flow. For interviews, be ready to refine unknown values.

- **🟢 Advanced and optional reading** · [TypeScript: TS Playground - An online editor for exploring TypeScript and JavaScript](https://www.typescriptlang.org/play/) · 20 min
  - Focus on compiler settings. For interviews, be ready to inspect type errors.

## Quick revision and self-check

> TypeScript checks assignability structurally. Control-flow analysis refines possible types using checks such as typeof, equality and discriminant fields. A never assignment can expose an unhandled union member.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Git-npm-and-modules.md) · [Next Lesson](Phase-01-Lesson-03-Generics-and-reusable-models.md)
