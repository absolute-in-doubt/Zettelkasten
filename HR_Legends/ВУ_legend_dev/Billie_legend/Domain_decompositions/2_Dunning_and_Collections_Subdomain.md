# Subdomain Definition Document (SDD-02)
## Smart Invoicing & Dunning Engine Subdomain (Core Domain)

**Classification:** Core Subdomain (Revenue Protection & Loss Prevention)  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Domain_decompositions\2_Dunning_and_Collections_Subdomain.md`  
**Reference SDD:** [`Billie_B2B_BNPL_SDD.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Billie_B2B_BNPL_SDD.md)  

---

## 1. Subdomain Scope & Strategic Role

The **Smart Invoicing & Dunning Engine** subdomain manages the entire lifecycle of purchased corporate receivables (**`InvoiceClaimAggregate`**) from the instant of shipment capture (`order_shipped`), through standard performing terms (7 to 120 days), maturity, automated 28-day dunning (*Mahnwesen*), to final recovery or bad-debt write-off.

Because Billie pays merchants upfront upon fulfillment, Billie legally acquires the receivable (factoring / debt assignment). This subdomain acts as the financial custodian of the claim, orchestrating automated late payment recovery in partnership with **Receeve** (digital soft collection & debtor engagement platform) and external Debt Collection Agencies (DCAs / *Inkassobüros*).

### Key Responsibilities:
1. **Receivable Lifecycle Custody (`InvoiceClaimAggregate`):** Manages the claim from day 1 in performing status (`CURRENT`), tracks maturity dates, reconciles open balances, and calculates statutory interest.
2. **Local Delinquency Detection:** The internal scheduler scans local database claims daily, identifying when maturity expires and activating the dunning state machine on Overdue Day 3 without distributed event ping-pong.
3. **Automated 28-Day Milestone Escalation:** Strict milestone enforcement (Day 3 Email Reminder -> Day 10 1st Dunning -> Day 19 2nd Dunning -> Day 21 Physical Postal Letter -> Day 28 DCA Handover).
4. **Receeve SaaS Soft Collection Orchestration:** Synchronizing claims with Receeve, triggering multi-channel notifications (white-label email, SMS, postal mail), and streaming debtor actions back via webhooks.
5. **Merchant Dispute Pauses:** Freezing dunning for up to 30 days when merchants report merchandise disputes or returns.
6. **Debtor Concession Management:** Validating self-service installment plans (*Ratenzahlung*) and payment commitments (*promise_to_pay*).
7. **Day 28 Legal Handover (Inkasso):** Packaging invoices, shipping proofs, and assignment certificates for external DCA transfer.
8. **Bad Debt Realization (Write-Off):** Accounting write-offs for uncollectable defaults under Billie's 100% guarantee.

---

## 2. C4 Architecture Diagrams

### 2.1. Service-Level Diagram (C4 Level 2 Container)
This diagram illustrates the `Dunning & Collections Service` as a single deployable microservice within the Billie system, showing its external boundaries, databases, and third-party integrations:

