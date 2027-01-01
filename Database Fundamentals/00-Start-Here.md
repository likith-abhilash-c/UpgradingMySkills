# Database Fundamentals

**Current lesson** · 🟡 Level 01 / Phase 01 / Lesson 01 · [Databases and the DBMS](Level-01-Relational-Foundations/Phase-01-Lesson-01-Databases-and-the-DBMS.md)

A database preserves facts beyond one program run. Relational systems represent those facts as tables, enforce rules and answer questions through SQL. The same logical result can come from very different physical plans. This course follows an order from a simple row through application code, concurrent transactions, storage, recovery and distributed reporting.

## Progress

| Measure | Current state |
|---|---|
| Lessons | 0 / 54 completed · 54 unfinished including 1 in progress · 0% |
| Independent assignments | 0 / 54 completed |
| Projects | 0 / 7 completed |
| Interview readiness | Unassessed · 0 / 6 level reviews passed |
| Revision queue | No topics flagged yet |

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

Read in numeric order. The first lesson's previous link and the last lesson's next link return here. A file or an explanation alone never earns completion. Advance in chat only with this exact message.

> I am done with the current step and completed understanding it, please proceed to next step

On that message update the lesson, level guide, roadmap checkboxes and counts. Set the next unfinished lesson in progress. Compute completion as 100 × completed lessons / 54. Record assignment and project evidence separately. Flag uncertain topics for revision and return to them after a day, a week and a month. Retain personal notes and integrate clarifications under the relevant topic.

## Entry and objectives

No previous database knowledge is required. Start with the first query on paper. By lesson three, use an editor and a private development database. Basic command-line skills help for recovery. For the final project choose a programming language you already know and a driver that supports transactions and bound values.

By graduation you should be able to model a business rule, prove SQL results on awkward inputs, design a safe write path, diagnose a regression, recover an isolated database and defend architecture decisions using measured evidence.

**Time budget** · 153 h of planned study, including required reading and assignments. At eight hours a week allow about 19.1 weeks before revision. Reserve an extra 20–30% for repeat labs, interview feedback and unfamiliar tools. Optional reading is additional.

## Tools and version boundaries

