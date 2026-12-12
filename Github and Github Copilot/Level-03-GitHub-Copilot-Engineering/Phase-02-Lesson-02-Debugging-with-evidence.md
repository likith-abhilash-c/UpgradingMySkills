# 23 · Debugging with evidence

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-01-Test-first-generation-and-refactoring.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-03-AI-code-review-and-human-signoff.md)

**Level 03 · Phase 02 · Implementation and evaluation**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [22 · Test first generation and refactoring](Phase-02-Lesson-01-Test-first-generation-and-refactoring.md).

## Learning objective

Be ready to answer **How would you challenge an AI diagnosis?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

A failing example narrows the search space. Use AI to rank hypotheses and propose observations that distinguish them. Separate the adapter that parses data from the pure rule so errors can be attributed to a specific layer.

```text
text input → parsing → typed minutes → priority function → response
```

## Worked example

```python
from ticket import priority
raw = "60"
print(type(raw).__name__)
print(priority(int(raw)))
```

### Hands-on assignment

Reproduce the TypeError from calling priority with the raw string in a toy script. Ask for two hypotheses before showing the type. Check the traceback and compare invalid text, negative numbers and whitespace. Define parsing policy before applying a fix at the adapter.

### Troubleshooting

Catching every exception and returning normal suppresses invalid input and can delay urgent tickets. Catch expected conversion failures narrowly and keep unexpected failures visible in tests.

## Interview practice

**30 seconds · How would you challenge an AI diagnosis?**

I ask what observation would falsify it. If the model blames comparison logic, I compare direct integer calls with the adapter path and verify the type at that boundary before editing code.

**Two minutes · The proposed fix calls int on every input. Is that safe for 59.9?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Python converts that float to 59, silently discarding a fraction. Decide whether fractional minutes should be rejected or rounded under a documented rule. Validate the external type before conversion and test malformed text and booleans if they are possible.

</details>

**Five minutes · Design follow-up**

The team proposes accepting generated changes whenever tests pass. Design a review process that detects a shared misunderstanding of the contract.

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Application card: GitHub Copilot Chat](https://docs.github.com/en/copilot/responsible-use/chat) · 10 min
  - Focus on 1. Overview and 2. Key terms. Use the documented behavior to answer “How would you challenge an AI diagnosis?”
- **🟡 Recommended reading** · [Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering) · 8 min
  - Focus on Start general, then get specific and Give examples. Identify the assumption in this case that the reference helps test — The proposed fix calls int on every input. Is that safe for 59.9?
- **🟢 Advanced and optional reading** · [Git - git-bisect Documentation](https://git-scm.com/docs/git-bisect) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Debugging with evidence and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [4. More Control Flow Tools — Python 3.15.3 documentation](https://docs.python.org/3/tutorial/controlflow.html) · 12 min
  - Focus on if statements and defining functions. Find one limit or prerequisite relevant to Debugging with evidence and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — I ask what observation would falsify it.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-01-Test-first-generation-and-refactoring.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-03-AI-code-review-and-human-signoff.md)
