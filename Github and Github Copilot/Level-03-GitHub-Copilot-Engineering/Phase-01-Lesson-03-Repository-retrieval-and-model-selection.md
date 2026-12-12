# 21 · Repository retrieval and model selection

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-02-Chat-prompts-and-context-windows.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-01-Test-first-generation-and-refactoring.md)

**Level 03 · Phase 01 · Editor and context**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Complete [20 · Chat prompts and context windows](Phase-01-Lesson-02-Chat-prompts-and-context-windows.md).

## Learning objective

Be ready to answer **Would you standardize on the most capable model?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

Repository indexing supports finding potentially useful code. Retrieval can miss dynamic calls, ignored content or recent edits. Model choice affects latency, cost and reasoning behavior. An answer grounded in a retrieved file can still miss the active entry point.

```text
question → search candidates → selected snippets → answer → local trace
```

## Worked example

```powershell
git grep -n priority -- '*.py'
git log -1 --oneline -- ticket.py
python -c "import ticket; print(ticket.__file__)"
```

### Hands-on assignment

Create two callers and an unused historical implementation. Ask for the active call path and file references. Compare with search results and the runtime import location. If two approved models are available, repeat with identical context and record latency and correct call edges.

### Troubleshooting

If an answer cites stale code, verify branch, unsaved changes and indexing availability. Text search misses dynamic imports, so confirm runtime resolution before deleting apparently unused code.

## Interview practice

**30 seconds · Would you standardize on the most capable model?**

I would benchmark representative changes using correctness, review time, policy constraints and cost per accepted solution. A faster model can suffice for routine completions while complex reasoning may justify a different choice.

**Two minutes · An indexed answer says the legacy service handles all traffic. How do you test it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Trace the actual entry point, configuration and import path at the deployed revision. Look for a routing flag that sends only some requests to legacy code. Document evidence for the active route and uncertainty about any unobserved paths.

</details>

**Five minutes · Design follow-up**

Design an onboarding experiment comparing developer answers with and without an assistant. What would count as reliable evidence?

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Indexing repositories for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/repository-indexing) · 10 min
  - Focus on Benefit of indexing repositories and Semantic code search in Copilot Chat. Use the documented behavior to answer “Would you standardize on the most capable model?”
- **🟡 Recommended reading** · [AI model comparison](https://docs.github.com/en/copilot/reference/ai-models/model-comparison) · 8 min
  - Focus on Comparison of AI models for GitHub Copilot and Task: General-purpose coding and writing. Identify the assumption in this case that the reference helps test — An indexed answer says the legacy service handles all traffic. How do you test it?
- **🟢 Advanced and optional reading** · [Managing context for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management) · 12 min
  - Focus on About the context window and Why the context window matters. Find one limit or prerequisite relevant to Repository retrieval and model selection and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — I would benchmark representative changes using correctness, review time, policy constraints and cost per accepted solution.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-02-Chat-prompts-and-context-windows.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-01-Test-first-generation-and-refactoring.md)
