# 24 · AI code review and human signoff

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-02-Debugging-with-evidence.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-01-Instructions-prompt-files-and-agents.md)

**Level 03 · Phase 02 · Implementation and evaluation**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [23 · Debugging with evidence](Phase-02-Lesson-02-Debugging-with-evidence.md).

## Learning objective

Be ready to answer **A reviewer flags five defects and only two reproduce. How do you report it?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

Automated review produces candidate findings from a change and its context. A review comment is evidence to investigate. Required human approval and executable checks have separate roles. Review quality depends on which real defects are caught and how much noise reviewers must triage.

```text
diff → candidate finding → reproduction → severity → decision
```

## Worked example

```text
Review the change against the inclusive SLA and rejection of negative ages.
For each claim provide file, triggering input, observed and expected result.
Separate correctness from style. Do not apply fixes.
```

### Hands-on assignment

In an unmerged practice PR seed two errors, > and missing negative validation. Request Copilot review if available or run the prompt in chat. Classify true findings, misses and duplicates. Compute recall as detected seeded errors divided by two. Fix both and rerun tests.

### Troubleshooting

An empty review may reflect skipped files, limited context or a miss. Confirm the reviewed commit and compare against the test report. Never treat silence as approval.

## Interview practice

**30 seconds · A reviewer flags five defects and only two reproduce. How do you report it?**

If all five are distinct and adjudicated, observed precision is two fifths. Recall needs a separate known defect set. I describe the small sample and investigate missed high-impact cases.

**Two minutes · A suggestion makes the implementation shorter by changing the expected value in a test. How do you review it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Trace the expected value back to a requirement. A changed expectation needs a separately approved contract change. Restore the original test for a bug fix and prove that it fails against the old behavior before merging.

</details>

**Five minutes · Design follow-up**

The team proposes accepting generated changes whenever tests pass. Design a review process that detects a shared misunderstanding of the contract.

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review) · 10 min
  - Focus on Introduction and Availability. Use the documented behavior to answer “A reviewer flags five defects and only two reproduce. How do you report it?”
- **🟡 Recommended reading** · [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) · 8 min
  - Focus on About reviewing pull requests and Understanding the purpose of the pull request. Identify the assumption in this case that the reference helps test — A suggestion makes the implementation shorter by changing the expected value in a test. How do you review it?
- **🟢 Advanced and optional reading** · [Approving a pull request with required reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews) · 12 min
  - Focus on Approving a pull request with required reviews. Find one limit or prerequisite relevant to AI code review and human signoff and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — If all five are distinct and adjudicated, observed precision is two fifths.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-02-Debugging-with-evidence.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-01-Instructions-prompt-files-and-agents.md)
