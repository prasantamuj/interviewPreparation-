# 20. Database Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Database Testing" category). Covers SQL validation, data integrity, transactions, ETL/migration testing, stored procedures, and NoSQL-specific concerns.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is database testing and what does it typically validate?

**Answer:** Database testing verifies the data layer independent of (or underneath) the application UI/API: schema correctness, data integrity, constraint enforcement, stored procedure/trigger logic, transaction behavior, and that data written via the app is stored and retrieved correctly. It typically covers: **schema validation** (tables, columns, types, keys), **data validation** (CRUD correctness, no data corruption/loss), **constraint testing** (NOT NULL, UNIQUE, FK, CHECK), and **procedure/trigger testing**.

---

### 2. What SQL clauses would you use to verify a specific record's field values after an app action?

**Answer:**
```sql
SELECT id, status, updated_at
FROM orders
WHERE id = 12345;
```
Then assert programmatically that `status = 'SHIPPED'` and `updated_at` is recent — the core pattern in DB-level test assertions: perform the action via the app/API, then query the DB directly to confirm the underlying state actually changed as expected, rather than trusting the API's response alone (which could report success while a bug leaves the DB unchanged).

---

### 3. What's the difference between `DELETE`, `TRUNCATE`, and `DROP`?

**Answer:**
- **DELETE** — removes rows matching a `WHERE` clause (or all rows if omitted); logged row-by-row, can be rolled back within a transaction, fires triggers, slower on large tables.
- **TRUNCATE** — removes *all* rows in a table; minimally logged, much faster, typically can't be selectively filtered, usually can't be rolled back in the same way (DB-dependent), resets auto-increment counters in many DBs, and often doesn't fire row-level triggers.
- **DROP** — removes the entire table structure itself (schema + data), not just rows.
Testing implication: know which one a cleanup script uses — a test suite that intends to just clear data between runs but accidentally uses `DROP` will also destroy the schema for the next run.

---

### 4. What are primary key, foreign key, and unique constraints and how would you test they're enforced?

