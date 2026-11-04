# Service Definition Document (SDD)
## Dunning & Collections Service (`dunning-service`)

**Service Name:** `dunning-service` (Smart Invoicing & Late Payment Recovery Engine)  
**Parent Subdomain:** Smart Invoicing & Dunning Engine Subdomain (Core Domain)  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Dunning_Service_SDD.md`  
**Reference Subdomain Document:** [`2_Dunning_and_Collections_Subdomain.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Domain_decompositions/2_Dunning_and_Collections_Subdomain.md)  
**Technology Stack:** Kotlin 1.9 / Java 17, Spring Boot 3.3, Spring Data JPA, PostgreSQL 16, Apache Kafka, Receeve OpenAPI v1.53, ShedLock, Resilience4j  

---

## 1. Service Scope & Strategic Boundary

The `dunning-service` is the financial and operational custodian of all purchased corporate debt receivables (**`InvoiceClaimAggregate`**) at Billie.

It assumes custody of claims the moment goods are shipped (`invoice.created`), tracks performing credit terms (7–120 days), and executes the automated **28-day statutory dunning sequence (*Mahnwesen*)** if payments are overdue. It integrates with **Receeve (InDebted Receive SaaS)** for digital soft collection and self-service concessions, and escalates to external collection agencies (DCAs / *Inkassobüros*) on Day 28.

---

## 2. Inbound REST API Specification (OpenAPI 3.0)

All internal endpoints are exposed under `/internal/v1/*` and require service-to-service mTLS or internal JWT authentication.

### 2.1. Pause Dunning Request
* **Endpoint:** `POST /internal/v1/invoices/{id}/dunning/pause`
* **Purpose:** Freezes automated dunning milestones when a merchant or customer service reports a delivery dispute, return, or invoice defect.
* **Headers:**
  * `Content-Type: application/json`
  * `X-Merchant-Id: {uuid}` (Context of the requesting merchant)
  * `Idempotency-Key: {uuid}` (Prevents duplicate pause executions)
* **Request Body Schema (`PauseDunningRequest`):**
  ```json
  {
    "pause_duration_days": 14,
    "reason_code": "MERCHANDISE_RETURN_IN_PROGRESS",
    "requested_by": "merchant_user_441",
    "comment": "Buyer received damaged batch, replacement dispatched"
  }
  ```
  *Validation Rules:*
  * `pause_duration_days`: `@NotNull`, `@Min(1)`, `@Max(30)`.
  * `reason_code`: `@NotNull`, Enum (`MERCHANDISE_RETURN_IN_PROGRESS`, `INVOICE_AMOUNT_DISPUTE`, `DELIVERY_DELAY`, `CUSTOMER_SERVICE_INVESTIGATION`).
* **Success Response (`200 OK`):**
  ```json
  {
    "claim_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "invoice_id": "03f74b37-3a04-4f76-aa88-221d01520e08",
    "status": "DUNNING_PAUSED",
    "pause_started_at": "2026-11-02T19:30:00Z",
    "pause_expires_at": "2026-11-16T19:30:00Z",
    "previous_status": "DUNNING_1_SENT"
  }
  ```
* **Error Responses:**
  * `404 Not Found`: Claim not found for given `invoice_id`.
  * `409 Conflict`: Returned if claim is in a terminal state (`SETTLED`, `WRITTEN_OFF`, `DCA_HANDOVER`).
  * `422 Unprocessable Entity`: Pause exceeds legal maximum allowance.

### 2.2. Resume Dunning Request
* **Endpoint:** `POST /internal/v1/invoices/{id}/dunning/resume`
* **Purpose:** Manually lifts an active pause before scheduled expiration.
* **Success Response (`200 OK`):**
  ```json
  {
    "claim_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "status": "DUNNING_1_SENT",
    "resumed_at": "2026-11-02T19:35:00Z",
    "next_scheduled_run": "2026-11-11T06:00:00Z"
  }
  ```