```mermaid
C4Container
    title Container Diagram - Dunning & Collections Subdomain (Service Level)

    Person(merchant, "Merchant Admin", "Pauses dunning via dashboard")
    Person(debtor, "Business Debtor", "Receives reminder emails/letters, uses self-service portal")
    
    Container_Ext(order_service, "Order & Capture Service", "Java / Spring Boot", "Invoice creation & capture events")
    Container_Ext(treasury_service, "Settlement & Treasury Service", "Kotlin / Spring Boot", "Reconciliation & Virtual IBAN")
    Container_Ext(debtor_master, "Debtor Master Data Service", "Kotlin / Spring Boot", "Verified registered office address")
    Container_Ext(gateway_webhooks, "Gateway Webhook Dispatcher", "Kotlin / Spring Boot", "Dispatches webhooks to merchants")
    
    System_Ext(receeve, "Receeve Dunning Platform", "External Soft Collection & Engagement SaaS")
    System_Ext(dca, "Debt Collection Agencies", "External Legal Enforcement (Inkasso)")
    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event backbone")

    Container_Boundary(dunning_subdomain, "Dunning & Collections Bounded Context") {
        Container(dunning_service, "Dunning & Collections Service", "Kotlin / Spring Boot 3", "Orchestrates 12-state InvoiceClaimAggregate lifecycle, fee calculations, Receeve synchronization, and DCA handovers")
        ContainerDb(dunning_db, "Dunning & Claims DB", "PostgreSQL", "Claims, 12-state audit logs, statutory interest, dossiers")
    }

    Rel(kafka, dunning_service, "1. Ingests invoice.created & payment.reconciled", "Kafka TLS")
    Rel(dunning_service, debtor_master, "2. Fetches registered office address for postal mail (Day 21)", "Internal REST")
    
    Rel(dunning_service, receeve, "3. Syncs claims & triggers reminder actions", "HTTPS REST API")
    Rel(receeve, debtor, "4. Dispatches white-label emails & postal letters", "Email / Postal Gateway")
    Rel(debtor, receeve, "5. Submits promise to pay / installment request", "Debtor Web Portal")
    Rel(receeve, dunning_service, "6. Forwards debtor actions via Webhooks", "HTTPS POST /webhooks/receeve")
    
    Rel(merchant, dunning_service, "Manually pauses dunning (POST /internal/.../pause)", "HTTPS / Internal REST")
    Rel(dunning_service, kafka, "Publishes dunning-events (dunning.paused, dca.escalated)", "Kafka TLS")
    Rel(kafka, gateway_webhooks, "Consumes dunning-events to notify merchants", "Kafka TLS")
    Rel(gateway_webhooks, merchant, "Sends merchant webhooks (dunning, dispute, dca)", "HTTPS Webhook")
    
    Rel(dunning_service, dca, "Transmits legal claim package on Day 28", "SFTP / Secure API")
    Rel(dunning_service, dunning_db, "Persists state, fees, logs", "JPA / PostgreSQL")
```

---

### 2.2. Component-Level Diagram (C4 Level 3 Component)
This diagram reveals the internal components and modular architecture inside the `Dunning & Collections Service` (running within the same JVM process):

```mermaid
C4Component
    title Component Diagram - Dunning & Collections Service (Internal Architecture)

    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event bus")
    Container_Ext(debtor_master, "Debtor Master Data Service", "Internal REST", "Company addresses")
    System_Ext(receeve, "Receeve SaaS", "External API", "Soft collection execution")
    System_Ext(dca, "External DCA (Inkasso)", "SFTP / API", "Legal debt enforcement")
    ComponentDb(dunning_db, "Dunning & Claims DB", "PostgreSQL", "Relational persistence")

    Container_Boundary(dunning_service_boundary, "Dunning & Collections Service (Single JVM)") {
        Component(dunning_scheduler, "Dunning Scheduler", "Quartz / Spring Task", "Scans local invoice_claims daily; filters clearing grace periods")
        Component(dunning_orchestrator, "Invoice Claim State Engine", "Spring StateMachine", "Maintains 12-state InvoiceClaimAggregate & coordinates stage transitions")
        Component(fee_calculator, "Dunning Fee & Interest Calculator", "Java / Kotlin", "Calculates statutory fees and § 288 BGB default interest")
        Component(notification_dispatcher, "Notification & Template Dispatcher", "Kotlin / Spring", "Renders localized legal reminder payloads & VIBAN payment instructions")
        Component(receeve_gateway, "Receeve API Adapter", "Spring WebClient / Retry", "Synchronizes delinquent claims and schedules actions in Receeve")
        Component(receeve_webhook_listener, "Receeve Inbound Webhook Listener", "@RestController", "Ingests webhooks from Receeve (promise_to_pay, dca, dispute)")
        Component(concession_mgr, "Debtor Concession Manager", "Kotlin / Spring", "Evaluates and monitors promises to pay and installment schedules")
        Component(dca_dossier_packager, "DCA Dossier Packager", "Apache PDFBox / Java", "Bundles invoice PDFs, delivery proofs, and legal claim assignments")
    }

    Rel(kafka, dunning_orchestrator, "Consumes invoice.created & payment.reconciled")
    Rel(dunning_scheduler, dunning_orchestrator, "Daily evaluation trigger (06:00 UTC)")
    
    Rel(dunning_orchestrator, fee_calculator, "Requests fee & interest calculation")
    Rel(dunning_orchestrator, notification_dispatcher, "Triggers notice dispatch")
    Rel(notification_dispatcher, debtor_master, "Fetches verified address (Day 21)")
    Rel(notification_dispatcher, receeve_gateway, "Passes compiled message payload")
    Rel(receeve_gateway, receeve, "Transmits action (POST /v1/claims/{id}/actions)")
    
    Rel(receeve, receeve_webhook_listener, "Dispatches Webhooks (promise_to_pay, closed)")
    Rel(receeve_webhook_listener, concession_mgr, "Passes debtor commitment")
    Rel(concession_mgr, dunning_orchestrator, "Transitions to CONCESSION_ACTIVE")
    
    Rel(dunning_orchestrator, dca_dossier_packager, "Triggers Day 28 escalation")
    Rel(dca_dossier_packager, dca, "Transmits signed legal package")
    
    Rel(dunning_orchestrator, dunning_db, "Persists InvoiceClaimAggregate & audit history")
    Rel(dunning_orchestrator, kafka, "Publishes dunning-events via Transactional Outbox")
```

