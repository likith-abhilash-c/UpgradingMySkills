# 26 · Local CLI and cloud delegation

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-01-Instructions-prompt-files-and-agents.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-03-MCP-tool-permissions-and-data-boundaries.md)

**Level 03 · Phase 03 · Customization and agents**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [25 · Instructions prompt files and agents](Phase-03-Lesson-01-Instructions-prompt-files-and-agents.md).

## Learning objective

Be ready to answer **Which tasks would you delegate asynchronously?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

An editor agent can inspect a workspace and propose tool calls. A CLI session operates in a terminal context. A delegated cloud task runs in a separate environment and can return a proposed change. Local uncommitted files and environment assumptions may be missing from that remote workspace.

```text
bounded issue → isolated branch → tool actions → diff and logs → human review
```

## Worked example

```text
Task — Add tests for 0 and 120 minutes in test_ticket.py only.
No network, new dependencies, publication or production edits.
Propose a plan first. Report exact commands and untested assumptions.
```

### Hands-on assignment

Use a clean sandbox branch. Check the installed client help with copilot --help if available. Run or simulate the task with explicit tool approvals. Inspect git status --short and git diff, including untracked files. Compare the cloud task starting SHA and local state before evaluating the result.

### Troubleshooting

A cloud agent failing to import ticket may lack a pushed file or setup step. Reproduce in a clean clone before granting more access. Stop if a requested tool exceeds the task boundary.

## Interview practice

**30 seconds · Which tasks would you delegate asynchronously?**

A bounded test addition with visible acceptance criteria and reversible scope. I keep ambiguous architecture decisions and production approvals with accountable humans and review the returned diff independently.

**Two minutes · An agent reports success but the branch includes a lockfile update. What would you check?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Inspect the full changed-file list and whether a setup tool rewrote the lockfile. Compare the requested scope and rerun tests in a clean environment. Remove incidental edits from the proposal or split a justified dependency change into its own review.

</details>

**Five minutes · Design follow-up**

Decide which capabilities to give a test-writing agent that reads internal documentation. How do you limit tool access and inspect its actions?

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About GitHub Copilot agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents) · 10 min
  - Focus on What is an agent? and Agents, chat, and automation. Use the documented behavior to answer “Which tasks would you delegate asynchronously?”
- **🟡 Recommended reading** · [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli) · 8 min
  - Focus on Introduction and Supported operating systems. Identify the assumption in this case that the reference helps test — An agent reports success but the branch includes a lockfile update. What would you check?
- **🟢 Advanced and optional reading** · [Application card: GitHub Copilot Agents](https://docs.github.com/en/copilot/responsible-use/agents) · 12 min
  - Focus on 1. Overview and 2. Key terms. Find one limit or prerequisite relevant to Local CLI and cloud delegation and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A bounded test addition with visible acceptance criteria and reversible scope.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-01-Instructions-prompt-files-and-agents.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-03-MCP-tool-permissions-and-data-boundaries.md)
