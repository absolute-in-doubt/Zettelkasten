# Retail Operations Platform (ROP) — Project Deep-Dive, Incidents & Legal Setup

---

## 1. Project Context & Business Purpose

### 1.1 Overview
The **Retail Operations Platform (ROP)** is a mission-critical, event-driven banking servicing platform responsible for all post-origination retail operations. Unlike frontal origination applications (credit card applications, loan issuance), ROP operates **after the point of sale**, automating two primary banking domains:

1. **Problem Assets & Debt Servicing:** Automated collection, structured debt restructuring workflows (multi-week legal and operational processes), government enforcement / legal holds (bailiff monitoring), and legacy core banking migration.
2. **Customer Documents & Statements:** Dynamic asynchronous generation, cryptographic signing, and multi-channel delivery of official account certificates, statements, and payment receipts.

### 1.2 Microservice Architecture & Event Backbone
The platform is designed around **Domain-Driven Design (DDD)** and an **Event-Driven Architecture (EDA)** powered by **Apache Kafka** and **PostgreSQL** (one database per microservice):

```
                                 ┌────────────────────────────────────────────────────────┐
                                 │                   Client / Operator                    │
                                 └──────────────────────────┬─────────────────────────────┘
                                                            │ HTTPS / REST
                                                            ▼
                                                 ┌─────────────────────┐
                                                 │     API Gateway     │
                                                 └──────────┬──────────┘
                                                            │
                     ┌──────────────────────────────────────┴──────────────────────────────────────┐
                     ▼                                                                             ▼
       ┌───────────────────────────┐                                                 ┌───────────────────────────┐
       │   Debt Servicing Domain   │                                                 │  Customer Docs Domain     │
       ├───────────────────────────┤                                                 ├───────────────────────────┤
       │ • debt-case-service       │                                                 │ • document-request-service│
       │ • restructuring-workflow  │                                                 │ • document-generation-eng │
       │ • legal-holds-service     │                                                 │ • document-template-reg   │
       │ • legacy-migration-service│                                                 │ • document-archive-service│
       │ • collection-notif-service│                                                 │ • document-delivery-serv  │
       └─────────────┬─────────────┘                                                 └─────────────┬─────────────┘
                     │                                                                             │
                     └───────────────────────────────┬─────────────────────────────────────────────┘
                                                     ▼
                                     ┌───────────────────────────────┐
                                     │  Apache Kafka Event Backbone  │
                                     │   (Partitioned by caseId)     │
                                     └───────────────────────────────┘
```