**Answer:** **Primary key** uniquely identifies a row, can't be null. **Foreign key** enforces referential integrity — a value must exist in the referenced table. **Unique constraint** ensures no duplicate values in a column (but nulls are typically allowed, unlike a PK). Testing:
- Attempt to insert a duplicate PK/unique value → should fail with a constraint violation error, not silently succeed or corrupt data.
- Attempt to insert a FK value with no matching parent row → should be rejected.
- Attempt to delete a parent row that has dependent child rows → should be rejected (or cascade, depending on the FK's `ON DELETE` rule) — test whichever behavior is actually configured, since both are valid designs but only one is correct for a given schema.

---

### 5. What is normalization and why does it matter for testing?

**Answer:** Normalization organizes tables to reduce data redundancy (1NF: atomic values, no repeating groups; 2NF: no partial dependency on a composite key; 3NF: no transitive dependency on non-key attributes). Testing relevance: in a normalized schema, updating one piece of information should never require synchronized updates across multiple denormalized copies — a test worth writing explicitly is verifying an update in one place doesn't leave a stale duplicate elsewhere (which would indicate incomplete normalization or a broken denormalization/caching sync).

---

### 6. What is a JOIN and how do you test that a query's JOIN logic is correct?

**Answer:** A JOIN combines rows from two or more tables based on a related column. Types: INNER (only matching rows both sides), LEFT/RIGHT OUTER (all rows from one side plus matches, NULL where no match), FULL OUTER (all rows both sides). Testing: construct known fixture data with a deliberate case that would produce different results under each join type (e.g. a customer with no orders), then assert the actual query returns the expected row (or correctly excludes/includes it) — this catches the common bug of using INNER JOIN where LEFT JOIN was intended, silently dropping valid records with no match.

---

### 7. How do you verify data type and format correctness in a database (e.g. dates, decimals)?

**Answer:**
- Query the column's declared type via schema introspection (`information_schema.columns` in most relational DBs) and assert it matches the expected type/precision (e.g. a monetary column should be `DECIMAL(10,2)`, not `FLOAT`, to avoid rounding errors).
- Insert boundary/edge values (max precision decimal, leap-year date, timezone-boundary timestamp) through the application and verify the stored value round-trips exactly.
- Check for silent truncation — insert a string longer than a `VARCHAR(n)` limit through the app layer and confirm the app validates/rejects it *before* the DB truncates it silently (some DB configurations truncate rather than error, which is a real data-loss bug if unguarded at the app layer).

---

### 8. What tools/approaches have you used to run and validate SQL as part of automated tests?

**Answer:** JDBC (Java) or a DB driver library (`psycopg2`/Python, `mysql2`/Node) to run raw assertion queries after an app action; ORMs' raw query escape hatches when the test framework already uses one; dedicated DB testing tools like DbUnit (for fixture setup/teardown and dataset comparison) or `pytest-postgresql`/testcontainers for spinning up an ephemeral, isolated DB instance per test run. The common thread: tests should hit an isolated test database, never a shared dev/prod-like environment, so DB-level assertions and fixtures don't collide with other test runs or real data.

---

## MEDIUM

### 9. How do you test database transactions and ACID properties?

**Answer:**
- **Atomicity** — force a failure partway through a multi-statement transaction (e.g. a business rule violation on the second of three inserts) and verify *none* of the statements persisted (full rollback), not a partial write.
- **Consistency** — verify constraints/business rules hold before and after the transaction (e.g. a fund transfer's total balance across both accounts is unchanged, just redistributed).
- **Isolation** — run two transactions concurrently that touch overlapping data and verify the configured isolation level's guarantees hold (see Q10 on isolation levels) — e.g. under Serializable, one of two conflicting concurrent transactions should fail/retry rather than both silently succeeding with a lost update.
- **Durability** — commit a transaction, then simulate/force a crash (or just verify via a fresh connection/after a service restart in a real environment) that the committed data survived.

---

### 10. Explain transaction isolation levels and how you'd test for related bugs (dirty read, non-repeatable read, phantom read).

**Answer:**
- **Read Uncommitted** — can see another transaction's uncommitted changes (**dirty read** possible).
- **Read Committed** — only sees committed data, but a value read twice in the same transaction can differ if another transaction commits in between (**non-repeatable read** possible).
- **Repeatable Read** — same row re-read returns the same value within a transaction, but a *new* row matching a range query can appear (**phantom read** possible in some DBs; MySQL's InnoDB actually prevents phantoms at this level via gap locking, which is itself a good "it depends on the DB" interview point).
- **Serializable** — strictest; transactions behave as if fully sequential, no anomalies, at the cost of concurrency/throughput.

**Testing approach:** open two DB connections/transactions in test code, interleave their statements deliberately (start T1, don't commit; start T2, read the same row; commit/rollback T1; read again in T2) to reproduce each anomaly at each isolation level, and assert the actual observed behavior matches the isolation level's documented guarantee. This is one of the few areas where you write tests specifically to *prove a concurrency guarantee*, not just a functional outcome.

---

### 11. How do you test stored procedures and triggers?

**Answer:**
- **Stored procedures** — treat like a function under test: call with valid inputs and assert output/return value and side effects (rows inserted/updated); call with invalid/boundary inputs and assert proper error handling; test any embedded business logic branches (e.g. a discount-calculation procedure tested across each discount tier).
- **Triggers** — perform the triggering action (e.g. insert into `orders`) and assert the trigger's side effect fired correctly (e.g. an `audit_log` row was created, or an `inventory` row was decremented) — and just as importantly, test that the trigger does **not** fire on actions it shouldn't (e.g. an `UPDATE` trigger shouldn't also fire on `SELECT`).
- **Trigger recursion/cascading** — if one trigger's action could fire another trigger, test that this doesn't cause an infinite loop or unintended cascade of side effects.
- Test procedures/triggers **directly at the DB level** (calling them via SQL client) in addition to indirectly through the app, so a bug in the procedure itself is isolated from a bug in how the app invokes it.

---

### 12. How do you approach ETL (Extract-Transform-Load) testing?

**Answer:**
- **Source-to-target count validation** — row counts match between source and destination (accounting for intentional filtering, e.g. only active records loaded).
- **Data transformation correctness** — for each transformation rule (currency conversion, date format normalization, field concatenation, code lookups), verify sample records against manually computed expected values, not just "some data landed."
- **Data completeness** — no silent record drops; a common bug is a transform step throwing on a bad record and the pipeline swallowing the error rather than failing loudly or routing it to a dead-letter/error table.
- **Duplicate detection** — verify the load step doesn't create duplicates on reruns (idempotent load, especially relevant if the pipeline could be re-triggered after a partial failure).
- **Referential integrity post-load** — foreign keys in the target still resolve correctly if IDs were regenerated/mapped during the transform (a common ETL bug: an ID remapping table has a bug that leaves some FKs pointing at the wrong regenerated ID).
- **Incremental load correctness** — for a delta/incremental ETL (only new/changed records since last run), verify the watermark/change-detection logic doesn't miss records updated exactly at the boundary timestamp, and doesn't reprocess unchanged records unnecessarily.

---

### 13. How do you test database migrations (schema changes) safely?

**Answer:**
- **Run the migration against a copy of production-like data volume/shape**, not just an empty test DB — a migration that's instant on 100 rows can lock a 50-million-row production table for minutes, which is a class of bug only visible at realistic scale.
- **Forward and rollback both tested** — every migration should have a tested down/rollback path; test that rolling back after a partial rollout doesn't leave the schema in a broken intermediate state.
- **Backward compatibility during rollout** — for a zero-downtime deploy, the app's old version must still function against the new schema for the deployment window (e.g. adding a NOT NULL column requires a default or a phased rollout: add nullable → backfill → add constraint, tested as separate safe steps rather than one big unsafe migration).
- **Data preservation** — verify no data loss/corruption for existing rows after a type change or column rename, especially for edge-case existing values (nulls, empty strings, max-length strings) that a naive migration script might mishandle.

---

### 14. How would you test a database for orphaned records or data integrity issues after a bug is suspected?

**Answer:**
```sql
-- Orphaned child rows with no matching parent
SELECT o.id FROM orders o
LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.id IS NULL;

-- Duplicate rows that should be unique
SELECT email, COUNT(*) FROM users
GROUP BY email HAVING COUNT(*) > 1;

-- Inconsistent denormalized aggregate (e.g. cached order_count)
SELECT c.id, c.cached_order_count, COUNT(o.id) AS actual_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.cached_order_count
HAVING c.cached_order_count != COUNT(o.id);
```
This class of query — proactive integrity auditing rather than reacting to a specific bug report — is worth running as a scheduled data-quality check in production-adjacent environments, not only when a bug is already suspected.

---

## HARD

### 15. How do you test for and reproduce a race condition / lost update at the database level (e.g. two concurrent requests decrementing the same inventory count)?

**Answer:**
1. **Reproduce deliberately** — open two DB connections, begin both transactions, have each read the current `inventory` value, pause both before their respective `UPDATE`, then commit both — under a naive `SELECT` then `UPDATE` pattern without proper locking, both transactions compute the decrement from the same stale read, and the second commit overwrites the first's update (lost update), leaving inventory one unit higher than it should be.
2. **Verify the fix under test** — if the app uses `SELECT ... FOR UPDATE` (pessimistic locking) or an atomic `UPDATE inventory SET qty = qty - 1 WHERE qty > 0` (avoiding the read-then-write race entirely) or optimistic locking (a version column checked in the `WHERE` clause), reproduce the same concurrent scenario and assert the correct one succeeds while the other correctly fails/retries, rather than both silently corrupting the count.
3. **Load-test the fix under real concurrency**, not just two hand-orchestrated connections — a fix that works for 2 concurrent transactions in a controlled test might still exhibit contention/deadlock behavior under 50 concurrent real-world requests, worth a targeted concurrency test at higher parallelism.
4. **Test deadlock handling** — if using pessimistic locking across multiple tables/rows, deliberately construct a scenario where two transactions lock rows in opposite order, and verify the DB's deadlock detection kills one transaction with a proper retryable error rather than the app hanging indefinitely.

---

### 16. How would you test a sharded/partitioned database for correctness?

**Answer:**
- **Shard-key routing correctness** — for a given shard key, verify a read/write always lands on the correct shard, including boundary values right at a partition range's edge.
- **Cross-shard query correctness** — if the app supports queries spanning shards (e.g. a global search), verify results are correctly aggregated/merged and not silently missing results from a shard that timed out or errored.
- **Rebalancing/resharding tests** — when data moves between shards (adding a new shard, changing hash ranges), verify no data is lost or duplicated during the migration, and that in-flight requests during a rebalance still get correct (if possibly slower) results rather than inconsistent ones.
- **Cross-shard transaction/consistency** — if the system doesn't support true distributed transactions across shards (common, since it's expensive), explicitly test the actual consistency model used (e.g. saga pattern with compensating actions) for its documented failure/compensation behavior, rather than assuming ACID guarantees that don't actually hold across shard boundaries.

---

### 17. How do you test data replication and eventual consistency (e.g. read replicas lagging behind a primary)?

**Answer:**
- **Replication lag test** — write to the primary, then immediately read from a replica, and verify the app either (a) tolerates the lag correctly (e.g. shows a "processing" state until it propagates) or (b) routes read-after-write scenarios to the primary explicitly when strong consistency is required for that specific flow (e.g. show the user their own just-placed order immediately, but browsing other users' historic data can tolerate replica lag).
- **Failover testing** — simulate a primary failure and verify a replica correctly promotes, that in-flight transactions during the failover are handled safely (not partially committed/lost), and that the app's connection layer correctly redirects to the new primary rather than continuing to write to a now-demoted node.
- **Split-brain scenarios** — for multi-primary or misconfigured failover setups, test that the system detects and resolves (or explicitly prevents) two nodes both believing they're primary and accepting conflicting writes.
- **Consistency window bounds** — measure and assert actual replication lag stays within an agreed SLA under realistic write load, since "eventually consistent" without a bounded, tested lag is an unfalsifiable claim in practice.

---

### 18. How do you performance-test database queries and what would you check beyond raw execution time?

**Answer:**
- **Execution plan analysis** — run `EXPLAIN`/`EXPLAIN ANALYZE` and check for full table scans on large tables where an index scan is expected, verifying a query actually uses the index you intended (an index existing doesn't guarantee the optimizer chooses it — e.g. a function wrapped around an indexed column, `WHERE UPPER(email) = ...`, silently disables index usage in many DBs).
- **Query performance at realistic data volume**, not the tiny dataset most functional tests use (per Web Testing Q21's N+1 point) — an unindexed query is invisible at 100 rows and severe at 10 million.
- **Lock contention under concurrent load** — a query might be individually fast but hold a lock long enough to serialize concurrent access at scale, degrading overall throughput in ways a single-query timing test won't reveal.
- **Connection pool exhaustion** — under load, verify the app's connection pool sizing and query timeout settings prevent one slow query from starving all other requests of DB connections.
- **Index maintenance cost tradeoff** — while indexes speed up reads, they slow down writes (each index must be updated); a good test/analysis explicitly measures write-path regression when a new index is added, not just the read-path improvement.

---

## EXPERT

### 19. Design a testing strategy for validating a live, zero-downtime database migration on a high-traffic production table (billions of rows), where you cannot take the system offline.

**Answer:**
- **Phased, backward-compatible schema evolution** — break the migration into small, independently safe steps validated in isolation: (1) add new column as nullable, deploy app code that writes to both old and new columns ("dual write"), (2) backfill historical data in batches with rate limiting to avoid replication lag/lock contention, verified via row-count and checksum comparison between old and new representations, (3) deploy app code reading from the new column with fallback to old, (4) once fully migrated and verified, stop dual-writing and drop the old column — each phase independently tested and independently revertible.
- **Shadow/dual-write verification** — during the dual-write phase, run an automated reconciliation job comparing old-column vs new-column values for a sample (or all) rows continuously, alerting on any divergence immediately rather than discovering a transform bug only after the old column is dropped and the data is unrecoverable.
- **Batched backfill safety testing** — test the backfill script's batch size and throttling against a production-scale replica first, explicitly measuring replication lag and lock duration introduced per batch, tuning batch size to stay under an agreed impact threshold (e.g. replication lag never exceeds 2s).
- **Rollback rehearsal, not just a rollback plan on paper** — actually execute the rollback path against a full-scale staging replica before the production migration window, since an untested rollback plan is a common cause of a routine migration becoming a multi-hour incident.
- **Canary the read path** — route a small percentage of production read traffic to the new column path behind a feature flag first, monitoring error rates/latency, before flipping 100% of traffic, so a subtle bug in the new path is caught at 1% blast radius rather than 100%.
- **Continuous automated integrity checks post-cutover** — keep the reconciliation job running for a defined burn-in period after full cutover, not just during the migration window itself, since some divergence bugs only surface under specific rare production traffic patterns that occur days later.

---

### 20. How would you architect a database test data strategy for a team of 50 engineers sharing a single staging environment, where test data pollution and flaky test interference are constant problems?

**Answer:** (Sets up the dedicated Test Data Management guide, but the DB-specific angle:)
- **Logical isolation via namespacing, not physical isolation per engineer** — since spinning up 50 full DB copies is often infeasible cost/ops-wise, use a naming/tagging convention (a `test_run_id` column or prefix on all test-created rows) so each engineer's/CI job's test data is queryable and cleanable independently, even sharing physical tables.
- **Automated, scheduled cleanup jobs** — a nightly (or per-test-teardown) job that deletes rows tagged as test-created past a TTL, rather than relying on every engineer to remember manual cleanup, which reliably degrades over time in a 50-person shared environment.
- **Read-only "golden" reference data + engineer-scoped mutable data** — separate genuinely shared reference/lookup tables (product catalog, country codes) that no test should mutate, from per-test mutable data, and enforce this via access patterns or code review convention, so one engineer's test accidentally mutating shared reference data doesn't cascade into everyone else's failures.
- **Contention-aware scheduling** — if genuinely exclusive access is sometimes required (a migration test, a load test), a lightweight locking/booking mechanism (a shared calendar, a CI job queue with a mutex) prevents two teams' incompatible tests from running simultaneously against the same shared environment.
- **Escape hatch to ephemeral environments for high-value cases** — for the subset of tests that truly need full isolation (destructive migration tests, load tests), invest in on-demand ephemeral DB instances (containerized, spun up per CI run via IaC) rather than trying to force every test type to be safe in the shared environment — accept that not all tests belong in the shared staging model.