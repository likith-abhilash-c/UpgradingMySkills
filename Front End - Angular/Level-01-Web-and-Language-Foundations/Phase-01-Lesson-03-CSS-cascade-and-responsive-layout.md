# 01.01.03 · CSS cascade and responsive layout

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Semantic-HTML-and-accessible-forms.md) · [Next Lesson](Phase-01-Lesson-04-DOM-events-and-delegation.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [Semantic HTML and accessible forms](Phase-01-Lesson-02-Semantic-HTML-and-accessible-forms.md)

## The problem

Long ticket subjects push action buttons outside the phone viewport.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

The cascade selects declarations by origin, importance, layer, specificity and order.

Inherited text styles differ from box properties. With border-box a declared width includes padding and borders. Flex distributes space along one main axis. Grid defines shared tracks in two dimensions. Intrinsic minimum sizes can prevent either layout from shrinking.

## Worked example

Apply these rules in a local stylesheet.

```css
* { box-sizing: border-box }
.queue { display:grid; gap:1rem; grid-template-columns:repeat(auto-fit,minmax(min(100%,18rem),1fr)) }
.ticket { display:flex; align-items:center; gap:.5rem }
.subject { min-width:0; overflow-wrap:anywhere; flex:1 }
```

### Predict, then check

The grid fits as many columns as the container allows. Inside a row, the subject uses remaining width and can wrap. The button keeps its intrinsic size when space permits.

## Troubleshooting drill

If a rule appears crossed out, inspect Computed and the winning selector. For overflow compare scrollWidth with clientWidth and toggle min-width on the flex child.

## Practical assignment · Ticket inbox

Create three article.ticket children of section.queue with a span.subject and button each. Test a 90-character word at 320 and 1024 CSS pixels and 200% zoom. Preserve keyboard order and avoid horizontal page scrolling.

## Interview rehearsal

**When would you choose Grid over Flexbox?**

**30 seconds** — For aligned columns across multiple rows I use shared grid tracks. For a toolbar driven by the widths of its children I use flex wrapping.

**Two-minute answer outline** — I start with the available width. A long unbroken word contributes a large intrinsic minimum. Letting the flex item shrink and allowing wrapping address different parts of that constraint.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would specify a minimum usable card width, allow the grid to choose columns and keep DOM order meaningful. I would test zoom and translations before adding breakpoint-specific overrides.

**Interviewer follow-up** — Why can a child overflow even with flex-shrink enabled?

## Reading path

- **🔴 Mandatory reading** · [Basic concepts of flexbox - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts) · 15 min
  - Focus on main axis and sizing. For interviews, be ready to explain item shrinkage.

- **🟡 Recommended reading** · [Basic concepts of grid layout - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Basic_concepts) · 12 min
  - Focus on tracks and gaps. For interviews, be ready to design responsive columns.

- **🟢 Advanced and optional reading** · [Introduction to the CSS cascade - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Introduction) · 20 min
  - Focus on precedence. For interviews, be ready to identify winning rules.

## Quick revision and self-check

> The cascade selects declarations by origin, importance, layer, specificity and order. For aligned columns across multiple rows I use shared grid tracks. For a toolbar driven by the widths of its children I use flex wrapping.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Semantic-HTML-and-accessible-forms.md) · [Next Lesson](Phase-01-Lesson-04-DOM-events-and-delegation.md)
