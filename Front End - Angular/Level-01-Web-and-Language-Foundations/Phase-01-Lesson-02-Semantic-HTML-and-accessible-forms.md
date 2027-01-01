# 01.01.02 · Semantic HTML and accessible forms

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-HTTP-and-the-browser.md) · [Next Lesson](Phase-01-Lesson-03-CSS-cascade-and-responsive-layout.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [HTTP and the browser](Phase-01-Lesson-01-HTTP-and-the-browser.md)

## The problem

An agent must submit a ticket without a mouse.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

HTML gives controls meaning and native behavior.

A form groups successful named controls for submission. An id associates a label, a name determines the submitted key and a value supplies its data. A button inside a form normally submits unless its type says otherwise. Native controls carry keyboard and focus behavior that a styled div lacks.

## Worked example

Use a local HTML document.

```html
<form method="get">
  <label for="q">Search tickets</label>
  <input id="q" name="term" required>
  <button>Search</button>
</form>
```

### Predict, then check

Selecting the label focuses the input. Enter on a nonempty value submits a query named term. Empty submission triggers browser validation. GET exposes search terms in history, so keep sensitive data out.

## Troubleshooting drill

A placeholder disappears during entry. Check the accessible name in the accessibility tree, then try clicking the label. Duplicate IDs can focus the wrong row.

## Practical assignment · Ticket inbox

Save as index.html. Add a fieldset of status choices, a reset button and visible focus styles. Submit with Enter and verify the query includes both names. Repeat with empty search.

## Interview rehearsal

**Why validate on the server too?**

**30 seconds** — The browser improves feedback. A caller can send arbitrary HTTP, so the server validates shape, length and permissions independently.

**Two-minute answer outline** — I can change an input's id without changing its submitted key if I update the label too. Removing its name breaks submission even if it still looks correct.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would make the form usable with native submission first, then add enhanced feedback. I would test keyboard order, announced errors and the actual request payload. The API would repeat the domain checks.

**Interviewer follow-up** — How do disabled and readonly controls differ on submission?

## Reading path

- **🔴 Mandatory reading** · [label HTML label element - HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label) · 15 min
  - Focus on explicit association. For interviews, be ready to test a control name.

- **🟡 Recommended reading** · [Forms and buttons in HTML - Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_forms) · 12 min
  - Focus on submission and buttons. For interviews, be ready to predict form behavior.

- **🟢 Advanced and optional reading** · [Event bubbling - Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling) · 20 min
  - Focus on target and bubbling. For interviews, be ready to delegate events.

## Quick revision and self-check

> HTML gives controls meaning and native behavior. The browser improves feedback. A caller can send arbitrary HTTP, so the server validates shape, length and permissions independently.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-HTTP-and-the-browser.md) · [Next Lesson](Phase-01-Lesson-03-CSS-cascade-and-responsive-layout.md)
