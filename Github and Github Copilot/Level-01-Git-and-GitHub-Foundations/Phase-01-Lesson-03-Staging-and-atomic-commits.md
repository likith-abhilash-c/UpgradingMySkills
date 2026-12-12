# 03 · Staging and atomic commits

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-02-Identity-and-repository-configuration.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-01-Objects-refs-and-history.md)

**Level 01 · Phase 01 · Local snapshots**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **Very high**

**Prerequisites** — Complete [02 · Identity and repository configuration](Phase-01-Lesson-02-Identity-and-repository-configuration.md).

## Learning objective

Be ready to answer **What does M in both columns mean?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

The index holds the proposed next snapshot. Adding a file copies its current content into that proposal. A later edit stays in the working tree. Plain git diff compares work with the index, while --cached compares the index with HEAD or an empty baseline on a new branch.

```text
working tree → git add → index → git commit → HEAD
```

## Worked example

```powershell
Set-Content README.md 'Support hours 09-17'
git add README.md
Add-Content README.md 'Owner Support'
git diff --cached
git diff
git commit -m "Document support hours"
git status --short
```

### Hands-on assignment

Predict both diffs before running. Confirm that git show HEAD:README.md contains hours only. Stage the owner line and commit it separately. Explain how this lets a reviewer reverse one decision independently.

### Troubleshooting

A file can have staged and unstaged edits at once. Inspect both columns in short status. Avoid git commit -a during this experiment because it stages tracked changes too.

## Interview practice

**30 seconds · What does M in both columns mean?**

The index differs from HEAD and the working file differs from the index. A normal commit without path arguments records the staged version only.

**Two minutes · You stage A, edit to B and commit without paths. Predict all three states.**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

HEAD and the index contain A. The working file contains B. Plain diff shows A to B, cached diff is empty. If you stage B before committing again, the first recorded checkpoint still contains A.

</details>

**Five minutes · Design follow-up**

Plan a workflow for two engineers who lose network access during a support shift. Which changes survive a restart and which survive loss of the laptop?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-add Documentation](https://git-scm.com/docs/git-add) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “What does M in both columns mean?”
- **🟡 Recommended reading** · [Git - git-diff Documentation](https://git-scm.com/docs/git-diff) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — You stage A, edit to B and commit without paths. Predict all three states.
- **🟢 Advanced and optional reading** · [Git - git-commit Documentation](https://git-scm.com/docs/git-commit) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Staging and atomic commits and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — The index differs from HEAD and the working file differs from the index.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-02-Identity-and-repository-configuration.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-01-Objects-refs-and-history.md)
