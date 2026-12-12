[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-02-Production-incident-interview.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-04-Lesson-02-Project-6-Dispatch-capstone.md)

# 47 · System design and experience interview

**Level 06 / Phase 04 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Production incident interview |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**How would you defend a modular monolith to an interviewer?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Start with correctness, workload and team constraints. A single deployment can retain explicit module ownership and local transactions. Independent deployments earn their complexity when a measured bottleneck or ownership requirement demands isolation.

## How it works

Clarify requirements → estimate peak load → choose consistency boundaries → trace one write and read → inject failure → explain evolution. Separate measured facts from estimates and name the decision that would change under a tenfold increase.


## Prediction and implementation

Read the diagram or sample observations from left to right. Predict the outcome before reading the explanation.

```text
Client -> Orders API -> SQL [Orders, Requests, Outbox]
                            v
                         Relay -> Queue -> Worker -> Fulfilment
Client -> Status API -> tenant-scoped order view
```

**Expected behavior** — The write can commit without waiting for fulfilment. A status read may observe Pending. A backlog affects completion time before it necessarily affects acceptance latency.

## Production scenario and troubleshooting

Splitting by technical layer creates network hops without clear business ownership. Consider extracting fulfilment first if scaling or failures justify it. Agree on event versions and ownership before moving data.

## Practical assignment

Run a 45-minute mock. Spend 5 minutes clarifying, 10 estimating and modelling, 15 tracing flows, 10 on failures and 5 summarizing. Prepare one real work example and one explicitly labelled lab example. State exactly what you owned.

## Interview rehearsal and assessment

**Opening question** — How would you defend a modular monolith to an interviewer?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How do you describe work owned by another team?

**Sample answer** — Identify their responsibility and the interface you used. State your own change and verification method. Use conditional language for proposed improvements and say when measurements are unavailable.

## Reading plan

### 🔴 Mandatory Reading

[Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) · 12 min for selected material

Focus on **What is a monolithic application?**. Use the terminology to answer in an interview — How would you defend a modular monolith to an interviewer?

### 🟡 Recommended Reading

[Strangler Fig pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig) · 10 min for selected material

Focus on **Workload design**. Connect the reading to this follow-up in an interview — How do you describe work owned by another team?

### 🟢 Advanced and Optional Reading

[Best practices for RESTful web API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) · 15 min for selected material

Focus on **RESTful web API design concepts**. Use the source to evaluate this design concern in an interview — Splitting by technical layer creates network hops without clear business ownership.

## Quick revision

- Start with correctness, workload and team constraints.
- The write can commit without waiting for fulfilment.
- Splitting by technical layer creates network hops without clear business ownership.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-02-Production-incident-interview.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-04-Lesson-02-Project-6-Dispatch-capstone.md)
