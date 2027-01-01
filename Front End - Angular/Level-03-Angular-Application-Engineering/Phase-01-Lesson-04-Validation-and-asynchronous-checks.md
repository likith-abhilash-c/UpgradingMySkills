# 03.01.04 · Validation and asynchronous checks

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Typed-reactive-forms.md) · [Next Lesson](Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Typed reactive forms](Phase-01-Lesson-03-Typed-reactive-forms.md)

## The problem

Two dates pass their individual checks but the closing date precedes opening.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

A synchronous validator returns an error map or null.

A group validator can compare siblings without overwriting child errors. Angular runs async validation after synchronous success. While awaiting a result the control can be PENDING. touched represents interaction and dirty normally records a user edit. Separate transport failure from an invalid domain value.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {ValidatorFn} from '@angular/forms';
export const ordered: ValidatorFn = group => {
 const a = group.get('start')?.value;
 const b = group.get('end')?.value;
 return a && b && a > b ? {order:true} : null;
};
```

### Predict, then check

Register with the group validators option. Fixed-width ISO calendar dates compare lexically in chronological order. Missing dates are left to required validators. Localized date strings would break this assumption.

## Troubleshooting drill

A submit condition checking only invalid can admit pending values. Require status VALID and guard the handler. Display the group error near both fields and associate help text with controls.

## Practical assignment · Search and editing console

Test equal dates, reversed dates and missing values. Add an asynchronous reference check on blur returning a completing observable or promise. Simulate an outage and provide retry.

## Interview rehearsal

**Can a uniqueness validator guarantee uniqueness?**

**30 seconds** — Two clients can both pass before either writes. A database constraint decides the race. Map its conflict response back to the form.

**Two-minute answer outline** — I attach an ordering rule to the group because it depends on both dates. I handle missing inputs separately and keep async validation pending until a definitive response arrives.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would use a lightweight client check for responsiveness, then validate again during the authoritative write. A server conflict should preserve the user's input and offer a way to correct it.

**Interviewer follow-up** — How would you handle an async validator that never completes?

## Reading path

- **🔴 Mandatory reading** · [Validate form input](https://angular.dev/guide/forms/form-validation) · 15 min
  - Focus on custom validators. For interviews, be ready to place errors correctly.

- **🟡 Recommended reading** · [Reactive forms](https://angular.dev/guide/forms/reactive-forms) · 12 min
  - Focus on grouping controls. For interviews, be ready to model an edit.

- **🟢 Advanced and optional reading** · [Strictly typed reactive forms](https://angular.dev/guide/forms/typed-forms) · 20 min
  - Focus on nullability. For interviews, be ready to predict reset values.

## Quick revision and self-check

> A synchronous validator returns an error map or null. Two clients can both pass before either writes. A database constraint decides the race. Map its conflict response back to the form.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Typed-reactive-forms.md) · [Next Lesson](Phase-02-Lesson-01-Observables-subscriptions-and-teardown.md)
