# Behavioral & Technical Interview Stories: STAR & ABT Portfolio

---

## Part 1: STAR Stories (Situation, Task, Action, Result)

### Story 1: Strangler Fig Core Banking Migration (High Metrics)
- **Situation:** Our retail servicing platform needed to replace a legacy Oracle PL/SQL core banking module managing active consumer debt cases. A big-bang migration was legally prohibited because thousands of debt cases were in active judicial or restructuring phases, and legacy PL/SQL triggers continued to mutate data.
- **Task:** Migrate over 40,000 active and historical debt cases to our new event-driven microservices architecture without downtime, while maintaining 100% data audit integrity and eliminating manual review overhead that was consuming ~400 engineering and analyst hours per week.
- **Action:**
  1. Built the `legacy-collection-migration-service` implementing the **Strangler Fig pattern**. It performed chunked JDBC batch extraction from an Oracle read-replica to avoid production locks.
  2. Implemented strict two-stage extraction: first, **structural validation** (catching corrupted legacy charsets, null client references), followed by **semantic transformation** (mapping deprecated integer status codes to modern domain enums and rounding floats to `BigDecimal` via `HALF_UP`).
  3. Engineered an automated dual-phase reconciliation engine:
     - **`INITIAL_PARITY`:** Listened to `rop.debt.case.opened` and diffed it against the initial snapshot to verify load accuracy.
     - **`LEGACY_FROZEN_CHECK`:** A nightly batch comparing the legacy live state against the migration snapshot (comparing legacy against itself) to immediately detect if operators made unauthorized updates in the old system.
  4. Auto-classified discrepancies into `MAPPING_ERROR` vs. `DATA_DRIFT` vs. `LEGACY_MUTATED_POST_MIGRATION`.
- **Result:**
  - Successfully migrated **40,000+ debt cases** across risk tiers with **zero data corruption or regulatory non-compliance**.
  - Slashed manual reconciliation review from **~400 cases/week down to 15–20 cases/week (a 95% reduction in operational overhead)**.
  - Enabled clean decommissioning of the legacy PL/SQL tables upon achieving 14 consecutive clean reconciliation days.

---

### Story 2: Asynchronous ERP Integration & Throughput Boost (High Metrics)
- **Situation:** In our enterprise retail CRM system, when customer orders progressed to fulfillment, the backend communicated synchronously via REST with an on-premise ERP (1C/SAP). During peak retail shopping hours, the legacy ERP suffered high latency (15–40s) and returned intermittent HTTP 503 errors.
- **Task:** Triple order dispatch throughput to at least 100 orders/minute, eliminate UI thread blocking, and ensure absolute idempotency to prevent duplicate orders and billing records in the ERP.
- **Action:**
  1. Decoupled order state transitions from ERP delivery by introducing an asynchronous **Event-Driven Architecture** using **Apache Kafka** and the **Transactional Outbox pattern**.
  2. In the `Order Service`, wrapped the database state update and the outbox event insertion into a single atomic PostgreSQL transaction.
  3. Built a dedicated `Integration Service` acting as an Anti-Corruption Layer (ACL). It consumed outbox events and batched orders into groups of 20–30 per outbound ERP call.
  4. Configured Resilience4j circuit breakers, exponential backoff retries, and unique idempotency keys (`order_uuid + version`) passed in ERP request headers.
- **Result:**
  - Increased peak order processing throughput from **35 to 120 orders per minute (a 242% increase)**.
  - Reduced end-user UI order submission latency from an average of 4.2 seconds down to **180 milliseconds**.
  - Completely eliminated duplicate invoice creation in the corporate ERP ledger.

---

### Story 3: Universal Reference Dictionaries Latency Optimization (High Metrics)
- **Situation:** The digital corporate banking platform relied on a central Universal Dictionaries API for branch directories, currency tables, tax codes, and tariff plans. During business hours, this service handled extreme read traffic, causing the p95 latency to peak at 180 ms and creating downstream latency across the customer web and mobile banking portals.
- **Task:** Accelerate the API to achieve sub-120 ms p95 response times under heavy load while preserving historical referential integrity for existing legally signed digital contracts.
- **Action:**
  1. Designed a temporal, non-destructive versioning scheme: replaced physical row updates/deletions with date-ranged validity flags (`valid_from`, `valid_to`), ensuring signed contracts always referenced exact historical snapshot states without complex table joins.
  2. Implemented a two-tier caching strategy using **Redis** with cache-aside patterns and probabilistic early expiration (jitter) to prevent cache stampedes.
  3. Analyzed slow query logs in PostgreSQL, rewriting unindexed joins and adding targeted compound B-tree indexes covering high-frequency search clauses (`dictionary_code`, `is_active`, `valid_to`).
- **Result:**
  - Slashed API **p95 latency by 35% (from 180 ms down to 117 ms)** under synthetic and production load.
  - Reduced database CPU utilization on the dictionary cluster by **45%**, providing headroom for future microservice scaling.

---