---

## 3. Receeve Integration Architecture: Master Orchestrator vs. Soft Collection Provider

A central architectural design decision is the strict division of responsibility between **Billie's Core Engine** and the **Receeve SaaS Platform**:

### 3.1. Is Billie or Receeve the Orchestrator?
**Billie is the Master Orchestrator and System of Record.**
* **Billie owns the financial claim:** The legal debt, customer balance, calculation of statutory interest (BGB § 288), dispute pause locks, and the authoritative 12-state state machine live exclusively in Billie's `dunning_db`.
* Billie decides **when** an invoice is overdue, **when** to advance stages, and **when** to escalate to legal collection.

### 3.2. What is Receeve's Exact Role? (Digital Soft Collection SaaS)
**Receeve is a specialized Digital Soft Collection & Debtor Engagement Provider (SaaS), NOT a collection agency.**
Billie leverages Receeve during the **soft collection phase (Overdue Days 3 to 28)** for three primary capabilities:
1. **Omni-Channel Template & Dispatch Engine:** Receeve handles the delivery of white-label emails, SMS notifications, and connections to postal printing APIs (Pingen / Deutsche Post for physical letters on Day 21).
2. **Interactive Debtor Self-Service Portal:** Instead of static emails, Receeve provides a hosted web portal where the debtor clicks their invoice link, views outstanding line items, selects installment payment plans (*instalment_plan*), or submits payment commitments (*promise_to_pay*).
3. **Bidirectional Event Gateway:** Every debtor interaction in the portal is streamed back to Billie via webhooks in real time (`promise_to_pay`, `instalment_plan`, `dispute`, `closed`).
4. **Day 28 DCA Gateway:** When soft collection is exhausted on Day 28, Receeve triggers the `dca` webhook event, coordinating the transfer of claim data to external debt collection agencies.

---

## 4. Component Breakdown & Business Logic

Each component inside the `Dunning & Collections Service` fulfills a distinct, isolated responsibility:

### 4.1. Dunning Scheduler (`DunningScheduler`)
* **Business Logic & Rules:** Executes daily at 06:00 UTC. Queries the local `invoice_claims` table for records where `status = 'CLEARING_GRACE'` and `due_date <= NOW() - INTERVAL '3 days'` with `outstanding_balance > 0`. Evaluates clearing buffer rules (skips Days 1–2 to allow SEPA clearing). If still unpaid on Day 3, dispatches the claim to the State Engine to initiate formal collection.

