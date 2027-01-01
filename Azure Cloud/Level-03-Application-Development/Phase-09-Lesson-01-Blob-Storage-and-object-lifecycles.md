[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-02-Identity-Networking-and-Compute/Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md) · [Next lesson →](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md)

# 17 · Blob Storage and object lifecycles

Level 03 · Phase 09 · Durable storage  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **High**

**Before starting** — [Project 2 Deploy a health API](../Level-02-Identity-Networking-and-Compute/Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md)

## Engineering problem

Customers need private PDF receipts. Where should the API put the bytes?

**Learning objective** — Map Python client setup to object creation and retrieval. Demonstrate your answer with the exercise below.

## How it works

A storage account contains containers. Each blob is addressed by a name within a container. Block blobs suit documents. Uploads can stage blocks and commit a list. In a flat namespace a slash in a name can simply represent a prefix. Store the object key in the order record.

```mermaid
flowchart TD
    0["API identity"]
    0 --> 1["container"]
    1 --> 2["named blob"]
    2 --> 3["metadata reference"]
```

**Trace in words** — API identity → container → named blob → metadata reference

## Decision and trade-offs

Azure Files provides a file share for applications expecting filesystem protocols. A blob is an object accessed through service operations. A cooler access tier can reduce storage cost while increasing retrieval costs. Archive requires rehydration.



## Practical assignment

Use the example against a private practice container with a test identity granted blob data access. Upload a synthetic receipt, read it back and repeat the same upload. Compare create-only behavior with unconditional overwrite. Plan deletion after the agreed retention period.

```python
# pip install azure-storage-blob azure-identity
# BLOB_URL is a full HTTPS blob URL without credentials.
import os
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobClient
client = BlobClient.from_blob_url(os.environ["BLOB_URL"],
                                  credential=DefaultAzureCredential())
client.upload_blob(b"receipt-42", overwrite=False)
assert client.download_blob().readall() == b"receipt-42"
```

<details>
<summary>Check your result and explain any difference</summary>

The first read matches the bytes. A second create should raise ResourceExistsError. Compare content or version before treating a conflict as success. Test unauthorized access separately and record no real customer data.

</details>

## Interview practice

### 30 seconds · Why store a receipt outside SQL?

If access is mostly whole-document retrieval, object storage can scale independently. I retain searchable business metadata and the object key in SQL and reconcile the two stores after interrupted writes.

### Two minutes · What if the upload succeeds and the database write fails?

Use a stable object key and reconciliation for orphaned uploads. Protect against accidental deletion with an appropriate recovery policy. Stream large downloads and separate transient transfer failures from authorization errors.

**Expand the answer.** Azure Files provides a file share for applications expecting filesystem protocols. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — If access is mostly whole-document retrieval, object storage can scale independently.
- **Minutes 2–3** — Walk from **API identity** to **metadata reference**. Pause at **named blob** and describe the effect of its failure or omission.
- **Minute 4** — The first read matches the bytes.
- **Minute 5** — Stream large downloads and separate transient transfer failures from authorization errors. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Quickstart: Azure Blob Storage client library for Python](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python) · 15 min for selected material

Focus on **Install the packages**. Interview goal — Map Python client setup to object creation and retrieval.

### 🟡 Recommended reading

[Introduction to Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction) · 12 min for selected material

Focus on **Blob Storage**. Interview goal — Select a data service by access pattern.

### 🟢 Advanced and optional reading

[Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) · 20 min for selected material

Focus on **Zone-redundant storage**. Interview goal — State which copy survives a zone or regional loss.

## Revision and evidence

**Recall without notes** — Why store a receipt outside SQL? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-02-Identity-Networking-and-Compute/Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md) · [Next lesson →](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md)
