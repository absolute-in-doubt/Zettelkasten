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

### 1.1. Enterprise B2B Entity Separation: Merchant vs. Debtor Data
A fundamental architectural principle of the Billie platform is the strict separation between **Merchants** and **Debtors (Buyers)**:
* **Debtors (Counterparties):** Business buyers are unauthenticated third-party companies entering data dynamically during checkout or ERP ingestion. They are resolved, deduplicated, and screened for sanctions by the **Debtor Master Data Subdomain** (`debtor-master-service`). Debtors do not log into the Billie API and have no API credentials.
* **Merchants (Partners):** Merchants are authenticated, contracted B2B partners who undergo thorough off-line/portal KYB contracting and factoring agreement signing. Their data is **never mixed into Debtor Master Data**, but partitioned across bounded contexts:
  * **IAM & Gateway Context (`iam_db` / Keycloak):** OAuth 2.0 Client credentials (`client_id`, `client_secret`), JWT scopes (`orders:write`, `captures:write`), webhook endpoint URLs, and HMAC-SHA256 signing secrets.
  * **Settlement & Treasury Context (`treasury_ledger`):** Merchant payout bank account (IBAN/BIC), payout batching rules, and reserve balances.
  * **Risk Decisioning Context (`MerchantPricingAgreement`):** Contractual factoring take-rate (*Disagio* %), payment duration options (14–120 days), and risk parameters.
  * **Commercial Contracting Context:** Master factoring contracts, debt assignment mandates, and refinancing bank pool allocation (VVRB, Raisin Bank, Varengold Bank).

---

## 2. API Catalog (Billie v2 Direct API & Webhooks)

All Billie v2 endpoints are exposed via `https://paella.billie.io/api/v2` (Production) and `https://paella-sandbox.billie.io/api/v2` (Sandbox).

### 2.1. Authentication & Security Endpoints
| HTTP Verb | Path | Operation / Purpose | Auth Type |
| :--- | :--- | :--- | :--- |
| `POST` | `/oauth/token` | Request OAuth 2.0 Access Token (`grant_type=client_credentials`, `client_id`, `client_secret`) | Basic / Body Auth |
| `GET` | `/oauth/authorization` | Validate bearer token validity, returns authorized `client_id` and scopes | Bearer Token |
| `POST` | `/oauth/token/revoke` | Revoke active access token (*Non-Public / Internal Admin only*, RFC 7009 via Keycloak) | Bearer Token / Admin Auth |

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

### 2.7. Internal Microservice Inter-Domain Endpoints & Subdomain Ownership
The table below specifies internal synchronous endpoints called across Billie microservices, their hosting subdomain, and calling domains:

| HTTP Verb | Path | Hosting Subdomain | Caller Domain(s) | Operation / Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/internal/v1/treasury/vibans/allocate` | **Settlement & Treasury** | Order & Capture | Allocates dedicated Virtual IBAN for debtor order/capture |
| `POST` | `/internal/v1/risk/evaluate` | **Risk Decisioning** | Order & Capture | Evaluates debtor credit risk and reserves credit limit (<800ms) |
| `POST` | `/internal/v1/risk/calculate-pricing` | **Risk Decisioning** | Merchant / Order | Pre-checkout dynamic interest rate & factoring fee estimation |
| `GET` | `/internal/v1/risk/debtors/{id}/risk-profile` | **Risk Decisioning** | Servicing / Back-Office | Fetches debtor credit limit, exposure, and scoring history |
| `POST` | `/internal/v1/risk/reviews/{id}/decision` | **Risk Decisioning** | Operations Portal | Submits human underwriter decision for orders in `waiting` state |
| `POST` | `/internal/v1/debtors/lookup-or-create` | **Debtor Master Data** | Order & Capture | Resolves canonical company identity & screens sanctions (gatekeeper) |
| `GET` | `/internal/v1/debtors/{debtorId}` | **Debtor Master Data** | Risk, Treasury, Dunning | Fetches verified company profile & registered address |
| `POST` | `/internal/v1/invoices/{id}/dunning/pause` | **Dunning & Collections** | Merchant Portal / Ops | Pauses dunning cycle during commercial goods dispute |
| `POST` | `/internal/v1/invoices/{id}/dunning/resume` | **Dunning & Collections** | Merchant Portal / Ops | Resumes dunning sequence after dispute resolution |
| `GET` | `/internal/v1/dunning/claims/{id}` | **Dunning & Collections** | Merchant Portal / Ops | Fetches current dunning stage, sent notices, and DCA dossier |
| `POST` | `/internal/v1/oauth/token/revoke` | **IAM & Gateway (Keycloak)** | Ops / Security Admin | Administrative OAuth token revocation (RFC 7009) |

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
* **Business Goal:** Allow a business buyer to select Billie at merchant checkout, run instant identity verification via Debtor Master Data, evaluate credit risk, allocate a Virtual IBAN, and confirm financing in <1.2 seconds.
* **Mapped Endpoints & Steps:**
  1. [[3_Order_and_Capture_Subdomain#SUC-OC-01 Front-End Checkout Session Creation & Widget Confirmation|POST /api/v2/checkout-sessions]] — Merchant shop initializes widget session with cart amount and merchant ID.
  2. [[3_Order_and_Capture_Subdomain#SUC-OC-01 Front-End Checkout Session Creation & Widget Confirmation|PUT /api/v2/checkout-sessions/{sessionId}/confirm]] — Merchant frontend confirms order once buyer inputs company data and consents.
  3. Internal: Order & Capture Service calls Debtor Master Data Service (`POST /internal/v1/debtors/lookup-or-create`) to verify company and screen sanctions (Gatekeeper).
  4. Internal: Order & Capture Service calls Risk Decisioning Service (`POST /internal/v1/risk/evaluate`) with verified `debtor_id`.
  5. Internal: Order & Capture Service calls Settlement & Treasury Service (`POST /internal/v1/treasury/vibans/allocate`) to allocate dedicated Virtual IBAN.
  6. Response: Order & Capture Service returns `200 OK` (status: `authorized`, order `uuid`, `payment_details.iban`) directly in response to `PUT /confirm`.
  7. Asynchronous Polling / Status Query (Optional): [[3_Order_and_Capture_Subdomain#SUC-OC-01 Front-End Checkout Session Creation & Widget Confirmation|GET /api/v2/checkout-sessions/{sessionId}/authorization]] — Public merchant endpoint used to retrieve latest authorization details or poll when session status is `waiting` (manual compliance review).
  8. Outbound Webhook: Emits Kafka event `order.created` (or `order.declined`), triggering outbound webhook `order_created` OR `authorization_declined` (with decline reason: `debtor_limit_exceeded`, `risk_policy`, etc.).

```mermaid
sequenceDiagram
rect rgb(240, 248, 255)
    autonumber
    actor Buyer as Business Buyer
    participant Merchant as Merchant Shop / Frontend
    participant Gateway as API Gateway (paella.billie.io)
    participant OrderSvc as Order & Capture Service
    participant MasterData as Debtor Master Data Service
    participant RiskSvc as Risk Decisioning Service
    participant Treasury as Settlement & Treasury Service
    participant Webhooks as Webhook Dispatcher

    Merchant->>Gateway: POST /api/v2/checkout-sessions (cart_amount, merchant_id)
    Gateway->>OrderSvc: Forward session creation
    OrderSvc-->>Merchant: 200 OK (sessionId)

    Buyer->>Merchant: Selects Billie Widget, inputs company details (HRB, VAT, Address)
    Merchant->>Gateway: PUT /api/v2/checkout-sessions/{sessionId}/confirm
    Gateway->>OrderSvc: Confirm checkout authorization

    rect rgb(240, 248, 255)
        Note over OrderSvc,MasterData: 1. Identity & Compliance Gatekeeper
        OrderSvc->>MasterData: POST /internal/v1/debtors/lookup-or-create (company_data)
        MasterData-->>OrderSvc: Verified canonical debtor_id + firmographics
    end

    rect rgb(245, 255, 245)
        Note over OrderSvc,RiskSvc: 2. Real-Time Risk & Dynamic Pricing Evaluation
        OrderSvc->>RiskSvc: POST /internal/v1/risk/evaluate (debtor_id, amount, duration)
        RiskSvc-->>OrderSvc: 200 OK (decision: APPROVED, pricing_quote, credit_exposure)
    end

    rect rgb(255, 250, 240)
        Note over OrderSvc,Treasury: 3. Virtual IBAN Allocation & Persistence
        OrderSvc->>Treasury: POST /internal/v1/treasury/vibans/allocate (debtor_id, order_id)
        Treasury-->>OrderSvc: Dedicated Virtual IBAN (payment_details.iban)
        OrderSvc->>OrderSvc: Persist OrderAggregate (state: created)
    end


    OrderSvc-->>Merchant: 200 OK (status: authorized, uuid, payment_details)
    OrderSvc-)Webhooks: Kafka: order.created
    Webhooks->>Merchant: HTTP POST Webhook: order_created
    Merchant-->>Buyer: Order Confirmation & Billie Payment Instructions