### 2.3. Query Claim & Dunning Dossier
* **Endpoint:** `GET /internal/v1/dunning/claims/{id}`
* **Success Response (`200 OK`):**
  ```json
  {
    "claim_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "invoice_id": "03f74b37-3a04-4f76-aa88-221d01520e08",
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "debtor_id": "deb-441092a-bc",
    "merchant_id": "mer-00129",
    "virtual_iban": "DE24100202009511167259",
    "status": "DUNNING_1_SENT",
    "currency": "EUR",
    "financials": {
      "original_principal_amount": "2380.00",
      "outstanding_balance": "2422.50",
      "statutory_late_fee": "40.00",
      "reminder_fees": "2.50",
      "accrued_default_interest": "0.00",
      "applied_base_interest_rate": "3.12",
      "contractual_interest_margin": "9.00",
      "effective_annual_interest_rate": "12.12"
    },
    "timeline": {
      "issued_at": "2026-10-01T10:00:00Z",
      "due_date": "2026-10-23",
      "days_overdue": 10,
      "current_stage": "DUNNING_1_SENT",
      "next_stage": "DUNNING_2_SENT",
      "next_milestone_date": "2026-11-11"
    },
    "active_concession": null,
    "notices_sent": [
      {
        "stage": "REMINDER_1_SENT",
        "channel": "EMAIL",
        "dispatched_at": "2026-10-26T06:15:00Z",
        "provider_message_id": "rec-msg-88192"
      },
      {
        "stage": "DUNNING_1_SENT",
        "channel": "EMAIL",
        "dispatched_at": "2026-11-02T06:15:00Z",
        "provider_message_id": "rec-msg-99410"
      }
    ]
  }
  ```

---

## 3. Asynchronous Messaging Contracts (Apache Kafka)

### 3.1. Inbound Events
#### A. `invoice.created` (from Order & Capture Subdomain)
* **Topic:** `invoice-events`
* **Partition Key:** `debtor_id` (Ensures sequential claim processing per debtor)
* **Payload Schema:**
  ```json
  {
    "event_id": "evt-00129841",
    "event_type": "invoice.created",
    "timestamp": "2026-10-01T10:00:00Z",
    "invoice_id": "03f74b37-3a04-4f76-aa88-221d01520e08",
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "debtor_id": "deb-441092a-bc",
    "merchant_id": "mer-00129",
    "virtual_iban": "DE24100202009511167259",
    "amount": { "gross": "2380.00", "currency": "EUR" },
    "duration_days": 22,
    "due_date": "2026-10-23",
    "dunning_policy": {
      "policy_id": "pol_mer00129_standard",
      "jurisdiction": "DE",
      "base_rate_provider": "DE_BUNDESBANK",
      "contractual_interest_margin_percent": 9.00,
      "grace_period_days": 2,
      "apply_statutory_late_fee": true
    }
  }
  ```
* **Consumer Logic:** Inserts `invoice_claims` record in state `CURRENT`, capturing the merchant's contractual dunning profile, dynamic interest margin, and jurisdiction base rate.

#### B. `payment.reconciled` (from Settlement & Treasury Subdomain)
* **Topic:** `payment-events`
* **Partition Key:** `claim_id`
* **Payload Schema:**
  ```json
  {
    "event_id": "evt-771920",
    "event_type": "payment.reconciled",
    "timestamp": "2026-11-02T05:15:00Z",
    "claim_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "reconciled_amount": "2422.50",
    "virtual_iban": "DE24100202009511167259",
    "bank_reference": "SEPA-CR-992140"
  }
  ```
* **Consumer Logic:**
  1. Acquires row lock `SELECT FOR UPDATE` on `invoice_claims`.
  2. Applies BGB § 367 debt allocation order (Fees -> Interest -> Principal).
  3. If `outstanding_balance == 0`: sets status to `SETTLED`, publishes `claim.settled`, and stops Receeve journey (`POST /v1/{clientId}/stop_journeys`).

