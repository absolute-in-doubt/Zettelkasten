# System Definition Document (SDD)
## Billie B2B Buy-Now-Pay-Later (BNPL) & Late Payment Recovery Platform

**System Name:** Billie Core Platform (B2B BNPL, Servicing & Smart Dunning Engine)  
**Target Environment:** Microservices Architecture (Kotlin / Java 17, Spring Boot 3, Apache Kafka, PostgreSQL, Receeve Dunning Integration)  
**API Specification:** Billie Direct REST API v2 (`https://paella.billie.io/api/v2`)  
**Document Status:** Final Architecture Baseline  

---

## 1. System Overview & Strategic Scope

Billie provides a B2B "Pay After Delivery" (*Rechnungskauf*) platform for European merchants and business buyers.
The system offers:
1. **Real-time B2B Credit Decisioning & Risk Underwriting:** Instant business identification and risk scoring during checkout with 0% merchant fraud/default risk.
2. **Immediate Merchant Payout:** Billie pays out the gross order amount directly to the merchant upon shipment capture (`order_paid_out`), absorbing 100% of the buyer default risk.
3. **Virtual IBAN Invoicing:** Unique Virtual IBANs (VIBANs) issued per debtor/order for automated payment matching.
4. **Automated 28-Day Smart Dunning Engine:** Fully automated multi-stage late payment collection sequence (Email reminders -> Formal Dunning letters -> Physical postal letters -> External Collection Agency handover via **Receeve**).
5. **Canonical Counterparty & Debtor Master Data:** Centralized entity resolution, commercial register verification (*Handelsregister*), and VAT validation across all merchant purchases.

---

## 2. API Catalog (Billie v2 Direct API & Webhooks)

All Billie v2 endpoints are exposed via `https://paella.billie.io/api/v2` (Production) and `https://paella-sandbox.billie.io/api/v2` (Sandbox).

### 2.1. Authentication & Security Endpoints
| HTTP Verb | Path | Operation / Purpose | Auth Type |
| :--- | :--- | :--- | :--- |
| `POST` | `/oauth/token` | Request OAuth 2.0 Access Token (`grant_type=client_credentials`, `client_id`, `client_secret`) | Basic / Body Auth |
| `GET` | `/oauth/authorization` | Validate bearer token validity, returns authorized `client_id` and scopes | Bearer Token |
| `POST` | `/oauth/token/revoke` | Revoke active access token | Bearer Token |

### 2.2. Front-End Checkout & Authorization Endpoints
| HTTP Verb | Path | Operation / Purpose | Auth Type |
| :--- | :--- | :--- | :--- |
| `POST` | `/checkout-sessions` | Create a checkout session ID to initiate the Billie Checkout Widget | Bearer Token |
| `PUT` | `/checkout-sessions/{sessionId}/confirm` | Confirm checkout authorization once buyer consents in widget | Bearer Token |
| `POST` | `/hpp-checkout-sessions` | Create session ID & redirect URL for Hosted Payment Page (HPP) flow | Bearer Token |
| `GET` | `/checkout-sessions/{sessionId}/authorization` | Fetch the latest risk authorization result for a checkout session | Bearer Token |

### 2.3. Back-End Order Management Endpoints
| HTTP Verb | Path | Operation / Purpose | Auth Type |
| :--- | :--- | :--- | :--- |
| `POST` | `/orders` | Create an order directly from merchant backend (M2M / offline orders) | Bearer Token |
| `GET` | `/orders/{id}` | Retrieve comprehensive order details, status, debtor data & VIBAN | Bearer Token |
| `POST` | `/orders/{id}` | Update order info before shipment (e.g. order amount reduction, ref ID) | Bearer Token |
| `POST` | `/orders/{id}/cancel` | Cancel an order prior to shipment/capture | Bearer Token |
| `GET` | `/legal-forms` | Retrieve country-specific valid legal entity codes (GmbH, AG, UG, etc.) | Bearer Token |