end
```

#### UC-02: Direct M2M Order Creation & Master Data Resolution
* **Business Goal:** Enable ERP/invoicing integrations to place pre-approved B2B orders without checkout widget UI.
* **Mapped Endpoints & Steps:**
  1. `GET /api/v2/legal-forms` — Fetches registry legal codes (e.g., DE: `GmbH`, `GmbH & Co. KG`) from Debtor Master Data.
  2. `POST /api/v2/orders` — Submits full order payload with line items, debtor company registration number, and VAT ID.
  3. Master Data Service resolves/creates canonical `DebtorCompanyAggregate`, verifies commercial register and screens sanctions.
  4. Risk Decisioning evaluates solvency, reserves credit limit, and returns dynamic pricing.
  5. Treasury allocates Virtual IBAN. Returns `200 OK` with `uuid` and dedicated Virtual IBAN (`payment_details.iban`).

```mermaid
sequenceDiagram
    autonumber
    actor ERP as Merchant ERP / Invoicing Backend
    participant Gateway as API Gateway (paella.billie.io)
    participant OrderSvc as Order & Capture Service
    participant MasterData as Debtor Master Data Service
    participant RiskSvc as Risk Decisioning Service
    participant Treasury as Settlement & Treasury Service
    participant Webhooks as Webhook Dispatcher

    ERP->>Gateway: GET /api/v2/legal-forms (Authorization: Bearer)
    Gateway->>MasterData: Fetch legal forms dictionary
    MasterData-->>ERP: 200 OK (GmbH, AG, UG, eK)

    ERP->>Gateway: POST /api/v2/orders (amount, duration, debtor, line_items)
    Gateway->>OrderSvc: Forward order creation

    OrderSvc->>MasterData: POST /internal/v1/debtors/lookup-or-create (debtor payload)
    Note over MasterData: Fuzzy Deduplication, Handelsregister, VIES, EU/OFAC Sanctions
    MasterData-->>OrderSvc: Canonical debtor_id (kyb_status: VERIFIED)

    OrderSvc->>RiskSvc: POST /internal/v1/risk/evaluate (debtor_id, amount, duration)
    Note over RiskSvc: ML Inference (<4ms), Credit Limit Reservation in Redis
    RiskSvc-->>OrderSvc: Decision: APPROVED, quote, credit headroom

    OrderSvc->>Treasury: POST /internal/v1/treasury/vibans/allocate
    Treasury-->>OrderSvc: Virtual IBAN (DE24...)

    OrderSvc->>OrderSvc: Persist OrderAggregate (state: created)
    OrderSvc-->>ERP: 200 OK (uuid, state: created, payment_details.iban)

    OrderSvc-)Webhooks: Kafka: order.created
    Webhooks->>ERP: HTTP POST Webhook: order_created