### 3.2. Outbound Events (via Transactional Outbox)
* **Topic:** `dunning-events`
* **Partition Key:** `debtor_id`
* **Dispatched Events:**
  * `dunning.started` (Milestone Day 3 reached)
  * `dunning.stage_advanced` (Milestones Day 10, 19, 21)
  * `dunning.paused` / `dunning.resumed`
  * `dca.escalated` (Milestone Day 28: triggers blacklisting in Risk Engine)
  * `claim.settled` / `claim.written_off`

---

## 4. Receeve (InDebted Receive) Integration Specification

Integrates against official **InDebted Receive OpenAPI 3.0.3** (`https://receive-api.indebted.co/openapi/apiSchema.yaml`).

### 4.1. Authentication
* **Endpoint:** `POST /v1/oauth2/token`
* **Payload:** `grant_type=client_credentials&client_id={id}&client_secret={secret}`
* **Token Cache:** In-memory caching with 5-minute pre-expiration refresh window.

### 4.2. Claim Ingestion on Day 3 Overdue
When an invoice reaches Overdue Day 3 without payment, it is onboarded into Receeve to initiate digital soft collection:
* **Endpoint:** `POST /v1/{clientId}/create_claims`
* **Request Payload:**
  ```json
  {
    "CLM-9b1deb4d": {
      "accountReference": "ACC-deb-441092a",
      "amount": 238000, // Cents
      "currency": "EUR",
      "dueDate": "2026-10-23",
      "claimType": "INVOICE",
      "customFields": {
        "billie_invoice_id": "03f74b37-3a04-4f76-aa88-221d01520e08",
        "billie_virtual_iban": "DE24100202009511167259",
        "merchant_name": "Bauhaus Supplies GmbH"
      }
    }
  }
  ```

### 4.3. Journey Control Endpoints
* **Pause Journey (Dispute):** `POST /v1/{clientId}/pause_journeys`
  ```json
  { "claimReferences": ["CLM-9b1deb4d"], "pauseUntil": "2026-11-16T19:30:00Z" }
  ```
* **Resume Journey:** `POST /v1/{clientId}/resume_journeys`
  ```json
  { "claimReferences": ["CLM-9b1deb4d"] }
  ```
* **Stop Journey (Full Repayment):** `POST /v1/{clientId}/stop_journeys`
  ```json
  { "claimReferences": ["CLM-9b1deb4d"], "resolutionReason": "PAID_IN_FULL" }
  ```

### 4.4. Inbound Receeve Webhook Handler
* **Endpoint:** `POST /webhooks/receeve`
* **Security & Validation:** Receeve delivers a cryptographic signature header `X-Receeve-Signature: t={timestamp},v1={HMAC-SHA256}`. The service verifies the signature using the configured `receeve.webhook.secret` before parsing JSON.
* **Supported Events (as documented in `docs.billie.io/reference/webhooks`):**
  1. `promise_to_pay`: Debtor selected a payment commitment date in portal. Transitions status to `CONCESSION_ACTIVE`.
  2. `instalment_plan`: Debtor accepted a 3-tranche repayment plan. Freezes standard dunning.
  3. `dispute`: Debtor clicked "Report issue with goods". Flags claim as disputed.
  4. `closed`: Receeve confirms claim is closed.
  5. `dca`: Soft collection exhausted; case escalated for debt collection agency handover.

---

## 5. Financial Algorithms & Legal Accounting Compliance

### 5.1. Dynamic Risk-Based Pricing vs. Statutory Dunning Interest
A critical architectural principle of Billie's platform is the decoupling of **Merchant Risk Pricing** from **Debtor Late Payment Dunning**:

1. **Merchant Factoring Take-Rate (Risk-Adjusted Disagio):**
   * Charged to the *merchant* upon payout capture (`payout = gross_invoice - factoring_fee`).
   * **Dynamic Pricing:** This is **not a fixed rate**. Billie dynamically prices merchant take-rates (typically 1.50% – 4.50%+) based on the merchant's credit score, historical debtor default probability, average order value (AOV), and invoice credit duration (e.g. 14, 30, 90, or 120 days). This is calculated upstream by the **Risk Decisioning Subdomain** and agreed in the **Merchant Master Agreement**.