### Story 4: Transactional Outbox & Zero Event Loss Under Peak Load (High Metrics)
- **Situation:** In distributed banking systems, standard dual-write patterns (writing to PostgreSQL and immediately publishing to Kafka) risk severe inconsistencies if the broker is unreachable or the application container restarts immediately following the database commit.
- **Task:** Guarantee exactly-once business processing and zero event loss across all core banking servicing operations during peak quarter-end reporting periods.
- **Action:**
  1. Implemented the **Transactional Outbox pattern** across all microservices using PostgreSQL and a dedicated outbox relay worker.
  2. Configured the relay worker to poll the outbox table utilizing `SELECT ... FOR UPDATE SKIP LOCKED` to allow multiple concurrent relay instances to process batches without lock contention.
  3. Hardened Kubernetes deployment lifecycles by extending `terminationGracePeriodSeconds` to 60s and adding a Spring `@PreDestroy` shutdown hook to flush in-flight outbox buffers before container teardown.
  4. Enforced consumer-side idempotency via database natural key checks and Redis deduplication.
- **Result:**
  - Reliably published and processed over **1.2 million domain events** during peak four-month operational reporting windows with **zero lost events (0% data loss)**.
  - Maintained end-to-end event propagation lag below 1.5 seconds across 99.8% of transactions.

---

## Part 2: ABT Stories (And, But, Therefore)

### Story 5: Bulk Customer Import Performance Optimization (Metrics-Driven)
- **And:** Our enterprise CRM required periodic bulk ingestion of customer records from newly onboarded regional branches and third-party partner networks, typically processing batches of 10,000 to 50,000 rows.
- **But:** The existing import logic executed individual row validations with iterative database `SELECT` queries inside nested loops, causing imports to drag on for over 18 minutes and triggering database connection pool exhaustion and table locks that degraded active user sessions.
- **Therefore:** I re-engineered the ingestion pipeline using Spring Batch with partitioned chunk sizes of 1,000 records, eliminated the redundant N+1 queries by pre-fetching reference sets into in-memory hash maps, optimized compound indexes on tax and client identifiers, and leveraged JPA/JDBC bulk inserts. Consequently, total batch processing time plummeted from **18 minutes down to 4 minutes (a 77% performance speedup)** without user-facing connection spikes.

---

### Story 6: Corporate Application Search Optimization (Metrics-Driven)
- **And:** The corporate digital banking back-office portal allowed bank operators to search and filter current account applications across client categories, application statuses, and regional branch IDs.
- **But:** Due to poorly optimized multi-table SQL `JOIN`s across customer, document, and branch tables, search queries took between 800 ms and 900 ms, leading to frequent operator complaints and timeout alerts during morning peak hours.
- **Therefore:** I profiled the query execution plan using `EXPLAIN ANALYZE`, eliminated redundant sub-selects and cartesian joins, and introduced composite partial B-tree indexes tailored to the specific search predicates. This reduced the average query execution time from **850 ms down to 220 ms (a 74% performance improvement)**.

---

### Story 7: Distributed Saga Process Duplication & Concurrency Race Condition
- **And:** Our debt restructuring domain orchestrated multi-week legal and financial workflows across microservices using Camunda BPMN, correlating subsequent customer response events back to the active workflow instance using `caseId`.
- **But:** When contact center operators experienced network latency, double-clicking the "Start Restructuring" button dispatched two concurrent HTTP requests, resulting in two simultaneous Camunda process instances for the same `caseId`; incoming Kafka responses correlated arbitrarily to only one instance, leaving the second process orphan until its SLA timer falsely triggered legal compensation rollbacks.
- **Therefore:** I architected an atomic distributed locking mechanism (`RestructuringWorkflowLock`) stored directly within `debt-case-service`. Before starting a BPMN workflow, the service executed an atomic `INSERT ... ON CONFLICT (caseId) DO NOTHING`. Any duplicate concurrent request immediately received an explicit HTTP 409 Conflict error. In addition, I implemented a background reaper job that checked `lockedAt` timestamps against active Camunda instance states to automatically purge orphaned locks caused by node crashes, completely eliminating duplicate process runs.

---

### Story 8: Kafka Message Loss via Premature Offset Commits
- **And:** We extracted the Notification Service into a standalone microservice responsible for dispatching regulatory payment reminders, legal hold updates, and debt relief notices to customers via SMS and email.
- **But:** Following service redeployments, we noticed intermittent customer complaints regarding missing notices; investigation revealed that Kafka consumer offsets were being automatically committed *before* external email/SMS dispatch had succeeded (an at-most-once anti-pattern), meaning that any container restart during dispatch caused the message to be permanently skipped.
- **Therefore:** I refactored the consumer to use strict **at-least-once manual offset commits**, committing the Kafka offset only after successful external message delivery. To prevent duplicate messages on retries or rebalances, I added an idempotency check against a Redis cache with a 24-hour TTL keyed by `notification_id`. Following this release, dropped notifications dropped to zero.

---

### Story 9: Third-Party Bailiff API Resilience & Throttling
- **And:** Our banking platform was legally required to poll the government bailiff and court enforcement gateway to detect legal attachments and account freezes that impacted customer repayment capability.
- **But:** The external government API had an unannounced daily quota limit and frequently became overloaded during business hours, responding with HTTP 429 Too Many Requests and erratic 30-second timeouts that threatened to block internal thread pools.
- **Therefore:** I engineered an Anti-Corruption Layer inside `legal-holds-integration-service` using **Resilience4j**, introducing an isolated ThreadPool Bulkhead, a Circuit Breaker, and a Redis-backed Token Bucket rate limiter with randomized jitter. Furthermore, I implemented a fail-open design: when the external endpoint degraded, client checks were flagged as `fssp_check_stale` rather than blocking active customer transactions, and automated background jobs rescheduled checks during off-peak night hours.
