# 04 · Objects refs and history

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-03-Staging-and-atomic-commits.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-02-Ignore-rules-and-line-endings.md)

**Level 01 · Phase 02 · History and file policies**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **Very high**

**Prerequisites** — Complete [03 · Staging and atomic commits](Phase-01-Lesson-03-Staging-and-atomic-commits.md).

## Learning objective

Be ready to answer **Does Git store every commit as a patch?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

A commit identifies a root tree, parents, author and committer metadata, and a message. Trees map names and modes to objects. Blobs hold file content. Two commits can reuse a blob. A branch is a movable reference and HEAD normally names the checked-out branch.

```text
HEAD → refs/heads/main → commit → tree → README blob
```

## Worked example

```powershell
git log --oneline --graph --all
git cat-file -p HEAD
git cat-file -p 'HEAD^{tree}'
git rev-parse HEAD:README.md
git diff HEAD~1 HEAD
```

### Hands-on assignment

Sketch both handbook commits and follow the parent ID. Compare the README blob IDs at both revisions. Add a separate file in a third commit and confirm the unchanged README keeps its ID.

### Troubleshooting

An ambiguous HEAD~1 on a root commit means no first parent exists. Check git log and shallow history before blaming object loss.

## Interview practice

**30 seconds · Does Git store every commit as a patch?**

Its logical model is a snapshot with shared objects. Packfiles may compress objects using deltas. That physical optimization does not define the parent relationship or the meaning of a commit.

**Two minutes · Two engineers create equal files named a.txt and b.txt. Which objects can be shared?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Identical content in one object format yields the same blob ID. Names live in tree entries. Changing a filename can therefore change the tree and commit while leaving the blob unchanged. File permissions can also affect the tree independently of the blob.

</details>

**Five minutes · Design follow-up**

How would you show a reviewer exactly what changed when a large Windows checkout is integrated on Linux?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-cat-file Documentation](https://git-scm.com/docs/git-cat-file) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “Does Git store every commit as a patch?”
- **🟡 Recommended reading** · [Git - git-log Documentation](https://git-scm.com/docs/git-log) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — Two engineers create equal files named a.txt and b.txt. Which objects can be shared?
- **🟢 Advanced and optional reading** · [Git - gitglossary Documentation](https://git-scm.com/docs/gitglossary) · 12 min
  - Focus on DESCRIPTION. Find one limit or prerequisite relevant to Objects refs and history and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Its logical model is a snapshot with shared objects.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-03-Staging-and-atomic-commits.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-02-Ignore-rules-and-line-endings.md)
