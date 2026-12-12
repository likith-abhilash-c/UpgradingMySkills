# 15 · Stash worktrees and interruptions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-02-Rebase-squash-and-release-branches.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-01-Restore-reset-revert-and-reflog.md)

**Level 02 · Phase 02 · Integration strategies**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Complete [14 · Rebase squash and release branches](Phase-02-Lesson-02-Rebase-squash-and-release-branches.md).

## Learning objective

Be ready to answer **Why prefer apply over pop during recovery?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

Stash saves selected local changes in objects referenced through a stash list. By default untracked files are omitted. A linked worktree has a separate working directory, index and HEAD while sharing objects and most refs. It lets a hotfix run beside unfinished work.

```text
shared object store → feature tree and independent hotfix tree
```

## Worked example

```powershell
git status --short
git stash push -u -m "priority experiment"
git stash list
git worktree add -b hotfix/docs ../queue-fix main
git worktree list
```

### Hands-on assignment

Make a harmless tracked edit and new scratch file first. In queue-fix verify a clean status. Back in the original directory apply the named entry using git stash apply 'stash@{0}'. Check both files. Remove only the clean linked worktree via git worktree remove ../queue-fix.

### Troubleshooting

A branch already checked out elsewhere is usually protected from a second checkout. Inspect git worktree list and create a distinct branch. If apply conflicts, preserve the entry until the result is verified.

## Interview practice

**30 seconds · Why prefer apply over pop during recovery?**

Apply leaves the saved entry available for comparison. Pop removes it after successful application. Neither makes a stash a shared backup.

**Two minutes · Two worktrees run tests against the same local database. Are they isolated?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Only their working directories and per-worktree Git state are distinct. Shared ports, external databases and caches can still collide. Give tests separate temporary databases and ports. Use separate clones if an exercise requires independent repository configuration.

</details>

**Five minutes · Design follow-up**

An urgent release interrupts a long feature. Preserve incomplete work, include only the fix and prove both branches still behave correctly.

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-stash Documentation](https://git-scm.com/docs/git-stash) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “Why prefer apply over pop during recovery?”
- **🟡 Recommended reading** · [Git - git-worktree Documentation](https://git-scm.com/docs/git-worktree) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — Two worktrees run tests against the same local database. Are they isolated?
- **🟢 Advanced and optional reading** · [Git - git-switch Documentation](https://git-scm.com/docs/git-switch) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Stash worktrees and interruptions and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Apply leaves the saved entry available for comparison.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-02-Rebase-squash-and-release-branches.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-01-Restore-reset-revert-and-reflog.md)