2. **Debtor Default Interest (*Verzugszinsen*) & Dynamic Dunning Policies:**
   * Surcharges applied to the *debtor* on overdue balances during the dunning sequence.
   * **Dynamic Contractual Margins:** While **German BGB § 288 Abs. 2** defines a statutory baseline for commercial B2B transactions ($\text{Basiszinssatz} + 9.00\%$), Billie does **not hardcode a static 9% margin across all invoices**.
   * Instead, the dunning engine supports **dynamic, policy-driven interest margins (`dunning_policy`)**:
     * **Enterprise Merchant Policies:** High-volume enterprise merchants (e.g. major industrial suppliers or marketplaces) frequently negotiate custom customer-relationship policies where late default interest is waived ($0.00\%$) or reduced (e.g. $+3.00\%$ or $+4.00\%$) during early dunning stages to protect buyer relationships.
     * **Risk-Differentiated Profiles:** Higher-risk debtor segments or custom merchant credit programs can carry differentiated dunning grace periods and interest margins up to the statutory limit.
     * **Multi-Jurisdiction Adaptive:** Automatically selects the appropriate Central Bank Base Rate provider and legal margin (e.g. Deutsche Bundesbank for DE, Bank of England $+8.00\%$ for UK, European Central Bank $+10.00\%$ for France).
     * **Statutory Fallback:** If a merchant contract does not specify a custom contractual margin, the system automatically falls back to the statutory commercial baseline ($\text{Base Rate} + 9.00\%$).

### 5.2. Daily Default Interest Calculation Formula
Daily accrued interest is calculated dynamically using the commercial legal convention **ACT/365**:

$$\text{Effective Annual Interest Rate} = \text{Central Bank Base Rate} + \text{Contractual Interest Margin}$$

$$\text{Daily Accrued Interest} = \text{Principal Amount} \times \frac{\text{Effective Annual Interest Rate}}{365} \times \text{Days Overdue}$$

* **Central Bank Base Rate Sync Worker (`CentralBankRateSyncWorker`):**
  * Schedule: Semi-annually on 1 January and 1 July at 01:00 UTC (ShedLock protected).
  * API Endpoint: **Deutsche Bundesbank SDMX REST API**:  
    `GET https://api.statistiken.bundesbank.de/rest/download/BBSIS/D.I.ZST.ZI.EUR.S1311.B.A604.R0101.R.A.A._Z._Z.A?format=json`
  * Fallback: European Central Bank (ECB) Data Portal SDMX API.
  * Persistence: Inserts current base rates into `central_bank_rates`.
* **Contractual Margin Resolution:** Loaded directly from the claim's `interest_margin_percent` (injected via `invoice.created` from the merchant contract/risk tier).
* *Precision:* Calculated using `BigDecimal` with 6 decimal places, rounded to cents (`RoundingMode.HALF_UP`).
* *Statutory Lump-Sum Late Fee:* Under **BGB § 288 Abs. 5**, if `apply_statutory_late_fee` is `true`, a mandatory flat fee of **€40.00** (*Mahnpauschale*) is charged immediately upon reaching formal dunning (Day 10).

### 5.3. Partial Payment Debt Allocation Order (BGB § 367)
When a partial payment is reconciled, funds **cannot** be randomly applied. German law strictly prescribes the allocation hierarchy:
1. **First:** Administrative and legal fees (*Kosten & Mahngebühren*).
2. **Second:** Accrued statutory default interest (*Zinsen*).
3. **Third:** Principal debt balance (*Hauptforderung*).

