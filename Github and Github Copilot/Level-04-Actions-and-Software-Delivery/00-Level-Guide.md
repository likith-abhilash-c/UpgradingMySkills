# Level 04 · Actions and Software Delivery

[Master index](../00-Start-Here.md) · ⬜ Not Started · Advanced · 22 hours

**Objective** — Build, test and promote a traceable release with restricted permissions. Your deliverable is **A gated Python release pipeline**.

**Prerequisites** — Level 3 test suite and an Actions-enabled sandbox. Review YAML indentation and job logs.

**Progress** — 0/9 lessons · 0/9 assignments · 0/1 project · Interview unassessed · No revision flags

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

## Phase 01 · Continuous integration

- [ ] ⬜ [28 · Events jobs runners and steps](Phase-01-Lesson-01-Events-jobs-runners-and-steps.md)
  - [ ] Lab evidence — Use the Level 3 ticket files in a sandbox.
- [ ] ⬜ [29 · Matrices expressions and dependencies](Phase-01-Lesson-02-Matrices-expressions-and-dependencies.md)
  - [ ] Lab evidence — Set python-version in setup-python to ${{ matrix.python }}.
- [ ] ⬜ [30 · Artifacts caches and reproducibility](Phase-01-Lesson-03-Artifacts-caches-and-reproducibility.md)
  - [ ] Lab evidence — Use a fresh output name.

**Checkpoint** — A dependency cache saves 15 seconds of installation and takes 25 seconds to restore. Keep it?

## Phase 02 · Reusable and secure automation

- [ ] ⬜ [31 · Reusable workflows and composite actions](Phase-02-Lesson-01-Reusable-workflows-and-composite-actions.md)
  - [ ] Lab evidence — In ci.yml add a job with uses: ./.github/workflows/shared.yml and with: {version: '3.12'} at job scope.
- [ ] ⬜ [32 · Tokens secrets and trust boundaries](Phase-02-Lesson-02-Tokens-secrets-and-trust-boundaries.md)
  - [ ] Lab evidence — Draw an access table for fork PR, internal PR and approved release.
- [ ] ⬜ [33 · OIDC environments and release approval](Phase-02-Lesson-03-OIDC-environments-and-release-approval.md)
  - [ ] Lab evidence — Model an approved staging job in OWNER/queue-lab.

**Checkpoint** — The identity token is accepted but uploading an artifact fails. Which layer remains?

## Phase 03 · Supply chain and operations

- [ ] ⬜ [34 · Dependency review and Dependabot](Phase-03-Lesson-01-Dependency-review-and-Dependabot.md)
  - [ ] Lab evidence — In the sandbox inspect workflow action versions and add the example to the default branch through review.
- [ ] ⬜ [35 · Code scanning and secret response](Phase-03-Lesson-02-Code-scanning-and-secret-response.md)
  - [ ] Lab evidence — Use fictional alerts only.
- [ ] ⬜ [36 · Packages provenance and rollback](Phase-03-Lesson-03-Packages-provenance-and-rollback.md)
  - [ ] Lab evidence — Fill the record from your artifact lab.

**Checkpoint** — The old image is healthy but the latest database migration removed a column. Roll back?

## Project 04 · A gated Python release pipeline

Allow 7 additional hours. Releases must be traceable and repeatable across environments.

**Deliverables** — Use the Python suite, a CI matrix, a reusable workflow and a staging approval design. Keep PRs read-only. Capture build identity and hash, plus a previous known-good package.

**Acceptance criteria** — Show one passing and one failing check. Refuse a mismatched digest, then rehearse restoring the retained artifact. Document which gates were enforced versus modeled.

- [ ] Implementation or explicitly labeled simulation reviewed
- [ ] Acceptance evidence captured, including one failure and recovery
- [ ] Project complete

## Interview readiness

CI passed and production fails. Trace commit, artifact, environment, migration and rollback compatibility.

Score each area from 0 to 2. Zero means unable to explain, one means prompted and two means independent with evidence. Assess mechanism, practical demonstration, troubleshooting and trade-offs. Aim for 7/8 with no zero. Mark 🔄 beside a weak lesson and revisit its worked case.

- [ ] Short explanation and two-minute follow-up delivered without notes
- [ ] Five-minute design defense includes a real limitation
- [ ] Level complete after checking all nine lessons

[Return to roadmap](../00-Start-Here.md)
