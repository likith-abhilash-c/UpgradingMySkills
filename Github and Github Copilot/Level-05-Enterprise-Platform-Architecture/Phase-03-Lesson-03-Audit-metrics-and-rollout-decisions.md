# 45 · Audit metrics and rollout decisions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-02-Copilot-policies-seats-and-data-handling.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-and-architecture-decisions.md)

**Level 05 · Phase 03 · Platform reliability and AI governance**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [44 · Copilot policies seats and data handling](Phase-03-Lesson-02-Copilot-policies-seats-and-data-handling.md).

## Learning objective

Be ready to answer **Would you expand immediately based on these numbers?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

Audit records explain administrative changes. Usage metrics describe adoption within their coverage. Delivery outcomes such as cycle time, rework and escaped defects require separate measurement. A before-and-after shift can reflect staffing or work mix as much as a tool.

```text
baseline cohort → limited pilot → usage and quality measures → review → expand or pause
```

## Worked example

```text
Baseline median PR time 20 h, pilot 16 h
Baseline defects 2/100 changes, pilot 3/100
Spend per accepted change = attributable spend / accepted changes
```

### Hands-on assignment

Calculate the 20 percent median time reduction and one percentage point defect increase. Compare equivalent repositories and ticket sizes. Define a quality guardrail, minimum observation period, privacy-preserving aggregation and pause owner. Trace a simulated model policy change in the audit log design.

### Troubleshooting

If dashboards disagree, check active-user definitions, time windows, coverage and missing client data. Avoid ranking individuals by accepted lines. Verify whether a budget warns or actually blocks spend for the relevant product.

## Interview practice

**30 seconds · Would you expand immediately based on these numbers?**

No. The pilot looks faster but the quality signal needs investigation. I would review defect severity, sample size, comparable workloads and costs, then extend or pause against predeclared decision criteria.

**Two minutes · A team doubled accepted lines while rework rose. What should leadership see?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Report quality and delivery alongside adoption, with denominators and observation windows. Segment by work type and investigate qualitative feedback. Accepted text measures interaction volume and may increase when repetitive work grows.

</details>

**Five minutes · Design follow-up**

Plan a limited AI rollout with auditable integrations. Which measures and failure signals would cause you to pause expansion?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Interpreting usage and adoption metrics for GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/interpret-copilot-metrics) · 10 min
  - Focus on Up next and Reviewing overall usage trends. Use the documented behavior to answer “Would you expand immediately based on these numbers?”
- **🟡 Recommended reading** · [Reviewing the audit log for your organization](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) · 8 min
  - Focus on Accessing the organization's audit log via the web interface and Searching the audit log. Identify the assumption in this case that the reference helps test — A team doubled accepted lines while rework rose. What should leadership see?
- **🟢 Advanced and optional reading** · [Budgets for usage-based billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/budgets) · 12 min
  - Focus on Understanding budget controls and How billing flows through budgets. Find one limit or prerequisite relevant to Audit metrics and rollout decisions and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — The pilot looks faster but the quality signal needs investigation.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-02-Copilot-policies-seats-and-data-handling.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-01-Requirements-and-architecture-decisions.md)
