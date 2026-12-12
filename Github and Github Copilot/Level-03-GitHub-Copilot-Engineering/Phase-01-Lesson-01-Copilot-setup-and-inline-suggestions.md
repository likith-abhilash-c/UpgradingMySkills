# 19 · Copilot setup and inline suggestions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-03-Tags-releases-and-backports.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-02-Chat-prompts-and-context-windows.md)

**Level 03 · Phase 01 · Editor and context**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Level 2, a trusted practice folder and Python. Live Copilot exercises need an eligible account and supported client.

## Learning objective

Be ready to answer **Who owns a suggested line after acceptance?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

An IDE integration sends permitted context to a model and displays a proposed continuation. Language syntax can look plausible even when the inferred business rule is wrong. Availability varies by account, editor, plan and organization policy.

```text
cursor and nearby code → model → proposed text → developer decision → test
```

## Worked example

```python
# ticket.py
def priority(age: int) -> str:
    """Reject negative ages. Urgent from 60 minutes inclusive."""
    # Complete the implementation here.
```

### Hands-on assignment

Open the trusted lab folder in updated VS Code. Sign in to an entitled account and check Copilot status and inline completion settings for Python. Type the stub. Inspect the suggestion before accepting any part. Compare with the Level 2 rule. Without access, manually review a candidate using > instead of >=.

### Troubleshooting

No suggestions can mean a disabled language, missing entitlement, policy, connectivity or an unsupported surface. Try a synthetic file, check editor output and avoid sharing logs containing source.

## Interview practice

**30 seconds · Who owns a suggested line after acceptance?**

The developer and team remain accountable for correctness, licensing review and maintenance. I read the diff, test boundary behavior and follow organization policy for attributable matches.

**Two minutes · A completion silently adds a third-party import. Would you keep it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Check whether the standard library already suffices, whether the API exists in the target version and whether the dependency is approved. Measure the cost of packaging and ongoing maintenance. For a simple integer comparison reject the unnecessary import.

</details>

**Five minutes · Design follow-up**

Design an onboarding experiment comparing developer answers with and without an assistant. What would count as reliable evidence?

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [GitHub Copilot in IDEs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-in-ides) · 10 min
  - Focus on Copilot in VS Code and Using Copilot in other IDEs. Use the documented behavior to answer “Who owns a suggested line after acceptance?”
- **🟡 Recommended reading** · [Copilot feature matrix](https://docs.github.com/en/copilot/reference/copilot-feature-matrix) · 8 min
  - Focus on Features by IDE and Features by VS Code version. Identify the assumption in this case that the reference helps test — A completion silently adds a third-party import. Would you keep it?
- **🟢 Advanced and optional reading** · [Application card: GitHub Copilot inline suggestions](https://docs.github.com/en/copilot/responsible-use/inline-suggestions) · 12 min
  - Focus on 1. Overview and 2. Key terms. Find one limit or prerequisite relevant to Copilot setup and inline suggestions and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [4. More Control Flow Tools — Python 3.15.3 documentation](https://docs.python.org/3/tutorial/controlflow.html) · 12 min
  - Focus on if statements and defining functions. Find one limit or prerequisite relevant to Copilot setup and inline suggestions and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — The developer and team remain accountable for correctness, licensing review and maintenance.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-03-Tags-releases-and-backports.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-02-Chat-prompts-and-context-windows.md)
