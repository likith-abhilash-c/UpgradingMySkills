# 01.02.02 · Functions closures and this

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Values-scope-and-coercion.md) · [Next Lesson](Phase-02-Lesson-03-Objects-prototypes-and-immutable-updates.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [Values scope and coercion](Phase-02-Lesson-01-Values-scope-and-coercion.md)

## The problem

Two inboxes unexpectedly share a page counter.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

A function closes over bindings in its lexical environment.

A returned function can keep those bindings alive after its creator returns. Each call to the factory creates a new environment. Regular function this depends on invocation. Arrows capture surrounding this. A closure is useful for private state but can retain large data through a long-lived listener.

## Worked example

Use a modern browser console or a scratch JavaScript module.

```js
function pager() {
  let page = 0;
  return () => ++page;
}
const a = pager(), b = pager();
console.log(a(), a(), b());
```

### Predict, then check

The result is 1 2 1. The first two calls share the same binding. The second factory call creates another binding.

## Troubleshooting drill

A loop using var creates one shared index for delayed callbacks. Compare the captured value with a let loop, which creates per-iteration bindings.

## Practical assignment · Ticket inbox

Implement a pager with next, reset and read methods sharing one private counter. Show that resetting one instance leaves the other untouched.

## Interview rehearsal

**Why can extracting obj.save break it?**

**30 seconds** — Calling the extracted regular function loses the receiver. A wrapper calling obj.save() or binding once preserves it. I retain that same callback for cleanup.

**Two-minute answer outline** — Both callbacks can have identical source code but different captured environments. I can demonstrate that by incrementing one pager twice and reading the other before its first increment.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would create state at the lifetime of its owner. A long-lived subscription retaining a callback can also retain its entire reachable draft. I would check disposal when a tab closes and compare memory after repeated opens.

**Interviewer follow-up** — Does a closure retain a frozen snapshot?

## Reading path

- **🔴 Mandatory reading** · [Functions - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions) · 15 min
  - Focus on scope and closures. For interviews, be ready to identify retained bindings.

- **🟡 Recommended reading** · [Grammar and types - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types) · 12 min
  - Focus on declarations and conversion. For interviews, be ready to predict coercion.

- **🟢 Advanced and optional reading** · [JavaScript execution model - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model) · 20 min
  - Focus on jobs and run-to-completion. For interviews, be ready to predict scheduling.

## Quick revision and self-check

> A function closes over bindings in its lexical environment. Calling the extracted regular function loses the receiver. A wrapper calling obj.save() or binding once preserves it. I retain that same callback for cleanup.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Values-scope-and-coercion.md) · [Next Lesson](Phase-02-Lesson-03-Objects-prototypes-and-immutable-updates.md)
