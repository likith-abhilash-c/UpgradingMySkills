# 12 · Review comments ownership and approvals

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-02-Forks-upstream-and-contribution-boundaries.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-01-Conflict-resolution-with-tests.md)

**Level 02 · Phase 01 · Planning and review**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [11 · Forks upstream and contribution boundaries](Phase-01-Lesson-02-Forks-upstream-and-contribution-boundaries.md).

## Learning objective

Be ready to answer **Do two owners on one line require two approvals?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

Reviewers evaluate a diff against requirements. CODEOWNERS maps paths to responsible users or teams on the base branch. The last matching rule wins. Review requests and required approvals are different controls. Enforcement depends on repository rules.

```text
base ownership rules → changed paths → review request → approval policy
```

## Worked example

```text
# .github/CODEOWNERS
* @ORG/platform
/queue.py @ORG/support @ORG/platform
```

### Hands-on assignment

Use real eligible owners in a sandbox or annotate this offline. Put the ownership file on the base first. Open a draft changing queue.py, mark ready when appropriate and predict reviewers. Write a blocking comment about 60 minutes and a separate optional naming suggestion.

### Troubleshooting

Missing requests can result from a draft, a rule only on the head branch or owners lacking write access. Check the base file and team visibility.

## Interview practice

**30 seconds · Do two owners on one line require two approvals?**

A required code owner review generally needs one eligible owner for that matching rule. A separate approval count or additional review policy may impose more requirements.

**Two minutes · A general wildcard follows a specific owner rule. Who gets requested?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

For a matching path the later wildcard wins. Put broad defaults first and exceptions later. Verify each owner has the needed permissions and inspect actual review requests on a non-draft change before rolling the policy out.

</details>

**Five minutes · Design follow-up**

How should an outside contributor propose a change while the support team owns approval and the initiative remains visible to management?

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) · 10 min
  - Focus on About reviewing pull requests and Understanding the purpose of the pull request. Use the documented behavior to answer “Do two owners on one line require two approvals?”
- **🟡 Recommended reading** · [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) · 8 min
  - Focus on About code owners and CODEOWNERS file location. Identify the assumption in this case that the reference helps test — A general wildcard follows a specific owner rule. Who gets requested?
- **🟢 Advanced and optional reading** · [Approving a pull request with required reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews) · 12 min
  - Focus on Approving a pull request with required reviews. Find one limit or prerequisite relevant to Review comments ownership and approvals and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A required code owner review generally needs one eligible owner for that matching rule.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-02-Forks-upstream-and-contribution-boundaries.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-01-Conflict-resolution-with-tests.md)