### 5.4. Bad Debt Write-Off under EU & German Law (HGB & UStG)
* **German HGB (§ 253 Abs. 4):** When a claim reaches Day 28 and external DCA reports debtor insolvency, uncollectability, or judicial liquidation (*Insolvenzverfahren*), Billie formally writes off the receivable (*Ausbuchung unersetzlicher Forderungen*).
* **EU VAT Directive (Art. 90) & German § 17 UStG:** Because Billie initially paid VAT to the merchant upon capture, the write-off generates a tax reclamation event (`claim.written_off`), allowing Billie's treasury to recover output VAT (*Umsatzsteuerkorrektur*) from the tax authority (*Finanzamt*).

---

## 6. PostgreSQL Database Schema & DDL (Flyway Migrations)

```sql
-- V1__create_dunning_schema.sql

-- 1. Central Bank Interest Rates
CREATE TABLE central_bank_rates (
    rate_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction VARCHAR(10) NOT NULL DEFAULT 'DE', -- 'DE', 'UK', 'EU'
    effective_from DATE NOT NULL,
    effective_to DATE,
    base_rate NUMERIC(5, 4) NOT NULL, -- e.g. 0.0312 for 3.12%
    statutory_default_margin NUMERIC(5, 4) NOT NULL DEFAULT 0.0900, -- statutory fallback
    statutory_rate NUMERIC(5, 4) GENERATED ALWAYS AS (base_rate + statutory_default_margin) STORED,
    source VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_rate_jurisdiction_effective UNIQUE (jurisdiction, effective_from)
);

-- 2. Core Invoice Claim Aggregate
CREATE TABLE invoice_claims (
    claim_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID NOT NULL UNIQUE,
    order_id UUID NOT NULL,
    debtor_id UUID NOT NULL,
    merchant_id UUID NOT NULL,
    virtual_iban VARCHAR(34) NOT NULL,
    
    -- Financials & Dynamic Pricing
    original_principal NUMERIC(15, 2) NOT NULL,
    outstanding_balance NUMERIC(15, 2) NOT NULL,
    accrued_statutory_late_fee NUMERIC(15, 2) NOT NULL DEFAULT 0.00,
    accrued_reminder_fees NUMERIC(15, 2) NOT NULL DEFAULT 0.00,
    accrued_interest NUMERIC(15, 2) NOT NULL DEFAULT 0.00,
    currency VARCHAR(3) NOT NULL DEFAULT 'EUR',
    
    -- Dynamic Dunning & Interest Policy
    dunning_policy_id VARCHAR(64) NOT NULL DEFAULT 'DEFAULT_B2B_STATUTORY',
    base_rate_provider VARCHAR(32) NOT NULL DEFAULT 'DE_BUNDESBANK',
    interest_margin_percent NUMERIC(5, 4) NOT NULL DEFAULT 0.0900, -- Dynamic from merchant contract / risk profile
    apply_statutory_late_fee BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- Status & Lifecycle
    status VARCHAR(30) NOT NULL,
    issued_at TIMESTAMPTZ NOT NULL,
    due_date DATE NOT NULL,
    pause_expires_at TIMESTAMPTZ,
    pause_reason VARCHAR(100),
    
    -- Technical
    version BIGINT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Index for Daily Scheduler Milestone Scan
CREATE INDEX idx_claims_dunning_scan 
ON invoice_claims (status, due_date) 
WHERE status NOT IN ('SETTLED', 'WRITTEN_OFF');

CREATE INDEX idx_claims_debtor ON invoice_claims (debtor_id);
CREATE INDEX idx_claims_viban ON invoice_claims (virtual_iban);

-- 3. Audit Trail for State Machine Transitions (GoBD Compliance)
CREATE TABLE claim_status_history (
    history_id BIGSERIAL PRIMARY KEY,
    claim_id UUID NOT NULL REFERENCES invoice_claims(claim_id) ON DELETE CASCADE,
    from_status VARCHAR(30) NOT NULL,
    to_status VARCHAR(30) NOT NULL,
    transition_reason VARCHAR(255) NOT NULL,
    triggered_by VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Debtor Concessions (Installments & Promise to Pay)
CREATE TABLE debtor_concessions (
    concession_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id UUID NOT NULL REFERENCES invoice_claims(claim_id) ON DELETE CASCADE,
    concession_type VARCHAR(30) NOT NULL, -- PROMISE_TO_PAY, INSTALMENT_PLAN
    promised_date DATE,
    total_installments INT,
    status VARCHAR(30) NOT NULL, -- ACTIVE, HONORED, BREACHED
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. DCA Collection Dossiers (Day 28 Legal Packages)
CREATE TABLE collection_dossiers (
    dossier_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id UUID NOT NULL REFERENCES invoice_claims(claim_id),
    dca_partner VARCHAR(50) NOT NULL, -- COEO, EOS
    claim_assignment_ref VARCHAR(100) NOT NULL UNIQUE,
    dossier_pdf_uri VARCHAR(500) NOT NULL,
    transferred_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 6. Idempotent Inbound Webhook Store
CREATE TABLE processed_webhooks (
    event_id VARCHAR(100) PRIMARY KEY,
    source VARCHAR(50) NOT NULL, -- RECEEVE, BANK
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 7. Transactional Outbox Table
CREATE TABLE outbox_events (
    outbox_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(50) NOT NULL,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ
);
CREATE INDEX idx_outbox_unprocessed ON outbox_events (created_at) WHERE processed_at IS NULL;
```

