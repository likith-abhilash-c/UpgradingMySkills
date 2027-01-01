[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-13-Lesson-01-Container-Apps-and-revisions.md) · [Next lesson →](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md)

# 26 · AKS workloads and service discovery

Level 04 · Phase 13 · Containers and orchestration  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **High**

**Before starting** — [Container Apps and revisions](Phase-13-Lesson-01-Container-Apps-and-revisions.md)

## Engineering problem

When does a team need direct Kubernetes control for order workers?

**Learning objective** — Trace control plane, node and workload responsibilities. Demonstrate your answer with the exercise below.

## How it works

AKS manages a Kubernetes control plane. Node pools supply worker capacity. A Deployment declares a desired replica count and pod template. Controllers reconcile actual state, the scheduler places pods and kubelets start containers. A Service selects endpoints by labels.

```mermaid
flowchart TD
    0["Deployment"]
    0 --> 1["ReplicaSet"]
    1 --> 2["scheduled pods"]
    2 --> 3["ready endpoints"]
    3 --> 4["Service"]
```

**Trace in words** — Deployment → ReplicaSet → scheduled pods → ready endpoints → Service

## Decision and trade-offs

Pod scaling changes replicas. Node scaling changes available machines. A pending pod may lack requested CPU or violate placement rules. Container Apps removes much cluster administration when direct Kubernetes APIs are unnecessary.

The image name deliberately uses a non-resolving domain for review. Replace it with your authorized registry digest before deployment. In a practice cluster compare `kubectl get pods --show-labels` with `kubectl get endpointslices`. Inspect scheduling conditions with `kubectl describe pod <name>`.

## Practical assignment

Review the manifest below. Predict endpoints if the selector changes to worker. Calculate requested CPU for three pods at 250m each and decide whether a node with 600m free can fit them. Add a readiness probe to your design.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: orders}
spec:
  replicas: 3
  selector: {matchLabels: {app: orders}}
  template:
    metadata: {labels: {app: orders}}
    spec:
      containers:
        - name: api
          image: example.invalid/orders:lab
          resources: {requests: {cpu: 250m}}
          readinessProbe:
            httpGet: {path: /health, port: 8000}
---
apiVersion: v1
kind: Service
metadata: {name: orders}
spec:
  selector: {app: orders}
  ports: [{port: 80, targetPort: 8000}]
```

<details>
<summary>Check your result and explain any difference</summary>

The mismatched Service selects no matching API pods. Three replicas request 750m and at most two fit on that node. Check events, labels and readiness before exposing traffic. Use a dedicated workload identity and limit cluster privileges.

</details>

## Interview practice

### 30 seconds · What does a Kubernetes Service solve?

Pods can move and change addresses. A Service gives clients a stable discovery target and uses matching ready endpoints. I check selectors and target ports before blaming the cluster network.

### Two minutes · Why can running pods still produce a 503?

Running does not imply ready. Inspect service endpoints, probe paths and target ports. Check for resource throttling and rollout changes. Use disruption budgets and zone placement appropriate to the failure model.

**Expand the answer.** Pod scaling changes replicas. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Pods can move and change addresses.
- **Minutes 2–3** — Walk from **Deployment** to **Service**. Pause at **scheduled pods** and describe the effect of its failure or omission.
- **Minute 4** — The mismatched Service selects no matching API pods.
- **Minute 5** — Use disruption budgets and zone placement appropriate to the failure model. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Core concepts for Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/core-aks-concepts) · 15 min for selected material

Focus on **Cluster components**. Interview goal — Trace control plane, node and workload responsibilities.

### 🟡 Recommended reading

[Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview) · 12 min for selected material

Focus on **Features**. Interview goal — Identify which orchestration tasks the platform manages.

### 🟢 Advanced and optional reading

[Design interservice communication for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication) · 20 min for selected material

Focus on **Challenges**. Interview goal — Choose synchronous or asynchronous interaction at a service boundary.

## Revision and evidence

**Recall without notes** — What does a Kubernetes Service solve? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-13-Lesson-01-Container-Apps-and-revisions.md) · [Next lesson →](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md)