```

#### UC-03: Pre-Shipment Order Amendments & Cancellations
* **Business Goal:** Support customer service order adjustments or order cancellation before shipment.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/orders/{id}` — Lowers authorized amount or updates external PO reference.
  2. `POST /api/v2/orders/{id}/cancel` — Releases reserved debtor credit line and transitions order to `canceled`.
  3. Webhook dispatched: `order_canceled`.

```mermaid
sequenceDiagram
    autonumber
    actor Merchant as Merchant Backend
    participant Gateway as API Gateway
    participant OrderSvc as Order & Capture Service
    participant RiskSvc as Risk Decisioning Service
    participant Webhooks as Webhook Dispatcher

    Merchant->>Gateway: POST /api/v2/orders/{id}/cancel
    Gateway->>OrderSvc: Forward order cancellation

    rect rgb(255, 245, 245)
        Note over OrderSvc: Verify State (Must be 'created' or 'authorized')
        OrderSvc->>OrderSvc: Update state to 'cancelled'
        OrderSvc-)RiskSvc: Kafka Topic: order-events (order.cancelled, debtor_id, amount)
    end

    rect rgb(240, 248, 255)
        Note over RiskSvc: Headroom Restoration
        RiskSvc->>RiskSvc: Atomic Lua: Decrement current_exposure in Redis
        RiskSvc->>RiskSvc: Update debtor_risk_profiles in PostgreSQL
    end

    OrderSvc-->>Merchant: 200 OK (uuid, state: cancelled)
    OrderSvc-)Webhooks: Kafka: order.cancelled
    Webhooks->>Merchant: HTTP POST Webhook: order_canceled
```

#### UC-04: Shipment Capture, Merchant Payout & VIBAN Activation
* **Business Goal:** Merchant fulfills order, Billie immediately disburses funds to merchant and takes over debt servicing.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/invoices` — Submits capture payload (`order_id`, `amount`, `invoice_url`).
  2. `POST /api/v2/invoices/{captureId}/update-details` — Attaches generated invoice PDF.
  3. Asynchronous Saga: Payout Engine triggers bank transfer to merchant (`order_paid_out`), while Servicing Engine schedules payment maturity date (7–120 days).
  4. Webhooks dispatched: `order_shipped`, `invoice_created`, `order_paid_out`.

```mermaid
sequenceDiagram
    autonumber
    actor Merchant as Merchant Backend
    participant Gateway as API Gateway
    participant OrderSvc as Order & Capture Service
    participant Treasury as Settlement & Treasury Service
    participant Bank as Partner Bank (EBICS/SEPA)
    participant Dunning as Dunning & Collections Service
    participant Webhooks as Webhook Dispatcher

    Merchant->>Gateway: POST /api/v2/invoices (order_id, amount, invoice_url)
    Gateway->>OrderSvc: Forward capture request

    OrderSvc->>OrderSvc: Create Capture entity, transition Order to 'shipped'
    OrderSvc-->>Merchant: 200 OK (capture_id, open_amount, due_date)

    par Asynchronous Payout & Invoicing Saga via Kafka
        OrderSvc-)Treasury: Kafka: order.shipped (captured_amount, merchant_id)
        rect rgb(240, 255, 240)
            Note over Treasury,Bank: Immediate Merchant Payout
            Treasury->>Treasury: Calculate net payout (gross - factoring_fee)
            Treasury->>Bank: Submit SEPA Credit Transfer (Pain.001 XML via EBICS)
            Bank-->>Merchant: Funds credited to Merchant Bank Account
            Treasury-)Webhooks: Kafka: order.paid_out
            Webhooks->>Merchant: HTTP POST Webhook: order_paid_out
        end
    and Receivable Custody & Servicing
        OrderSvc-)Dunning: Kafka: invoice.created (claim data, duration, VIBAN)
        rect rgb(255, 250, 240)
            Note over Dunning: Claim Ingestion
            Dunning->>Dunning: Insert InvoiceClaimAggregate (status: CURRENT)
            Dunning->>Dunning: Schedule maturity timer (due_date = capture + duration)
        end
    end

    OrderSvc-)Webhooks: Kafka: order.shipped
    Webhooks->>Merchant: HTTP POST Webhook: order_shipped
