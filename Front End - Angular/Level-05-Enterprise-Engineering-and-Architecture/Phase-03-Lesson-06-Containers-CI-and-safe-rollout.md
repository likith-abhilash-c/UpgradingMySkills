# 05.03.06 · Containers CI and safe rollout

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-05-Observability-and-incident-response.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-sizing-and-design-decisions.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Observability and incident response](Phase-03-Lesson-05-Observability-and-incident-response.md)

## The problem

A deployment succeeds but deep links fail and old tabs request missing chunks.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Build immutable artifacts from a lockfile.

A multi-stage image separates build tools from runtime dependencies. Serve the Angular browser output with SPA fallback for application routes. Keep API paths distinct and retain old hashed assets during rollout. The Node service needs runtime configuration, readiness checks, bounded shutdown and compatible schema changes.

## Worked example

Save as Dockerfile in the API build context.

```dockerfile
FROM node:24-bookworm-slim AS deps
WORKDIR /srv
COPY package*.json ./
RUN npm ci --omit=dev
FROM node:24-bookworm-slim
WORKDIR /srv
COPY --from=deps /srv/node_modules ./node_modules
COPY --chown=node:node *.mjs ./
USER node
CMD ["node","server.mjs"]
```

### Predict, then check

This minimal API image assumes flat .mjs sources, a lockfile and server.mjs listening on a container-accessible interface. Include required subfolders explicitly in a real build. Exclude secrets from build context and pin reviewed digests for reproducibility.

## Troubleshooting drill

A container bound only to loopback is unreachable through published ports. Inspect readiness, mapped ports and logs. A successful static root with failed refresh suggests routing fallback. Never rewrite API 404s to HTML.

## Practical assignment · Production readiness lab

Complete the readiness lab. In CI run npm ci, type checks, tests, production build and browser smoke tests. Start a local stack, verify deep links, stage an additive migration, roll back the app and prove both versions read the schema.

## Interview rehearsal

**How would you roll out a breaking column rename?**

**30 seconds** — Expand with a compatible field, migrate readers and writers, backfill and verify, then remove the old field after the rollback window. Avoid coupling destructive changes to the first application release.

**Two-minute answer outline** — I build once, test the exact artifact and keep runtime configuration external. A successful health check still needs a deep-link and API smoke test to establish user-visible readiness.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would roll out a compatible schema change first, shift limited traffic, compare errors and latency and retain old chunks for existing tabs. My rollback test includes records created by the new release.

**Interviewer follow-up** — Why should a temporary database outage not necessarily fail liveness?

## Reading path

- **🔴 Mandatory reading** · [Building best practices](https://docs.docker.com/build/building/best-practices/) · 15 min
  - Focus on build stages. For interviews, be ready to reduce runtime contents.

- **🟡 Recommended reading** · [Building and testing Node.js - GitHub Docs](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs) · 12 min
  - Focus on build and test steps. For interviews, be ready to reproduce CI.

- **🟢 Advanced and optional reading** · [Deployment](https://angular.dev/tools/cli/deployment) · 20 min
  - Focus on routed apps. For interviews, be ready to support deep links.

## Quick revision and self-check

> Build immutable artifacts from a lockfile. Expand with a compatible field, migrate readers and writers, backfill and verify, then remove the old field after the rollback window. Avoid coupling destructive changes to the first application release.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-05-Observability-and-incident-response.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-sizing-and-design-decisions.md)
