[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-03-Application-Development/Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md) · [Next lesson →](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md)

# 25 · Container Apps and revisions

Level 04 · Phase 13 · Containers and orchestration  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **High**

**Before starting** — [Project 3 Reliable receipt worker](../Level-03-Application-Development/Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md)

## Engineering problem

A team wants to ship the same API image through test and production. What changes at release time?

**Learning objective** — Distinguish a provisioned revision from a healthy running version. Demonstrate your answer with the exercise below.

## How it works

An image packages application files and runtime dependencies. A registry stores versions. A Container Apps environment hosts apps. A revision captures a versioned template and replicas run that template. Ingress routes requests to ready replicas. Revision scope and application scope affect how updates propagate.

```mermaid
flowchart TD
    0["Source"]
    0 --> 1["image digest"]
    1 --> 2["registry"]
    2 --> 3["revision"]
    3 --> 4["replicas"]
    4 --> 5["ingress"]
```

**Trace in words** — Source → image digest → registry → revision → replicas → ingress

## Decision and trade-offs

Single revision mode simplifies replacement. Multiple revision mode enables controlled traffic splitting. A digest identifies exact bytes. A mutable tag can point at different bytes on a later pull. Scaling to zero can increase first-request latency.

Save as Dockerfile beside the Level 2 app.py and requirements.txt. Use `docker build -t orders:lab .` then `docker run --rm -p 127.0.0.1:8000:8000 orders:lab`. Request /health on port 8000. Stop with Ctrl+C. The floating base tag is convenient for a lab. Record a reviewed digest and lock dependencies for release.

## Practical assignment

Build the local image using the earlier health app. Test port mapping, stop the container and restart from the image. Model a 90/10 split across old and new revisions for 2000 requests. Define the rollback condition and record the previous digest.

```dockerfile
FROM python:3.12-slim
WORKDIR /srv
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
USER 10001
EXPOSE 8000
CMD ["gunicorn","--bind","0.0.0.0:8000","app:app"]
```

<details>
<summary>Check your result and explain any difference</summary>

Expect roughly 200 candidate requests. If 10 fail, the candidate rate is 5 percent even if the aggregate is only 0.5 percent. Shift traffic back and inspect startup probes, target port and image pull identity.

</details>

## Interview practice

### 30 seconds · Why split traffic between revisions?

I can expose a small share to the new build, compare health by revision and restore traffic quickly. That works only when the old version can still handle the current data and configuration.

### Two minutes · What makes rollback unsafe even with an old image?

A destructive schema migration or changed shared secret can break both revisions. Keep changes compatible, pin approved images and restrict registry push rights. Measure cold starts before changing minimum replicas.

**Expand the answer.** Single revision mode simplifies replacement. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I can expose a small share to the new build, compare health by revision and restore traffic quickly.
- **Minutes 2–3** — Walk from **Source** to **ingress**. Pause at **revision** and describe the effect of its failure or omission.
- **Minute 4** — Expect roughly 200 candidate requests.
- **Minute 5** — Measure cold starts before changing minimum replicas. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Update and deploy changes in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/revisions) · 15 min for selected material

Focus on **Lifecycle**. Interview goal — Distinguish a provisioned revision from a healthy running version.

### 🟡 Recommended reading

[Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview) · 12 min for selected material

Focus on **Features**. Interview goal — Identify which orchestration tasks the platform manages.

### 🟢 Advanced and optional reading

[Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) · 20 min for selected material

Focus on **Architecture**. Interview goal — Eliminate unsuitable hosts using runtime and network constraints.

## Revision and evidence

**Recall without notes** — Why split traffic between revisions? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-03-Application-Development/Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md) · [Next lesson →](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md)
