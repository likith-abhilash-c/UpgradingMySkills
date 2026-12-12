# 25 · Instructions prompt files and agents

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-03-AI-code-review-and-human-signoff.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-02-Local-CLI-and-cloud-delegation.md)

**Level 03 · Phase 03 · Customization and agents**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Complete [24 · AI code review and human signoff](Phase-02-Lesson-03-AI-code-review-and-human-signoff.md).

## Learning objective

Be ready to answer **Where would you put a rule against merging failing code?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

Repository instructions supply recurring conventions. A prompt file packages a reusable task on supported clients. A custom agent can specialize a role and available tools. These mechanisms steer behavior probabilistically. CI enforces deterministic rules.

```text
repository guidance plus chosen task → candidate diff → mandatory checks
```

## Worked example

```text
# .github/copilot-instructions.md
Use Python standard library only for this exercise.
Preserve the inclusive 60-minute threshold.
Run python -m unittest -v and report the test count or say it was not run.
```

### Hands-on assignment

Add the file on a branch. In a supported editor create .github/prompts/check-boundary.prompt.md with the review request from the preceding lesson. Invoke through the editor prompt picker. Compare two runs and check whether tests actually ran. Specify a read-only reviewer role separately.

### Troubleshooting

If guidance appears ignored, check supported file scope and client, branch, conflicting instructions and context references. Keep critical constraints executable and review instruction changes like code.

## Interview practice

**30 seconds · Where would you put a rule against merging failing code?**

In required status checks and repository policy. Instructions can remind an assistant about expected tests but cannot enforce merge authorization.

**Two minutes · Two repositories need different test commands. Should you copy one global instruction?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Keep shared principles general and put actual commands near the repository. Check client support for path-specific guidance and ask for the exact command chosen. CI should execute the repository's authoritative command on every relevant change.

</details>

**Five minutes · Design follow-up**

Decide which capabilities to give a test-writing agent that reads internal documentation. How do you limit tool access and inspect its actions?

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) · 10 min
  - Focus on Introduction and Prerequisites for repository custom instructions. Use the documented behavior to answer “Where would you put a rule against merging failing code?”
- **🟡 Recommended reading** · [Prompt files for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files) · 8 min
  - Focus on Prompt file support by IDE and version and Examples. Identify the assumption in this case that the reference helps test — Two repositories need different test commands. Should you copy one global instruction?
- **🟢 Advanced and optional reading** · [Custom agents](https://docs.github.com/en/copilot/concepts/customizations/custom-agents) · 12 min
  - Focus on About agent profiles and Where you can use custom agents. Find one limit or prerequisite relevant to Instructions prompt files and agents and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — In required status checks and repository policy.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-03-AI-code-review-and-human-signoff.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-02-Local-CLI-and-cloud-delegation.md)
