# 02.01.01 · Git npm and modules

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Web-and-Language-Foundations/Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md) · [Next Lesson](Phase-01-Lesson-02-TypeScript-contracts-and-narrowing.md)

**⬜ Not Started** · Beginner to intermediate · 4 h including practice · High interview priority

**Prerequisite** — [Fetch JSON and error boundaries](../Level-01-Web-and-Language-Foundations/Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md)

## The problem

A teammate cannot reproduce your working build.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Typed triage board**.

## How it works

Git tracks snapshots.

The working tree holds edits, the index stages a proposed snapshot and a commit records it. A branch names a line of history. package.json declares acceptable dependency ranges and scripts. package-lock.json records resolutions. ES modules expose named or default bindings with explicit imports. Browser modules and Node resolution differ, so use the project build for package imports.

## Worked example

Run these commands in PowerShell in a disposable exercise project.

```powershell
git status
git diff
git add package.json package-lock.json
git diff --staged
```

### Predict, then check

In a Git project with both files these commands show unstaged edits, stage two manifests and show the proposed changes. Review before committing. npm ci in a disposable clone reinstalls locked dependencies and removes that clone's existing node_modules.

## Troubleshooting drill

When CI fails but local builds pass, compare Node versions, lockfile drift, case-sensitive import paths and npm flags. Inspect install scripts before trusting a package.

## Practical assignment · Typed triage board

Create a scratch Git repository with npm init -y and npm install --package-lock-only. Export a sum function from math.mjs and import it in demo.mjs. Ignore node_modules and secrets. Commit, clone locally, run npm ci and node demo.mjs.

## Interview rehearsal

**What is the difference between fetch and pull in Git?**

**30 seconds** — Fetch updates remote tracking information. Pull also integrates changes according to configuration. I inspect divergent histories and coordinate before rewriting shared work.

**Two-minute answer outline** — I compare the staged snapshot with the working tree, then check whether the manifest and lockfile agree. A clean install exposes dependencies that existed only on my laptop.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would pin runtime versions in CI, run a clean install and build from a fresh checkout. I would separate dependency upgrades into reviewable changes and document any install flags that affect resolution.

**Interviewer follow-up** — What does git diff omit after staging?

## Reading path

- **🔴 Mandatory reading** · [Git - Recording Changes to the Repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) · 15 min
  - Focus on staging and diff. For interviews, be ready to review a snapshot.

- **🟡 Recommended reading** · [npm-ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/) · 12 min
  - Focus on clean installs. For interviews, be ready to reproduce dependencies.

- **🟢 Advanced and optional reading** · [JavaScript modules - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) · 20 min
  - Focus on imports and exports. For interviews, be ready to describe module boundaries.

## Quick revision and self-check

> Git tracks snapshots. Fetch updates remote tracking information. Pull also integrates changes according to configuration. I inspect divergent histories and coordinate before rewriting shared work.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Web-and-Language-Foundations/Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md) · [Next Lesson](Phase-01-Lesson-02-TypeScript-contracts-and-narrowing.md)
