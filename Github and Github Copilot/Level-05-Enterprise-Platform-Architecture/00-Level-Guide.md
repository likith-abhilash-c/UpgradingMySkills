# Level 05 · Enterprise Platform Architecture

[Master index](../00-Start-Here.md) · ⬜ Not Started · Advanced · 24 hours

**Objective** — Design identity, governance and integration controls for multiple teams. Your deliverable is **A platform design for twenty engineering teams**.

**Prerequisites** — Level 4, HTTP request basics and familiarity with service identities. Enterprise changes are design exercises unless you have an authorized test tenant.

**Progress** — 0/9 lessons · 0/9 assignments · 0/1 project · Interview unassessed · No revision flags

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

## Phase 01 · Tenancy and governance

- [ ] ⬜ [37 · Cloud Server and migration strategy](Phase-01-Lesson-01-Cloud-Server-and-migration-strategy.md)
  - [ ] Lab evidence — Compare a managed tenant and self-hosted deployment for twenty teams with a regional source requirement and two operators.
- [ ] ⬜ [38 · SAML SCIM and managed users](Phase-01-Lesson-02-SAML-SCIM-and-managed-users.md)
  - [ ] Lab evidence — Draw separate sign-in and provisioning paths.
- [ ] ⬜ [39 · Teams rulesets and merge queues](Phase-01-Lesson-03-Teams-rulesets-and-merge-queues.md)
  - [ ] Lab evidence — Design read, write and admin access for developers, maintainers and platform owners.

**Checkpoint** — Two required jobs share a display name. Why is this operationally risky?

## Phase 02 · Scale and integration

- [ ] ⬜ [40 · Large repositories and recovery](Phase-02-Lesson-01-Large-repositories-and-recovery.md)
  - [ ] Lab evidence — Use a clean committed repository.
- [ ] ⬜ [41 · Runner isolation and capacity](Phase-02-Lesson-02-Runner-isolation-and-capacity.md)
  - [ ] Lab evidence — Build a capacity sheet with 2x peak traffic, a concurrency budget and a queue-time objective.
- [ ] ⬜ [42 · REST pagination and GitHub Apps](Phase-02-Lesson-03-REST-pagination-and-GitHub-Apps.md)
  - [ ] Lab evidence — Use GitHub CLI authenticated to your sandbox and substitute names.

**Checkpoint** — Your nightly inventory lists fewer repositories immediately after an installation change. Is deletion safe?

## Phase 03 · Platform reliability and AI governance

- [ ] ⬜ [43 · Webhooks queues and idempotency](Phase-03-Lesson-01-Webhooks-queues-and-idempotency.md)
  - [ ] Lab evidence — Use only a synthetic secret and payload.
- [ ] ⬜ [44 · Copilot policies seats and data handling](Phase-03-Lesson-02-Copilot-policies-seats-and-data-handling.md)
  - [ ] Lab evidence — Create a pilot for five engineers.
- [ ] ⬜ [45 · Audit metrics and rollout decisions](Phase-03-Lesson-03-Audit-metrics-and-rollout-decisions.md)
  - [ ] Lab evidence — Calculate the 20 percent median time reduction and one percentage point defect increase.

**Checkpoint** — A team doubled accepted lines while rework rose. What should leadership see?

## Project 05 · A platform design for twenty engineering teams

Allow 9 additional hours. Twenty teams need consistent governance with bounded operational cost.

**Deliverables** — Deliver an architecture diagram, identity matrix, migration inventory, runner sizing, App permissions, webhook retry contract and Copilot pilot policy. Choose one documented exception owner.

**Acceptance criteria** — Demonstrate a user transfer, duplicate delivery, delayed queue and model restriction in a tabletop review. Give a testable recovery objective and cost assumption for each hosting option.

- [ ] Implementation or explicitly labeled simulation reviewed
- [ ] Acceptance evidence captured, including one failure and recovery
- [ ] Project complete

## Interview readiness

The identity provider is down during an incident. Which operations still work and what preapproved recovery path is available?

Score each area from 0 to 2. Zero means unable to explain, one means prompted and two means independent with evidence. Assess mechanism, practical demonstration, troubleshooting and trade-offs. Aim for 7/8 with no zero. Mark 🔄 beside a weak lesson and revisit its worked case.

- [ ] Short explanation and two-minute follow-up delivered without notes
- [ ] Five-minute design defense includes a real limitation
- [ ] Level complete after checking all nine lessons

[Return to roadmap](../00-Start-Here.md)