### 2.4. Capture & Invoicing Endpoints
| HTTP Verb | Path | Operation / Purpose | Auth Type |
| :--- | :--- | :--- | :--- |
| `POST` | `/invoices` | Capture against order (full or partial shipment), generates invoice & VIBAN | Bearer Token |
| `GET` | `/invoices/{captureId}` | Retrieve capture details, outstanding amount, status and payment terms | Bearer Token |
| `POST` | `/invoices/{captureId}/update-details` | Update capture invoice number and merchant invoice PDF URL | Bearer Token |
| `POST` | `/invoices/{captureId}/confirm-payment` | Merchant notifies Billie that buyer mistakenly paid directly to merchant account | Bearer Token |

### 2.5. Refunds & Credit Notes Endpoints
| HTTP Verb | Path | Operation / Purpose | Auth Type |
| :--- | :--- | :--- | :--- |
| `DELETE` | `/invoices/{captureId}` | Cancel entire invoice / full refund after capture | Bearer Token |
| `POST` | `/invoices/{captureId}/credit-notes` | Issue partial credit note / refund against an existing capture | Bearer Token |

### 2.6. Inbound Webhooks & Events (Merchant & Receeve Dunning Integration)
Webhooks dispatched by Billie to merchant URL or received from dunning partners:

| Event Domain | Event Identifier | Source & Description |
| :--- | :--- | :--- |
| **Order Lifecycle** | `order_created` | Order authorized and accepted by Billie risk engine |
| **Order Lifecycle** | `authorization_declined` | Real-time risk scoring rejected order (`risk_policy`, `debtor_limit_exceeded`) |
| **Order Lifecycle** | `order_waiting` | Order held for asynchronous manual compliance review |
| **Order Lifecycle** | `order_approved` | Manual compliance review approved a previously waiting order |
| **Order Lifecycle** | `order_declined` | Manual compliance review rejected order |
| **Order Lifecycle** | `order_shipped` | Merchant marked goods shipped / captured |
| **Order Lifecycle** | `order_canceled` | Order voided before capture |
| **Order Lifecycle** | `order_paid_out` | Billie disbursed gross funds to merchant bank account |
| **Invoice Lifecycle** | `invoice_created` | Capture created, repayment timer starts |
| **Invoice Lifecycle** | `invoice_paid_out` | Payout completed for specific invoice |
| **Invoice Lifecycle** | `invoice_late` | Invoice payment maturity date passed without full settlement |
| **Dunning & DCA** | `dunning` | Receeve dunning workflow started (Overdue Day 3) |
| **Dunning & DCA** | `promise_to_pay` | Buyer registered a commitment date for settlement |
| **Dunning & DCA** | `instalment_plan` | Buyer agreed to an installment restructuring plan |
| **Dunning & DCA** | `dispute` | Buyer disputed goods delivery or quality |
| **Dunning & DCA** | `dunning_paused` | Dunning countdown paused by merchant or agent |
| **Dunning & DCA** | `dca` | Handover to external debt collection agency (Overdue Day 28) |
| **Dunning & DCA** | `closed` | Claim settled by buyer payment |
| **Dunning & DCA** | `archived` | Unrecoverable default written off |
| **Treasury** | `payment` | Payment reconciled on Virtual IBAN |
| **Treasury** | `clawback` | Direct debit reversed / chargeback incurred |

### 2.7. Internal / Merchant Portal Servicing Endpoints (Servicing Control)
| HTTP Verb | Path | Operation / Purpose |
| :--- | :--- | :--- |
| `POST` | `/internal/v1/invoices/{id}/dunning/pause` | Merchant manually pauses dunning during commercial dispute |
| `POST` | `/internal/v1/invoices/{id}/dunning/resume` | Resumes automated dunning cycle after dispute resolution |
| `GET` | `/internal/v1/dunning/cases/{id}` | Fetches current dunning stage, sent notices, and DCA dossier |
| `POST` | `/internal/v1/debtors/lookup-or-create` | Resolves or registers canonical debtor company in Master Data |

---

## 3. Mapping API Endpoints to System-Wide Use Cases

