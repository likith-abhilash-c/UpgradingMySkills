# 17 · Bisect blame and regression isolation

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-01-Restore-reset-revert-and-reflog.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-03-Tags-releases-and-backports.md)

**Level 02 · Phase 03 · Incident drills**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [16 · Restore reset revert and reflog](Phase-03-Lesson-01-Restore-reset-revert-and-reflog.md).

## Learning objective

Be ready to answer **How many tests for 128 candidate commits?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

Bisect chooses candidate commits between known good and bad revisions. A deterministic classification can halve the search each round on a linear history. Blame identifies the last change to a line and may point to formatting instead of the decision that caused a defect.

```text
good → unknown revisions → bad → test midpoint → narrower interval
```

### External checker

Save as ../check_boundary.py. Run only against trusted practice commits. The subprocess imports from the current checked-out directory.

```python
import subprocess, sys
probe = "from queue_rule import priority; print(priority(60))"
run = subprocess.run([sys.executable, "-c", probe], text=True, capture_output=True)
if run.returncode:
    sys.exit(125)
sys.exit(0 if run.stdout.strip() == "urgent" else 1)
```

Replace GOOD_ID with a verified earlier commit. Always end the experiment with git bisect reset, including after an inconclusive run.

## Worked example

```powershell
git bisect start
git bisect bad HEAD
git bisect good GOOD_ID
git bisect run python ../check_boundary.py
git bisect reset
```

### Hands-on assignment

In a disposable history introduce > in place of >= between harmless edits. Put a checker outside the repository that uses the following subprocess example. Record the first bad ID and confirm by running both parent and child.

### Troubleshooting

Exit 0 means good, 1 through 127 except 125 mean bad, and 125 skips an untestable revision. A missing dependency can masquerade as a failure. Validate the harness on both endpoints before automation.

## Interview practice

**30 seconds · How many tests for 128 candidate commits?**

About seven midpoint decisions in an ideal linear history with reliable endpoints. Merges, skipped builds and flaky behavior complicate that estimate. Reproduce the result independently.

**Two minutes · Your checker fails randomly once in ten runs. Is bisect still reliable?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

A single false bad decision can discard the correct interval. Stabilize dependencies and seeds, repeat known endpoints and mark inconclusive candidates untestable. Report a range when evidence cannot distinguish adjacent revisions.

</details>

**Five minutes · Design follow-up**

A release changed SLA behavior. Identify a safe recovery path, how to isolate the regression and what evidence to publish with the correction.

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-bisect Documentation](https://git-scm.com/docs/git-bisect) · 10 min
  - Focus on DESCRIPTION and EXAMPLES. Use the documented behavior to answer “How many tests for 128 candidate commits?”
- **🟡 Recommended reading** · [Git - git-blame Documentation](https://git-scm.com/docs/git-blame) · 8 min
  - Focus on DESCRIPTION and OPTIONS. Identify the assumption in this case that the reference helps test — Your checker fails randomly once in ten runs. Is bisect still reliable?
- **🟢 Advanced and optional reading** · [Git - git-log Documentation](https://git-scm.com/docs/git-log) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Bisect blame and regression isolation and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — About seven midpoint decisions in an ideal linear history with reliable endpoints.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-01-Restore-reset-revert-and-reflog.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-03-Tags-releases-and-backports.md)
