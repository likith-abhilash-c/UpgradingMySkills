# 02.01.01 · ER Models and Cardinality

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-03-Project-01-Sales-Register.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-02-Functional-Dependencies-and-Normalization.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — Project 01 Sales Register  
**Phase** — Modeling and schema evolution

## The question to answer

**How do orders represent several products at different historical prices?**

An entity has identity. A relationship describes how instances associate. Resolve many-to-many purchases through an order line carrying quantity and the agreed price.

## Learning objectives

- Explain how to choose a constraint for each invariant.
- Demonstrate the result below and defend your answer to “Why store a price on the line if product already has one?”

## How it works

Read cardinality in both directions. One order owns zero or more draft lines. Each line belongs to exactly one order. A product may appear on many lines. The identifier (order_id,line_no) permits two discounts for the same product.

```mermaid
flowchart LR
Customer -->|places many| Order
Order -->|contains many| Line
Product -->|appears on many| Line
```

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
CREATE TABLE product_lab(id int PRIMARY KEY, sku varchar(30) UNIQUE NOT NULL);
CREATE TABLE line_lab(order_id int REFERENCES orders_lab(id),line_no int, product_id int NOT NULL REFERENCES product_lab(id), qty int NOT NULL CHECK(qty>0), price decimal(9,2) NOT NULL, PRIMARY KEY(order_id,line_no));
```

### Check your prediction

Insert product (7,'A') then line (1,1,7,2,20). Price times quantity gives 40. A duplicate line number within order 1 fails.

### Failure modes and trade-offs

A foreign key from line to order cannot ensure a submitted order contains at least one line. Enforce submission through a controlled transaction.

## Interview practice

### 30 seconds · How do orders represent several products at different historical prices?

An entity has identity. A relationship describes how instances associate.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why store a price on the line if product already has one?**

A product price is a current offer. A line price records a historical agreement. Updating the offer must leave old receipts reproducible.

### Five minutes · Design review

**Scenario** — Draw a conceptual model, annotate optionality and migrate one attribute safely.

**Sample design answer** — I would preserve the agreed price on each line while referencing the product catalog for its current description. During a schema change I would compare reconstructed receipts across old and new reads before retiring the old column.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A foreign key from line to order cannot ensure a submitted order contains at least one line. |
| 3–4 min | Compare a second approach using what you learned about foreign keys and referential integrity. |
| 4–5 min | Say how you would remove update anomalies and identify one result that would change your decision. |

## Independent assignment

Draw customer, order, line and product. Identify where a cancelled line and a price adjustment belong.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

The model is Customer 1 to many Orders, Order 1 to many Lines and Product 1 to many Lines. Put cancellation status on a line for partial cancellation. Preserve the paid price and post later adjustments separately so the original receipt can be reconstructed.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 8 min

Focus on **check, unique, primary and foreign keys**. For interviews, be ready to choose a constraint for each invariant.

### 🟡 Recommended Reading

[Primary and foreign key constraints - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints) · 12 min

Focus on **foreign keys and referential integrity**. For interviews, be ready to predict orphan rejection.

### 🟢 Advanced and Optional Reading

[Database normalization description](https://learn.microsoft.com/en-us/troubleshoot/microsoft-365-apps/access/database-normalization-description) · 18 min

Focus on **first through third normal forms**. For interviews, be ready to remove update anomalies.

## Revision and progress

**Recall cue** — Why store a price on the line if product already has one?  
**Key point** — A product price is a current offer.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-03-Project-01-Sales-Register.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-02-Functional-Dependencies-and-Normalization.md)