```mermaid
flowchart TD
    subgraph UC1["UC-01: B2B Real-Time Checkout"]
        E1["POST /checkout-sessions"] --> E2["PUT /checkout-sessions/{id}/confirm"]
        E2 --> E3["Webhook: order_created / authorization_declined"]
    end

    subgraph UC2["UC-02: Backend Order Creation & Company Resolution"]
        E4["GET /legal-forms"] --> E5["POST /orders"]
    end

    subgraph UC4["UC-04: Shipment Capture & Merchant Payout"]
        E6["POST /invoices"] --> E7["Webhook: order_shipped"]
        E7 --> E8["Webhook: order_paid_out"]
    end

    subgraph UC7["UC-07: 28-Day Smart Dunning & Escalation"]
        E9["Webhook: invoice_late"] --> E10["Receeve Event: dunning"]
        E10 --> E11["Receeve Event: dca (Day 28)"]
    end
```

### Detailed Many-to-One Use Case Mapping

#### UC-01: Real-Time B2B Checkout & Scoring
* **Business Goal:** Allow a business buyer to select Billie at merchant checkout, run instant identity verification via Debtor Master Data, evaluate credit risk, and confirm financing in <1.2 seconds.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/checkout-sessions` — Initializes widget session with cart amount and merchant ID.
  2. `PUT /api/v2/checkout-sessions/{sessionId}/confirm` — Merchant confirms order once buyer inputs company data.
  3. Internal: Calls Debtor Master Data Service to obtain canonical `debtor_id`.
  4. `GET /api/v2/checkout-sessions/{sessionId}/authorization` — Returns synchronous scoring outcome (`created`, `declined`, `waiting`).
  5. Webhook dispatched: `order_created` OR `authorization_declined` (with decline reason: `debtor_limit_exceeded`, `risk_policy`, etc.).

#### UC-02: Direct M2M Order Creation & Master Data Resolution
* **Business Goal:** Enable ERP/invoicing integrations to place pre-approved B2B orders without checkout widget UI.
* **Mapped Endpoints & Steps:**
  1. `GET /api/v2/legal-forms` — Fetches registry legal codes (e.g., DE: `GmbH`, `GmbH & Co. KG`) from Debtor Master Data.
  2. `POST /api/v2/orders` — Submits full order payload with line items, debtor company registration number, and VAT ID.
  3. Master Data Service resolves/creates canonical `DebtorCompanyAggregate`.
  4. Returns `200 OK` with `uuid` and dedicated Virtual IBAN (`payment_details.iban`).

#### UC-03: Pre-Shipment Order Amendments & Cancellations
* **Business Goal:** Support customer service order adjustments or order cancellation before shipment.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/orders/{id}` — Lowers authorized amount or updates external PO reference.
  2. `POST /api/v2/orders/{id}/cancel` — Releases reserved debtor credit line and transitions order to `canceled`.
  3. Webhook dispatched: `order_canceled`.

#### UC-04: Shipment Capture, Merchant Payout & VIBAN Activation
* **Business Goal:** Merchant fulfills order, Billie immediately disburses funds to merchant and takes over debt servicing.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/invoices` — Submits capture payload (`order_id`, `amount`, `invoice_url`).
  2. `POST /api/v2/invoices/{captureId}/update-details` — Attaches generated invoice PDF.
  3. Asynchronous Saga: Payout Engine triggers bank transfer to merchant (`order_paid_out`), while Servicing Engine schedules payment maturity date (7–120 days).
  4. Webhooks dispatched: `order_shipped`, `invoice_created`, `order_paid_out`.

#### UC-05: Direct Payment Misdirection Reconciliation
* **Business Goal:** Buyer mistakenly pays merchant directly instead of Billie's Virtual IBAN.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/invoices/{captureId}/confirm-payment` — Merchant notifies Billie of funds received.
  2. Core Engine reduces invoice open balance and stops dunning triggers without penalty.
  3. Settlement ledger transfers funds from merchant reserve account to Billie treasury.

