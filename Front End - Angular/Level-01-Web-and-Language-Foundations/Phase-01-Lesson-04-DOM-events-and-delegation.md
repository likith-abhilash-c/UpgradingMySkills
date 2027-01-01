# 01.01.04 · DOM events and delegation

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-CSS-cascade-and-responsive-layout.md) · [Next Lesson](Phase-02-Lesson-01-Values-scope-and-coercion.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [CSS cascade and responsive layout](Phase-01-Lesson-03-CSS-cascade-and-responsive-layout.md)

## The problem

One handler should support rows added after the initial render.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

The DOM is the browser's object tree.

An event travels through capture to its target and may bubble back. target identifies the original element, currentTarget the listener owner. Delegation uses a stable ancestor, reducing listener setup. preventDefault cancels a cancelable default action. stopPropagation affects traversal.

## Worked example

Use a local HTML document.

```html
<div id="list"><button data-id="7"><span>Open</span></button></div>
<script>
document.querySelector('#list').addEventListener('click', e => {
  const b = e.target.closest('button[data-id]');
  if (b && e.currentTarget.contains(b)) console.log(b.dataset.id);
});
</script>
```

### Predict, then check

Clicking the span prints the string 7. closest walks upward to the button. A new button in the same container uses the existing listener.

## Troubleshooting drill

Reading target.dataset directly loses nested clicks. Log target and currentTarget together. A listener below the container can also stop bubbling.

## Practical assignment · Ticket inbox

Insert a second button using createElement and textContent. Verify both keyboard activation and nested clicks log exactly once. Click whitespace and expect silence.

## Interview rehearsal

**Can every event be delegated this way?**

**30 seconds** — Bubbling click works. For focus I can use focusin or a capture listener. I check propagation semantics first.

**Two-minute answer outline** — I can prove delegation by adding a new row after listener registration. The listener still receives a bubbling event because the propagation path includes its ancestor.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I keep a listener at the feature boundary, resolve the intended action from a contained button and validate its ID before updating state. On teardown I release the listener if its owner outlives the view.

**Interviewer follow-up** — What happens when a nested handler calls stopPropagation?

## Reading path

- **🔴 Mandatory reading** · [Event bubbling - Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling) · 15 min
  - Focus on target and bubbling. For interviews, be ready to delegate events.

- **🟡 Recommended reading** · [label HTML label element - HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label) · 12 min
  - Focus on explicit association. For interviews, be ready to test a control name.

- **🟢 Advanced and optional reading** · [Functions - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions) · 20 min
  - Focus on scope and closures. For interviews, be ready to identify retained bindings.

## Quick revision and self-check

> The DOM is the browser's object tree. Bubbling click works. For focus I can use focusin or a capture listener. I check propagation semantics first.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-CSS-cascade-and-responsive-layout.md) · [Next Lesson](Phase-02-Lesson-01-Values-scope-and-coercion.md)