---

## 7. Hexagonal / Clean Architecture Project Structure

```
dunning-service/
├── src/main/kotlin/io/billie/dunning/
│   ├── domain/                              # Pure Domain Layer (No frameworks)
│   │   ├── model/
│   │   │   ├── InvoiceClaimAggregate.kt     # Core Aggregate Root (12 states)
│   │   │   ├── InvoiceClaimStatus.kt        # Enum (CURRENT .. WRITTEN_OFF)
│   │   │   ├── DebtorConcession.kt
│   │   │   └── Money.kt                     # Monetary Value Object
│   │   ├── service/
│   │   │   ├── StatutoryInterestCalculator.kt # BGB § 288 calculation rules
│   │   │   └── DebtAllocationService.kt       # BGB § 367 allocation order
│   │   └── repository/
│   │       └── InvoiceClaimRepository.kt    # Domain Port
│   ├── application/                         # Use Case Layer
│   │   ├── usecase/
│   │   │   ├── PauseDunningUseCase.kt
│   │   │   ├── ResumeDunningUseCase.kt
│   │   │   ├── AdvanceDunningMilestonesUseCase.kt
│   │   │   ├── ReconcilePaymentUseCase.kt
│   │   │   └── EscalateToDcaUseCase.kt
│   │   └── port/
│   │       ├── out/ReceeveClientPort.kt
│   │       ├── out/DcaTransferPort.kt
│   │       └── out/EventPublisherPort.kt
│   └── infrastructure/                      # Infrastructure & Adapters
│       ├── adapters/
│       │   ├── inbound/
│       │   │   ├── rest/
│       │   │   │   ├── DunningInternalController.kt # /internal/v1/*
│       │   │   │   └── ReceeveWebhookController.kt  # /webhooks/receeve
│       │   │   ├── kafka/
│       │   │   │   ├── InvoiceCreatedConsumer.kt
│       │   │   │   └── PaymentReconciledConsumer.kt
│       │   │   └── scheduler/
│       │   │       ├── DailyDunningScheduler.kt        # 06:00 UTC Cron
│       │   │       └── CentralBankRateSyncWorker.kt    # Semi-annual Bundesbank Sync
│       │   └── outbound/
│       │       ├── receeve/
│       │       │   ├── ReceeveHttpClient.kt            # InDebted OpenAPI v1.53 Client
│       │       │   └── ReceeveSignatureValidator.kt
│       │       ├── bundesbank/
│       │       │   └── BundesbankSdmxClient.kt         # REST SDMX Client
│       │       └── persistence/
│       │           ├── InvoiceClaimJpaRepository.kt
│       │           └── OutboxEventJpaRepository.kt
```
