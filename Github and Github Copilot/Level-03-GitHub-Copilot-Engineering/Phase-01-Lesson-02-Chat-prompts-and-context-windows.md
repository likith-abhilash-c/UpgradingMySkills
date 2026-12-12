# 20 · Chat prompts and context windows

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-01-Copilot-setup-and-inline-suggestions.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-03-Repository-retrieval-and-model-selection.md)

**Level 03 · Phase 01 · Editor and context**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [19 · Copilot setup and inline suggestions](Phase-01-Lesson-01-Copilot-setup-and-inline-suggestions.md).

## Learning objective

Be ready to answer **Why might extra context reduce quality?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

A prompt gives a task, constraints and success criteria. Context may include selections, attached files, conversation and retrieved text. A finite input budget means unrelated material can displace the decisive example. A precise example often removes more ambiguity than a longer request.

```text
task plus selected evidence → model response → check against acceptance table
```

## Worked example

```text
Inspect only ticket.py. Explain behavior at -1, 59, 60 and 61.
Quote the deciding expression. Flag assumptions about types.
Return a table. Do not edit files or run tools.
```

### Hands-on assignment

Compare the example with a vague request to improve the function in a separate chat. Score correct predictions out of four and count statements unsupported by source. Manually run the function for each case. Save discrepancies in the PR description.

### Troubleshooting

If the answer describes a different version, inspect attached paths and current branch. Start a clean conversation with the precise function. Do not attach production tickets or credentials.

## Interview practice

**30 seconds · Why might extra context reduce quality?**

Irrelevant or conflicting examples compete with the actual contract. I supply the smallest complete path from input through decision to test and check citations against the working tree.

**Two minutes · The model returns the right result with an invented file citation. Does it pass?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Score behavioral correctness and grounding separately. Verify cited paths and lines in the checked-out revision, then execute the test. A lucky prediction may be useful as a hypothesis but cannot justify an architecture decision.

</details>

**Five minutes · Design follow-up**

Design an onboarding experiment comparing developer answers with and without an assistant. What would count as reliable evidence?

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering) · 10 min
  - Focus on Start general, then get specific and Give examples. Use the documented behavior to answer “Why might extra context reduce quality?”
- **🟡 Recommended reading** · [Managing context for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management) · 8 min
  - Focus on About the context window and Why the context window matters. Identify the assumption in this case that the reference helps test — The model returns the right result with an invented file citation. Does it pass?
- **🟢 Advanced and optional reading** · [Application card: GitHub Copilot Chat](https://docs.github.com/en/copilot/responsible-use/chat) · 12 min
  - Focus on 1. Overview and 2. Key terms. Find one limit or prerequisite relevant to Chat prompts and context windows and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Irrelevant or conflicting examples compete with the actual contract.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-01-Copilot-setup-and-inline-suggestions.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-03-Repository-retrieval-and-model-selection.md)