### 4.2. Invoice Claim State Engine (`DunningStateEngine`)
* **Business Logic & Rules:** Maintains the master **12-state finite state machine** of the `InvoiceClaimAggregate`. Enforces strict state transitions, validates prerequisite milestones, calculates pause expirations, and handles immediate state transitions to `SETTLED` whenever a `payment.reconciled` event is received.

### 4.3. Dunning Fee & Interest Calculator (`DunningFeeCalculator`)
* **Business Logic & Rules:** Implements statutory German and European commercial debt recovery laws:
  1. **Reminder Fees (*Mahngebühren*):** Adds flat administrative reminder fees starting at Level 1 (e.g. €2.50 for email notices, €5.00 for registered postal mail).
  2. **Default Interest (*Verzugszinsen* under BGB § 288 Abs. 2 & Dynamic Merchant Policies):** Computes interest dynamically based on the central bank base rate plus the merchant's contractual margin (configured per merchant risk tier or customer relationship policy, defaulting to the statutory B2B benchmark of **Bundesbank/ECB Base Rate + 9.00%** per annum if not overridden), computed daily using ACT/365.
  3. **Statutory Late Fee (*Mahnpauschale* under BGB § 288 Abs. 5):** Automatically applies the mandatory statutory lump sum of **€40.00** for B2B debt default upon reaching formal dunning.

### 4.4. Notification & Template Dispatcher (`NotificationDispatcher`)
* **Business Logic & Rules:** Prepares the outbound communication payload for the debtor. Injects localized legal copy (German, English, French), the exact breakdown of principal debt, statutory fees, accrued interest, dedicated Virtual IBAN (VIBAN), and a dynamic self-service payment deep-link. For postal notices (Day 21), queries the Debtor Master Data Service to retrieve the verified registered office address (*ladungsfähige Anschrift*).

### 4.5. Receeve API Adapter (`ReceeveGateway`)
* **Business Logic & Rules:** Resilient HTTP client communicating with the external Receeve SaaS API. Handles claim onboarding (`POST /v1/claims`), scheduling communication actions (Email, SMS, letter generation), pausing active claims, and updating claim balances. Wrapped with Resilience4j circuit breakers and exponential backoff retry policies.

### 4.6. Receeve Inbound Webhook Listener (`ReceeveWebhookListener`)
* **Business Logic & Rules:** Spring `@RestController` endpoint exposing `POST /webhooks/receeve`. Validates incoming webhook HMAC signatures, verifies event timestamps, and deduplicates delivery via a transactional `processed_webhooks` table. Routes event payloads (`promise_to_pay`, `instalment_plan`, `dispute`, `closed`, `dca`) to the appropriate internal managers.

### 4.7. Debtor Concession Manager (`DebtorConcessionManager`)
* **Business Logic & Rules:** Handles debtor self-service concessions submitted through the Receeve debtor portal:
  * **Promise to Pay:** Evaluates committed payment dates. Allows a maximum grace extension of 14 days. If honored, dunning terminates; if breached (date + 2 days without payment), dunning resumes immediately at the next higher escalation level.
  * **Installment Plan (*Ratenzahlung*):** Validates proposed repayment tranches (e.g., maximum 3 monthly installments, minimum tranche €50.00). If accepted, freezes standard dunning and tracks installment due dates.

### 4.8. DCA Dossier Packager (`DcaDossierPackager`)
* **Business Logic & Rules:** Triggered upon Day 28 milestone expiration. Automatically compiles a comprehensive legal evidence package:
  1. Original merchant invoice PDF and purchase order data.
  2. Carrier proof of delivery (*Abliefernachweis* / tracking log).
  3. Immutable audit log of all sent email reminders and postal mail tracking numbers.
  4. Digitally generated and signed claim assignment certificate (*Abtretungserklärung*), transferring collection rights from Billie to the collection agency (e.g. Coeo Inkasso / EOS). Transmits package via secure SFTP / REST API.

---

