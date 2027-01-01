# 03.01.03 · Typed reactive forms

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Guards-resolvers-and-unsaved-changes.md) · [Next Lesson](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Guards resolvers and unsaved changes](Phase-01-Lesson-02-Guards-resolvers-and-unsaved-changes.md)

## The problem

Editing a nullable field produces a payload the API rejects.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

A FormControl holds a value and interaction status.

FormGroup names related controls and FormArray handles variable-length ordered controls. Reactive forms keep an explicit model. Template-driven forms build much of it through directives. Non-nullable controls reset to their initial values. Disabled children of an enabled group are omitted from value.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {FormControl,FormGroup,Validators} from '@angular/forms';
const form = new FormGroup({
 title:new FormControl('Fix',{nonNullable:true,validators:[Validators.required]}),
 id:new FormControl({value:7,disabled:true},{nonNullable:true})
});
console.log(form.value,form.getRawValue());
```

### Predict, then check

The first object has title only. The raw value includes id. Import ReactiveFormsModule and bind [formGroup]="form" with formControlName="title" when exposing form on a component.

## Troubleshooting drill

setValue expects a complete structure. patchValue can overlook missing keys. Log control paths and map an explicit write payload so hidden or disabled fields cannot silently become writable.

## Practical assignment · Search and editing console

Add a FormArray of tags, reset and remove controls. Submit only permitted fields on ngSubmit. Verify empty, reset and disabled behavior with assertions.

## Interview rehearsal

**When would you use a custom value accessor?**

**30 seconds** — When a reusable widget must cooperate with Angular forms. It bridges model writes, user changes, touched state and disabled state. Writing a model value must avoid echoing a user change.

**Two-minute answer outline** — I inspect both the group value and raw value. A disabled identifier may be intentionally excluded from one representation. I build a command explicitly from editable fields.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would separate the form model from the wire contract and reset from the last confirmed record. I would test partial updates and dynamically removed controls so stale values cannot leak into submission.

**Interviewer follow-up** — Why might reset produce null?

## Reading path

- **🔴 Mandatory reading** · [Reactive forms](https://angular.dev/guide/forms/reactive-forms) · 15 min
  - Focus on grouping controls. For interviews, be ready to model an edit.

- **🟡 Recommended reading** · [Strictly typed reactive forms](https://angular.dev/guide/forms/typed-forms) · 12 min
  - Focus on nullability. For interviews, be ready to predict reset values.

- **🟢 Advanced and optional reading** · [Binding dynamic text, properties and attributes](https://angular.dev/guide/templates/binding) · 20 min
  - Focus on properties and attributes. For interviews, be ready to choose a binding target.

## Quick revision and self-check

> A FormControl holds a value and interaction status. When a reusable widget must cooperate with Angular forms. It bridges model writes, user changes, touched state and disabled state. Writing a model value must avoid echoing a user change.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Guards-resolvers-and-unsaved-changes.md) · [Next Lesson](Phase-01-Lesson-04-Validation-and-asynchronous-checks.md)