```

#### UC-05: Direct Payment Misdirection Reconciliation
* **Business Goal:** Buyer mistakenly pays merchant directly instead of Billie's Virtual IBAN.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/invoices/{captureId}/confirm-payment` — Merchant notifies Billie of funds received (`paid_amount: 2380.00`).
  2. Core Engine reduces invoice open balance and stops dunning triggers without penalty.
  3. Settlement ledger debits merchant settlement account for next payout batch.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Business Buyer
    actor Merchant as Merchant Backend
    participant Gateway as API Gateway
    participant Treasury as Settlement & Treasury Service
    participant Dunning as Dunning & Collections Service
    participant RiskSvc as Risk Decisioning Service

    Buyer->>Merchant: Mistakenly wires €2,380.00 to Merchant bank account
    Merchant->>Gateway: POST /api/v2/invoices/{captureId}/confirm-payment (paid_amount: 2380.00)
    Gateway->>Treasury: Forward misdirected payment confirmation

    rect rgb(240, 248, 255)
        Note over Treasury: Settlement Adjustment
        Treasury->>Treasury: Reduce invoice open_amount to 0.00
        Treasury->>Treasury: Debit merchant settlement reserve account for next payout
        Treasury-)Dunning: Kafka: payment.reconciled (claim_id, paid_amount)
        Treasury-)RiskSvc: Kafka: payment.reconciled (debtor_id, restored_amount)
    end

    rect rgb(255, 250, 240)
        Note over Dunning,RiskSvc: Claim Settlement & Exposure Release
        Dunning->>Dunning: Transition claim status to 'SETTLED'
        RiskSvc->>RiskSvc: Atomic Lua: Release debtor credit limit in Redis
    end

    Treasury-->>Merchant: 204 No Content
```

#### UC-06: Post-Capture Credit Notes & Returns
* **Business Goal:** Buyer returns merchandise after capture, necessitating partial or full debt reduction.
* **Mapped Endpoints & Steps:**
  1. `POST /api/v2/invoices/{captureId}/credit-notes` — Submits partial refund with item details.
  2. `DELETE /api/v2/invoices/{captureId}` — Full refund / cancellation of capture.
  3. Billie treasury debits next merchant payout batch and adjusts invoice `open_amount`.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Business Buyer
    actor Merchant as Merchant Backend
    participant Gateway as API Gateway
    participant OrderSvc as Order & Capture Service
    participant Treasury as Settlement & Treasury Service
    participant Dunning as Dunning & Collections Service
    participant RiskSvc as Risk Decisioning Service

    Buyer->>Merchant: Returns merchandise (partial or full return)
    Merchant->>Gateway: POST /api/v2/invoices/{captureId}/credit-notes (amount, line_items)
    Gateway->>OrderSvc: Issue Credit Note

    OrderSvc->>OrderSvc: Persist CreditNote entity, reduce capture open_amount
    OrderSvc-->>Merchant: 200 OK (credit_note_id, remaining_open_amount)

    par Financial Rebalancing via Kafka
        OrderSvc-)Treasury: Kafka: credit_note.issued (merchant_id, refund_amount)
        Treasury->>Treasury: Ledger: Debit merchant upcoming settlement payout batch
    and Claim Balance Adjustment
        OrderSvc-)Dunning: Kafka: invoice.credit_applied (claim_id, credit_amount)
        Dunning->>Dunning: Reduce outstanding_balance on InvoiceClaimAggregate
    and Credit Headroom Restoration
        OrderSvc-)RiskSvc: Kafka: credit_note.issued (debtor_id, credit_amount)
        RiskSvc->>RiskSvc: Decrement current_exposure in Redis
    end
```

