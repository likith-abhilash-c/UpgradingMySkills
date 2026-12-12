# 29 · Matrices expressions and dependencies

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-01-Events-jobs-runners-and-steps.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-03-Artifacts-caches-and-reproducibility.md)

**Level 04 · Phase 01 · Continuous integration**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [28 · Events jobs runners and steps](Phase-01-Lesson-01-Events-jobs-runners-and-steps.md).

## Learning objective

Be ready to answer **Should every deployment cancel an older run?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

A matrix expands combinations into job executions. Context expressions resolve workflow metadata while shell variables are interpreted by a runner. A downstream job waits on needs and normally requires success. Concurrency groups can limit redundant work on repeated updates.

```text
two Python versions × two systems → four jobs → aggregate decision
```

## Worked example

```yaml
# Insert under jobs.test and replace runs-on
strategy:
  fail-fast: false
  matrix:
    os: [ubuntu-latest, windows-latest]
    python: ['3.11', '3.12']
runs-on: ${{ matrix.os }}
```

### Hands-on assignment

Set python-version in setup-python to ${{ matrix.python }}. Predict four combinations. Add a job with needs: test that prints a success summary. Compare queue time and runtime. Group replaceable CI by workflow and PR number, with a ref fallback for manual runs.

### Troubleshooting

A summary may skip after a failed dependency. For a required aggregate check explicitly evaluate dependency results and fail when needed. Never splice untrusted PR titles directly into a shell script. Pass them through env and quote them.

## Interview practice

**30 seconds · Should every deployment cancel an older run?**

No. Canceling stale CI saves compute. A partially executed deployment may need a controlled finish or rollback. Coordinate by target environment and design idempotent operations.

**Two minutes · Three operating systems and four versions exclude two pairs. What is the cost?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Ten combinations remain before any includes. At three minutes each the total is roughly thirty runner-minutes before overhead. With five slots the ideal elapsed time is six minutes. Queue delay, platform differences and billing rules can change the real result.

</details>

**Five minutes · Design follow-up**

Build a CI feedback loop for contributors on multiple operating systems. Which results block merge, and which work can be reused?

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · 10 min
  - Focus on About YAML syntax for workflows and name. Use the documented behavior to answer “Should every deployment cancel an older run?”
- **🟡 Recommended reading** · [Contexts](https://docs.github.com/en/actions/concepts/workflows-and-actions/contexts) · 8 min
  - Focus on About contexts and Determining when to use contexts. Identify the assumption in this case that the reference helps test — Three operating systems and four versions exclude two pairs. What is the cost?
- **🟢 Advanced and optional reading** · [Concurrency](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency) · 12 min
  - Focus on concurrency groups and cancellation behavior. Find one limit or prerequisite relevant to Matrices expressions and dependencies and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Canceling stale CI saves compute.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-01-Events-jobs-runners-and-steps.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-03-Artifacts-caches-and-reproducibility.md)
