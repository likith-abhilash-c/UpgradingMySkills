# 28 · Events jobs runners and steps

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-03-MCP-tool-permissions-and-data-boundaries.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-02-Matrices-expressions-and-dependencies.md)

**Level 04 · Phase 01 · Continuous integration**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Level 3 test suite and an Actions-enabled sandbox. Review YAML indentation and job logs.

## Learning objective

Be ready to answer **Does a PR run always test the head commit alone?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

A workflow under .github/workflows responds to events. Jobs run on runners and may execute concurrently unless connected by needs. Steps in a job share a workspace, but each shell step starts a new process. A clean runner needs an explicit checkout to see your code.

```text
pull request → workflow → job → checkout → test steps → check result
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["pull request"] --> N1
  N1["workflow"] --> N2
  N2["job"] --> N3
  N3["checkout"] --> N4
  N4["test steps"] --> N5
  N5["check result"]
```

## Worked example

```yaml
# .github/workflows/ci.yml
name: queue-ci
on: [pull_request, workflow_dispatch]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: '3.12'
      - run: python -m unittest -v
```

### Hands-on assignment

Use the Level 3 ticket files in a sandbox. Open a PR containing the workflow, inspect the event and SHA, and compare the test count with local results. Push the intentional boundary bug then fix it. Record both runs. For production replace example major tags with verified full commit SHAs.

### Troubleshooting

A missing run suggests event filters, fork approval, Actions settings or YAML errors. A started run with no tests suggests checkout or discovery. Inspect the first failed step before changing permissions.

## Interview practice

**30 seconds · Does a PR run always test the head commit alone?**

For a typical mergeable pull_request event the default checkout uses the synthetic merge result. Inspect event context and actual checkout SHA. Explicit ref selection can change what the result represents.

**Two minutes · A passing workflow used the wrong Python version. What evidence exposes it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Log python --version and the interpreter executable immediately before tests. Inspect setup inputs and path changes between steps. Compare the actual runtime with the support matrix. A green result only applies to the environment that ran.

</details>

**Five minutes · Design follow-up**

Build a CI feedback loop for contributors on multiple operating systems. Which results block merge, and which work can be reused?

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) · 10 min
  - Focus on Overview and The components of GitHub Actions. Use the documented behavior to answer “Does a PR run always test the head commit alone?”
- **🟡 Recommended reading** · [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · 8 min
  - Focus on About YAML syntax for workflows and name. Identify the assumption in this case that the reference helps test — A passing workflow used the wrong Python version. What evidence exposes it?
- **🟢 Advanced and optional reading** · [Continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration) · 12 min
  - Focus on About continuous integration and About continuous integration using GitHub Actions. Find one limit or prerequisite relevant to Events jobs runners and steps and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [unittest — Unit testing framework — Python 3.15.3 documentation](https://docs.python.org/3/library/unittest.html) · 12 min
  - Focus on Basic example and Command-Line Interface. Find one limit or prerequisite relevant to Events jobs runners and steps and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — For a typical mergeable pull_request event the default checkout uses the synthetic merge result.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-03-MCP-tool-permissions-and-data-boundaries.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-02-Matrices-expressions-and-dependencies.md)
