# 16 · Restore reset revert and reflog

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-03-Stash-worktrees-and-interruptions.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-02-Bisect-blame-and-regression-isolation.md)

**Level 02 · Phase 03 · Incident drills**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [15 · Stash worktrees and interruptions](Phase-02-Lesson-03-Stash-worktrees-and-interruptions.md).

## Learning objective

Be ready to answer **How do you undo a broken public release?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

Restore updates selected paths. Reset can move a branch and optionally change the index and working files. Revert adds an inverse change to history. A local reflog records recent ref movements, so a formerly reachable commit may still be recoverable until entries and objects expire.

```text
bad public commit → inverse commit or misplaced local tip → rescue branch
```

## Worked example

```powershell
git status --short
git log -3 --oneline
git branch safety/before
git reset --soft HEAD^
git diff --cached
git reflog -4
```

### Hands-on assignment

In a disposable branch with two or more commits, run the example and compare HEAD with safety/before. Use git branch rescue OLD_ID using the reflog. In a separate clean clone practice git revert HEAD on a simple non-merge commit and inspect both entries.

### Troubleshooting

Soft reset leaves index and work intact. Mixed resets the index too. Hard reset can destroy local changes. Reflog cannot reliably recover edits never recorded as objects. Save work before experimenting.

## Interview practice

**30 seconds · How do you undo a broken public release?**

First stabilize service with an approved known-good artifact if compatible. Revert the source through review, run regression tests and publish a corrected build. A source revert alone does not redeploy anything.

**Two minutes · How would you recover after a soft reset when a second commit followed it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Inspect reflog messages and timestamps. Name the old tip with a new branch before any further movement. Compare trees and commits to see whether the second commit already contains the staged changes. Reapplying duplicate patches can create avoidable conflicts.

</details>

**Five minutes · Design follow-up**

A release changed SLA behavior. Identify a safe recovery path, how to isolate the regression and what evidence to publish with the correction.

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-revert Documentation](https://git-scm.com/docs/git-revert) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “How do you undo a broken public release?”
- **🟡 Recommended reading** · [Git - git-restore Documentation](https://git-scm.com/docs/git-restore) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — How would you recover after a soft reset when a second commit followed it?
- **🟢 Advanced and optional reading** · [Git - git-reset Documentation](https://git-scm.com/docs/git-reset) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Restore reset revert and reflog and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — First stabilize service with an approved known-good artifact if compatible.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-03-Stash-worktrees-and-interruptions.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-02-Bisect-blame-and-regression-isolation.md)
