# Legend 1: Noesis (an Altia Company) — Digital Corporate Banking Platform

> [!info] **Company & Role Passport**
> - **Company:** **Noesis** (an Altia Company) — [noesis.pt](https://www.noesis.pt/)
> - **Headquarters:** Lisbon, Portugal (Offices in Lisbon, Porto, Coimbra, Madrid, US)
> - **Business Profile:** International IT Consultancy & System Integrator specializing in Digital Transformation, Cloud, and Enterprise Banking Solutions (1,000+ engineers).
> - **Client / Domain:** Major Portuguese Commercial Bank (Tier-1 Portuguese Retail & Corporate Bank, e.g., Millennium bcp / Novo Banco).
> - **Period:** **Q3 2018 – Q1 2021** (~2.5 years)
> - **Role:** **Java Developer** (Backend Engineering Squad)
> - **Employment Type:** Employee / Independent Services Contract (*Contrato de Prestação de Serviços*)
> - **Core Stack:** Java 11, Spring Boot 2.2/2.4, Spring Data JPA, PostgreSQL 12, Liquibase, Redis, Apache Kafka 2.6, Docker, OpenShift / Kubernetes, GitLab CI, Maven, JUnit 5, Mockito, Testcontainers.

---

## 1. Subsystem Architecture & Service Map

The project was the **Digital Corporate Banking Platform** (B2B Internet Banking for SMEs and Corporate Clients). The candidate’s squad owned the **Core Servicing, Reference Data & B2B Invoicing Subsystem**, providing high-availability master reference data, tenant configuration hierarchies, and corporate billing workflows to web and mobile channels.

```mermaid
flowchart TD
    classDef client fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;
    classDef service fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#1B5E20;
    classDef storage fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100;
    classDef queue fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;

    Client["Corporate Web & Mobile Banking / Operator Portal"]:::client
    Gateway["API Gateway (OAuth2 / OIDC)"]:::client

    subsystem["Core Servicing & Reference Data Subsystem"]
        subgraph subsystem
            DictSvc["Universal Dictionaries Service\n(reference-data-service)"]:::service
            ConfigSvc["Global Platform Settings Service\n(global-settings-service)"]:::service
            InvoiceSvc["B2B Invoice Payment Service\n(invoice-payment-service)"]:::service
            AppSvc["Corporate Account Applications Service\n(account-application-service)"]:::service
        end

    RedisCache[("Redis Cluster\n(p95 Latency Cache & Dedup Filter)")]:::storage
    PostgresDB[("PostgreSQL 12\n(Master DB per Service)")]:::storage
    KafkaBroker{{"Apache Kafka Cluster\n(b2b.payments.*, b2b.settings.*)"}}:::queue
    BankPaymentGW["Core Banking Payment Gateway"]:::client

    Client -->|HTTPS / REST| Gateway
    Gateway -->|REST / JSON| DictSvc
    Gateway -->|REST / JSON| ConfigSvc
    Gateway -->|REST / JSON| InvoiceSvc
    Gateway -->|REST / JSON| AppSvc

    DictSvc <-->|Cache-Aside / Jitter TTL| RedisCache
    DictSvc <-->|Spring Data JPA / Liquibase| PostgresDB

    ConfigSvc <-->|Batch Upload / Hierarchy Resolution| PostgresDB

    InvoiceSvc <-->|Fast Deduplication SET NX EX| RedisCache
    InvoiceSvc <-->|ACID Upsert ON CONFLICT| PostgresDB
    InvoiceSvc -->|Publish Status Changes| KafkaBroker

    BankPaymentGW -->|Payment Notification Events| KafkaBroker
    KafkaBroker -->|Consume Inbound Payments| InvoiceSvc
```

---

## 2. Services Breakdown & Responsibilities

### 2.1 `reference-data-service` (Universal Dictionaries Service)
- **Role:** High-concurrency master-data provider for bank branches, currency exchange tables, SWIFT/BIC codes, legal form directories, and tariff plans across all digital banking modules.
- **Key Mechanics:**
  - **Temporal Non-Destructive Versioning:** Records are never physically deleted (`valid_from`, `valid_to` date ranges). Legally signed agreements reference exact historical snapshot states without complex multi-table joins.
  - **Two-Tier Redis Caching:** Cache-aside pattern with probabilistic early expiration (jitter) to prevent cache stampedes during morning business surges.
- **Database:** PostgreSQL (partitioned by dictionary code) + Redis.

### 2.2 `global-settings-service` (Platform Settings & Tenant Configuration)
- **Role:** Resolves dynamic configuration parameters across a 3-tier hierarchy: **Global Default → Regional Branch → Corporate Client Override**.
- **Key Mechanics:**
  - Fast resolution algorithm computing the active parameter value based on client context.
  - Bulk REST onboarding endpoints allowing enterprise clients to update hundreds of operational limits in a single batch transaction.
- **Database:** PostgreSQL with composite indexing on `(tenant_id, branch_id, parameter_key)`.

### 2.3 `invoice-payment-service` (B2B Invoicing & Status Tracking)
- **Role:** Lifecycle management of commercial invoices issued by corporate clients to their counterparties.
- **Key Mechanics:**
  - Tracks invoice states: `DRAFT → ISSUED → SENT → PARTIALLY_PAID → PAID / EXPIRED / CANCELLED`.
  - Consumes incoming payment clearing events from Apache Kafka.
  - Employs a **two-tier deduplication filter**: Redis `SET dedup:{eventId} 1 NX EX 300` as an optimistic memory filter, backed by PostgreSQL `ON CONFLICT (invoice_id, event_id) DO NOTHING` natural key upsert.
- **Database:** PostgreSQL + Redis + Apache Kafka.

### 2.4 `account-application-service` (Corporate Account Application Processing)
- **Role:** Back-office service allowing bank operators to query, filter, and approve corporate account opening applications across client categories, tax IDs, and branch jurisdictions.
- **Key Mechanics:**
  - Complex SQL search over millions of historical applications.
  - Heavy query optimization using composite B-tree indexes and rewritten join execution plans.

---

## 3. Key Achievements & Quantified Metrics

> [!tip] **Resume & Interview Ready Bullets**
> 1. **Low-Latency Caching & API Acceleration:** Designed and implemented a two-tier **Redis** cache-aside architecture with temporal soft-versioning for the Universal Dictionaries API, slashing p95 latency by **35% (from 180 ms down to 117 ms)** under peak morning traffic.
> 2. **SQL Query & Index Optimization:** Tuned complex corporate application search queries by analyzing PostgreSQL `EXPLAIN ANALYZE` execution plans, removing redundant cartesian joins and creating targeted composite indexes, cutting average query execution time from **850 ms down to 220 ms (a 74% performance speedup)**.
> 3. **High-Speed Event Deduplication:** Hardened payment processing in `invoice-payment-service` by engineering a two-tier deduplication layer combining a Redis fast filter (`SET NX EX 300`) with PostgreSQL natural key upserts (`ON CONFLICT DO NOTHING`), completely eliminating duplicate customer payment alerts caused by Kafka rebalances.
> 4. **Hierarchical Configuration Resolution Engine:** Built a dynamic multi-tenant configuration resolution engine resolving operational limits across three inheritance layers (*Global → Branch → Client*), enabling bulk onboarding of corporate accounts via batch REST endpoints.
> 5. **CI/CD Quality Gates & Testing Culture:** Introduced **JaCoCo** test coverage metrics and **SonarQube** Quality Gates into GitLab CI pipelines, driving automated unit and component test coverage on critical business logic from **45% to over 80%**.

---

## 4. Production Incidents, Root Causes & Fixes

### Incident 1: Redis Cache Stampede on Morning Exchange Rate Updates
- **Symptoms & Impact:** At 08:30 AM every business day (when official European Central Bank and interbank exchange rates were refreshed), the API p95 latency spiked from 120 ms to over 3.5 seconds. PostgreSQL CPU utilization surged to 98%, triggering timeout alerts across corporate web banking.
- **Root Cause Analysis:** The dictionary cache for currency rates had a rigid 24-hour TTL expiring at exactly 08:30. When thousands of concurrent corporate transactions hit the service simultaneously, the cache was empty, causing all parallel threads to query PostgreSQL for the same rate rows at the same time (classic *Thundering Herd / Cache Stampede*).
- **The Fix:**
  1. Implemented **Probabilistic Early Expiration (XFetch algorithm)** and randomized TTL jitter (varying expiry by ±10 minutes).
  2. Added a distributed Redis mutex lock (`SET lock:currency_rates 1 NX EX 10`): only the first worker thread that encountered a stale cache queried PostgreSQL and repopulated Redis; all other concurrent threads either waited on the lock or read the previous version.
  3. Pre-warmed the cache via a scheduled background worker 5 minutes before the official business day opened.

---

### Incident 2: Connection Pool Exhaustion on Corporate Batch Settings Upload
- **Symptoms & Impact:** When enterprise clients uploaded batch settings for hundreds of branch accounts, the `global-settings-service` started throwing `HikariPool-1 - Connection is not available, request timed out after 30000ms`. Downstream users could not log into the corporate portal.
- **Root Cause Analysis:** The batch REST controller iterated over incoming arrays within a single monolithic `@Transactional` method. Each item executed an individual `SELECT` followed by an `UPDATE`. Because the network transmission of large payloads was slow and Hikari connection holding time exceeded 30 seconds, all 20 pooled database connections were locked up.
- **The Fix:**
  1. Refactored batch ingestion into **chunked batches of 100 records** using JPA bulk operations (`saveAllAndFlush`) and clear separation between read validation and write execution.
  2. Enforced HikariCP pool isolation: separated the web read pool from the batch write pool.
  3. Reduced transaction holding time from 35s to under 650 ms, completely eliminating connection starvation.

---

## 5. Developer Milestones & Progression

```mermaid
timeline
    title Noesis Engineering Timeline (Q3 2018 - Q1 2021)
    section 2018 - Onboarding & Core
        Q3 2018 : Onboarding & Banking Domain : Docker/GitLab setup : Unit testing with JUnit 5
        Q4 2018 : Universal Dictionaries API : Spring Data JPA CRUD : Non-destructive versioning design
    section 2019 - Performance & Messaging
        Q1 2019 : Redis Cache-Aside Implementation : Fixing Cache Stampede : P95 latency reduction (180ms -> 117ms)
        Q2 2019 : Global Settings Engine : Hierarchical resolution algorithm : Bulk REST import
        Q3 2019 : B2B Invoice Service Initiation : Kafka consumer integration : Status workflow model
        Q4 2019 : Event Deduplication Architecture : Redis SET NX EX filter : Postgres natural key idempotency
    section 2020 - Optimization & Testing
        Q1 2020 : Corporate Application Search Bottlenecks : EXPLAIN ANALYZE profiling : SQL query optimization (850ms -> 220ms)
        Q2 2020 : CI/CD Quality Gates : JaCoCo & SonarQube enforcement : Raising test coverage from 45% to 80%+
        Q3 2020 : OpenShift Container Migration : Health probes & graceful shutdown tuning : Testcontainers integration
        Q4 2020 : Maintenance & Technical Debt Repayment : Production on-call support : Knowledge transfer
    section 2021 - Handover
        Q1 2021 : System stability sign-off : Transition to next career stage at Delivery Hero
```

> [!note] **Summary of Developer Progression**
> Started as a solid Java Developer handling REST APIs and basic persistence. Progressed rapidly into owning caching strategies, high-concurrency event deduplication with Redis/Kafka, complex PostgreSQL query plan tuning, and establishing the engineering quality gates (Testcontainers, JaCoCo 80%+) that became the team standard.
