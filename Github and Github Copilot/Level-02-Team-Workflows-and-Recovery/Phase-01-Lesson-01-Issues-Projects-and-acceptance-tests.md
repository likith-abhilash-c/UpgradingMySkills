# 10 · Issues Projects and acceptance tests

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-03-First-pull-request-and-README.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-02-Forks-upstream-and-contribution-boundaries.md)

**Level 02 · Phase 01 · Planning and review**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Level 1, a sandbox repository and basic Python conditionals.

## Learning objective

Be ready to answer **Why record acceptance examples separately from tasks?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

An issue describes a decision or outcome. A project adds planning fields and views across items. A linked pull request carries implementation. Closing keywords can close a linked issue when the PR reaches the default branch. A board status by itself proves little about behavior.

```text
request → issue with examples → project view → linked PR → test evidence
```

### Python bridge

Save this example as scratch.py outside your repository and run python scratch.py. A function groups reusable logic, indentation defines its body and return gives a value to the caller. The type hint documents intended input without enforcing it. A raised exception stops normal execution.

```python
def classify(age: int) -> str:
    if age < 0:
        raise ValueError("negative age")
    return "urgent" if age >= 60 else "normal"

for minutes in (59, 60, 61):
    print(minutes, classify(minutes))
```

Expect normal, urgent, urgent. A plain Python assert checks a condition during normal execution. The later unittest suite makes these expectations repeatable.

## Worked example

```text
Title — Escalate tickets at 60 minutes
Given an open ticket aged 59 minutes, expect normal.
At 60 and 61 minutes, expect urgent.
For negative ages, reject the input.
PR body — Closes #1
```

### Hands-on assignment

Create a private queue-lab repository with README and clone it. File the rule above, replacing #1 with the real number later. Add it to a project with Status and Priority. Write one test example for each boundary before assigning work.

### Troubleshooting

If a merged PR leaves the issue open, check target branch, keyword syntax and cross-repository qualification. Verify the timeline before manually closing it.

## Interview practice

**30 seconds · Why record acceptance examples separately from tasks?**

Tasks describe work such as editing a function. Examples define externally observable behavior. They let a reviewer challenge the implementation even if all planned tasks are checked.

**Two minutes · The board says Done but the SLA still fails at exactly 60. What should reopen?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Run the agreed example against the deployed revision. If it fails only there, trace the release. If it fails on main, link a regression issue and failing test. Distinguish implementation, merge and availability to users in the project's status definitions.

</details>

**Five minutes · Design follow-up**

How should an outside contributor propose a change while the support team owns approval and the initiative remains visible to management?

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issues) · 10 min
  - Focus on About sub-issues and About issue artifacts. Use the documented behavior to answer “Why record acceptance examples separately from tasks?”
- **🟡 Recommended reading** · [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) · 8 min
  - Focus on About Projects. Identify the assumption in this case that the reference helps test — The board says Done but the SLA still fails at exactly 60. What should reopen?
- **🟢 Advanced and optional reading** · [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests) · 12 min
  - Focus on Why use pull requests and What you can do with pull requests. Find one limit or prerequisite relevant to Issues Projects and acceptance tests and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [4. More Control Flow Tools — Python 3.15.3 documentation](https://docs.python.org/3/tutorial/controlflow.html) · 12 min
  - Focus on if statements and defining functions. Find one limit or prerequisite relevant to Issues Projects and acceptance tests and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Tasks describe work such as editing a function.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-03-First-pull-request-and-README.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-02-Forks-upstream-and-contribution-boundaries.md)
