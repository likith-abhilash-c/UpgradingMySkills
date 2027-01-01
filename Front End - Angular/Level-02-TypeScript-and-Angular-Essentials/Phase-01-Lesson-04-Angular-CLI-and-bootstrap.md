# 02.01.04 · Angular CLI and bootstrap

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Generics-and-reusable-models.md) · [Next Lesson](Phase-02-Lesson-01-Templates-binding-and-control-flow.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · Medium interview priority

**Prerequisite** — [Generics and reusable models](Phase-01-Lesson-03-Generics-and-reusable-models.md)

## The problem

A new contributor needs a running app and a way to trace startup.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

The CLI scaffolds a workspace and invokes a compiler and build system.

Angular compiles templates into rendering instructions. The browser loads an HTML host and the entry module. bootstrapApplication creates the application environment, resolves providers and instantiates the root component at its selector. A standalone component lists its template dependencies locally.

## Worked example

Run these commands in PowerShell in a disposable exercise project.

```powershell
node --version
npm --version
npx @angular/cli@22 new desk --routing --style=css --standalone --defaults
Set-Location desk
npm start
```

### Predict, then check

With a compatible runtime and network access the dev server prints a local address. Follow src/main.ts to the root class, its selector and the matching element in src/index.html. npm run build produces distribution artifacts.

## Troubleshooting drill

An unsupported Node warning is a dependency issue. Angular 22 requires a compatible patch line such as Node 24.15+ within 24.x. Check the matrix before installing. An unmatched host selector causes a separate bootstrap error.

## Practical assignment · Typed triage board

Create the workspace in a new parent directory. Replace the starter view with a heading. Trace the entry point, application config and root template, then run the production build and record its output path.

## Interview rehearsal

**What did NgModule do in older code?**

**30 seconds** — It grouped declarations, imports, exports and providers. Standalone components declare template dependencies directly. Existing module-based libraries can still be integrated.

**Two-minute answer outline** — I follow the script entry point to bootstrap, then match the root selector with the host in the HTML. A provider failure and a missing host happen at different stages.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would reproduce startup from a clean clone, record the compatible runtime and verify the optimized build independently of the development server. I would migrate older module features incrementally behind stable routes.

**Interviewer follow-up** — Why might a dev server work while deployed refresh fails?

## Reading path

- **🔴 Mandatory reading** · [Installation](https://angular.dev/installation) · 15 min
  - Focus on local setup. For interviews, be ready to create a workspace.

- **🟡 Recommended reading** · [Version compatibility](https://angular.dev/reference/versions) · 12 min
  - Focus on supported versions. For interviews, be ready to select compatible compiler and runtime.

- **🟢 Advanced and optional reading** · [Anatomy of components](https://angular.dev/guide/components) · 20 min
  - Focus on component metadata. For interviews, be ready to connect class and view.

## Quick revision and self-check

> The CLI scaffolds a workspace and invokes a compiler and build system. It grouped declarations, imports, exports and providers. Standalone components declare template dependencies directly. Existing module-based libraries can still be integrated.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Generics-and-reusable-models.md) · [Next Lesson](Phase-02-Lesson-01-Templates-binding-and-control-flow.md)