## 5. Communication Architecture: Debtor vs. Merchant

A critical design requirement of this subdomain is the clean separation of communication paths between the **Debtor (Buyer)** and the **Merchant**:

```mermaid
flowchart LR
    subgraph DunningDomain["Dunning & Collections Subdomain"]
        DS["Dunning & Collections Service"]
    end

    subgraph DebtorChannel["DEBTOR COMMUNICATION CHANNEL (Direct)"]
        REC["Receeve Dunning Platform<br/>(White-label Omni-Channel SaaS)"]
        BUYER["Debtor / Business Buyer"]
        DS -->|1. Triggers Email & Letter Actions| REC
        REC -->|White-Label Email / SMS| BUYER
        REC -->|Postal Mail Service - Pingen| BUYER
        BUYER -->|Self-Service Portal - Installments/Promise| REC
        REC -->|2. Inbound Webhooks| DS
    end

    subgraph MerchantChannel["MERCHANT COMMUNICATION CHANNEL (Events & API)"]
        KAFKA["Kafka: dunning-events"]
        GW["Gateway Webhook Dispatcher"]
        MERCH["Merchant ERP / Dashboard"]
        
        DS -->|3. Publishes Domain Events| KAFKA
        KAFKA --> GW
        GW -->|4. Signed Webhooks - HMAC-SHA256| MERCH
        MERCH -->|5. Pause / Resume API| DS
    end
```

### 5.1. How We Communicate with the Debtor (Buyer)
* **Direct Channel via Receeve SaaS:** Billie does not send raw transactional emails directly from the dunning service. Instead, the `NotificationDispatcher` delegates execution to **Receeve**, which acts as Billie's white-label omni-channel communication layer.
* **Channels used:**
  * **Day 3, 10, 19:** HTML emails in neutral white-label design containing invoice details, Virtual IBAN, and payment portal deep-links.
  * **Day 21:** Automated generation of physical PDF letters routed to digital postal printing providers (e.g. Deutsche Post / Pingen) for registered physical mail.
  * **Self-Service Debtor Portal:** Receeve hosts an interactive web portal where debtors can click their payment link, view open balances, initiate bank transfers, request an installment plan, or report a goods dispute.

### 5.2. How We Communicate with the Merchant
* **Asynchronous Webhooks (Event-Driven):** Merchants need to know if their customers are in dunning or if a customer reported a dispute. When dunning milestones change, the `DunningStateEngine` publishes events to Kafka (`dunning-events`). The **Gateway Webhook Dispatcher** picks up these events and dispatches signed HTTP POST webhooks to the merchant's endpoint:
  * `dunning`: Notifies merchant that the 28-day dunning sequence has begun.
  * `promise_to_pay`: Debtor committed to a payment date.
  * `instalment_plan`: Debtor entered an installment plan.
  * `dispute`: Debtor raised a goods delivery or billing dispute.
  * `dca`: Claim handed over to external collection agency.
* **Synchronous Merchant Controls (Dashboard / API):** Merchants can intervene at any time via `POST /internal/v1/invoices/{id}/dunning/pause` to freeze dunning while investigating returns or defective goods.

---

## 6. Communication Channels & Protocols

### 6.1. Inbound Channels
| Channel Type | Protocol / Technology | Sender Domain | Purpose / Payload |
| :--- | :--- | :--- | :--- |
| **Async Topic** | Kafka Topic: `invoice-events` | Order & Capture Subdomain | Event `invoice.created`: registers new healthy receivable (`InvoiceClaimAggregate`) in status `CURRENT`. |
| **Async Topic** | Kafka Topic: `payment-events` | Settlement & Treasury | Event `payment.reconciled`: reduces open balance; if balance is zero, immediately transitions status to `SETTLED` and closes Receeve case. |
| **Webhook API** | Public HTTPS Endpoint (`POST /webhooks/receeve`) | External: Receeve SaaS | Ingests debtor actions: `promise_to_pay`, `instalment_plan`, `dispute`, `dca`, `closed`. |
| **Sync API** | Internal REST (`POST /internal/v1/invoices/{id}/dunning/pause`) | Merchant Dashboard / CRM | Pauses dunning sequence for up to 30 days due to merchant-buyer dispute. |
| **Sync API** | Internal REST (`POST /internal/v1/invoices/{id}/dunning/resume`) | Merchant Dashboard / CRM | Manually resumes dunning cycle after dispute resolution. |
| **Sync API** | Internal REST (`GET /internal/v1/dunning/claims/{id}`) | Back-Office Operations | Fetches timeline, issued notices, accumulated late fees, and DCA status. |

