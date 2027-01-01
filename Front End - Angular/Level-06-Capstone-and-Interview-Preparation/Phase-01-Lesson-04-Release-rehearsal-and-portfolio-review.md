# 06.01.04 · Release rehearsal and portfolio review

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Resilient-UI-and-integration-evidence.md) · [Next Lesson](Phase-02-Lesson-01-JavaScript-and-TypeScript-coding-screen.md)

**⬜ Not Started** · Advanced synthesis · 10 h including practice · Medium interview priority

**Prerequisite** — [Resilient UI and integration evidence](Phase-01-Lesson-03-Resilient-UI-and-integration-evidence.md)

## The problem

A reviewer should reproduce the demo without access to company systems.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

A release candidate needs a pinned build, migrations, synthetic data, health checks, test results and recovery instructions.

Keep the static UI, API, database and relay separately observable. Readiness reflects ability to serve. Liveness should avoid triggering restart loops during a dependency incident. A rollback plan must account for data written by the new version.

## Worked example

Run these commands in PowerShell in a disposable exercise project.

```powershell
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail 30 api
```

### Predict, then check

Run in your local project with a compose file defining api, web, db and relay services. Validate syntax before starting. Inspect health and sanitized logs, then verify the application journey separately. A running container alone proves little.

## Troubleshooting drill

Cold database startup may race API initialization. Use readiness conditions and bounded retries. Compare image version, migration state and environment names. Keep secrets out of images, screenshots, commits and logs.

## Practical assignment · DeskOps capstone

Publish locally from a clean clone. Demonstrate sign-in, close, conflict, audit and relay recovery. Roll back one app release without losing history. Record median and p95 latency, sample size and test conditions. Prepare a README with setup, diagram, limitations and a three-minute demo.

## Interview rehearsal

**What evidence makes a portfolio claim credible?**

**30 seconds** — A runnable revision, repeatable tests, documented assumptions and a trace showing the failure and recovery. I describe the exercise as a personal project and report only measured results.

**Two-minute answer outline** — I want a reviewer to start from a clean checkout and reproduce the key journey using synthetic data. I record the exact revision and limitations so results have context.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would demonstrate the happy path and then stop the relay. The business write should remain durable and the backlog should drain on recovery. I would show the observed evidence and identify any untested deployment risks.

**Interviewer follow-up** — What if the previous application version cannot read newly written data?

## Reading path

- **🔴 Mandatory reading** · [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/) · 15 min
  - Focus on service definitions. For interviews, be ready to reproduce local startup.

- **🟡 Recommended reading** · [Building and testing Node.js - GitHub Docs](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs) · 12 min
  - Focus on build and test steps. For interviews, be ready to reproduce CI.

- **🟢 Advanced and optional reading** · [Google SRE - Blameless Postmortem for System Resilience](https://sre.google/sre-book/postmortem-culture/) · 20 min
  - Focus on incident review. For interviews, be ready to derive corrective actions.

## Quick revision and self-check

> A release candidate needs a pinned build, migrations, synthetic data, health checks, test results and recovery instructions. A runnable revision, repeatable tests, documented assumptions and a trace showing the failure and recovery. I describe the exercise as a personal project and report only measured results.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Resilient-UI-and-integration-evidence.md) · [Next Lesson](Phase-02-Lesson-01-JavaScript-and-TypeScript-coding-screen.md)
