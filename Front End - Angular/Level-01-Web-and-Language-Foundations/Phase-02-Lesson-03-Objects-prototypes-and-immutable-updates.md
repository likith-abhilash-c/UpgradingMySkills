# 01.02.03 · Objects prototypes and immutable updates

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Functions-closures-and-this.md) · [Next Lesson](Phase-02-Lesson-04-Collections-and-interview-algorithms.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [Functions closures and this](Phase-02-Lesson-02-Functions-closures-and-this.md)

## The problem

Editing a draft changes the original ticket before Save.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

An object maps keys to values.

A missing own property can resolve along its prototype chain. Class methods normally live on the prototype. Assignment copies a reference value. Spread copies enumerable own properties into a new object but nested references survive. Immutable updates copy the changed path while retaining untouched identities.

## Worked example

Use a modern browser console or a scratch JavaScript module.

```js
const old = {id:1, owner:{name:'Li'}};
const copy = {...old};
copy.owner.name = 'Jo';
const next = {...old, owner:{...old.owner, name:'Al'}};
console.log(old.owner.name, next.owner === old.owner);
```

### Predict, then check

The output is Jo false. The first write already changed the original. The second update creates a distinct owner but cannot undo the earlier mutation.

## Troubleshooting drill

Logging an object and expanding it later can show later state. Log a primitive snapshot at the write site. Inspect Object.hasOwn before trusting inherited keys.

## Practical assignment · Ticket inbox

Write rename(ticket,name). Assert original values stay unchanged, the owner identity changes and an untouched tags array retains identity.

## Interview rehearsal

**Why avoid deep copying every row?**

**30 seconds** — It increases allocation and discards useful reference equality. Copying the changed path supports cheap comparisons and avoids touching unrelated rows.

**Two-minute answer outline** — I compare identities at each level. Different root objects can still refer to the same owner. Copying the owner isolates edits while retaining unchanged tags.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would keep canonical rows separate from drafts and commit a replacement only after validation. Reference checks make incremental rendering cheap. I would test cancellation, nested editing and unchanged sibling identities.

**Interviewer follow-up** — What happens to prototype methods after object spread?

## Reading path

- **🔴 Mandatory reading** · [Working with objects - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects) · 15 min
  - Focus on properties and inheritance. For interviews, be ready to distinguish own and shared state.

- **🟡 Recommended reading** · [Functions - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions) · 12 min
  - Focus on scope and closures. For interviews, be ready to identify retained bindings.

- **🟢 Advanced and optional reading** · [Grammar and types - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types) · 20 min
  - Focus on declarations and conversion. For interviews, be ready to predict coercion.

## Quick revision and self-check

> An object maps keys to values. It increases allocation and discards useful reference equality. Copying the changed path supports cheap comparisons and avoids touching unrelated rows.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Functions-closures-and-this.md) · [Next Lesson](Phase-02-Lesson-04-Collections-and-interview-algorithms.md)