#### UC-07: Automated 28-Day Smart Dunning & Receeve Escalation
* **Business Goal:** Recover overdue receivables through a staged, legally compliant notification pipeline.
* **Mapped Endpoints & Steps:**
  1. System Event: Maturity date + 2-day clearing buffer expires -> Webhook `invoice_late`.
  2. Dunning Engine triggers **Receeve** orchestration:
     - **Day 3 Overdue:** White-label Email Reminder 1 (`Zahlungserinnerung`).
     - **Day 10 Overdue:** Email Reminder 2 / 1st Dunning Letter (`1. Mahnung`) + €40 statutory fee.
     - **Day 19 Overdue:** Email Reminder 3 / 2nd Dunning Letter (`2. Mahnung`).
     - **Day 21 Overdue:** Physical registered postal mail (`3. Mahnung`) sent to registered office from Master Data.
     - **Day 28 Overdue:** Handover to external Debt Collection Agency (`dca`).

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler as Dunning Scheduler (06:00 UTC)
    participant Dunning as Dunning & Collections Service
    participant MasterData as Debtor Master Data Service
    participant Receeve as Receeve SaaS (InDebted Receive)
    actor Debtor as Business Debtor
    participant DCA as External DCA (Inkasso)
    participant RiskSvc as Risk Decisioning Service

    Scheduler->>Dunning: Daily scan: overdue claims (due_date + 3 days)
    
    rect rgb(240, 255, 240)
        Note over Dunning,Receeve: Day 3 Overdue: Soft Collection Onboarding
        Dunning->>Receeve: POST /v1/{clientId}/create_claims (claim details, VIBAN)
        Receeve->>Debtor: White-label Email Reminder 1 (Zahlungserinnerung)
    end

    rect rgb(255, 250, 240)
        Note over Dunning,Receeve: Day 10 Overdue: 1. Mahnung + Statutory Fees
        Dunning->>Dunning: Apply BGB § 288 (5) €40 fee + €2.50 reminder fee + default interest
        Dunning->>Receeve: POST /v1/{clientId}/claims/{id}/actions (trigger 1. Mahnung)
        Receeve->>Debtor: Formal Dunning Email 1 (1. Mahnung)
    end

    rect rgb(255, 245, 245)
        Note over Dunning,MasterData: Day 21 Overdue: Physical Postal Letter
        Dunning->>MasterData: GET /internal/v1/debtors/{debtorId}
        MasterData-->>Dunning: Verified Registered Office Address (ladungsfähige Anschrift)
        Dunning->>Receeve: Trigger postal mail dispatch via Deutsche Post/Pingen
        Receeve->>Debtor: Physical Registered Postal Letter (3. Mahnung)
    end

    rect rgb(255, 230, 230)
        Note over Dunning,DCA: Day 28 Overdue: Legal Debt Collection Handover
        Dunning->>DCA: Transmit legal dossier (invoice PDF, proof of delivery, signed assignment)
        Dunning-)RiskSvc: Kafka: dca.escalated (debtor_id)
        RiskSvc->>RiskSvc: Blacklist debtor & freeze credit line in Redis/PostgreSQL
    end
```

#### UC-08: Dispute Freeze & Concession Restructuring
* **Business Goal:** Prevent dunning harassment when buyer raises a legitimate return/delivery dispute.
* **Mapped Endpoints & Steps:**
  1. Merchant invokes `POST /internal/v1/invoices/{id}/dunning/pause` (or debtor files dispute in portal).
  2. Receeve registers event `dunning_paused` and suspends all outbound communications.
  3. On dispute agreement: `POST /internal/v1/invoices/{id}/dunning/resume` OR debtor agrees to `instalment_plan`.

```mermaid
sequenceDiagram
    autonumber
    actor Merchant as Merchant Backend / Portal
    actor Debtor as Business Debtor
    participant Dunning as Dunning & Collections Service
    participant Receeve as Receeve SaaS
    participant Webhooks as Webhook Dispatcher

    alt Dispute Initiated by Merchant
        Merchant->>Dunning: POST /internal/v1/invoices/{id}/dunning/pause (duration: 14 days)
        Dunning->>Dunning: Set status: DUNNING_PAUSED, set pause_expires_at
        Dunning->>Receeve: POST /v1/{clientId}/pause_journeys (claimReference)
    else Dispute Initiated by Debtor in Portal
        Debtor->>Receeve: Clicks "Report Issue with Goods" in Portal
        Receeve->>Dunning: Inbound Webhook: dispute
        Dunning->>Dunning: Set status: DUNNING_PAUSED
    end

    Dunning-)Webhooks: Kafka: dunning.paused
    Webhooks->>Merchant: HTTP POST Webhook: dunning_paused

    alt Dispute Resolved: Merchant Resumes
        Merchant->>Dunning: POST /internal/v1/invoices/{id}/dunning/resume
        Dunning->>Receeve: POST /v1/{clientId}/resume_journeys
        Dunning->>Dunning: Resume state machine at previous stage
    else Debtor Agrees to Installment Plan in Portal
        Debtor->>Receeve: Agrees to 3-tranche repayment plan
        Receeve->>Dunning: Inbound Webhook: instalment_plan
        Dunning->>Dunning: Set status: CONCESSION_ACTIVE, track installment due dates
    end