### 6.2. Outbound Channels
| Channel Type | Protocol / Technology | Receiver Domain | Purpose / Payload | Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **Sync Client** | HTTPS REST API | External: Receeve SaaS | `POST /v1/claims` (claim creation), `POST /v1/claims/{id}/pause`, `POST /v1/claims/{id}/actions`. | Retries with exponential backoff (Resilience4j) |
| **Sync Client** | Internal REST (`GET /internal/v1/debtors/{id}`) | Debtor Master Data | Resolves verified registered office address for postal mail (Day 21). | Redis cached |
| **Secure Transfer** | SFTP / Dedicated REST API | External: Debt Collection Agencies | Transmits signed assignment of claim (*Abtretungserklärung*), invoice copies, and audit trail. | Idempotent file upload + SHA256 checksum |
| **Async Topic** | Kafka Topic: `dunning-events` | Risk Subdomain, Gateway Subdomain | Event `dunning.started`, `dunning.paused`, `dunning.resumed`, `dca.escalated`, `claim.written_off`. | At-least-once (Transactional Outbox) |

---

## 7. Decomposition into Service-Level Use Cases (API Endpoints & Handlers)

### SUC-DN-01: Receivable Ingestion & Delinquency Initialization
* **Trigger:** Kafka event `invoice.created` (from `POST /api/v2/invoices` capture).
* **Service Handler:** `KafkaListener: onInvoiceCreated(InvoiceCreatedEvent event)`
* **Service Responsibility:**
  1. Inserts new `InvoiceClaimAggregate` into `dunning_db` with status `CURRENT`.
  2. Sets `outstanding_balance = gross_amount`, `due_date = capture_date + duration`.
  3. No reminders are scheduled while `now() <= due_date`.

### SUC-DN-02: 28-Day Milestone Escalation Engine
* **Trigger:** Daily automated state machine evaluation run (06:00 UTC).
* **Service Handler:** `DunningStateEngine.advanceDunningStages()`
* **Execution Milestones:**
  * **Day 0 (`DUE`):** Invoice maturity date reached.
  * **Days 1–2 (`CLEARING_GRACE`):** Bank transfer clearing buffer (no actions).
  * **Day 3 Overdue (`REMINDER_1_SENT`):** Registers claim in Receeve (`POST /v1/claims`); triggers neutral email reminder (*Zahlungserinnerung*).
  * **Day 10 Overdue (`DUNNING_1_SENT`):** Triggers 1st formal dunning email notice (*1. Mahnung*). Adds €2.50 fee and €40.00 statutory late fee.
  * **Day 19 Overdue (`DUNNING_2_SENT`):** Triggers 2nd formal dunning email notice (*2. Mahnung*), warning of imminent debt agency escalation.
  * **Day 21 Overdue (`DUNNING_3_POSTAL_SENT`):** Queries Debtor Master Data for registered office address; triggers automated physical postal letter printing and delivery.
  * **Day 28 Overdue (`DCA_HANDOVER`):** Freezes internal dunning, packages legal dossier, and transfers claim to external DCA.

### SUC-DN-03: Merchant Dispute Dunning Pause & Resume
* **Trigger:** Merchant submits pause request via Billie Merchant Dashboard.
* **Service Endpoints:**
  * `POST /internal/v1/invoices/{id}/dunning/pause`
  * `POST /internal/v1/invoices/{id}/dunning/resume`
