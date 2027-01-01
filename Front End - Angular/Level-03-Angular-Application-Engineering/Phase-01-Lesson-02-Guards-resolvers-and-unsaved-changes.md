# 03.01.02 · Guards resolvers and unsaved changes

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md) · [Next Lesson](Phase-01-Lesson-03-Typed-reactive-forms.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Routes lazy loading and parameters](Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md)

## The problem

An editor loses changes when the agent follows another link.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

A canDeactivate guard receives the component being left.

canActivate can allow or redirect entry. Returning a URL tree lets the router manage redirection. canMatch returning false allows alternate matches. A resolver obtains critical data before activation and can delay navigation. Browser code is controlled by the user, so access must also be enforced on every API request.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {CanDeactivateFn} from '@angular/router';
interface Editable { dirty(): boolean }
export const leave: CanDeactivateFn<Editable> =
  editor => !editor.dirty() || window.confirm('Discard draft?');
```

### Predict, then check

Attach canDeactivate:[leave] to a browser editor implementing dirty(). Clean navigation short-circuits the confirmation. Cancel returns false and preserves the current route.

## Troubleshooting drill

A router guard does not protect a hard reload. Persist a safe draft where appropriate. A slow resolver can look like a frozen click. Observe navigation timing and handle failures explicitly.

## Practical assignment · Search and editing console

Test clean, dirty-cancel and dirty-accept paths. Add an access guard returning a sign-in URL tree and document how a denied API request still returns an error independently.

## Interview rehearsal

**Should every request go in a resolver?**

**30 seconds** — Only data required for a meaningful initial screen. Independent panels can load after entry with local retry and loading states.

**Two-minute answer outline** — A leave guard protects unsaved interaction state. An entry guard improves the user journey. Neither establishes server trust. A resolver adds another decision about whether navigation can wait for data.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would separate unsaved changes, authentication and resource permission. I would test revoked access during editing and keep a safe recovery path when the route can no longer load the record.

**Interviewer follow-up** — What is different about canMatch returning false?

## Reading path

- **🔴 Mandatory reading** · [Control route access with guards](https://angular.dev/guide/routing/route-guards) · 15 min
  - Focus on return types. For interviews, be ready to handle denied navigation.

- **🟡 Recommended reading** · [Route data resolvers](https://angular.dev/guide/routing/data-resolvers) · 12 min
  - Focus on resolver errors. For interviews, be ready to recover from failed navigation.

- **🟢 Advanced and optional reading** · [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · 20 min
  - Focus on deny by default. For interviews, be ready to enforce per-resource permissions.

## Quick revision and self-check

> A canDeactivate guard receives the component being left. Only data required for a meaningful initial screen. Independent panels can load after entry with local retry and loading states.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Routes-lazy-loading-and-parameters.md) · [Next Lesson](Phase-01-Lesson-03-Typed-reactive-forms.md)