- Windows primary lab — [SQL Server installation](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server) with a development edition or suitable local edition, [SSMS installation](https://learn.microsoft.com/en-us/ssms/install/install) and [first connection](https://learn.microsoft.com/en-us/ssms/quickstarts/ssms-connect-query-sql-server). Use [SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025) as the modern T-SQL reference. Check server edition and database compatibility before assuming a feature exists.
- Second engine — [PostgreSQL for Windows](https://www.postgresql.org/download/windows/), psql and [pgAdmin Query Tool](https://www.pgadmin.org/docs/pgadmin4/latest/query_tool.html). PostgreSQL examples target stable 19 syntax or earlier. Links to current manuals track the stable release. Select your installed major in the manual for older labs.
- Keep .sql scripts and Markdown in VS Code with Git. Use synthetic data. Use a dedicated database, never an existing company connection. Store credentials outside scripts. Measure load only on isolated systems.
- Run unlabelled examples as shared SQL. For labelled examples run only the indicated dialect. Use separate SSMS batches for view definitions. Treat legacy NOLOCK advice as a consistency risk. Prefer explicit joins, parameter binding and measured plans.
- Seed data represents three customers and four orders in one currency. Recreate a clean lab between independent changes. For a second connection use the same committed instance and database. For the three capstone milestones retain the same project schema.

## Interview strategy

Start with a 30-second answer in plain language. Spend two minutes tracing an example and five defending a design under failure. In timed practice ask about ties, nulls, scale and consistency first. Score correctness, explanation, tests, trade-offs and ownership separately from 0 to 2 each. Aim for at least 8/10 twice with no zero. This is a practice target.

For company examples describe the actual situation, your task, your own change and the outcome you observed. When evidence is missing say so. Label every synthetic result as a lab measurement. Never share proprietary data or claim responsibility for another team's deployment.

## Portfolio milestones

- [ ] [Project 01 Sales Register](Level-01-Relational-Foundations/Phase-03-Lesson-03-Project-01-Sales-Register.md) — Deliver schema, seed, report and three boundary tests. Require unique IDs, no personal fields and the same output on both engines.
- [ ] [Project 02 Customer Statement](Level-02-Relational-Design-and-Querying/Phase-03-Lesson-03-Project-02-Customer-Statement.md) — Deliver an ER diagram, reporting view, reconciliation query and regression fixture with a repeated payment attempt. Restrict the view to required columns.
- [ ] [Project 03 Idempotent Checkout](Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md) — Deliver the corrected transaction, receipt lookup and two-client test. Require one success for the last unit, identical replay, conflict on changed SKU and no orphan claims.
- [ ] [Project 04 Performance Investigation](Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-03-Project-04-Performance-Investigation.md) — Submit plans, timing data, index bytes, write comparison and rollback SQL. Choose a latency target before testing. Reject a change that breaks result equivalence.
- [ ] [Project 05 Recovery Game Day](Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md) — Deliver a dated runbook, protected archive inventory, measured RTO, missing IDs and corrective action. Fail the drill if validation or access tests fail.
- [ ] [Project 06 Incremental Revenue Mart](Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-03-Project-06-Incremental-Revenue-Mart.md) — Deliver staging checks, a corrected cancellation path, replay tests, source-to-target reconciliation and a freshness metric. Require 80 after cancellation and repeated reload.
- [ ] [Project 07A Domain and API Design](Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-01-Project-07A-Domain-and-API-Design.md) — Complete design, implementation and release review across milestones A–C. Submit one reproducible repository.

## Full learning sequence and competency milestones

### [Level 01 · Relational Foundations](Level-01-Relational-Foundations/00-Level-Guide.md) · 11 h

Build a trustworthy order register.

**Phase 01 · Databases and tools**

- [ ] 🟡 01.01.01 · [Databases and the DBMS](Level-01-Relational-Foundations/Phase-01-Lesson-01-Databases-and-the-DBMS.md)
- [ ] ⬜ 01.01.02 · [Clients Servers and Sessions](Level-01-Relational-Foundations/Phase-01-Lesson-02-Clients-Servers-and-Sessions.md)
- [ ] ⬜ 01.01.03 · [Local Lab and SQL Dialects](Level-01-Relational-Foundations/Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md)

**Phase 02 · Tables and integrity**

- [ ] ⬜ 01.02.01 · [Rows Types and Precision](Level-01-Relational-Foundations/Phase-02-Lesson-01-Rows-Types-and-Precision.md)
- [ ] ⬜ 01.02.02 · [Keys Constraints and Relationships](Level-01-Relational-Foundations/Phase-02-Lesson-02-Keys-Constraints-and-Relationships.md)
- [ ] ⬜ 01.02.03 · [NULL and Three Valued Logic](Level-01-Relational-Foundations/Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md)

**Phase 03 · Writing and reading SQL**

- [ ] ⬜ 01.03.01 · [CRUD and Safe Changes](Level-01-Relational-Foundations/Phase-03-Lesson-01-CRUD-and-Safe-Changes.md)
- [ ] ⬜ 01.03.02 · [Filtering Sorting and Paging](Level-01-Relational-Foundations/Phase-03-Lesson-02-Filtering-Sorting-and-Paging.md)
- [ ] ⬜ 01.03.03 · [Project 01 Sales Register](Level-01-Relational-Foundations/Phase-03-Lesson-03-Project-01-Sales-Register.md)


### [Level 02 · Relational Design and Querying](Level-02-Relational-Design-and-Querying/00-Level-Guide.md) · 17 h

Design a normalized checkout and reconcile customer totals.

**Phase 01 · Modeling and schema evolution**

- [ ] ⬜ 02.01.01 · [ER Models and Cardinality](Level-02-Relational-Design-and-Querying/Phase-01-Lesson-01-ER-Models-and-Cardinality.md)
- [ ] ⬜ 02.01.02 · [Functional Dependencies and Normalization](Level-02-Relational-Design-and-Querying/Phase-01-Lesson-02-Functional-Dependencies-and-Normalization.md)
- [ ] ⬜ 02.01.03 · [Schema Migrations and Defaults](Level-02-Relational-Design-and-Querying/Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md)

**Phase 02 · Combining and reducing rows**

- [ ] ⬜ 02.02.01 · [Inner Outer and Cross Joins](Level-02-Relational-Design-and-Querying/Phase-02-Lesson-01-Inner-Outer-and-Cross-Joins.md)
- [ ] ⬜ 02.02.02 · [Grouping Aggregates and HAVING](Level-02-Relational-Design-and-Querying/Phase-02-Lesson-02-Grouping-Aggregates-and-HAVING.md)
- [ ] ⬜ 02.02.03 · [Subqueries EXISTS and Set Operations](Level-02-Relational-Design-and-Querying/Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md)

**Phase 03 · Reporting features**

- [ ] ⬜ 02.03.01 · [Expressions Strings and Dates](Level-02-Relational-Design-and-Querying/Phase-03-Lesson-01-Expressions-Strings-and-Dates.md)
- [ ] ⬜ 02.03.02 · [Views and Common Table Expressions](Level-02-Relational-Design-and-Querying/Phase-03-Lesson-02-Views-and-Common-Table-Expressions.md)
- [ ] ⬜ 02.03.03 · [Project 02 Customer Statement](Level-02-Relational-Design-and-Querying/Phase-03-Lesson-03-Project-02-Customer-Statement.md)


### [Level 03 · Advanced SQL and Transactions](Level-03-Advanced-SQL-and-Transactions/00-Level-Guide.md) · 23 h

Make checkout correct under concurrency and retries.

**Phase 01 · Analytical SQL**

- [ ] ⬜ 03.01.01 · [Ranking and Top N per Group](Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md)
- [ ] ⬜ 03.01.02 · [Window Frames and LAG](Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-02-Window-Frames-and-LAG.md)
- [ ] ⬜ 03.01.03 · [Recursive Queries and Hierarchies](Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md)

**Phase 02 · Correctness under concurrency**

- [ ] ⬜ 03.02.01 · [ACID Transactions and Savepoints](Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-01-ACID-Transactions-and-Savepoints.md)
- [ ] ⬜ 03.02.02 · [Isolation MVCC and Anomalies](Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-02-Isolation-MVCC-and-Anomalies.md)
- [ ] ⬜ 03.02.03 · [Locks Blocking and Deadlocks](Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md)

**Phase 03 · Database programming**

- [ ] ⬜ 03.03.01 · [Functions Procedures and Error Handling](Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-01-Functions-Procedures-and-Error-Handling.md)
- [ ] ⬜ 03.03.02 · [Triggers and Audit Trails](Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-02-Triggers-and-Audit-Trails.md)
- [ ] ⬜ 03.03.03 · [Project 03 Idempotent Checkout](Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md)


### [Level 04 · Performance and Application Engineering](Level-04-Performance-and-Application-Engineering/00-Level-Guide.md) · 24 h

Diagnose a slow endpoint and design a safe data access layer.

**Phase 01 · Storage and access paths**

- [ ] ⬜ 04.01.01 · [Pages WAL and Vacuum](Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md)
- [ ] ⬜ 04.01.02 · [B Trees Heaps and Clustering](Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-02-B-Trees-Heaps-and-Clustering.md)
- [ ] ⬜ 04.01.03 · [Composite Covering and Partial Indexes](Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md)

**Phase 02 · Execution plans and diagnostics**

- [ ] ⬜ 04.02.01 · [Execution Plans and Join Algorithms](Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-01-Execution-Plans-and-Join-Algorithms.md)
- [ ] ⬜ 04.02.02 · [Statistics Skew and Plan Reuse](Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-02-Statistics-Skew-and-Plan-Reuse.md)
- [ ] ⬜ 04.02.03 · [Monitoring Waits and Regression Triage](Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md)

**Phase 03 · Application integration**

- [ ] ⬜ 04.03.01 · [Parameters Permissions and Injection Prevention](Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-01-Parameters-Permissions-and-Injection-Prevention.md)
- [ ] ⬜ 04.03.02 · [Connection Pools ORM and N Plus One](Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-02-Connection-Pools-ORM-and-N-Plus-One.md)
- [ ] ⬜ 04.03.03 · [Project 04 Performance Investigation](Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-03-Project-04-Performance-Investigation.md)


### [Level 05 · Enterprise Operations and Architecture](Level-05-Enterprise-Operations-and-Architecture/00-Level-Guide.md) · 26 h

Design a recoverable service with explicit security and consistency boundaries.

**Phase 01 · Access control and releases**

- [ ] ⬜ 05.01.01 · [Roles Grants and Data Protection](Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md)
- [ ] ⬜ 05.01.02 · [Multi Tenancy and Row Security](Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-02-Multi-Tenancy-and-Row-Security.md)
- [ ] ⬜ 05.01.03 · [Online Changes and Release Safety](Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md)

**Phase 02 · Reliability and recovery**

- [ ] ⬜ 05.02.01 · [Backups Restore and Point in Time Recovery](Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-01-Backups-Restore-and-Point-in-Time-Recovery.md)
- [ ] ⬜ 05.02.02 · [Replication Failover and Read Consistency](Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-02-Replication-Failover-and-Read-Consistency.md)
- [ ] ⬜ 05.02.03 · [Project 05 Recovery Game Day](Level-05-Enterprise-Operations-and-Architecture/Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md)

**Phase 03 · Scale and distributed workflows**

- [ ] ⬜ 05.03.01 · [Partitioning Sharding and Consistency](Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-01-Partitioning-Sharding-and-Consistency.md)
- [ ] ⬜ 05.03.02 · [Caching CQRS and Read Models](Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-02-Caching-CQRS-and-Read-Models.md)
- [ ] ⬜ 05.03.03 · [Outbox CDC and Sagas](Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md)


### [Level 06 · Data Systems Capstone and Interviews](Level-06-Data-Systems-Capstone-and-Interviews/00-Level-Guide.md) · 52 h

Ship a portfolio system and defend its trade-offs with evidence.

**Phase 01 · Choosing a data model**

- [ ] ⬜ 06.01.01 · [Relational Document and Key Value Stores](Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-01-Relational-Document-and-Key-Value-Stores.md)
- [ ] ⬜ 06.01.02 · [OLTP OLAP and Star Schemas](Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-02-OLTP-OLAP-and-Star-Schemas.md)
- [ ] ⬜ 06.01.03 · [Project 06 Incremental Revenue Mart](Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-03-Project-06-Incremental-Revenue-Mart.md)

**Phase 02 · Capstone order platform**

- [ ] ⬜ 06.02.01 · [Project 07A Domain and API Design](Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-01-Project-07A-Domain-and-API-Design.md)
- [ ] ⬜ 06.02.02 · [Project 07B Checkout and Failure Tests](Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-02-Project-07B-Checkout-and-Failure-Tests.md)
- [ ] ⬜ 06.02.03 · [Project 07C Deployment and Operations](Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-03-Project-07C-Deployment-and-Operations.md)

**Phase 03 · Technical interview circuit**

- [ ] ⬜ 06.03.01 · [SQL Coding and Output Prediction](Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-01-SQL-Coding-and-Output-Prediction.md)
- [ ] ⬜ 06.03.02 · [Production Debugging Interview](Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-02-Production-Debugging-Interview.md)
- [ ] ⬜ 06.03.03 · [System Design and Experience Interview](Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-03-System-Design-and-Experience-Interview.md)
