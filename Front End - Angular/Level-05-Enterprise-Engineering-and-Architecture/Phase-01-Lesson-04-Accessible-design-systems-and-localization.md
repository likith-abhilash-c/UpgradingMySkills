# 05.01.04 · Accessible design systems and localization

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-SSR-prerendering-and-hydration.md) · [Next Lesson](Phase-02-Lesson-01-Identity-sessions-and-authorization.md)

**⬜ Not Started** · Advanced · 6 h including practice · Medium interview priority

**Prerequisite** — [SSR prerendering and hydration](Phase-01-Lesson-03-SSR-prerendering-and-hydration.md)

## The problem

A shared status badge uses color alone and breaks with translated labels.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

A design system combines public component contracts, tokens, interaction rules and tests.

Angular emulated encapsulation scopes component selectors but inherited properties and custom properties still cross boundaries. Use semantic HTML and persistent focus cues. Mark messages for translation, preserve interpolation context and let locale-aware pipes format dates and numbers.

## Worked example

Use this fragment in an Angular component template with the fields described below.

```html
<section aria-labelledby="summary">
 <h2 id="summary" i18n>Queue summary</h2>
 <p role="status" i18n>Open tickets: {{ count() }}</p>
 <button type="button" (click)="refresh()" i18n>Refresh</button>
</section>
```

### Predict, then check

With a count signal and refresh method the label remains meaningful without color. The live region can announce updates without moving focus. The fixed ID assumes one instance per document.

## Troubleshooting drill

Repeated IDs confuse associations. Inspect accessible names in a page with two instances. Avoid overflow from fixed widths. Frequent live region updates overwhelm users. Respect reduced-motion settings for enter and leave effects.

## Practical assignment · Production readiness lab

Extract messages with ng extract-i18n in a localization-ready app. Test a long translation, RTL layout, keyboard use and zoom. Package a badge and a button with documented inputs and CSS custom properties.

## Interview rehearsal

**How do you evolve shared components safely?**

**30 seconds** — Publish a small supported API, test accessibility and consumers, document migrations and phase out obsolete inputs. Avoid relying on child DOM selectors that may change.

**Two-minute answer outline** — I want a visible label, an accessible name and a predictable focus path. A translated label twice as long is a useful test of whether a component has assumed a fixed content width.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would publish component semantics, theme tokens and keyboard behavior alongside examples. Automated checks would cover basic roles, and manual tests would cover announcements, reduced motion and translated layouts.

**Interviewer follow-up** — What should happen to focus after a modal closes?

## Reading path

- **🔴 Mandatory reading** · [Accessibility](https://angular.dev/best-practices/a11y) · 15 min
  - Focus on ARIA and focus. For interviews, be ready to verify keyboard journeys.

- **🟡 Recommended reading** · [Internationalization](https://angular.dev/guide/i18n) · 12 min
  - Focus on translation workflow. For interviews, be ready to prepare localized text.

- **🟢 Advanced and optional reading** · [Styling](https://angular.dev/guide/components/styling) · 20 min
  - Focus on encapsulation. For interviews, be ready to scope component styling.

- **🟢 Advanced and optional reading** · [Enter and Leave animations](https://angular.dev/guide/animations) · 15 min
  - Focus on enter and leave. For interviews, be ready to reason about motion.

## Quick revision and self-check

> A design system combines public component contracts, tokens, interaction rules and tests. Publish a small supported API, test accessibility and consumers, document migrations and phase out obsolete inputs. Avoid relying on child DOM selectors that may change.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-SSR-prerendering-and-hydration.md) · [Next Lesson](Phase-02-Lesson-01-Identity-sessions-and-authorization.md)
