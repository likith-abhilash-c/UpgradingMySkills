# 14 · Rebase squash and release branches

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-01-Conflict-resolution-with-tests.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-03-Stash-worktrees-and-interruptions.md)

**Level 02 · Phase 02 · Integration strategies**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [13 · Conflict resolution with tests](Phase-02-Lesson-01-Conflict-resolution-with-tests.md).

## Learning objective

Be ready to answer **When would you choose trunk-based development?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

Rebase replays changes on a new base, usually creating new commit IDs. Squash merging places a combined change on the target. A merge commit preserves ancestry. Cherry-pick copies a selected change, useful when a maintenance line needs one fix without unrelated features.

```text
main A → B and private A → C become main B → C-prime
```

## Worked example

```powershell
git branch backup/priority
git fetch origin
git rebase origin/main
git log --graph --oneline --all
git diff backup/priority HEAD
```

### Hands-on assignment

Use an unpublished feature branch with one commit and an advanced origin/main. Compare the graph and run tests. On a separate disposable release branch use git cherry-pick COMMIT_ID for the fix. Record dependencies and compare patch intent even if IDs differ.

### Troubleshooting

For a paused replay resolve, stage and use git rebase --continue, or --abort to return. Skipping discards a patch. Rewriting a shared branch can invalidate collaborators' work. Prefer coordination and a new branch.

## Interview practice

**30 seconds · When would you choose trunk-based development?**

For frequent delivery with small changes, fast checks and feature flags, short branches reduce divergence. Maintained versions can justify release branches with documented backports and retirement dates.

**Two minutes · An author wants to rebase a feature already used by three teams. What is at risk?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Replayed commits can give the same change new identities. Downstream branches may retain old ancestry and require manual reconciliation. Prefer a non-rewriting integration for shared work. If rewriting is essential, coordinate a freeze, preserve tips and verify downstream recovery.

</details>

**Five minutes · Design follow-up**

An urgent release interrupts a long feature. Preserve incomplete work, include only the fix and prove both branches still behave correctly.

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-rebase Documentation](https://git-scm.com/docs/git-rebase) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “When would you choose trunk-based development?”
- **🟡 Recommended reading** · [About merge methods on GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github) · 8 min
  - Focus on Squashing your merge commits and Rebasing and merging your commits. Identify the assumption in this case that the reference helps test — An author wants to rebase a feature already used by three teams. What is at risk?
- **🟢 Advanced and optional reading** · [Git - git-cherry-pick Documentation](https://git-scm.com/docs/git-cherry-pick) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Rebase squash and release branches and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — For frequent delivery with small changes, fast checks and feature flags, short branches reduce divergence.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-01-Conflict-resolution-with-tests.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-02-Lesson-03-Stash-worktrees-and-interruptions.md)
