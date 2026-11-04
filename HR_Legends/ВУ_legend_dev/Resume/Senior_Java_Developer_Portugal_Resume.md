# [FULL NAME]
**Senior Java / Distributed Systems Engineer**  
Lisbon, Portugal • Remote (B2B Contractor / *Recibos Verdes* / WET / UTC+0 / CET-1)  
[email@example.com] • [+351 9XX XXX XXX] • [linkedin.com/in/username] • [github.com/username]

---

### PROFESSIONAL SUMMARY
Senior Java Engineer with 6+ years of experience architecting and delivering high-throughput, fault-tolerant distributed systems across FinTech, Digital Banking, and Enterprise E-Commerce. Deep expertise in Java 17/21, Spring Boot 3, Apache Kafka event-driven architectures, distributed transaction management (Saga orchestration via Camunda BPMN, Transactional Outbox/Inbox patterns), and PostgreSQL performance tuning. Proven track record of decomposing enterprise monoliths into resilient microservices (Strangler Fig pattern), slashing API latencies by up to 74%, and managing zero-downtime database migrations of 40,000+ financial records. Available immediately for remote B2B contracts (*Contrato de Prestação de Serviços / Recibos Verdes / Unipessoal Lda*) across Portugal, the EU, and the UK.

---

### CORE COMPETENCIES & TECHNICAL SKILLS

- **Languages & Core:** Java 17 / 21, Kotlin, SQL (PostgreSQL, Oracle PL/SQL), Bash
- **Frameworks & Libraries:** Spring Boot 3 (Core, Data JPA, Web MVC, Security, Batch), Camunda BPMN, Resilience4j, Jackson, Liquibase, Flyway, MapStruct, Thymeleaf
- **Distributed Systems & Messaging:** Apache Kafka, Event-Driven Architecture (EDA), Transactional Outbox / Inbox Pattern, Distributed Saga Orchestration, Redis (Deduplication, Distributed Caching, Rate Limiting), Exactly-Once Business Semantics
- **Databases & Storage:** PostgreSQL (Indexing, Query Plan Optimization, `FOR UPDATE SKIP LOCKED`, Table Partitioning), Oracle DB, Amazon S3 / MinIO, Redis
- **DevOps, Cloud & Infrastructure:** Docker, Kubernetes (K8s), Helm, GitLab CI/CD, GitHub Actions, AWS (S3, EKS, IAM), Zero-Trust Architecture
- **Testing & Quality Assurance:** JUnit 5, Mockito, Testcontainers, WireMock, Contract Testing (JSON Schema / Pact), SonarQube, JaCoCo (80%+ coverage enforcement)
- **Observability & Reliability:** Prometheus, Grafana, OpenTelemetry, Distributed Tracing (Correlation IDs), Structured JSON Logging, Circuit Breakers, Bulkheads
- **Architecture & Methodologies:** Domain-Driven Design (DDD), Microservices, Strangler Fig Pattern, RESTful APIs, OpenAPI/Swagger, Agile/Scrum, CI/CD, GDPR Chapter V (SCCs/DPA) & PCI-DSS compliance principles

---

### PROFESSIONAL EXPERIENCE

#### **Airwallex** | Lisbon, Portugal (Remote B2B Contractor)
**Senior Java Engineer — Financial Servicing & Post-Origination Operations**  
*2024 – Present*

*Engineered core backend microservices for the Retail & Corporate Servicing Platform (ROP), handling automated debt restructuring, regulatory legal holds monitoring, and zero-downtime legacy core banking migration.*

- **Distributed Saga Orchestration:** Architected an asynchronous command/event Saga using **Camunda BPMN** and **Apache Kafka** for long-running debt restructuring workflows; engineered idempotent compensating actions with at-least-once retry mechanisms, eliminating orphaned financial states across microservices.
- **Transactional Integrity & Zero Data Loss:** Implemented **Transactional Outbox** (`SELECT ... FOR UPDATE SKIP LOCKED`) and **Inbox deduplication** patterns in PostgreSQL, ensuring exactly-once business processing and reliably dispatching **1.2M+ domain events** during peak financial reporting periods without message loss.
- **Distributed Concurrency & Race-Condition Prevention:** Eliminated concurrent process collisions by designing an atomic workflow lock (`RestructuringWorkflowLock`) using PostgreSQL `INSERT ... ON CONFLICT DO NOTHING` and automated orphaned-lock TTL eviction, preventing duplicate BPMN execution instances upon client network retries.
- **Third-Party Resilience & Throttling Mitigation:** Engineered the `legal-holds-integration-service` connecting to government and legal enforcement screening APIs; implemented **Resilience4j** circuit breakers, bulkheads, and **Redis-backed rate limiters**, maintaining 99.95% system uptime despite severe external API rate-limiting (HTTP 429) and latency spikes.
- **Zero-Downtime Data Migration (Strangler Fig):** Built the `legacy-collection-migration-service` to extract, validate, and migrate **40,000+ debt cases** from legacy Oracle PL/SQL databases to PostgreSQL/Kafka event streams; created an automated dual-phase reconciliation engine (`INITIAL_PARITY` + daily `LEGACY_FROZEN_CHECK`) classifying data drifts vs. mapping errors, cutting manual audit triage by **95%** (from ~400 to 15 cases/week).
- **Contract Testing & Breaking Change Elimination:** Introduced **JSON Schema** contract validation into GitLab CI with strict envelope versioning (`schemaVersion`), completely eliminating cross-service deserialization regressions and safeguarding consumer lag across all topic partitions.
- **Memory Profiling & Performance Tuning:** Diagnosed and resolved memory leaks in the document generation pipeline using JVM heap-dump analysis (Eclipse MAT), introducing size-based cache eviction and explicit checkpoint cleanup in S3, reducing service heap footprint by **40%**.

