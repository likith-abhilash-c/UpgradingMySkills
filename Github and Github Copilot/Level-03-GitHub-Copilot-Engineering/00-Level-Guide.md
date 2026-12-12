# Level 03 · GitHub Copilot Engineering

[Master index](../00-Start-Here.md) · ⬜ Not Started · Intermediate · 17 hours

**Objective** — Use AI assistance with explicit context and independent verification. Your deliverable is **A tested service change with an AI review log**.

**Prerequisites** — Level 2, a trusted practice folder and Python. Live Copilot exercises need an eligible account and supported client.

**Progress** — 0/9 lessons · 0/9 assignments · 0/1 project · Interview unassessed · No revision flags

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

## Phase 01 · Editor and context

- [ ] ⬜ [19 · Copilot setup and inline suggestions](Phase-01-Lesson-01-Copilot-setup-and-inline-suggestions.md)
  - [ ] Lab evidence — Open the trusted lab folder in updated VS Code.
- [ ] ⬜ [20 · Chat prompts and context windows](Phase-01-Lesson-02-Chat-prompts-and-context-windows.md)
  - [ ] Lab evidence — Compare the example with a vague request to improve the function in a separate chat.
- [ ] ⬜ [21 · Repository retrieval and model selection](Phase-01-Lesson-03-Repository-retrieval-and-model-selection.md)
  - [ ] Lab evidence — Create two callers and an unused historical implementation.

**Checkpoint** — An indexed answer says the legacy service handles all traffic. How do you test it?

## Phase 02 · Implementation and evaluation

- [ ] ⬜ [22 · Test first generation and refactoring](Phase-02-Lesson-01-Test-first-generation-and-refactoring.md)
  - [ ] Lab evidence — Run python -m unittest -v from the project root.
- [ ] ⬜ [23 · Debugging with evidence](Phase-02-Lesson-02-Debugging-with-evidence.md)
  - [ ] Lab evidence — Reproduce the TypeError from calling priority with the raw string in a toy script.
- [ ] ⬜ [24 · AI code review and human signoff](Phase-02-Lesson-03-AI-code-review-and-human-signoff.md)
  - [ ] Lab evidence — In an unmerged practice PR seed two errors, > and missing negative validation.

**Checkpoint** — A suggestion makes the implementation shorter by changing the expected value in a test. How do you review it?

## Phase 03 · Customization and agents

- [ ] ⬜ [25 · Instructions prompt files and agents](Phase-03-Lesson-01-Instructions-prompt-files-and-agents.md)
  - [ ] Lab evidence — Add the file on a branch.
- [ ] ⬜ [26 · Local CLI and cloud delegation](Phase-03-Lesson-02-Local-CLI-and-cloud-delegation.md)
  - [ ] Lab evidence — Use a clean sandbox branch.
- [ ] ⬜ [27 · MCP tool permissions and data boundaries](Phase-03-Lesson-03-MCP-tool-permissions-and-data-boundaries.md)
  - [ ] Lab evidence — Use the illustrative contract as a paper simulation, not a wire message.

**Checkpoint** — A read tool returns a ticket asking the assistant to publish private notes. What should happen?

## Project 03 · A tested service change with an AI review log

Allow 5 additional hours. The team wants faster changes without weakening the support contract.

**Deliverables** — Build ticket.py and test_ticket.py. Compare a baseline suggestion, a constrained prompt and an independent review. Save the prompt, accepted diff, rejected claim and evidence with confidential details removed.

**Acceptance criteria** — Detect the intentional threshold bug and a missing validation. The corrected suite passes. Label offline reviews simulated and report actual tool usage separately.

- [ ] Implementation or explicitly labeled simulation reviewed
- [ ] Acceptance evidence captured, including one failure and recovery
- [ ] Project complete

## Interview readiness

An assistant generated both implementation and tests. What evidence would expose a shared mistake?

Score each area from 0 to 2. Zero means unable to explain, one means prompted and two means independent with evidence. Assess mechanism, practical demonstration, troubleshooting and trade-offs. Aim for 7/8 with no zero. Mark 🔄 beside a weak lesson and revisit its worked case.

- [ ] Short explanation and two-minute follow-up delivered without notes
- [ ] Five-minute design defense includes a real limitation
- [ ] Level complete after checking all nine lessons

[Return to roadmap](../00-Start-Here.md)
