# 06.01.02 · OLTP OLAP and Star Schemas

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-01-Relational-Document-and-Key-Value-Stores.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-03-Project-06-Incremental-Revenue-Mart.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Relational Document and Key Value Stores  
**Phase** — Choosing a data model

## The question to answer

**Why separate operational orders from a revenue mart?**

OLTP serves short correctness-sensitive transactions. OLAP scans and groups history. A fact table records measurements at an explicit grain. Dimensions supply descriptive context.

## Learning objectives

- Explain how to separate transactional and analytical needs.
- Demonstrate the result below and defend your answer to “Can daily balances be summed for a month?”

## How it works

Use one fact per paid order for this example. A date dimension describes reporting periods. A type 1 dimension overwrites attributes. Type 2 inserts a new surrogate-key version with nonoverlapping effective dates. Resolve the correct version at event time.

## Guided lab

### Starting data

Use a fresh, private practice database for this exercise. Run this once if the tables are absent. For repeat practice use a fresh copy. Shared-session experiments need both connections pointing to the **same committed tables**. One row represents one order in a single currency.

```sql
CREATE TABLE customers_lab(id int PRIMARY KEY);
CREATE TABLE orders_lab(
 id int PRIMARY KEY,
 customer_id int NOT NULL REFERENCES customers_lab(id),
 amount decimal(12,2) NOT NULL CHECK(amount>=0),
 state varchar(12) NOT NULL,
 placed date NOT NULL
);
INSERT INTO customers_lab(id) VALUES (1),(2),(3);
INSERT INTO orders_lab(id,customer_id,amount,state,placed) VALUES
 (1,1,40,'paid','20260101'),
 (2,1,40,'pending','20260102'),
 (3,2,80,'paid','20260103'),
 (4,2,20,'cancelled','20260104');
```

Predict the outcome before execution.

```sql
SELECT placed,COUNT(*) AS paid_orders,SUM(amount) AS revenue FROM orders_lab WHERE state='paid' GROUP BY placed ORDER BY placed;
```

### Check your prediction

With the seed dates expect January 1 worth 40 and January 3 worth 80. A product dimension cannot correctly divide order totals without line facts or an allocation rule.

### Failure modes and trade-offs

Adding daily distinct customers overcounts repeat buyers. Inventory balances are usually additive across stores but unsuitable for summing across time.

## Interview practice

### 30 seconds · Why separate operational orders from a revenue mart?

OLTP serves short correctness-sensitive transactions. OLAP scans and groups history.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can daily balances be summed for a month?**

That counts the same carried balance repeatedly. Choose a month-end snapshot or time-weighted average according to the business question.

### Five minutes · Design review

**Scenario** — Write a storage decision record and reconcile a small analytical mart.

**Sample design answer** — I would retain a normalized operational source, move historical summaries into a fact model and reconcile every load by business key. Late cancellations need explicit handling. I would demonstrate the error by cancelling an already imported order.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Adding daily distinct customers overcounts repeat buyers. |
| 3–4 min | Compare a second approach using what you learned about facts, dimensions and slowly changing attributes. |
| 4–5 min | Say how you would choose a freshness budget and identify one result that would change your decision. |

## Independent assignment

Design a line-grain fact and two buyer-region versions. Move a buyer mid-month and preserve the original regional attribution.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use (order_id,line_no) as the source fact identity. Resolve buyer region via effective_from <= order_time and order_time < effective_to, with an open-ended current version. A mid-month move produces separate dimension keys without rewriting earlier sales.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Online Transaction Processing (OLTP) - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-transaction-processing) · 8 min

Focus on **workload characteristics**. For interviews, be ready to separate transactional and analytical needs.

### 🟡 Recommended Reading

[Understand star schema and the importance for Power BI - Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) · 12 min

Focus on **facts, dimensions and slowly changing attributes**. For interviews, be ready to preserve historical context.

### 🟢 Advanced and Optional Reading

[Materialized View Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/materialized-view) · 18 min

Focus on **precomputation trade-offs**. For interviews, be ready to choose a freshness budget.

## Revision and progress

**Recall cue** — Can daily balances be summed for a month?  
**Key point** — That counts the same carried balance repeatedly.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-01-Relational-Document-and-Key-Value-Stores.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-03-Project-06-Incremental-Revenue-Mart.md)