*Tech Stack:* Java 17/21, Spring Boot 3, Apache Kafka, Camunda BPMN, PostgreSQL, Redis, Resilience4j, AWS S3, Docker, Kubernetes, Testcontainers, GitLab CI/CD, Prometheus, Grafana.

---

#### **EPAM Systems** | Lisbon, Portugal (Remote B2B Contractor)
**Senior Java Developer — Enterprise Retail & Omnichannel CRM**  
*2022 – 2024*

*Modernized an enterprise omnichannel retail management and CRM platform (supporting 300+ operational staff and high-volume order flows) through progressive monolith-to-microservices migration.*

- **Modular Monolith Decomposition:** Led the backend decomposition of a legacy modular monolith into event-driven microservices (`Order Service`, `Catalog Service`, `Integration Service`, `Notification Service`, `Document Service`) using the **Strangler Fig pattern** with zero operational downtime.
- **Throughput & Asynchronous Integration Overhaul:** Replaced blocking synchronous ERP (1C/SAP) HTTP endpoints with an asynchronous **Kafka + Transactional Outbox** pipeline with batched delivery (20–30 orders per call) and circuit breakers, boosting order processing throughput from **35 to 120 orders/min (242% increase)**.
- **Bulk Data Ingestion Optimization:** Optimized bulk customer data import routines from **18 minutes down to 4 minutes (77% reduction)** by eliminating N+1 query patterns, creating composite B-tree indexes, and leveraging batch JPA/JDBC bulk operations.
- **At-Least-Once Consumer Hardening:** Fixed critical at-most-once message processing bugs in the Notification Service by implementing manual Kafka offset commits coupled with **Redis idempotency keys** (`notification_id`), eliminating dropped customer communications and preventing duplicate message dispatch.
- **Nightly Financial Reconciliation:** Created an automated batch reconciliation job comparing CRM order entities against external ERP ledger data; implemented Dead Letter Queues (DLQ) and alerting, reducing operational data discrepancy triage time by **80%**.
- **Observability & Production Support:** Participated in on-call engineering rotations (P1/P2 resolution <30m SLA) using distributed tracing (**OpenTelemetry**, correlation IDs) and structured JSON logging; conducted rigorous code reviews and mentored mid/junior engineers in concurrent programming and Testcontainers integration testing.

*Tech Stack:* Java 17, Spring Boot 3, Spring Data JPA, Apache Kafka, PostgreSQL, Redis, Keycloak, MinIO (S3), Docker, Kubernetes, Testcontainers, SonarQube, GitLab CI/CD, Prometheus, Grafana.

---

#### **ELEKS** | Lisbon, Portugal (Remote B2B Contractor)
**Java Software Engineer — Digital Corporate Banking Platform**  
*2020 – 2022*

*Developed high-availability financial microservices for SME and corporate internet banking platforms, focusing on universal reference data, dynamic platform configurations, and B2B invoice lifecycle management.*

- **Low-Latency Caching & API Acceleration:** Engineered high-concurrency REST endpoints for the Universal Dictionaries Service, applying temporal non-destructive versioning for signed legal agreements and two-tier **Redis** caching, slashing API p95 latency from **180 ms to 117 ms (-35%)**.
- **Hierarchical Configuration Resolution Engine:** Built a multi-tenant platform configuration resolution service resolving settings across three dynamic layers (*Global → Branch → Client*), enabling seamless batch REST onboarding for enterprise corporate accounts.
- **Event Deduplication & Stream Protection:** Designed payment status ingestion in the `invoice-payment-service` via Kafka, incorporating a high-speed Redis deduplication filter (`SET NX EX`) backed by database natural key upserts (`ON CONFLICT DO NOTHING`), completely eliminating duplicate customer payment alerts.
- **Complex SQL Query & Index Optimization:** Profiled and tuned heavy SQL joins and execution plans for corporate account application queries, creating targeted composite indexes and reducing average query latency from **850 ms to 220 ms (74% improvement)**.
- **CI/CD Quality Gates & Test Automation:** Established standardized GitLab CI pipelines integrating **JaCoCo** test coverage metrics and **SonarQube** quality gates, raising automated unit and component test coverage from **45% to over 80%**.

*Tech Stack:* Java 11/17, Spring Boot 2.7/3, Spring Data JPA, PostgreSQL, Apache Kafka, Redis, Liquibase, Docker, Kubernetes, Helm, GitLab CI, JUnit 5, Mockito, Testcontainers.

---

### EDUCATION & CREDENTIALS

- **Bachelor / Master of Science in Computer Science or Software Engineering** — [University Name]
- **Oracle Certified Professional:** Java SE 17 Developer
- **Certifications (Optional):** AWS Certified Developer – Associate / Confluent Certified Developer for Apache Kafka
