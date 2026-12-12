# 54 · Portfolio defense and behavioral interview

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-02-System-design-and-scale-interview.md) · [Next Lesson · course review](../00-Start-Here.md)

**Level 06 · Phase 03 · Interview and portfolio defense**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [53 · System design and scale interview](Phase-03-Lesson-02-System-design-and-scale-interview.md).

## Learning objective

Be ready to answer **What did Copilot contribute and how did you verify it?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

A credible engineering story separates the setting, your responsibility, alternatives, evidence and limits. A portfolio lab demonstrates technical skill without implying production ownership. A reproducible repository lets interviewers verify a claim and explore trade-offs beyond a rehearsed answer.

```text
problem → decision → implementation evidence → measured result → limitation → next experiment
```

## Worked example

```text
In my personal lab I tested __ under __ conditions.
I chose __ over __ because __.
The evidence is __. The observed limitation was __.
At work my actual responsibility was __. I would verify __ before rollout.
```

### Hands-on assignment

Prepare a README with prerequisites, commands, diagram, test report, recovery timing and sanitized screenshots. Run it from a clean clone. Record a 30-second pitch, two-minute trade-off answer and five-minute whiteboard defense. Ask a reviewer to reproduce one result and challenge one assumption.

### Troubleshooting

If you cannot reproduce a number, remove it or label it an estimate with assumptions. Exclude employer code, customer names and private logs. Distinguish proposed enterprise controls from those you actually exercised.

## Interview practice

**30 seconds · What did Copilot contribute and how did you verify it?**

Describe only actual use. For example, if true, explain which test ideas it suggested, which boundary you chose independently and what defect the test exposed. If you simulated review, say so and explain how you would evaluate a live pilot.

**Two minutes · An interviewer asks how many production users your lab served. How do you answer?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Say it was a personal lab with synthetic records and no production users. Describe measured conditions and the next load test. Connect a real job example only if you can describe your personal contribution accurately and without disclosing confidential details.

</details>

**Five minutes · Design follow-up**

Defend a real decision from your lab under a changed reliability or cost constraint. Explain which parts you tested and which require more evidence.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About the repository README file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) · 10 min
  - Focus on About READMEs and Auto-generated table of contents for markdown files. Use the documented behavior to answer “What did Copilot contribute and how did you verify it?”
- **🟡 Recommended reading** · [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests) · 8 min
  - Focus on Why use pull requests and What you can do with pull requests. Identify the assumption in this case that the reference helps test — An interviewer asks how many production users your lab served. How do you answer?
- **🟢 Advanced and optional reading** · [Interpreting usage and adoption metrics for GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/interpret-copilot-metrics) · 12 min
  - Focus on Up next and Reviewing overall usage trends. Find one limit or prerequisite relevant to Portfolio defense and behavioral interview and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — For example, if true, explain which test ideas it suggested, which boundary you chose independently and what defect the test exposed.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-02-System-design-and-scale-interview.md) · [Next Lesson · course review](../00-Start-Here.md)