* **Service Responsibility:**
  1. Acquires lock on `InvoiceClaimAggregate`.
  2. Sets status to `DUNNING_PAUSED` with expiration timestamp (`pause_expires_at`).
  3. Calls Receeve API: `POST /v1/claims/{claimId}/pause`.
  4. Emits Kafka event: `dunning.paused` -> Gateway sends `dunning_paused` webhook to merchant.
  5. If pause expires without resolution, daily scheduler automatically resumes workflow at the exact previous stage.

### SUC-DN-04: Debtor Concession Ingestion (Installments & Promise to Pay)
* **Trigger:** Webhook received from Receeve portal when debtor commits to pay.
* **Service Endpoint:** `POST /webhooks/receeve`
* **Handling Logic:**
  * **Event `promise_to_pay`:** Transitions claim to `CONCESSION_ACTIVE`. Sets grace timer until promised date (max 14 days). If payment not received by date + 2 days, dunning resumes at next escalation level.
  * **Event `instalment_plan`:** Debtor agrees to split balance (e.g., 3 monthly tranches). Creates `DebtorConcession` entity, schedules custom invoice tranches, and suspends standard 28-day dunning while installments are honored.
  * **Event `dispute`:** Flags claim as disputed, notifies merchant support team.

### SUC-DN-05: Day 28 External Debt Collection Handover (Inkasso)
* **Trigger:** Milestone Day 28 reached without full payment or active dispute pause.
* **Service Handler:** `DcaDossierPackager.executeHandover(UUID claimId)`
* **Service Responsibility:**
  1. Computes total accrued default interest (central bank base rate + merchant dynamic contractual margin / BGB § 288 statutory fallback) and dunning fees.
  2. Bundles:
     - Original merchant invoice PDF.
     - Proof of shipment/delivery confirmation (*Abliefernachweis*).
     - Audit log of sent emails and physical letters.
     - Signed digital claim assignment (*Abtretungserklärung*).
  3. Dispatches package to collection partner (e.g., Coeo Inkasso / EOS).
  4. Publishes Kafka event: `dca.escalated` (notifies Risk Subdomain to blacklist debtor).

### SUC-DN-06: Default Realization & Bad Debt Write-Off
* **Trigger:** External DCA reports bankruptcy, unrecoverable debtor, or enforcement exhaustion (Receeve event `archived`).
* **Service Handler:** `DunningStateEngine.writeOff(UUID claimId)`
* **Service Responsibility:**
  1. Closes claim with status `WRITTEN_OFF`.
  2. Emits event `claim.written_off` to Treasury ledger to record bad debt expense against Billie risk reserve fund.
  3. Merchant is completely unaffected (retains 100% of payout).

---

## 8. Domain Model & 12-State Lifecycle Machine

