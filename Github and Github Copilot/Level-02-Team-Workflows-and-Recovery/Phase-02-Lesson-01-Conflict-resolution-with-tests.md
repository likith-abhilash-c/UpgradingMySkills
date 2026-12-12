# 13 · Conflict resolution with tests

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-03-Review-comments-ownership-and-approvals.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-02-Rebase-squash-and-release-branches.md)

**Level 02 · Phase 02 · Integration strategies**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [12 · Review comments ownership and approvals](Phase-01-Lesson-03-Review-comments-ownership-and-approvals.md).

## Learning objective

Be ready to answer **Why is accepting ours unsafe here?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

When two edits overlap, Git may keep three index stages for a path. Stage 1 is the base when present, 2 is ours and 3 theirs in a normal merge. A resolved file replaces those entries when staged. Product intent decides the result.

```text
base age > 60 → boundary correction plus input validation → combined function
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["base age > 60"] --> N1
  N1["boundary correction plus input validation"] --> N2
  N2["combined function"]
```

## Worked example

```python
# queue_rule.py
def priority(age):
    if age < 0:
        raise ValueError("negative age")
    return "urgent" if age >= 60 else "normal"
```

### Hands-on assignment

Commit a one-line function returning urgent for age > 60 else normal. From that commit make one branch change > to >= and another replace the same return with validation and a rewritten condition. Merge one into the other. Inspect git ls-files -u, combine as shown, test -1, 59, 60, 61, then git add queue_rule.py and git merge --continue if paused. Use 'urgent' and 'normal' as the two return strings and name the function priority(age). Keep the final file for the bisect drill.

### Troubleshooting

If markers disappear but status still lists an unmerged path, the resolution has not been staged. Start merges clean so git merge --abort has a reliable baseline. During rebase the side labels can surprise you.

## Interview practice

**30 seconds · Why is accepting ours unsafe here?**

It can discard a valid change. I reconstruct both intentions from their diffs and require tests for validation and the inclusive threshold before completing integration.

**Two minutes · Two versions both pass their own tests. How do you prove the resolution?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Build a combined acceptance table. One row must distinguish the inclusive threshold and another must exercise negative rejection. Run the combined suite and inspect the staged resolution against both parents. A successful build with only one side's tests is weak evidence.

</details>

**Five minutes · Design follow-up**

An urgent release interrupts a long feature. Preserve incomplete work, include only the fix and prove both branches still behave correctly.

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-merge Documentation](https://git-scm.com/docs/git-merge) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “Why is accepting ours unsafe here?”
- **🟡 Recommended reading** · [Git - git-status Documentation](https://git-scm.com/docs/git-status) · 8 min
  - Focus on DESCRIPTION and OPTIONS. Identify the assumption in this case that the reference helps test — Two versions both pass their own tests. How do you prove the resolution?
- **🟢 Advanced and optional reading** · [Git - git-diff Documentation](https://git-scm.com/docs/git-diff) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Conflict resolution with tests and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [4. More Control Flow Tools — Python 3.15.3 documentation](https://docs.python.org/3/tutorial/controlflow.html) · 12 min
  - Focus on if statements and defining functions. Find one limit or prerequisite relevant to Conflict resolution with tests and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It can discard a valid change.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-03-Review-comments-ownership-and-approvals.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-02-Rebase-squash-and-release-branches.md)