- **[`debt-case-service`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Banking/03_services.md#L126):** Domain aggregate root for distressed cases (`DebtCase`). Enforces state machines, transactional outbox publishing (`SELECT ... FOR UPDATE SKIP LOCKED`), and owns the distributed `RestructuringWorkflowLock`.
- **[`restructuring-workflow-service`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Banking/03_services.md#L150):** Orchestrates the multi-step debt restructuring saga using **Camunda BPMN**. Dispatches asynchronous commands (`cmd.proposeTerms`, `cmd.applyNewTerms`, `cmd.closeOldCase`) and correlates incoming domain events (`evt.*`).
- **[`legal-holds-integration-service`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Banking/03_services.md#L157):** Connects to external government bailiff and court enforcement APIs. Features **Resilience4j** circuit breakers, bulkheads, and Redis-backed distributed rate limiting to handle upstream instability.
- **[`legacy-collection-migration-service`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Banking/10_collection_migration_service.md):** Strangler Fig migration pipeline reading legacy Oracle PL/SQL databases, validating and transforming records, and running automated dual-phase reconciliation (`INITIAL_PARITY` + daily `LEGACY_FROZEN_CHECK`) before cutover.
- **[`collection-notification-service`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Banking/03_services.md#L184):** Handles multi-channel client messaging (SMS, Push, Email) and tracks SLA-based auto-escalation timers starting upon verified delivery.
- **`document-generation-engine`:** Asynchronous two-phase rendering engine (Assembly into `StatementNode` trees -> HTML/CSS via Thymeleaf -> Headless PDF rendering -> S3 archiving).

---

## 2. Team Structure & Engineering Processes

### 2.1 Team Composition (~11–13 People)
- **1 Product Owner (PO):** Retail Operations representative prioritizing business value and legal compliance needs.
- **1 Tech Lead / Solution Architect:** Architectural governance, BPMN workflow design approval, and senior code reviews.
- **5 Backend Engineers (Java/Kotlin):** Distributed across two sub-streams:
  - *Problem Assets Stream (3–4 Engineers, including Senior Developer):* Saga orchestration, Transactional Outbox/Inbox, legacy migration, and resilience patterns.
  - *Documents Stream (1–2 Engineers):* Template engines, PDF generation pipeline, and S3 archival.
- **1 Frontend Engineer:** Internal operational UI for contact center operators.
- **2 QA Engineers:** Automated end-to-end testing, WireMock stubs, and regression testing.
- **1 Systems / Business Analyst:** Technical specifications, regulatory alignment, and Kafka schema definition.
- **0.5 DevOps Engineer (Shared):** Kubernetes infrastructure, Helm charts, and CI/CD pipelines.
- **1 Scrum Master (Shared):** Agile facilitation and team flow metrics.

### 2.2 Operational Rituals
- **Scrum Framework:** 2-week sprints with standard planning, daily standups, backlog refinement, sprint review, and blameless retrospectives.
- **"Three Amigos" Requirements Refinement:** Before any story reached Planning Poker estimation, the developer, analyst, and QA engineer analyzed edge cases, error boundary conditions, and test strategies.
- **Compliance Gate & Privacy by Design:** Because debt restructuring directly touches consumer financial records and credit ratings, tasks underwent a formal **Compliance Gate**. For high-risk operations, a formal Data Protection Impact Assessment (DPIA) was completed before implementation.
- **Deployment & Release:** GitLab CI/CD with automated unit, component (Testcontainers), and contract tests. Releases followed a **Canary deployment strategy** (5% → 25% → 100%) in Kubernetes with automated metric-based rollbacks.

---

## 3. Production Incidents & Architectural Resolutions

### Incident 1: Incompatible Kafka Schema Change (`overdueAmount`)
- **Situation:** An engineer modified the `overdueAmount` field in the `rop.debt.case.status-changed` event from a flat numeric value (`Double`) to a nested object (`{ amount, currency }`) to support future multi-currency operations, considering it a minor backward-compatible change without requesting a contract review.
- **Impact:** Downstream consumer `collection-notification-service` utilized strict Jackson object mapping without schema tolerance. It threw immediate deserialization exceptions upon reading the new message format. Because the offset was not committed on error, the consumer stalled, leading to a monotonic lag increase (~140 messages stuck over 6 hours) and delaying urgent legal hold release notices to clients.
- **Diagnosis & Fix:**
  1. Triggered alert on Kafka consumer group lag.
  2. Applied an emergency hotfix in `debt-case-service` restoring the flat numeric format.
  3. Replayed stalled messages cleanly from the PostgreSQL Transactional Outbox table.
- **Long-Term Prevention:**
  - Introduced **JSON Schema Contract Testing** in GitLab CI: PRs affecting Kafka payloads run automated consumer-producer compatibility checks.
  - Added an immutable envelope with mandatory `schemaVersion: int`.
  - Enforced a team rule: modifying or renaming existing fields is prohibited; breaking changes require a new `eventType` or topic suffix with a formal `contract-change` PR tag requiring sign-off from all consumer service owners.

---

### Incident 2: External Enforcement API Rate-Limiting & Cascading Stale Checks
- **Situation:** To detect customer judicial attachments earlier, the team increased the polling frequency of the external government enforcement and bailiff API (`legal-holds-integration-service`).
- **Impact:** The external government gateway lacked scalable throughput and abruptly returned HTTP 429 (Too Many Requests). The naive retry loop overwhelmed the gateway, causing the Resilience4j circuit breaker to trip open for extended durations, marking thousands of customer checks as failed and stalling loan servicing pipelines.
- **Diagnosis & Fix:**
  1. Profiled traffic and confirmed external quotas: max 50 records per batch, 5,000 requests per day.
  2. Implemented a distributed Token Bucket rate limiter using **Redis** with randomized jitter to smooth request spikes.
  3. Fine-tuned the Resilience4j Circuit Breaker and Bulkhead configurations to isolate external calls from the internal service pool.
  4. Implemented a **Fail-Open strategy**: if the external API is unavailable, the check is marked as `fssp_check_stale` rather than blocking the customer’s active debt workflow, and an asynchronous queue schedules a low-priority off-peak re-check.

---

### Incident 3: Duplicate Camunda Saga Process Instances (Race Condition)
- **Situation:** A contact-center operator initiated debt restructuring on a customer account. Due to a network lag spike, the UI did not show an immediate progress spinner, prompting the operator to click "Start Restructuring" twice. Both HTTP requests passed to `restructuring-workflow-service`.
- **Impact:** Two concurrent Camunda BPMN process instances were initialized for the exact same `caseId`. When the downstream event `evt.termsProposed` returned, Camunda correlated it to only one instance, leaving the second process orphan and waiting indefinitely until its SLA timer expired and falsely triggered compensation actions.
- **Diagnosis & Fix:**
  1. Identified that optimistic locking on the entity was insufficient because the race condition occurred at the workflow orchestration layer before entity mutation.
  2. Architected a distributed lock table: `RestructuringWorkflowLock(caseId PK, activeProcessInstanceId, lockedAt)` directly in `debt-case-service`.
  3. Enforced atomic process registration via `INSERT ... ON CONFLICT (caseId) DO NOTHING`. The second concurrent request received an immediate HTTP 409 Conflict.
  4. Built a scheduled background reaper that evaluates `lockedAt` timestamps against active Camunda process states to automatically release orphaned locks caused by node crashes.

---

### Incident 4: Outbox Relay Lag & Lost Dispatches during Pod Termination
- **Situation:** During high-frequency Kubernetes deployments, occasional spikes in message latency occurred, and some domain events were delayed by over 20 minutes.
- **Impact:** Downstream services did not receive state change events promptly, leading to temporary reconciliation mismatches between services.
- **Diagnosis & Fix:**
  1. Analysis of pod termination logs revealed that when Kubernetes sent a `SIGTERM`, the pod terminated before the background outbox relay worker finished publishing buffered records to Kafka.
  2. Increased `terminationGracePeriodSeconds` to 60 seconds in Helm charts.
  3. Added a Spring `@PreDestroy` graceful shutdown hook ensuring that the relay loop (`SELECT ... FOR UPDATE SKIP LOCKED`) flushes all pending outbox records to Kafka and confirms broker acknowledgments before shutting down the container.

---

### Incident 5: Memory Leak & Heap Exhaustion in Document Generation Engine
- **Situation:** During end-of-month financial closing, large customer accounts requested consolidated statement certificates spanning multiple years with thousands of transaction records.
- **Impact:** `document-generation-engine` suffered steep heap memory growth, triggering frequent Stop-The-World (STW) garbage collection pauses and eventually crashing with `java.lang.OutOfMemoryError: Java heap space`.
- **Diagnosis & Fix:**
  1. Captured and analyzed a JVM heap dump using **Eclipse Memory Analyzer (MAT)**.
  2. Identified that the recursive `StatementNode` object tree remained referenced in memory because intermediate checkpoint snapshots were retained during the headless PDF render phase.
  3. Implemented explicit checkpoint reference dereferencing immediately after the Assembly phase.
  4. Configured size-based LRU cache eviction for compiled Thymeleaf templates and configured automated S3 lifecycle rules with TTLs for transient render files, cutting the service memory footprint by 40%.

---

### Incident 6: Incomplete Compensation Flow on Network Partitions
- **Situation:** In the debt restructuring saga, if a customer rejected proposed terms or an SLA timer expired, Camunda initiated compensating transactions (`cmd.compensateApplyNewTerms` and `cmd.compensateProposeTerms`).
- **Impact:** During a transient network glitch between the workflow engine and the database, the terms rollback succeeded in `debt-case-service`, but the acknowledgement failed to reach Camunda. When Camunda retried the task, naive compensation logic threw an unhandled state exception, halting the process in a partially compensated, locked state.
- **Diagnosis & Fix:**
  1. Redesigned all saga compensation handlers to be **strictly idempotent** using database inbox deduplication.
  2. Enforced at-least-once compensation execution: compensation tasks retry indefinitely without arbitrary SLA timeouts until an explicit human operator review flag is set.
  3. Added comprehensive integration tests using Testcontainers that intentionally simulate network partitions and intermediate step crashes during saga rollbacks.

---

## 4. Legal & Regulatory Framework (The Portuguese B2B Contractor Setup)

When working remotely on enterprise banking and financial systems from Portugal (or targeting Portuguese entities), strict legal and compliance mechanisms are established to satisfy European regulators:

### 4.1 Legal & Contractual Structure
- **Contract Type:** Independent B2B Services Agreement (*Contrato de Prestação de Serviços* / *Recibos Verdes* or single-member company *Unipessoal Lda*).
- **Invoicing & Taxes:** Invoiced monthly under EU VAT Reverse Charge rules (*artigo 6.º do Código do IVA* for EU cross-border services, or zero-rated export for non-EU entities).
- **No Direct Employment Overhead:** The hiring company bears zero local social security, holiday allowance, or labor law overhead, operating purely as a commercial vendor relationship.

### 4.2 Cross-Border Data Privacy (GDPR Chapter V Compliance)
European banks and FinTechs cannot transmit European personal data outside the European Economic Area (EEA) without validated safeguards:
- **Standard Contractual Clauses (SCCs):** The B2B contract incorporates the European Commission’s Standard Contractual Clauses alongside a binding **Data Processing Agreement (DPA)**, integrating the remote contractor directly into the company’s EU security perimeter.
- **Zero-Trust Network Access (ZTNA) & VDI:** Remote development is performed inside isolated Virtual Desktop Infrastructures (AWS WorkSpaces / cloud VDI) or encrypted VPNs with AES-256 encryption. Downloading production customer data or source code to local drives is blocked at the infrastructure level.
- **Data Minimization & Synthetic Environments:** Development and QA environments never receive raw production PII. Automated data pipelines mask and synthesize test datasets using pseudonymization.

### 4.3 Banking Security & Data Retention
- **Field-Level Encryption:** Sensitive customer attributes (tax IDs, account numbers, debt balances) are encrypted at the column level in PostgreSQL using AES-256 before writing to disk.
- **GDPR Article 17 (Right to Erasure) vs. Banking Audit Mandates (7-Year Retention):**
  - Banking laws require keeping financial records for 5–7 years, which appears to conflict with GDPR's "Right to be Forgotten".
  - **Resolution:** Implemented **Crypto-Shredding**. Each customer's PII is encrypted with an individual master key stored in AWS KMS. Upon a valid GDPR erasure request, the individual encryption key is permanently deleted from KMS. The historical financial transactions in the audit log remain intact for banking compliance, but the personal data is cryptographically unrecoverable, fulfilling both legal requirements.