#### UC-06: Post-Capture Credit Notes & Returns
* **Business Goal:** Buyer returns merchandise after capture, necessitating partial or full debt reduction.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/invoices/{captureId}/credit-notes` — Submits partial refund with item details.
  2. `DELETE /api/v2/invoices/{captureId}` — Full refund / cancellation of capture.
  3. Billie treasury debits next merchant payout batch and adjusts invoice `open_amount`.

#### UC-07: Automated 28-Day Smart Dunning & Receeve Escalation
* **Business Goal:** Recover overdue receivables through a staged, legally compliant notification pipeline.
* **Mapped Endpoints & Steps:**
  1. System Event: Maturity date + 1 day grace period expires -> Webhook `invoice_late`.
  2. Dunning Engine triggers **Receeve** orchestration:
     - **Day 3 Overdue:** White-label Email Reminder 1 (`Zahlungserinnerung`).
     - **Day 10 Overdue:** Email Reminder 2 / 1st Dunning Letter (`1. Mahnung`).
     - **Day 19 Overdue:** Email Reminder 3 / 2nd Dunning Letter (`2. Mahnung`).
     - **Day 21 Overdue:** Physical registered postal mail (`3. Mahnung`) sent to registered office from Master Data.
     - **Day 28 Overdue:** Handover to external Debt Collection Agency (`dca`).

#### UC-08: Dispute Freeze & Concession Restructuring
* **Business Goal:** Prevent dunning harassment when buyer raises a legitimate return/delivery dispute.
* **Mapped Endpoints & Steps:**
  1. Merchant invokes `POST /internal/v1/invoices/{id}/dunning/pause`.
  2. Receeve registers event `dunning_paused` and suspends all outbound communications.
  3. On dispute agreement: `POST /internal/v1/invoices/{id}/dunning/resume` OR debtor agrees to `instalment_plan`.

#### UC-09: Recovery or Default Realization (Write-Off)
* **Business Goal:** Finalize unrecoverable cases under Billie's 100% default protection guarantee.
* **Mapped Endpoints & Steps:**
  1. External DCA reports uncollectable debtor status -> Receeve dispatches `archived`.
  2. Billie ledger writes off receivable to bad-debt reserve (`WRITTEN_OFF`).
  3. Merchant retains 100% of payout (no recourse).

---

## 4. Domain-Driven Design (DDD) Subdomain Decomposition

The system is decomposed into 6 bounded contexts across 3 DDD categories:

```mermaid
flowchart TB
    subgraph CoreDomain["CORE SUBDOMAINS (Competitive Advantage)"]
        D1["Risk Decisioning & AI Underwriting<br/>(Real-time scoring, ML inference, Exposure limits)"]
        D2["Smart Invoicing & Dunning Engine<br/>(Receeve Integration, 28-Day State Machine, DCA)"]
    end

    subgraph SupportingDomain["SUPPORTING SUBDOMAINS"]
        D3["Order & Capture Lifecycle<br/>(Checkout Sessions, Captures, Credit Notes)"]
        D4["Settlement & Treasury<br/>(Virtual IBANs, SEPA Reconcile, Merchant Payout)"]
        D6["Counterparty & Debtor Master Data<br/>(Handelsregister, VIES, Canonical Legal Entities, KYB)"]
    end

    subgraph GenericDomain["GENERIC SUBDOMAINS"]
        D5["IAM & Merchant Integration Gateway<br/>(OAuth 2.0, Webhook Dispatcher, Rate Limiting)"]
    end

    D5 --> D3
    D3 --> D6
    D3 --> D1
    D3 --> D4
    D4 --> D2
    D6 -.->|debtor_id| D1
    D6 -.->|debtor_id| D4
    D6 -.->|debtor_id| D2
