# 01.02.01 · Values scope and coercion

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-DOM-events-and-delegation.md) · [Next Lesson](Phase-02-Lesson-02-Functions-closures-and-this.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [DOM events and delegation](Phase-01-Lesson-04-DOM-events-and-delegation.md)

## The problem

Ticket count zero is displayed as unknown.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

Primitive values include string, number, boolean, bigint, symbol, undefined and null.

Objects carry identity. let and const have block scope and cannot be read before initialization. var is function scoped and its binding initially holds undefined. Strict equality avoids implicit type conversion. Logical OR falls back for all falsy values. Nullish coalescing only falls back for null and undefined.

## Worked example

Use a modern browser console or a scratch JavaScript module.

```js
const count = 0;
console.log(count || 'unknown', count ?? 'unknown');
console.log('0' === 0, Number('0') === 0);
```

### Predict, then check

The first line prints unknown and 0. The second prints false and true. Conversion belongs at an input boundary where invalid values can be rejected.

## Troubleshooting drill

Number('') produces 0. Inspect raw text and typeof, reject blank input before conversion and check Number.isFinite on the result.

## Practical assignment · Ticket inbox

Write parseCount for nonnegative integers. Table-test zero, blank text, null, negative numbers, fractions and numeric strings. Document whether whitespace is allowed.

## Interview rehearsal

**Can const protect a settings object?**

**30 seconds** — It prevents rebinding. Properties can still change. Object.freeze is shallow, so nested values need their own policy.

**Two-minute answer outline** — A fallback based on truthiness conflates a measured zero with missing information. I preserve zero, validate the boundary and give the view an explicit missing state.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would document whether the API omits an unknown count or sends null. I would test serialization and rendering together with zero, missing, invalid and large values so reporting cannot silently distort the data.

**Interviewer follow-up** — What changes if the incoming value is an empty string?

## Reading path

- **🔴 Mandatory reading** · [Grammar and types - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types) · 15 min
  - Focus on declarations and conversion. For interviews, be ready to predict coercion.

- **🟡 Recommended reading** · [Functions - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions) · 12 min
  - Focus on scope and closures. For interviews, be ready to identify retained bindings.

- **🟢 Advanced and optional reading** · [Working with objects - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects) · 20 min
  - Focus on properties and inheritance. For interviews, be ready to distinguish own and shared state.

## Quick revision and self-check

> Primitive values include string, number, boolean, bigint, symbol, undefined and null. It prevents rebinding. Properties can still change. Object.freeze is shallow, so nested values need their own policy.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-DOM-events-and-delegation.md) · [Next Lesson](Phase-02-Lesson-02-Functions-closures-and-this.md)
