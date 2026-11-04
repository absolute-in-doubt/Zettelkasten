# Legend 2: Delivery Hero — Enterprise Order Management & Merchant Integration Platform

> [!info] **Company & Role Passport**
> - **Company:** **Delivery Hero SE** — [deliveryhero.com](https://www.deliveryhero.com/) | [tech.deliveryhero.com](https://tech.deliveryhero.com/)
> - **Headquarters:** Berlin, Germany (Tech hubs in Berlin, Lisbon, Singapore, Dubai; Glovo, Foodpanda, PedidosYa)
> - **Business Profile:** Global leader in food delivery and Quick Commerce, operating across 70+ countries handling millions of daily orders.
> - **Domain / Subsystem:** **Enterprise Order Management, Merchant CRM & Supply Chain Integrations** (Quick Commerce & Partner Retail Operations).
> - **Period:** **Q2 2021 – Q4 2023** (~2.5 years)
> - **Role:** **Senior Java Developer** (Promoted: *Software Engineer II / L4 → Senior Software Engineer / L5*)
> - **Employment Type:** Remote Employee / B2B Contractor (Lisbon / CET time-zone aligned)
> - **Core Stack:** Java 17, Spring Boot 3, Spring Data JPA, Apache Kafka 3.2, PostgreSQL 14, Redis, Resilience4j, Keycloak, MinIO (S3), Docker, Kubernetes (K8s), Helm, Testcontainers, SonarQube, GitLab CI / ArgoCD, Prometheus, Grafana.

---

## 1. Subsystem Architecture & Service Map

The squad was responsible for modernizing the **Order Management & Partner Integration Subsystem**. The system handled customer orders, merchant inventory reconciliation, and high-volume billing integrations with external corporate ERPs (SAP / 1C / Retail Logistics). The candidate drove the progressive decomposition of a legacy modular monolith into an **Event-Driven Microservices Architecture** using the **Strangler Fig pattern**.

```mermaid
flowchart TD
    classDef client fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;
    classDef service fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#1B5E20;
    classDef storage fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100;
    classDef queue fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;
    classDef external fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F;

    Client["Customer Web/Mobile & Merchant Portal"]:::client
    APIGW["API Gateway / Keycloak OAuth2"]:::client

    subgraph OrderSubsystem ["Enterprise Order & Integration Subsystem"]
        OrderSvc["Order Service\n(State Machine, Lifecycle, Outbox)"]:::service
        CatalogSvc["Catalog & Inventory Service\n(Stock Sync, Drift Check)"]:::service
        IntegrationSvc["Integration Service\n(Anti-Corruption Layer, Batched ERP)"]:::service
        NotificationSvc["Notification Service\n(At-Least-Once Consumer, Redis Dedup)"]:::service
        DocSvc["Document Service\n(Invoices & Contracts, MinIO/S3)"]:::service
    end

    KafkaBus{{"Apache Kafka Event Backbone\n(order.events, inventory.events, outbox.events)"}}:::queue
    PostgresDB[("PostgreSQL 14\n(Per-Service Database)")]:::storage
    RedisCache[("Redis Cluster\n(Idempotency Keys & Session Cache)")]:::storage
    ExternalERP["Corporate ERP & Warehouse Systems\n(SAP / 1C / Logistics Gateway)"]:::external

    Client -->|HTTPS| APIGW
    APIGW --> OrderSvc
    APIGW --> CatalogSvc

    OrderSvc <-->|Transactional Outbox| PostgresDB
    OrderSvc -->|Publish order.created / status-changed| KafkaBus

    KafkaBus -->|Consume Order Events| IntegrationSvc
    KafkaBus -->|Consume Order Events| NotificationSvc
    KafkaBus -->|Consume Order Events| DocSvc

    IntegrationSvc <-->|Redis Dedup & Rate Limit| RedisCache
    IntegrationSvc -->|Async Batched REST / Circuit Breaker| ExternalERP

    DocSvc <-->|Store PDF Invoices| PostgresDB
    NotificationSvc <-->|Manual Offset Commit + Idempotency| RedisCache
```

---

## 2. Services Breakdown & Responsibilities

### 2.1 `order-service` (Order State Machine & Lifecycle)
- **Role:** Central domain aggregate managing the complete order lifecycle from draft to completion:
  `DRAFT → SUBMITTED → CONFIRMED → RESERVATION_PENDING → RESERVED → IN_FULFILLMENT → SHIPPED → COMPLETED / CANCELLED`.
- **Key Mechanics:**
  - Implemented an internal finite state machine (FSM) enforcing transition rules and rollback compensating steps upon inventory failure.
  - **Transactional Outbox Pattern:** Every order status transition writes the domain mutation and an `outbox_events` record in a single atomic PostgreSQL transaction. A dedicated outbox publisher safely dispatches events to Kafka.

### 2.2 `integration-service` (Anti-Corruption Layer & ERP Bridge)
- **Role:** High-throughput integration adapter communicating with external merchant ERPs, accounting systems, and warehouse management gateways.
- **Key Mechanics:**
  - Replaced legacy synchronous blocking HTTP calls with an asynchronous Kafka-driven pipeline.
  - **Batching & Buffering:** Batches individual order events into chunks of **20–30 orders per outbound ERP call**, minimizing TCP connection overhead and protecting fragile partner APIs.
  - **Resilience4j Integration:** Configured Circuit Breakers, Bulkheads, and exponential backoff retries with Dead Letter Queues (DLQ).
  - **Nightly Reconciliation Engine:** An automated Spring Batch job comparing daily CRM orders against ERP ledger entries to detect and flag state discrepancies.

### 2.3 `notification-service` (Customer & Merchant Alerts)
- **Role:** Dispatches real-time order updates across push notifications, SMS, and email.
- **Key Mechanics:**
  - Hardened Kafka consumer architecture: migrated from auto-commit to **strict manual offset commits** after successful message dispatch.
  - Employs **Redis idempotency keys** (`notification_id`) with 24-hour TTLs to prevent duplicate customer notices during consumer rebalances.

### 2.4 `catalog-service` & `document-service`
- **`catalog-service`:** High-speed product catalog search and stock reservation checking. Uses periodic batch synchronization with merchant inventory feeds.
- **`document-service`:** Automated PDF generation of B2B purchase agreements, invoices, and packing slips, storing artifacts in S3-compatible object storage (MinIO/AWS S3).

---

## 3. Key Achievements & Quantified Metrics

> [!tip] **Resume & Interview Ready Bullets**
> 1. **Throughput Boost & Asynchronous Integration Overhaul:** Replaced blocking synchronous ERP HTTP calls with an asynchronous **Kafka + Transactional Outbox** pipeline with batched delivery (20–30 orders per call) and **Resilience4j** circuit breakers, boosting order processing throughput from **35 to 120 orders/min (a 242% increase)** while cutting user checkout latency to **180 ms**.
> 2. **Modular Monolith Decomposition (Strangler Fig):** Led the engineering decomposition of a legacy monolithic retail platform into decoupled microservices (`Order`, `Catalog`, `Integration`, `Notification`, `Document`) with zero downtime using feature flags and backward-compatible APIs.
> 3. **Bulk Data Ingestion Optimization:** Re-engineered the customer and merchant bulk import pipeline using chunked Spring Batch operations (1,000 records/chunk), eliminating N+1 queries and creating targeted composite indexes, slashing import runtimes from **18 minutes down to 4 minutes (a 77% performance improvement)**.
> 4. **At-Least-Once Consumer Hardening:** Diagnosed and resolved critical message loss in the Notification Service by replacing auto-commit offsets with manual acknowledgement and **Redis-backed idempotency filters**, completely eliminating dropped order confirmations during Kubernetes pod redeployments.
> 5. **Automated Financial Reconciliation:** Designed an automated nightly batch reconciliation job comparing CRM order states against external ERP ledgers with automated alerting, reducing operational data discrepancy triage time by **80%**.

---

## 4. Production Incidents, Root Causes & Fixes

### Incident 1: Dropped Notifications on Pod Redeployments (At-Most-Once Bug)
- **Symptoms & Impact:** Following standard Kubernetes deployments or horizontal pod autoscaling events, customers complained that order confirmation emails and SMS receipts were missing, even though orders were successfully completed in the database.
- **Root Cause Analysis:** The Spring Kafka consumer configuration in `notification-service` had `enable.auto.commit=true`. When a consumer pod received a batch of messages, it committed the Kafka offset *immediately* before initiating the external email/SMS REST call. When pods were terminated by Kubernetes between offset commitment and delivery, the in-flight messages were marked as processed and permanently skipped upon restart (an *at-most-once anti-pattern*).
- **The Fix:**
  1. Disabled auto-commit: set `enable.auto.commit=false` and configured `AckMode.MANUAL_IMMEDIATE`.
  2. Offsets are committed **only after** the notification provider returns HTTP 200 OK.
  3. Added an idempotency table and Redis cache keyed by `notification_id`: if an identical message is redelivered after a consumer restart, the service checks Redis, detects it was already delivered, commits the offset, and skips redelivery without sending duplicates.

---

### Incident 2: Table Lock & Outage During Daytime Bulk Customer Migration
- **Symptoms & Impact:** During business hours, a product team initiated a regional customer database import. Immediately, customer search and order placement degraded across the entire platform. The `customers` table suffered shared lock contention, and API responses timed out for 40 minutes.
- **Root Cause Analysis:** The migration script was executed without a newly required foreign key index that had been merged in a parallel feature branch. Because PostgreSQL lacked the supporting index on `tenant_customer_id`, each bulk batch check triggered a full sequential table scan, holding exclusive row locks across active customer accounts.
- **The Fix:**
  1. Performed an immediate transaction rollback and applied the missing composite B-tree index concurrently (`CREATE INDEX CONCURRENTLY`).
  2. Restricted bulk batch sizes to 500 records and added explicit transaction boundaries to prevent connection holding.
  3. **New Team Rule:** All batch migration and heavy import scripts must be pre-tested against a production data clone in staging to verify query plans, and migrations with missing indexes are blocked by automated CI linter checks.

---

### Incident 3: Cascading ERP 503 Outages During Black Friday Flash Sales
- **Symptoms & Impact:** During a high-traffic promotional campaign, the external corporate ERP system slowed to 30-second response times and began returning HTTP 503 Service Unavailable. The synchronous order worker threads backed up, exhausting the Tomcat thread pool and threatening to crash the main CRM gateway.
- **Root Cause Analysis:** High consumer checkout volume overwhelmed the legacy ERP hardware, which was simultaneously running daytime inventory reconciliations. The caller lacked a circuit breaker, causing hundreds of concurrent worker threads to block waiting on dead sockets.
- **The Fix:**
  1. Wrapped all external ERP client calls in a **Resilience4j Circuit Breaker**: configured a failure rate threshold of 50% and a slow call duration threshold of 3 seconds. When tripped, the circuit opens instantly and routes traffic to an asynchronous retry buffer.
  2. Implemented exponential backoff with jitter and a Dead Letter Topic (DLT) in Kafka.
  3. Added an outbound rate limiter restricting ERP dispatch to 120 calls per minute, perfectly matching the ERP's documented capacity.

---

## 5. Developer Milestones & Progression

```mermaid
timeline
    title Delivery Hero Progression Timeline (Q2 2021 - Q4 2023)
    section 2021 - Monolith & Core Orders (L4)
        Q2 2021 : Onboarding & Codebase Analysis : REST API development (Order, Customer modules)
        Q3 2021 : Order Lifecycle State Machine : Spring Data JPA query tuning
        Q4 2021 : Bulk Import Bottleneck Diagnosis : Batch JPA optimization (18m -> 4m)
    section 2022 - Decomposition & Messaging (Promotion to L5)
        Q1 2022 : Strangler Fig Monolith Decomposition : Extracting Notification & Integration services
        Q2 2022 : Promotion to Senior Java Developer (L5) : Leading async integration architecture
        Q3 2022 : Kafka Transactional Outbox Implementation : SELECT FOR UPDATE SKIP LOCKED
        Q4 2022 : ERP Throughput Boost (35 -> 120 orders/min) : Batched dispatch & Resilience4j Circuit Breakers
    section 2023 - Reliability & Hardening
        Q1 2023 : Notification At-Least-Once Hardening : Manual Kafka commits + Redis idempotency
        Q2 2023 : Nightly Reconciliation Engine : Automated mismatch detection & DLQ tooling
        Q3 2023 : Observability Overhaul : Distributed tracing with OpenTelemetry & correlation IDs
        Q4 2023 : Knowledge transfer & system stability : On-call rotation leadership : Handover
```

> [!note] **Summary of Senior Leadership (L4 → L5)**
> Transitioned from developing individual feature modules to driving the core architectural decomposition of the monolith. Spearheaded the asynchronous Kafka event backbone, designed the Transactional Outbox pattern, resolved high-stakes production incidents, and established the operational resilience and on-call practices for the entire integration stream.