```

#### UC-09: Recovery or Default Realization (Write-Off)
* **Business Goal:** Finalize unrecoverable cases under Billie's 100% default protection guarantee.
* **Mapped Endpoints & Steps:**
  1. External DCA reports uncollectable debtor status -> Receeve dispatches `archived`.
  2. Billie ledger writes off receivable to bad-debt reserve (`WRITTEN_OFF`).
  3. Merchant retains 100% of payout (no recourse).

```mermaid
sequenceDiagram
    autonumber
    participant DCA as External DCA (Inkasso)
    participant Receeve as Receeve SaaS
    participant Dunning as Dunning & Collections Service
    participant Treasury as Settlement & Treasury (Double-Entry Ledger)
    actor Merchant as Merchant Backend

    DCA->>Receeve: Reports debtor uncollectable (court bankruptcy verified)
    Receeve->>Dunning: Inbound Webhook: archived
    
    rect rgb(240, 248, 255)
        Note over Dunning,Treasury: Bad Debt Realization
        Dunning->>Dunning: Transition claim status to 'WRITTEN_OFF'
        Dunning-)Treasury: Kafka: claim.written_off (claim_id, principal_loss)
        Treasury->>Treasury: Double-Entry Ledger: Debit Bad-Debt Reserve, Credit Receivable
    end

    Note over Merchant: Billie 100% Default Protection Guarantee
    Note over Merchant: Merchant retains 100% of upfront payout. Zero recourse against merchant!
```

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
  - Controls order status transitions across official Billie states (`waiting`, `authorized`, `created`, `partially_shipped`, `shipped`, `complete`, `declined`, `cancelled`).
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
  - Standardized OAuth 2.0 Identity & Access Management implemented via **Keycloak** (deployed on Kubernetes with PostgreSQL storage), providing out-of-the-box Client Credentials grant, token introspection, and RFC 7009 token revocation.
  - Public exposure of `/oauth/token` while keeping `/oauth/token/revoke` restricted to internal administrative / security operations.
  - Outbound Webhook dispatching with exponential backoff and HMAC signature verification.
  - Edge rate limiting and schema validation via API Gateway.
* **Entities & Aggregates:** `MerchantCredential`, `WebhookSubscription`, `DeliveryAttempt`.

---

## 5. Architectural Quality Attributes & Non-Functional Requirements (NFRs)

| NFR Metric | Requirement Target | Architectural Solution |
| :--- | :--- | :--- |
| **Scoring Latency** | p95 < 800 ms, p99 < 1.2 s | Synchronous REST API (`POST /internal/v1/risk/evaluate`) with strict client timeouts (Connect: 100 ms, Read: 800 ms, Hard: 1200 ms with fallback to `waiting` state); in-memory feature vectors, parallel bureau lookups (400 ms timeout), Redis caching. gRPC reserved for future service-to-service optimization. |
| **Event Reliability** | Zero event loss (RPO = 0) | Kafka Transactional Outbox pattern with Debezium CDC and idempotent consumers. |
| **Dunning Consistency** | Exactly-once notice dispatch | Distributed locks on `InvoiceClaimAggregate` via PostgreSQL advisory locks. |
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