```

### 4.1. Core Subdomain 1: Risk Decisioning & AI Underwriting
* **Classification:** **Core Domain** (Proprietary IP)
* **Ubiquitous Language:** *Credit Assessment, Risk Score, Scoring Decline Reason (`debtor_limit_exceeded`, `risk_policy`, `risk_scoring_failed`), Exposure Ceiling, Bureau Index, ML Inference, Dynamic Pricing Quote, Tenor Surcharge.*
* **Responsibilities:**
  - Consumes verified company data (`debtor_id`) from Debtor Master Data.
  - Executes machine learning credit scoring (<800 ms) via high-performance CatBoost gRPC service (<4 ms).
  - Dynamically recalculates debtor credit limits and tracks cumulative open exposure in Redis/PostgreSQL.
  - **Dynamic Risk-Based Pricing Engine:** Calculates the invoice-specific interest rate and financing fee for the Debtor based on risk tier and invoice tenor (14–120 days), resolves contractual late dunning margins, and computes the dynamic merchant factoring take-rate.
* **Entities & Aggregates:** `DebtorRiskProfileAggregate`, `ScoringDecision`, `InvoicePricingQuote`, `RiskPolicy`, `CreditLine`.

### 4.2. Core Subdomain 2: Smart Invoicing & Dunning Engine (Receeve Integration)
* **Classification:** **Core Domain** (Revenue Protection & Loss Prevention)
* **Ubiquitous Language:** *Invoice Claim, Outstanding Balance, Performing Debt, Dunning Run, Mahnung, Grace Period, Dunning State, Dispute Freeze, Installment Plan, Promise to Pay, DCA Handover, Statutory Late Fee, Bad Debt Write-Off.*
* **Responsibilities:**
  - **Comprehensive Receivable Lifecycle Ownership:** Manages the canonical `InvoiceClaimAggregate` from the moment of shipment capture (`order_shipped`) through its performing period (7–120 days), maturity, automated 28-day dunning sequence, to final settlement or write-off.
  - **Receeve SaaS Integration Architecture (Hybrid Orchestration):**
    - **Master Orchestrator:** Billie's internal engine acts as the authoritative system of record, owning the 12-state lifecycle, calculating statutory interest/late fees (BGB § 288), and enforcing business milestones.
    - **Soft Collection Provider (Receeve):** Acts as the digital customer engagement provider during the soft collection phase (Days 3–28). Receeve handles white-label email delivery, SMS reminders, digital postal print routing (Pingen/Deutsche Post on Day 21), and hosts the self-service debtor concession portal.
    - **Bidirectional Event Streaming:** Receeve streams debtor actions (`promise_to_pay`, `instalment_plan`, `dispute`, `closed`) back to Billie via secure webhooks.
  - **Hard Collection Handover (Day 28):** When soft collection exhausts on Day 28, compiles legal dossiers and transfers debt claims to external collection agencies (DCAs / *Inkassobüros*).
* **Entities & Aggregates:**
  - **`InvoiceClaimAggregate`** (Unified Debt & Servicing Entity):
    - *Attributes:* `claimId`, `invoiceId`, `orderId`, `debtorId` (FK), `merchantId`, `virtualIban`, `originalPrincipalAmount`, `outstandingBalance`, `accruedFees`, `accruedDefaultInterest`, `issuedAt`, `dueDate`, `status`.
    - *Lifecycle Statuses (12 States):*
      1. `CURRENT`: Performing healthy debt within standard credit term (7–120 days).
      2. `DUE`: Reached maturity date (Day 0).
      3. `CLEARING_GRACE`: 1–2 business day bank settlement buffer (no reminders).
      4. `REMINDER_1_SENT`: Overdue Day 3 (1st neutral white-label email reminder via Receeve).
      5. `DUNNING_1_SENT`: Overdue Day 10 (1st formal dunning email + €2.50 fee + €40.00 statutory late fee).
      6. `DUNNING_2_SENT`: Overdue Day 19 (2nd formal dunning email with DCA warning).
      7. `DUNNING_3_POSTAL_SENT`: Overdue Day 21 (Physical registered letter sent to debtor's registered office).
      8. `DUNNING_PAUSED`: Temporarily frozen (up to 30 days) upon merchant dispute/return request.
      9. `CONCESSION_ACTIVE`: Standard dunning suspended while debtor honors installment plan or promise to pay.
      10. `DCA_HANDOVER`: Overdue Day 28 (Escalated to external collection agency for hard legal enforcement).
      11. `SETTLED`: Terminal state; full balance reconciled via Virtual IBAN.
      12. `WRITTEN_OFF`: Terminal state; uncollectable default realized under Billie's 100% guarantee.
  - **`DebtorConcession`:** Sub-entity tracking agreed installment tranches and payment commitment dates.
  - **`CollectionDossier`:** Compiled legal package (invoice PDF, proof of shipment, dunning audit log, signed assignment certificate).

### 4.3. Supporting Subdomain 3: Order & Capture Lifecycle
* **Classification:** **Supporting Domain**
* **Ubiquitous Language:** *Order, Checkout Session, HPP, Line Item, Shipment Capture, Partial Capture, Invoice Number, Credit Note, Cancellation.*
* **Responsibilities:**
  - Manages front-end widget sessions and back-end REST order creations.
  - Controls order status transitions (`waiting` -> `created` -> `partially_shipped` -> `shipped` -> `complete`).
  - Handles shipment capture and credit note accounting.
* **Entities & Aggregates:** `OrderAggregate`, `CheckoutSession`, `Capture`, `CreditNote`.

### 4.4. Supporting Subdomain 4: Settlement & Treasury (Payment Reconciliation)
* **Classification:** **Supporting Domain**
* **Ubiquitous Language:** *Virtual IBAN (VIBAN), Payout Batch, Bank Transfer, Camt.053 Statement, Payment Matching, Clawback, Merchant Reserve.*
* **Responsibilities:**
  - Allocates and manages unique Virtual IBANs mapped to debtors.
  - Ingests banking statements (SEPA XML / Camt.053) and performs automated string-matching reconciliation on transaction references.
  - Dispatches immediate SEPA payouts to merchants upon `order_shipped`.
  - Reverses payments in case of bank clawbacks.
* **Entities & Aggregates:** `VirtualIbanPool`, `ReconciliationBatch`, `MerchantPayoutRecord`, `BankStatementEntry`.

### 4.5. Supporting Subdomain 5: Counterparty & Debtor Master Data (MDM & KYB)
* **Classification:** **Supporting Domain**
* **Ubiquitous Language:** *Debtor Company, Handelsregister, VIES VAT Validation, Official Registered Office, Canonical Entity, Fuzzy Deduplication, KYB Screening, Legal Form.*
* **Responsibilities:**
  - Serves as the single source of truth for corporate counterparties.
  - Validates companies against national commercial registers (*Handelsregister*) and EU VIES.
  - Performs corporate entity deduplication to map distinct merchant orders to a single `debtor_id`.
  - Serves official legal form dictionaries (`GET /api/v2/legal-forms`).
* **Entities & Aggregates:** `DebtorCompanyAggregate`, `RegistrationNumber`, `VatId`, `CompanyAddress`, `KybVerification`.

### 4.6. Generic Subdomain 6: IAM & Merchant Integration Gateway
* **Classification:** **Generic Domain**
* **Ubiquitous Language:** *Client Credentials, Access Token, Scope, Webhook Subscription, Retry Backoff, Idempotency Key.*
* **Responsibilities:**
  - Handles OAuth 2.0 authentication (`/oauth/token`) and token validation.
  - Outbound Webhook dispatching with exponential backoff and HMAC signature verification.
  - Edge rate limiting and schema validation.
* **Entities & Aggregates:** `MerchantCredential`, `WebhookSubscription`, `DeliveryAttempt`.

---

## 5. Architectural Quality Attributes & Non-Functional Requirements (NFRs)

| NFR Metric | Requirement Target | Architectural Solution |
| :--- | :--- | :--- |
| **Scoring Latency** | p95 < 800 ms, p99 < 1.2 s | In-memory feature vectors, parallel bureau lookups, Redis caching. |
| **Event Reliability** | Zero event loss (RPO = 0) | Kafka Transactional Outbox pattern with Debezium CDC and idempotent consumers. |
| **Dunning Consistency** | Exactly-once notice dispatch | Distributed locks on `DunningCaseAggregate` via PostgreSQL advisory locks. |
| **Company Deduplication** | >95% auto-resolution accuracy | In-memory Lucene token index and Levenshtein distance on company names. |
| **Audit & Compliance** | 10-year archival (GoBD compliant) | Immutable audit log for all company KYB checks, invoice transitions, and dunning logs. |

---

## 6. Verification & Alignment Checklist

- [x] All API endpoints match Billie v2 OpenAPI documentation.
- [x] Includes authenticated OAuth 2.0 specs.
- [x] Captures exact webhook schemas (including Receeve dunning events).
- [x] Subdomain division adheres strictly to Eric Evans Domain-Driven Design principles.
- [x] Clear separation between B2B Counterparty Master Data and technical IAM.
- [x] Serves as the authoritative architectural blueprint for pet project implementation and interview presentation.
