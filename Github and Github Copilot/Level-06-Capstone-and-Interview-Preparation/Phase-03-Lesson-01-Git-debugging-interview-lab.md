# 52 · Git debugging interview lab

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-03-Failure-drills-and-disaster-recovery.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-02-System-design-and-scale-interview.md)

**Level 06 · Phase 03 · Interview and portfolio defense**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [51 · Failure drills and disaster recovery](Phase-02-Lesson-03-Failure-drills-and-disaster-recovery.md).

## Learning objective

Be ready to answer **A colleague rebased and my commit vanished. What is your first move?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

An interviewer evaluating a lost-change report wants a model of state before commands. Separate dirty working files, local commits, remote-tracking observations and published history. A rescue branch keeps an object reachable while investigation continues.

```text
symptom → read-only inspection → preserve object → classify publication → recover → verify
```

## Worked example

```powershell
git status --short --branch
git log --all --graph --oneline -12
git reflog -8
git branch -vv
```

### Hands-on assignment

Use a disposable clone. Make a commit on a detached HEAD and switch back to main. Locate the commit using reflog and create a branch pointing to its ID. Demonstrate recovery with git show and a test. Repeat verbally for a published change that must be undone.

### Troubleshooting

An empty local reflog after a fresh clone is expected for work done elsewhere. Check the original clone, teammates' branches and backups. Avoid cleanup operations during recovery.

## Interview practice

**30 seconds · A colleague rebased and my commit vanished. What is your first move?**

I preserve both visible tips and inspect the original clone's reflog. I compare patch content because rebase can change IDs without losing work. If a patch is missing, I recover it on a new branch, test and open a coordinated PR.

**Two minutes · You found the old commit ID, yet cherry-pick reports an empty change. Why?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Equivalent content may already exist under a different ID or the resolution retained the same tree. Compare the patch and run the original regression test. Do not create an empty commit simply to make a recovery narrative look complete.

</details>

**Five minutes · Design follow-up**

Defend a real decision from your lab under a changed reliability or cost constraint. Explain which parts you tested and which require more evidence.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-reflog Documentation](https://git-scm.com/docs/git-reflog) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “A colleague rebased and my commit vanished. What is your first move?”
- **🟡 Recommended reading** · [Git - git-revert Documentation](https://git-scm.com/docs/git-revert) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — You found the old commit ID, yet cherry-pick reports an empty change. Why?
- **🟢 Advanced and optional reading** · [Git - git-bisect Documentation](https://git-scm.com/docs/git-bisect) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Git debugging interview lab and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — I preserve both visible tips and inspect the original clone's reflog.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-03-Failure-drills-and-disaster-recovery.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-02-System-design-and-scale-interview.md)
