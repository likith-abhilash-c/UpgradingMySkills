# 04.01.01 · Node modules configuration and files

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Angular-Application-Engineering/Phase-03-Lesson-02-Browser-automation-and-accessibility.md) · [Next Lesson](Phase-01-Lesson-02-Node-event-loop-and-worker-pool.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Browser automation and accessibility](../Level-03-Angular-Application-Engineering/Phase-03-Lesson-02-Browser-automation-and-accessibility.md)

## The problem

A script works locally but cannot find a fixture in CI.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

Node executes JavaScript outside the browser and supplies process, filesystem and networking APIs.

.mjs explicitly selects ES modules, .cjs selects CommonJS and package type governs typical .js usage. import.meta.url identifies the current module. A relative path string often resolves from process.cwd(). Environment variables are strings or absent. Validate configuration before accepting traffic.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import {readFile} from 'node:fs/promises';
const file = new URL('./tickets.json',import.meta.url);
const rows = JSON.parse(await readFile(file,'utf8'));
if (!Array.isArray(rows)) throw Error('Invalid fixture');
console.log(rows.length);
```

### Predict, then check

Save as read.mjs beside tickets.json containing []. Run node read.mjs. The output is 0 even when invoking via another working directory. Top-level await works in this module context.

## Troubleshooting drill

ENOENT points to path or packaging. Log the resolved nonsecret path and current directory. A syntax error during parsing instead indicates invalid content. Do not log whole customer files.

## Practical assignment · Ticket service

Create a separate api folder with npm init -y. Read PORT with a default, reject invalid integer ranges and load fixtures from two working directories. Add start and test scripts.

## Interview rehearsal

**What changes when migrating require to import?**

**30 seconds** — Check package type, explicit file extensions, default versus named exports and module-relative paths. Migrate a boundary at a time with tests for consumers.

**Two-minute answer outline** — A relative path passed to readFile depends on where the process started. Building a file URL from import.meta.url makes a packaged fixture relative to its module.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would validate required configuration at startup, inject it into services and keep secrets out of client bundles. A CI run from another working directory catches accidental dependencies on a developer's terminal.

**Interviewer follow-up** — When would a working-directory-relative path be intentional?

## Reading path

- **🔴 Mandatory reading** · [Modules: ECMAScript modules](https://nodejs.org/api/esm.html) · 15 min
  - Focus on enabling modules. For interviews, be ready to resolve local imports.

- **🟡 Recommended reading** · [File system](https://nodejs.org/api/fs.html) · 12 min
  - Focus on promise API. For interviews, be ready to read files asynchronously.

- **🟢 Advanced and optional reading** · [Node.js — Node.js Releases](https://nodejs.org/en/about/previous-releases) · 20 min
  - Focus on release phases. For interviews, be ready to choose a supported LTS line.

## Quick revision and self-check

> Node executes JavaScript outside the browser and supplies process, filesystem and networking APIs. Check package type, explicit file extensions, default versus named exports and module-relative paths. Migrate a boundary at a time with tests for consumers.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Angular-Application-Engineering/Phase-03-Lesson-02-Browser-automation-and-accessibility.md) · [Next Lesson](Phase-01-Lesson-02-Node-event-loop-and-worker-pool.md)