```mermaid
stateDiagram-v2
    [*] --> CURRENT: Invoice Created (Goods Shipped)
    note right of CURRENT: Performing Debt (Terms: 7-120 Days)
    
    CURRENT --> DUE: Maturity Date Reached (Day 0)
    DUE --> CLEARING_GRACE: Days 1-2 (SEPA Settlement Buffer)
    
    CLEARING_GRACE --> REMINDER_1_SENT: Overdue Day 3 (Email Reminder)
    REMINDER_1_SENT --> DUNNING_1_SENT: Overdue Day 10 (1. Mahnung Email + Fee + 40EUR)
    DUNNING_1_SENT --> DUNNING_2_SENT: Overdue Day 19 (2. Mahnung Email)
    DUNNING_2_SENT --> DUNNING_3_POSTAL_SENT: Overdue Day 21 (3. Mahnung Physical Letter)
    DUNNING_3_POSTAL_SENT --> DCA_HANDOVER: Overdue Day 28 (External Inkasso)
    
    REMINDER_1_SENT --> DUNNING_PAUSED: Merchant Pause Request
    DUNNING_1_SENT --> DUNNING_PAUSED: Merchant Pause Request
    DUNNING_2_SENT --> DUNNING_PAUSED: Merchant Pause Request
    DUNNING_PAUSED --> DUNNING_1_SENT: Pause Expired / Resumed
    
    REMINDER_1_SENT --> CONCESSION_ACTIVE: Debtor Promise to Pay / Installment
    DUNNING_1_SENT --> CONCESSION_ACTIVE: Debtor Promise to Pay / Installment
    CONCESSION_ACTIVE --> DUNNING_2_SENT: Concession Broken / Defaulted
    
    CURRENT --> SETTLED: Payment Reconciled on VIBAN
    DUE --> SETTLED: Payment Reconciled on VIBAN
    CLEARING_GRACE --> SETTLED: Payment Reconciled on VIBAN
    REMINDER_1_SENT --> SETTLED: Payment Reconciled on VIBAN
    DUNNING_1_SENT --> SETTLED: Payment Reconciled on VIBAN
    DUNNING_2_SENT --> SETTLED: Payment Reconciled on VIBAN
    DUNNING_3_POSTAL_SENT --> SETTLED: Payment Reconciled on VIBAN
    DCA_HANDOVER --> SETTLED: Recovered by DCA
    
    DCA_HANDOVER --> WRITTEN_OFF: Insolvency / Default Realized
    
    SETTLED --> [*]
    WRITTEN_OFF --> [*]
```

### Complete Class Diagram: `InvoiceClaimAggregate`

```mermaid
classDiagram
    class InvoiceClaimAggregate {
        +UUID claimId
        +UUID invoiceId
        +UUID orderId
        +UUID debtorId
        +UUID merchantId
        +String virtualIban
        +Money originalPrincipalAmount
        +Money outstandingBalance
        +Money accruedFees
        +Money accruedDefaultInterest
        +Instant issuedAt
        +LocalDate dueDate
        +InvoiceClaimStatus status
        +Instant pauseExpiresAt
        +applyPayment(Money amount)
        +advanceToOverdue()
        +pauseDunning(int durationDays, String reason)
        +resumeDunning()
        +applyConcession(ConcessionDetails concession)
        +escalateToDca(UUID dossierId)
        +writeOff(String reason)
    }

    class InvoiceClaimStatus {
        <<enumeration>>
        CURRENT
        DUE
        CLEARING_GRACE
        REMINDER_1_SENT
        DUNNING_1_SENT
        DUNNING_2_SENT
        DUNNING_3_POSTAL_SENT
        DUNNING_PAUSED
        CONCESSION_ACTIVE
        DCA_HANDOVER
        SETTLED
        WRITTEN_OFF
    }

    class DebtorConcession {
        +UUID concessionId
        +ConcessionType type
        +LocalDate promisedPaymentDate
        +List~InstallmentTranche~ installmentTranches
        +ConcessionStatus status
    }

    class CollectionDossier {
        +UUID dossierId
        +String dcaPartnerCode
        +String claimAssignmentRef
        +List~String~ pdfDocumentUris
        +Instant dispatchedAt
    }

    InvoiceClaimAggregate "1" *-- "1" InvoiceClaimStatus
    InvoiceClaimAggregate "1" o-- "0..1" DebtorConcession
    InvoiceClaimAggregate "1" o-- "0..1" CollectionDossier
```

---

## 9. Resilience, Idempotency & Legal Compliance

1. **Strict Exactly-Once Notice Dispatch:**
   * Dunning runs utilize PostgreSQL advisory locks (`pg_advisory_xact_lock(hash(claim_id))`) to guarantee two workers never send duplicate dunning letters or charge duplicate late fees during concurrent batch execution.
2. **Receeve Webhook Idempotency:**
   * All inbound webhook payloads from Receeve are deduplicated via `event_id` in a dedicated `processed_webhooks` table before state transitions are executed.
3. **Legal Auditability (GoBD Compliance):**
   * Every email dispatch, postal mail tracking ID, pause request, and fee computation is logged immutably in `dunning_audit_log` with cryptographic timestamps for German court enforcement.
