# 40 · Large repositories and recovery

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-03-Teams-rulesets-and-merge-queues.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-02-Runner-isolation-and-capacity.md)

**Level 05 · Phase 02 · Scale and integration**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [39 · Teams rulesets and merge queues](Phase-01-Lesson-03-Teams-rulesets-and-merge-queues.md).

## Learning objective

Be ready to answer **Would sparse checkout solve a slow first clone?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

Sparse checkout limits materialized paths. Partial clone can defer eligible object downloads when supported. Git LFS uses pointer files and a separate object store. A bundle captures selected Git history and refs for transfer. Recovery must include data outside those objects.

```text
Git refs and objects plus LFS content plus platform metadata → separate restore checks
```

## Worked example

```powershell
git bundle create ../queue.bundle --all
git bundle verify ../queue.bundle
git clone ../queue.bundle ../restored-queue
git -C ../restored-queue fsck --full
```

### Hands-on assignment

Use a clean committed repository. Compare git rev-parse HEAD in both copies and run tests in the restore. In a second clone try git sparse-checkout init --cone and git sparse-checkout set src tests for a repository with those folders. Measure disk and startup time separately.

### Troubleshooting

A successful fsck cannot confirm that LFS objects, issues or secrets are available. Test opening a representative large file and recreating configuration from approved sources. Protect backup copies like source code.

## Interview practice

**30 seconds · Would sparse checkout solve a slow first clone?**

It mainly reduces the working set. For transfer costs evaluate partial clone with server support, history needs and subsequent on-demand fetches. Measure total developer setup time.

**Two minutes · A bundle restores every branch but the design assets are tiny text files. Why?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Those files may be LFS pointers. Restore the separate LFS store and verify representative content against expected object IDs. Treat the restore as incomplete until assets can be opened in a clean environment.

</details>

**Five minutes · Design follow-up**

Size the platform for larger repositories and peak build demand. Which bottleneck would you measure first and why?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-sparse-checkout Documentation](https://git-scm.com/docs/git-sparse-checkout) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “Would sparse checkout solve a slow first clone?”
- **🟡 Recommended reading** · [About Git Large File Storage](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage) · 8 min
  - Focus on About Git Large File Storage and Pointer file format. Identify the assumption in this case that the reference helps test — A bundle restores every branch but the design assets are tiny text files. Why?
- **🟢 Advanced and optional reading** · [Git - git-bundle Documentation](https://git-scm.com/docs/git-bundle) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Large repositories and recovery and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It mainly reduces the working set.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-03-Teams-rulesets-and-merge-queues.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-02-Runner-isolation-and-capacity.md)
