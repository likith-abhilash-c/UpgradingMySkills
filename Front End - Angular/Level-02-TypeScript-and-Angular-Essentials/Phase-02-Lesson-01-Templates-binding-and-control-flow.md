# 02.02.01 · Templates binding and control flow

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Angular-CLI-and-bootstrap.md) · [Next Lesson](Phase-02-Lesson-02-Inputs-outputs-and-projection.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [Angular CLI and bootstrap](Phase-01-Lesson-04-Angular-CLI-and-bootstrap.md)

## The problem

A filtered list must retain the correct row when order changes.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

Interpolation renders text.

Square brackets bind evaluated values to properties, event parentheses attach handlers and attr. targets attributes. A literal disabled="false" still supplies a boolean attribute. Built-in @if and @for create conditional and repeated views. A stable track key connects data identity with existing DOM and component instances.

## Worked example

Use this fragment in an Angular component template with the fields described below.

```html
@for (t of tickets; track t.id) {
  <button [disabled]="t.closed" (click)="select(t.id)">{{ t.title }}</button>
} @empty { <p>No tickets</p> }
```

### Predict, then check

With tickets = [{id:1,title:'Fix',closed:false}] and a select(id:number) method the button is enabled. Replacing tickets with [] renders the empty block. Interpolation treats a title as text.

## Troubleshooting drill

Tracking mutable lists by index can move local input state to another record. Focus a row and reorder while inspecting DOM identity. Duplicate keys also break identity.

## Practical assignment · Typed triage board

Create three typed rows and reverse their order. Disable closed rows and show the selected ID. Verify selection survives reorder and that a title containing markup remains text.

## Interview rehearsal

**How does two-way binding work?**

**30 seconds** — It combines a value binding with a change event. A model input supports that convention. For complex workflows I prefer explicit events so ownership stays visible.

**Two-minute answer outline** — I track the ticket ID because the same record can move. I can reveal an index bug by focusing a row, sorting the list and checking whether focus still corresponds to the same record.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would put durable selection in feature state keyed by ID and leave purely visual focus local. I would measure row creation and verify identity during sorting, filtering and replacement with fresh objects.

**Interviewer follow-up** — When is tracking by index reasonable?

## Reading path

- **🔴 Mandatory reading** · [Binding dynamic text, properties and attributes](https://angular.dev/guide/templates/binding) · 15 min
  - Focus on properties and attributes. For interviews, be ready to choose a binding target.

- **🟡 Recommended reading** · [Control flow](https://angular.dev/guide/templates/control-flow) · 12 min
  - Focus on tracking and empty blocks. For interviews, be ready to preserve list identity.

- **🟢 Advanced and optional reading** · [Anatomy of components](https://angular.dev/guide/components) · 20 min
  - Focus on component metadata. For interviews, be ready to connect class and view.

## Quick revision and self-check

> Interpolation renders text. It combines a value binding with a change event. A model input supports that convention. For complex workflows I prefer explicit events so ownership stays visible.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Angular-CLI-and-bootstrap.md) · [Next Lesson](Phase-02-Lesson-02-Inputs-outputs-and-projection.md)
