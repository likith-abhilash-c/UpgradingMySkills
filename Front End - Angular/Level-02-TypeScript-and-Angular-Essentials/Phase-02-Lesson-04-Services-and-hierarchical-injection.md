# 02.02.04 · Services and hierarchical injection

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-Signals-computed-state-and-effects.md) · [Next Lesson](Phase-02-Lesson-05-Lifecycle-directives-and-pipes.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [Signals computed state and effects](Phase-02-Lesson-03-Signals-computed-state-and-effects.md)

## The problem

Two tabs should have independent drafts but share a session.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

Dependency injection resolves a runtime token to a value through providers.

Angular searches eligible element injectors and then environment injectors. A root provider usually shares one instance per application. A component provider creates an instance for that component's scope. Interfaces vanish at runtime, so configuration often uses InjectionToken.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {Injectable,Component,inject,signal} from '@angular/core';
@Injectable() class Draft { text = signal(''); }
@Component({selector:'desk-editor',providers:[Draft],template:'{{draft.text()}}'})
export class Editor { draft = inject(Draft); }
```

### Predict, then check

Rendering two editors resolves two Draft instances. Moving provision to providedIn: 'root' and removing local providers makes both resolve the shared instance.

## Troubleshooting drill

Unexpected resets often indicate a shadowing provider. Log an instance identifier and inspect component creation. inject() called later in an arbitrary callback lacks an injection context. Capture the service during creation.

## Practical assignment · Typed triage board

Render two editors and add a button to set each draft. Compare local and root provision. Substitute a fake provider via useValue and describe which consumers see it.

## Interview rehearsal

**Why use a factory provider?**

**30 seconds** — It can derive configuration or choose an implementation from other injected values. A token separates the caller from construction and makes tests deterministic.

**Two-minute answer outline** — The same token can resolve to different instances because resolution begins near the consumer. Two local providers create two drafts even when both children request the same class.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would scope session state to the application and edits to the feature. I would verify editor disposal, account switching and provider overrides in tests to prevent stale or cross-account state.

**Interviewer follow-up** — Why can a TypeScript interface alone not act as a token?

## Reading path

- **🔴 Mandatory reading** · [Dependency Injection](https://angular.dev/guide/di) · 15 min
  - Focus on providing dependencies. For interviews, be ready to explain token resolution.

- **🟡 Recommended reading** · [Hierarchical injectors](https://angular.dev/guide/di/hierarchical-dependency-injection) · 12 min
  - Focus on resolution rules. For interviews, be ready to predict service lifetime.

- **🟢 Advanced and optional reading** · [NgModules](https://angular.dev/guide/ngmodules/overview) · 20 min
  - Focus on imports and declarations. For interviews, be ready to read older code.

## Quick revision and self-check

> Dependency injection resolves a runtime token to a value through providers. It can derive configuration or choose an implementation from other injected values. A token separates the caller from construction and makes tests deterministic.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-Signals-computed-state-and-effects.md) · [Next Lesson](Phase-02-Lesson-05-Lifecycle-directives-and-pipes.md)
