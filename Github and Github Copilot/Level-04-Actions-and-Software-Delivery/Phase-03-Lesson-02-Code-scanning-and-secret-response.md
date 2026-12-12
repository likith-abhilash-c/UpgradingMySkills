# 35 · Code scanning and secret response

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-01-Dependency-review-and-Dependabot.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-03-Packages-provenance-and-rollback.md)

**Level 04 · Phase 03 · Supply chain and operations**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [34 · Dependency review and Dependabot](Phase-03-Lesson-01-Dependency-review-and-Dependabot.md).

## Learning objective

Be ready to answer **Why is deleting the line insufficient?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

Code scanning analyzes supported source patterns and data flow. Secret scanning looks for credential-like material. Different findings require different owners. A potential credential exposure needs containment, while a code finding needs evidence about the affected path and a tested fix.

```text
alert → classify → owner → containment or code change → verification → closure
```

## Worked example

```text
Record — alert type, affected ref, owner, first seen, scope
Evidence — redacted location, action taken, verification, residual risk
Follow-up — prevention change, accountable reviewer, due date
```

### Hands-on assignment

Use fictional alerts only. For a detected credential record immediate revocation, replacement, consumer validation and audit review. For a code-quality finding trace the input and expected output, add a regression test and verify the next scan. Check whether default CodeQL setup is available in the lab.

### Troubleshooting

A missing result can indicate unsupported language, failed extraction or no eligible run. Check analysis status and ref. Never paste suspected secrets into chat, issues or build logs.

## Interview practice

**30 seconds · Why is deleting the line insufficient?**

Earlier commits, clones and logs can retain the value. Revocation removes its future authority. I coordinate investigation, replacement and any history cleanup separately and document residual exposure.

**Two minutes · A scanner reports no findings after the repository switched languages. Is coverage intact?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Inspect the languages and files actually analyzed, successful extraction and the target commit. Compare against the new build configuration. Establish an explicit coverage check so absence of results cannot be mistaken for a complete analysis.

</details>

**Five minutes · Design follow-up**

An urgent package correction is required. Trace the dependency, reviewed fix, build identity and deployment rollback decision.

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Code scanning](https://docs.github.com/en/code-security/concepts/code-scanning/code-scanning) · 10 min
  - Focus on Up next and About tools for code scanning. Use the documented behavior to answer “Why is deleting the line insufficient?”
- **🟡 Recommended reading** · [Code scanning with CodeQL](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning) · 8 min
  - Focus on About CodeQL and Modeling custom or niche frameworks. Identify the assumption in this case that the reference helps test — A scanner reports no findings after the repository switched languages. Is coverage intact?
- **🟢 Advanced and optional reading** · [About secret scanning alerts](https://docs.github.com/en/code-security/concepts/secret-security/about-alerts) · 12 min
  - Focus on About types of alerts and About user alerts. Find one limit or prerequisite relevant to Code scanning and secret response and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Earlier commits, clones and logs can retain the value.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-01-Dependency-review-and-Dependabot.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-03-Packages-provenance-and-rollback.md)
