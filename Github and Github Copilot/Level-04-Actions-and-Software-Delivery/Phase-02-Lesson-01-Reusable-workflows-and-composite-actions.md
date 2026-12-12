# 31 · Reusable workflows and composite actions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-03-Artifacts-caches-and-reproducibility.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-02-Tokens-secrets-and-trust-boundaries.md)

**Level 04 · Phase 02 · Reusable and secure automation**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [30 · Artifacts caches and reproducibility](Phase-01-Lesson-03-Artifacts-caches-and-reproducibility.md).

## Learning objective

Be ready to answer **How would you roll this out across 100 repositories?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

A reusable workflow is called as a job and can orchestrate multiple jobs. A composite action bundles steps within a caller job. Typed inputs make the contract explicit. Separate implementation changes from adoption by publishing reviewed revisions.

```text
caller job → workflow_call inputs → called jobs → outputs
```

## Worked example

```yaml
# .github/workflows/shared.yml
on:
  workflow_call:
    inputs:
      version:
        required: true
        type: string
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: ${{ inputs.version }}
      - run: python -m unittest -v
```

### Hands-on assignment

In ci.yml add a job with uses: ./.github/workflows/shared.yml and with: {version: '3.12'} at job scope. Compare with the original job, then deliberately omit the required input on a branch. Record the validation failure and restore it.

### Troubleshooting

A job calling a reusable workflow does not also declare its own steps. Confirm access to private shared repositories. Avoid inheriting every secret when only a named input is necessary.

## Interview practice

**30 seconds · How would you roll this out across 100 repositories?**

Version the contract, test against representative callers and pin external references. Migrate a pilot group through PRs, track failures and retain the last known-good revision for rollback.

**Two minutes · An organization changes a required workflow input. How do you avoid breaking callers?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Introduce an optional input with a compatible default, publish a migration guide and test both old and new callers. Track adoption. Make it mandatory only in a new contract revision with a defined retirement date for the old version.

</details>

**Five minutes · Design follow-up**

Draw the credential path for promotion from an untrusted change to an approved staging job. Where is each permission granted?

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Reusing workflow configurations](https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations) · 10 min
  - Focus on Reusable workflows and Workflow templates. Use the documented behavior to answer “How would you roll this out across 100 repositories?”
- **🟡 Recommended reading** · [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · 8 min
  - Focus on About YAML syntax for workflows and name. Identify the assumption in this case that the reference helps test — An organization changes a required workflow input. How do you avoid breaking callers?
- **🟢 Advanced and optional reading** · [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) · 12 min
  - Focus on Writing workflows and Mitigating the risks of untrusted code checkout. Find one limit or prerequisite relevant to Reusable workflows and composite actions and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Version the contract, test against representative callers and pin external references.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-03-Artifacts-caches-and-reproducibility.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-02-Tokens-secrets-and-trust-boundaries.md)
