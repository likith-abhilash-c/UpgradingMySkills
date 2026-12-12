# 06 · Branches and three way merges

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-02-Ignore-rules-and-line-endings.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-01-Accounts-authentication-and-remotes.md)

**Level 01 · Phase 02 · History and file policies**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **Very high**

**Prerequisites** — Complete [05 · Ignore rules and line endings](Phase-02-Lesson-02-Ignore-rules-and-line-endings.md).

## Learning objective

Be ready to answer **Why can a clean merge still break a service?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

Creating a branch records a new pointer cheaply. A fast-forward advances a pointer to a descendant. When tips diverge Git compares each side with a shared base and can create a two-parent merge commit. The graph records integration even if final file content is familiar.

```text
base → main change and topic change → merge with two parents
```

## Worked example

```powershell
git switch -c hours
Set-Content hours.md 'Weekdays only'
git add hours.md
git commit -m "Specify weekdays"
git switch main
git merge --ff-only hours
```

### Hands-on assignment

Start clean on main. Run the fast-forward. Repeat with a new branch and a different file, this time committing an independent change on main before merging normally. Compare git log --graph --oneline --all and git show -s --format=%P HEAD.

### Troubleshooting

If --ff-only refuses, inspect both tips with git log --left-right --oneline main...hours. Decide how to integrate according to team policy. Do not force a pointer just to remove the error.

## Interview practice

**30 seconds · Why can a clean merge still break a service?**

Git reconciles text. One branch may rename a setting while another adds a reader using its old name in a different file. Test the integrated behavior even when no textual conflict appears.

**Two minutes · Both branches add different files and merge cleanly. Why did the build fail?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Suppose one adds a generated report and the other a test that rejects generated files. Each change can pass alone. Run tests on the merged tree and improve integration checks. A clean merge only indicates Git found a textual combination.

</details>

**Five minutes · Design follow-up**

How would you show a reviewer exactly what changed when a large Windows checkout is integrated on Linux?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-switch Documentation](https://git-scm.com/docs/git-switch) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “Why can a clean merge still break a service?”
- **🟡 Recommended reading** · [Git - git-branch Documentation](https://git-scm.com/docs/git-branch) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — Both branches add different files and merge cleanly. Why did the build fail?
- **🟢 Advanced and optional reading** · [Git - git-merge Documentation](https://git-scm.com/docs/git-merge) · 12 min
  - Focus on DESCRIPTION and OPTIONS. Find one limit or prerequisite relevant to Branches and three way merges and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — One branch may rename a setting while another adds a reader using its old name in a different file.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-02-Ignore-rules-and-line-endings.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-01-Accounts-authentication-and-remotes.md)
