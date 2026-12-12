# 05 · Ignore rules and line endings

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-01-Objects-refs-and-history.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-03-Branches-and-three-way-merges.md)

**Level 01 · Phase 02 · History and file policies**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **High**

**Prerequisites** — Complete [04 · Objects refs and history](Phase-02-Lesson-01-Objects-refs-and-history.md).

## Learning objective

Be ready to answer **Will ignoring a leaked token fix exposure?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

Ignore patterns reduce noise from untracked files. Attributes define how paths are treated, including normalization when adding text to the index and line endings at checkout. Versioned attributes help Windows and Linux contributors agree on bytes.

```text
working bytes → clean and normalize → index → checkout conversion
```

## Worked example

```powershell
Set-Content .gitignore '*.tmp'
Set-Content .gitattributes '*.md text eol=lf'
Set-Content trial.tmp 'sample'
git status --ignored --short
git ls-files --eol
```

### Hands-on assignment

Stage and commit only the policy files. Confirm trial.tmp appears with !!. On a practice branch preview git add --renormalize . followed by git diff --cached. Keep any reviewed normalization separate from feature edits.

### Troubleshooting

A tracked file remains tracked after adding a pattern. Check git ls-files -- path. If the team agrees, git rm --cached -- path stages removal from future snapshots while leaving the local copy. Prior history remains.

## Interview practice

**30 seconds · Will ignoring a leaked token fix exposure?**

No. Revoke or rotate it immediately through the provider, follow incident policy and assess affected logs and history. Ignore rules only help prevent accidental additions of untracked paths.

**Two minutes · A one-line Windows edit produces 800 changed lines. How do you bound the review?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Compare git diff --stat and git diff --ignore-space-at-eol. Check attribute policy and git ls-files --eol before concluding all differences are cosmetic. Agree on normalization, review it separately and reapply the semantic edit against the normalized baseline.

</details>

**Five minutes · Design follow-up**

How would you show a reviewer exactly what changed when a large Windows checkout is integrated on Linux?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - gitignore Documentation](https://git-scm.com/docs/gitignore) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “Will ignoring a leaked token fix exposure?”
- **🟡 Recommended reading** · [Git - gitattributes Documentation](https://git-scm.com/docs/gitattributes) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — A one-line Windows edit produces 800 changed lines. How do you bound the review?
- **🟢 Advanced and optional reading** · [Git - git-status Documentation](https://git-scm.com/docs/git-status) · 12 min
  - Focus on DESCRIPTION and OPTIONS. Find one limit or prerequisite relevant to Ignore rules and line endings and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Revoke or rotate it immediately through the provider, follow incident policy and assess affected logs and history.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-01-Objects-refs-and-history.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-03-Branches-and-three-way-merges.md)
