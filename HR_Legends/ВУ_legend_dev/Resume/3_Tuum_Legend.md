# Legend 3: Tuum — Cloud-Native Core Banking & Lending Engine

> [!info] **Company & Role Passport**
> - **Company:** **Tuum** (formerly Modularbank) — [tuumplatform.com](https://tuumplatform.com/) | [tuum.com](https://tuum.com/)
> - **Headquarters:** Tallinn, Estonia / Western European Engineering Hubs (Active remote hiring across Portugal, UK, EU)
> - **Funding & Scale:** **Series B ($26M)** led by CommerzVentures (Commerzbank venture arm) & Citi Ventures.
> - **Business Profile:** API-first, modular cloud-native core banking platform powering Tier-2/3 banks, neobanks, and embedded finance providers across Europe.
> - **Domain / Subsystem:** **Lending Core, Post-Origination Servicing & Strangler Fig Migration** (Retail Operations Platform / ROP).
> - **Period:** **Q1 2024 – Present** (Current role)
> - **Role:** **Senior Java Developer / Distributed Systems Engineer**
> - **Employment Type:** Independent B2B Contractor (*Contrato de Prestação de Serviços / Recibos Verdes / Sole Proprietorship*) — Lisbon, Portugal (Remote, WET / CET-1)
> - **Core Stack:** Java 17 / 21, Spring Boot 3, Apache Kafka 3.6, Camunda BPMN 7/8, PostgreSQL 15, Redis 7, Resilience4j, AWS (S3, EKS, KMS), Spring AI / LangChain4j, Docker, Kubernetes, Helm, Testcontainers, WireMock, JSON Schema Contract Testing, Prometheus, Grafana.

---

## 1. Subsystem Architecture & Service Map

The engineer is a senior core contributor in the **Lending & Post-Origination Servicing Squad**. The subsystem automates distressed asset servicing, long-running debt restructuring workflows (multi-week legal processes), regulatory bailiff / judicial attachment monitoring, and zero-downtime migration of legacy core banking portfolios (Oracle PL/SQL) into Tuum’s event-driven microservices architecture.

```mermaid
flowchart TD
    classDef client fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;
    classDef service fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#1B5E20;
    classDef storage fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100;
    classDef queue fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;
    classDef external fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F;

    BankOperator["Bank Operator / Contact Center Portal"]:::client
    MobileApp["Consumer Mobile & Web Banking"]:::client
    APIGW["Tuum API Gateway (OAuth2 / OIDC)"]:::client

    subgraph LendingSubsystem ["Tuum Lending Core & Servicing Subsystem"]
        DebtSvc["debt-case-service\n(Aggregate Root, Outbox, Concurrency Lock)"]:::service
        WorkflowSvc["restructuring-workflow-service\n(Camunda BPMN Saga Orchestrator)"]:::service
        LegalSvc["legal-holds-integration-service\n(Court / Bailiff Screening, ACL, Circuit Breaker)"]:::service
        MigrationSvc["legacy-collection-migration-service\n(Strangler Fig, Dual Reconciliation Engine)"]:::service
        NotifSvc["collection-notification-service\n(Client Notices, SLA Escalation Timers)"]:::service
        DocSvc["document-generation-engine\n(HTML/CSS -> Headless PDF, Statements)"]:::service
        AISvc["intelligent-triage-module\n(Spring AI / RAG Regulatory Analyzer)"]:::service
    end

    KafkaBus{{"Apache Kafka Event Backbone\n(tuum.lending.case.*, cmd.*, evt.*)"}}:::queue
    PostgresDB[("PostgreSQL 15 Cluster\n(Per-Service Database)")]:::storage
    RedisCluster[("Redis Cluster\n(Distributed Locks & Rate Limiters)")]:::storage
    AWS_S3[("AWS S3 Bucket\n(Encrypted PDF Documents & Snapshots)")]:::storage
    LegacyOracle[("Legacy Core Banking\n(Oracle PL/SQL Read-Replica)")]:::external
    CourtAPI["Government Bailiff / Court Enforcement API"]:::external

    BankOperator -->|HTTPS| APIGW
    MobileApp -->|HTTPS| APIGW

    APIGW --> DebtSvc
    APIGW --> WorkflowSvc
    APIGW --> LegalSvc

    DebtSvc <-->|Transactional Outbox & Lock| PostgresDB
    DebtSvc -->|Publish case.opened / status-changed| KafkaBus
    DebtSvc <-->|Case Enrichment & Triage| AISvc

    WorkflowSvc <-->|Saga Commands & Events| KafkaBus
    WorkflowSvc <-->|Camunda State Persistence| PostgresDB
    WorkflowSvc -->|Synchronous Atomic Lock Check| DebtSvc

    LegalSvc <-->|Resilience4j + Redis Rate Limiter| CourtAPI
    LegalSvc -->|Publish legal.hold.*| KafkaBus

    MigrationSvc <-->|Chunked JDBC Read| LegacyOracle
    MigrationSvc <-->|Store Snapshots & Reconciliation Records| PostgresDB
    MigrationSvc -->|Publish case.migrated| KafkaBus

    KafkaBus --> NotifSvc
    KafkaBus --> DocSvc
    DocSvc <-->|Archive PDF Statements| AWS_S3
```

---

## 2. Services Breakdown & Responsibilities

### 2.1 `debt-case-service` (Lending Core Aggregate Root)
- **Role:** Master record owner for distressed debt cases (`DebtCase`). Enforces financial state transitions and legal servicing statuses.
- **Key Mechanics:**
  - **Transactional Outbox:** Dispatches domain events (`case.opened`, `case.status-changed`, `payment-received`) using `SELECT ... FOR UPDATE SKIP LOCKED`, preventing dual-write inconsistencies.
  - **Concurrency Protection (`RestructuringWorkflowLock`):** Maintains an atomic lock table with `INSERT ... ON CONFLICT (caseId) DO NOTHING` preventing concurrent duplicate Camunda saga processes from starting.
  - **Separation of Status Paths:** Strict segregation between human operator requests (REST `PATCH /status`) and automated Saga events (Kafka `cmd.*`), ensuring complete audit traceability.

### 2.2 `restructuring-workflow-service` (Camunda BPMN Saga Orchestrator)
- **Role:** Orchestrates multi-week debt restructuring negotiations with clients across banking microservices.
- **Key Mechanics:**
  - Coordinates asynchronous commands (`cmd.proposeTerms`, `cmd.applyNewTerms`, `cmd.closeOldCase`) and correlates incoming domain events (`evt.*`) by `caseId`.
  - **Idempotent Compensating Actions:** In the event of client rejection or SLA timeout, triggers non-blocking compensating transactions (`compensateApplyNewTerms`, `compensateProposeTerms`) with infinite at-least-once retries until resolved.

### 2.3 `legacy-collection-migration-service` (Strangler Fig Pipeline)
- **Role:** Safely migrates 40,000+ debt records from aging legacy Oracle PL/SQL databases to Tuum’s event-driven core banking modules.
- **Key Mechanics:**
  - **Two-Stage Processing:** Structural validation (syntax/schema integrity) followed by semantic transformation (status enum mapping, `HALF_UP` BigDecimal rounding).
  - **Automated Dual Reconciliation Engine:**
    - `INITIAL_PARITY`: Compares `case.opened` payload with extraction snapshot upon ingestion.
    - `LEGACY_FROZEN_CHECK`: Nightly job comparing the legacy live database against the initial snapshot (legacy vs. itself) to immediately detect unauthorized back-office edits in the old system.
  - Discrepancy auto-classification into `MAPPING_ERROR` vs. `DATA_DRIFT` vs. `LEGACY_MUTATED_POST_MIGRATION`.

### 2.4 `legal-holds-integration-service` (Judicial Attachments & Court API)
- **Role:** Connects to government bailiff and court registries to detect account attachments and legal freezes.
- **Key Mechanics:**
  - Operates as an Anti-Corruption Layer (ACL) parsing unstructured legal responses into structured domain events (`hold.detected`, `hold.released`).
  - **Resilience Layer:** Resilience4j Circuit Breakers, Bulkheads, and a **Redis-backed Token Bucket rate limiter** with randomized jitter to manage upstream 429 throttling.
  - **Fail-Open Design:** Unresponsive external APIs flag customer checks as `fssp_check_stale` without halting active loan transactions.

### 2.5 `intelligent-triage-module` (Spring AI / RAG Case Analyzer)
- **Role:** AI-driven case triage evaluating client financial hardship history and regulatory restructuring rules.
- **Key Mechanics:**
  - Integrates **Spring AI / LangChain4j** with pgvector embeddings to retrieve relevant debt workout policies.
  - Generates recommended restructuring concession parameters for bank operators, cutting manual review time.

---

## 3. Key Achievements & Quantified Metrics

> [!tip] **Resume & Interview Ready Bullets**
> 1. **Distributed Saga Orchestration:** Architected an asynchronous command/event Saga using **Camunda BPMN** and **Apache Kafka** for long-running debt restructuring workflows, engineering idempotent compensating actions that eliminated orphaned financial states across microservices.
> 2. **Transactional Integrity & Zero Event Loss:** Built the **Transactional Outbox** (`SELECT ... FOR UPDATE SKIP LOCKED`) and **Inbox deduplication** pipeline in PostgreSQL, reliably publishing **over 1.2 million domain events** during peak quarter-end reporting periods with **zero data loss (0%)**.
> 3. **Strangler Fig Core Banking Migration:** Developed the `legacy-collection-migration-service` migrating **40,000+ debt cases** from legacy Oracle PL/SQL to PostgreSQL/Kafka event streams; designed a dual-phase reconciliation engine (`INITIAL_PARITY` + daily `LEGACY_FROZEN_CHECK`) cutting manual audit triage by **95% (from ~400 down to 15 cases/week)**.
> 4. **Distributed Concurrency Lock:** Solved concurrent process collision risks by creating an atomic workflow lock (`RestructuringWorkflowLock`) using PostgreSQL `INSERT ... ON CONFLICT DO NOTHING` and automated background orphan lock eviction, completely preventing duplicate Camunda process instances upon client network retries.
> 5. **Third-Party API Resilience & Throttling Mitigation:** Engineered the judicial attachments integration using **Resilience4j** circuit breakers and **Redis-backed rate limiters**, sustaining 99.95% system uptime despite upstream government API rate-limiting (HTTP 429) and network latency spikes.
> 6. **Contract Testing & Breaking Change Elimination:** Introduced **JSON Schema** contract validation into GitLab CI with strict envelope versioning (`schemaVersion`), eliminating cross-service deserialization regressions and safeguarding consumer lag.

---

## 4. Production Incidents, Root Causes & Fixes

### Incident 1: Incompatible Kafka Schema Change (`overdueAmount`)
- **Symptoms & Impact:** Following a deployment of `debt-case-service`, the downstream `collection-notification-service` stalled. Consumer lag grew monotonically (~140 messages backed up over 6 hours), delaying urgent legal hold release notices to clients.
- **Root Cause Analysis:** A developer modified the `overdueAmount` field in `rop.debt.case.status-changed` from a flat numeric `Double` to a nested JSON object `{amount, currency}` for future multi-currency support without an architectural contract review. The consumer utilized strict Jackson object mapping without schema tolerance, causing instant `MismatchedInputException` and blocking offset commits.
- **The Fix:**
  1. Deployed an emergency hotfix rolling back the payload format to a flat numeric field.
  2. Replayed stalled messages cleanly from the PostgreSQL Transactional Outbox table.
  3. **New Architectural Standard:**
     - Enforced **JSON Schema Contract Testing** in CI for all Kafka producers and consumers.
     - Added mandatory `schemaVersion: int` to event envelopes.
     - Rule: Modifying existing field types is strictly forbidden; breaking changes require a new `eventType` or topic suffix with mandatory cross-team PR approval.

---

### Incident 2: External Enforcement API Rate-Limiting & Cascading Stale Checks
- **Symptoms & Impact:** The platform increased bailiff screening frequency to catch new attachments faster. Within 30 minutes, the external gateway returned HTTP 429 Too Many Requests, causing upstream connection timeouts and tripping the circuit breaker wide open, which blocked all new loan origination checks.
- **Root Cause Analysis:** The government API had an undocumented daily quota (5,000 requests/day, max 50 items/batch). Uncoordinated horizontal pods hammered the endpoint concurrently, triggering IP-level blacklisting.
- **The Fix:**
  1. Implemented a centralized **Redis-backed Token Bucket rate limiter** with randomized jitter across all service pods.
  2. Restructured the caller into an asynchronous batch scheduler operating strictly within documented quota boundaries.
  3. Adopted a **Fail-Open architecture**: unavailable external endpoints mark checks as `fssp_check_stale` with low-priority night retry schedules rather than halting active customer transactions.

---

### Incident 3: Memory Leak & Heap Exhaustion in Document Generation Engine
- **Symptoms & Impact:** At month-end financial statement closing, `document-generation-engine` suffered steep JVM heap memory spikes, leading to frequent Stop-The-World (STW) GC pauses and eventually crashing with `java.lang.OutOfMemoryError: Java heap space`.
- **Root Cause Analysis:** Captured and analyzed a heap dump via **Eclipse Memory Analyzer (MAT)**. Discovered that multi-year account statement generation produced deep recursive `StatementNode` object trees. The rendering pipeline retained strong references to intermediate checkpoint snapshots during the headless PDF conversion phase, preventing garbage collection.
- **The Fix:**
  1. Added explicit checkpoint dereferencing immediately after the Assembly phase.
  2. Configured size-based LRU eviction for compiled Thymeleaf HTML templates.
  3. Established automated S3 lifecycle expiration rules for temporary render files, reducing steady-state service heap footprint by **40%**.

---

## 5. Developer Milestones & Progression

```mermaid
timeline
    title Tuum Lending Core Progression Timeline (Q1 2024 - Present)
    section 2024 - Foundation & Sagas
        Q1 2024 : Onboarding & Domain Model : C4 architecture : Initial DebtCase aggregate design
        Q2 2024 : Camunda BPMN Saga Orchestration : Asynchronous command/event pipeline : Transactional Outbox
        Q3 2024 : Concurrency Race Condition Fix : RestructuringWorkflowLock : Incident 1 (Kafka schema) post-mortem & JSON Schema CI
        Q4 2024 : Judicial Attachments Integration : Resilience4j circuit breakers & Redis rate limiting (Incident 2)
    section 2025 - Migration & High Load
        Q1 2025 : Strangler Fig Migration Engine : Extraction & semantic transformation from Oracle PL/SQL
        Q2 2025 : Automated Dual Reconciliation : INITIAL_PARITY & LEGACY_FROZEN_CHECK : Cutover for Tier-1 portfolios
        Q3 2025 : Document Engine Performance : Incident 3 (Heap Memory Leak) analysis & fix : S3 lifecycle policies
        Q4 2025 : Intelligent Triage with Spring AI : RAG policy retrieval : Regulatory compliance automation
    section 2026 - Mature Operations
        Q1 2026 : Scale milestone: 40k+ cases migrated : Triage review overhead cut by 95% : 1.2M+ outbox events
        Q2-Q3 2026 : Production on-call leadership : Mentoring junior/mid engineers : Architecture governance
```

> [!note] **Summary of Senior Systems Engineering Scope**
> Architected the distributed transactional backbone of Tuum’s lending and debt servicing engine. Drove the core Camunda Saga implementation, designed the zero-loss Transactional Outbox pattern, authored the zero-downtime Strangler Fig migration pipeline for 40,000+ debt cases, and introduced contract testing and AI-driven case triage to the platform.
