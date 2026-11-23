# Service Definition Document (SDD)
## Risk Decisioning Service (`risk-decisioning-service`)

**Service Name:** `risk-decisioning-service` (Real-Time Credit Risk & Dynamic Pricing Engine)  
**Parent Subdomain:** Risk Decisioning & AI Underwriting Subdomain (Core Domain)  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Risk_Decisioning_Service_SDD.md`  
**Reference Subdomain Document:** [`1_Risk_Decisioning_Subdomain.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Domain_decompositions/1_Risk_Decisioning_Subdomain.md)  
**Technology Stack:** Java 17, Spring Boot 3.3, Spring Data JPA, PostgreSQL 16 (GCP Cloud SQL), Redis 7 (Atomic Exposure Ledger), gRPC / Protobuf, Apache Kafka, Google Kubernetes Engine (GKE), Resilience4j, Micrometer  

---

## 1. Service Scope & Strategic Boundary

The `risk-decisioning-service` is the financial safeguard and core proprietary pricing engine of Billie. Because Billie guarantees **100% absorption of default and fraud risk** and pays merchants upfront upon capture, this service evaluates creditworthiness, assigns buying power, and computes tailored pricing in real time during checkout (<800 ms SLA).

### 1.1. Core Architectural Responsibilities
1. **Real-Time Credit Decisioning:** Orchestrates synchronous creditworthiness checks during checkout, evaluating buyer solvency, credit bureau reports, internal transaction velocity, and machine learning default predictions.
2. **Atomic Credit Limit & Exposure Management:** Enforces corporate credit limits across multiple merchants using distributed Redis atomic locks and transaction ledgers to eliminate race conditions and over-allocation.
3. **Dynamic Risk-Based Pricing Engine:** Beyond binary approve/decline decisions, calculates **personalized, risk-adjusted pricing** for each transaction:
   * **Debtor Financing Interest Rate:** Determines the customer-facing interest rate and financing surcharge for extended invoice tenors (14, 30, 60, 90, 120 days) or installment credit.
   * **Contractual Late Dunning Margin:** Computes the dynamic margin over the central bank base rate (defaulting to the German statutory benchmark of BGB § 288 Abs. 2 $+9.00\%$ if no custom enterprise policy is defined) for downstream use by the Dunning Engine.
   * **Merchant Factoring Take-Rate (Disagio):** Computes the dynamic merchant discount fee (e.g. 1.50% – 4.50%) deducted at settlement payout based on debtor loss probability and merchant volume tier.
4. **Fraud Velocity & Anomaly Detection:** Identifies multi-merchant bust-out fraud, device spoofing, and abnormal order concentration within sliding time windows.
5. **Human-in-the-Loop Underwriting:** Provides a 4-eyes manual review queue (`waiting` state) for high-value or borderline transactions.

### 1.3. Strategic Rationale: Two Distinct Endpoints & Master Data Dependency

#### A. Why Separate `/calculate-pricing` and `/evaluate`?
A common architectural inquiry is why pricing calculation and risk evaluation are separated into distinct REST endpoints:
1. **Pre-Checkout Exploration vs. Atomic Financial Commitment:**
   * **`POST /internal/v1/risk/calculate-pricing` (Read-Only / Exploratory):** Invoked during the buyer's pre-purchase journey (e.g., inside the merchant's product page or cart widget) when the buyer toggles between payment options ("Pay in 30 days" vs. "Pay in 90 days" vs. "3 Installments"). It is **strictly non-mutating and idempotent**:
     - It does **not** reserve credit limits in Redis or PostgreSQL.
     - It does **not** trigger external credit bureau API calls (Creditreform / D&B), preventing costly commercial inquiry fees and avoiding hard search inquiries on the debtor's public record.
     - It does **not** create persistent scoring audit records or dispatch Kafka events.
     - It evaluates the debtor's cached risk class (or assigns a baseline default tier if unknown) and dynamically computes tenor-specific interest rates, financing fees, and merchant discount rates.
   * **`POST /internal/v1/risk/evaluate` (Transactional Underwriting / Binding):** Invoked *only once* when the buyer clicks "Confirm Order". It performs real-time fraud velocity screening, refreshes bureau reports, invokes the CatBoost ML scoring model (<4 ms), reserves credit exposure atomically in Redis, creates immutable audit trails in PostgreSQL (`scoring_decisions`, `invoice_pricing_quotes`), and dispatches Kafka domain events via the Transactional Outbox pattern.

#### B. Why Does `/evaluate` Accept Only `debtor_id` and Fetch Firmographics from Master Data?
1. **Zero-Trust Input & Anti-Fraud Protection:** The payload originating from the public checkout form or merchant ERP contains unverified strings (company name, street address, incorporation date). If the client could pass firmographics directly to Risk, a fraudulent actor could manipulate parameters (e.g. falsely declaring a 25-year incorporation age or a top-tier revenue bracket) to artificially inflate their ML credit score.
2. **Canonical Entity Resolution Upstream:** The `Order & Capture Service` must first route the raw checkout data through the **`Debtor Master Data Service`** (`POST /internal/v1/debtors/lookup-or-create`). The Master Data Service acts as the compliance gatekeeper:
   * It deduplicates the company against existing canonical records using fuzzy Lucene algorithms.
   * It verifies official registry existence against the German *Handelsregister* and European commercial databases.
   * It validates VAT identifiers against the European Commission's VIES system.
   * It executes mandatory **KYB and international sanctions screening (EU/OFAC watchlists)**. If sanctioned, the order is blocked immediately and never reaches Risk Decisioning.
3. **Verified Single Source of Truth (SSOT):** Once verified, the Master Data Service issues an immutable `debtor_id`. When Risk Decisioning is invoked with `debtor_id`, it pulls the verified, canonical corporate attributes (`incorporation_date`, `legal_form`, `nace_industry_code`, `registered_office`) directly from the Master Data Service (or its high-speed Redis cache). This ensures the ML feature vector is assembled exclusively from verified, tamper-proof corporate data.

### 1.2. Division of Labor with `risk-ml-scoring-service`
* **`risk-decisioning-service` (Java 17 / Spring Boot):** Owns domain business rules, Redis exposure counters, credit bureau integrations (Creditreform / D&B), pricing calculations, database persistence, and Kafka event publishing.
* **`risk-ml-scoring-service` (Python 3.11 / Triton / FastAPI):** Pure compute worker hosting optimized gradient-boosted decision tree models (CatBoost). Receives a compiled 35-dimensional feature vector over **gRPC** and returns default probability ($PD$) in <4 ms.

```mermaid
flowchart LR
    Checkout["Order & Capture Service<br/>(Checkout Session)"] -->|POST /internal/v1/risk/evaluate| RDS["Risk Decisioning Service<br/>(Java 17 / Spring Boot)"]
    
    RDS <-->|Atomic Lua Check & Reserve| Redis[("Redis 7<br/>Exposure Ledger")]
    RDS <-->|CrefoScore REST| Bureau["Creditreform / D&B<br/>(External Bureaus)"]
    RDS <-->|gRPC PredictDefault <4ms| ML["Risk ML Scoring Service<br/>(Python 3.11 / CatBoost)"]
    RDS -->|Persist Decision & Quote| DB[("PostgreSQL 16<br/>Audit & Ledgers")]
    RDS -->|risk.score_evaluated| Kafka[["Apache Kafka<br/>Event Backbone"]]
```

---

## 2. Inbound REST API Specification (OpenAPI 3.0)

All internal endpoints are exposed under `/internal/v1/*` and require service-to-service mTLS or internal JWT bearer authentication.

### 2.1. Real-Time Risk & Pricing Evaluation
* **Endpoint:** `POST /internal/v1/risk/evaluate`
* **Protocol:** HTTP REST (synchronous internal call from Order & Capture Service; gRPC is reserved for future service-to-service optimization).
* **Latency SLA & Client Timeouts (Spring WebClient / RestTemplate):**
  * **Connection Timeout:** `100 ms`
  * **Read/Socket Timeout:** `800 ms` (target p95 latency budget)
  * **Circuit Breaker Ceiling:** `1200 ms` (Resilience4j timeout)
  * **Fallback Behavior:** If timeout occurs or HTTP 5xx is returned, the caller transitions the order to **`WAITING`** (triggering the `order_waiting` webhook) for 4-eyes manual review, ensuring zero false declines and zero un-underwritten default risk.
* **Purpose:** Synchronously called during checkout to evaluate debtor solvency, reserve credit limit, and calculate dynamic pricing terms.
* **Headers:**
  * `Content-Type: application/json`
  * `X-Request-Id: {uuid}` (Distributed tracing correlation ID)
  * `Idempotency-Key: {uuid}` (Prevents duplicate credit limit reservations)
* **Request Body Schema (`RiskEvaluationRequest`):**
  ```json
  {
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "merchant_id": "mer-00129",
    "debtor_id": "deb-441092a-bc",
    "requested_amount": {
      "currency": "EUR",
      "net": "2000.00",
      "tax": "380.00",
      "gross": "2380.00"
    },
    "payment_duration_days": 30,
    "basket_category": "OFFICE_IT_HARDWARE",
    "telemetry": {
      "ip_address": "194.12.88.10",
      "device_fingerprint": "df_88192a9bce41029",
      "checkout_flow": "DIRECT_API"
    }
  }
  ```
* **Validation Rules:**
  * `order_id`, `merchant_id`, `debtor_id`: `@NotNull`, UUID format.
  * `requested_amount.gross`: `@NotNull`, `@DecimalMin("1.00")`.
  * `payment_duration_days`: `@NotNull`, `@Min(1)`, `@Max(120)` (Standard B2B financing terms: 14, 30, 60, 90, 120 days or custom contractual durations e.g. 22 days).
* **Success Response (`200 OK` - Approved):**
  ```json
  {
    "decision": "APPROVED",
    "scoring_id": "sc-9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "debtor_id": "deb-441092a-bc",
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "credit_exposure": {
      "approved_credit_limit": "15000.00",
      "current_exposure": "4250.00",
      "available_credit_limit": "10750.00",
      "currency": "EUR"
    },
    "pricing_quote": {
      "quote_id": "quo-881920-aa",
      "payment_term_days": 30,
      "debtor_interest_rate_annual": "0.00",
      "contractual_interest_margin_percent": "9.00",
      "financing_fee_gross": "0.00",
      "merchant_factoring_fee_percent": "2.15",
      "currency": "EUR",
      "valid_until": "2026-11-02T20:30:00Z"
    },
    "model_metadata": {
      "model_version": "catboost_b2b_v2.4",
      "probability_of_default": 0.0142,
      "risk_band": "AA"
    },
    "decline_reason": null,
    "evaluated_at": "2026-11-02T19:50:00Z"
  }
  ```
* **Success Response (`200 OK` - Declined):**
  ```json
  {
    "decision": "DECLINED",
    "scoring_id": "sc-9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "debtor_id": "deb-441092a-bc",
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "credit_exposure": {
      "approved_credit_limit": "5000.00",
      "current_exposure": "4800.00",
      "available_credit_limit": "200.00",
      "currency": "EUR"
    },
    "pricing_quote": null,
    "model_metadata": {
      "model_version": "catboost_b2b_v2.4",
      "probability_of_default": 0.1850,
      "risk_band": "D"
    },
    "decline_reason": "debtor_limit_exceeded",
    "decline_description": "Total requested amount exceeds remaining available debtor line",
    "evaluated_at": "2026-11-02T19:50:00Z"
  }
  ```
* **Success Response (`200 OK` - Waiting / Manual Review Required):**
  ```json
  {
    "decision": "WAITING",
    "scoring_id": "sc-9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "debtor_id": "deb-441092a-bc",
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "review_id": "rev-33910-bc",
    "decline_reason": null,
    "waiting_reason": "BASKET_AMOUNT_EXCEEDS_AUTOMATED_BAND",
    "evaluated_at": "2026-11-02T19:50:00Z"
  }
  ```
* **Standard Decline Reason Enumeration (`decline_reason` - matching official Billie v2 API):**
  * `debtor_limit_exceeded`: Requested amount surpasses buyer's available credit line.
  * `risk_policy`: Default probability exceeds cutoff threshold, company age < 6 months, or internal policy block (e.g., active delinquency or DCA escalation).
  * `risk_scoring_failed`: Unrecoverable bureau timeout, severe negative bureau marker, or insufficient data available to make a decision.
  * `debtor_not_identified`: Debtor company could not be resolved or verified in commercial registers.
  * `debtor_address`: Debtor registered office address or trading name mismatch.
  *(Note: Internal triggers like `debtor_blacklisted` map externally to `risk_policy` per Billie API specifications).*

* **Detailed Operational Logic & Execution Pipeline:**
  1. **Idempotency & Request Validation:** Checks incoming `Idempotency-Key` in Redis. If duplicate, returns cached response. Validates that requested duration is within 1–120 days and gross amount $\ge 1.00$.
  2. **Atomic Exposure Pre-Reservation (Redis Lua):** Executes atomic script `check_and_pre_reserve` in Redis. Checks `current_exposure + requested_gross <= total_credit_limit`. If exceeded, immediately short-circuits with `decision: DECLINED` and `decline_reason: debtor_limit_exceeded` without invoking external bureaus or ML models.
  3. **Debtor Master Data Firmographics Lookup:** Queries `Debtor Master Data Service` (`GET /internal/v1/debtors/{debtorId}`) to fetch canonical company age, incorporation date, official legal form code (GmbH, UG, AG), and NACE industry sector. Responses are cached locally in Redis (1h TTL).
  4. **Credit Bureau Assessment (Creditreform / D&B):** Checks Redis 24-hour bureau cache. If missed, queries external bureau API with Resilience4j circuit breaker (400 ms timeout). If bureau is slow or fails, falls back to cached data or degraded scoring without failing the user.
  5. **Feature Vector Engineering:** Compiles a 35-dimensional mathematical feature vector combining firmographics, credit bureau indices, basket categories, order history, and device telemetry.
  6. **ML Inference via gRPC (<4 ms):** Transmits feature vector to `risk-ml-scoring-service` over persistent HTTP/2 Protobuf channel. Python CatBoost worker returns Probability of Default ($PD$).
  7. **Business Rule Engine & Decision Tiering:** Evaluates $PD$ against policy thresholds. If $PD \le 0.025$, assigns risk tier (e.g., AA) and approves. If $PD > 0.15$, declines (`risk_policy`). If score is borderline or basket exceeds automated underwriting limits, assigns `WAITING` for human review.
  8. **Dynamic Pricing Calculation (`DynamicPricingEngine`):** Calculates debtor interest rate based on tenor, contractual dunning margin (defaulting to BGB § 288 +9.00%), and merchant factoring discount rate (disagio).
  9. **Transactional ACID Persistence:** Atomically writes `scoring_decisions`, `invoice_pricing_quotes`, and updates `debtor_risk_profiles` in PostgreSQL. Writes `risk.score_evaluated` to `outbox_events`.
  10. **Redis Commitment & Response Dispatch:** Finalizes Redis exposure counters and returns synchronous `200 OK` response with decision and pricing quote.

* **Service-Local Sequence Diagram (`POST /internal/v1/risk/evaluate`):**

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Order & Capture Service
    participant Controller as RiskEvaluationRestController
    participant AppService as RiskEvaluationApplicationService
    participant Redis as Redis 7 (Exposure & Locks)
    participant MasterData as Debtor Master Data Service
    participant Bureau as External Bureau (Creditreform/D&B)
    participant FeatureEng as FeatureVectorAssembler
    participant ML as Risk ML Worker (CatBoost gRPC)
    participant PricingEngine as DynamicPricingEngine
    participant Postgres as PostgreSQL 16 (Risk DB)
    participant Outbox as Transactional Outbox

    Caller->>Controller: POST /internal/v1/risk/evaluate (order_id, debtor_id, amount, duration)
    Controller->>AppService: evaluateRisk(RiskEvaluationCommand)
    
    rect rgb(245, 245, 255)
        Note over AppService,Redis: Step 1: Idempotency & Atomic Exposure Pre-Check
        AppService->>Redis: EVALSHA check_and_pre_reserve(debtor_id, amount)
        alt Credit Limit Exceeded
            Redis-->>AppService: Return EXCEEDED (exposure + amount > limit)
            AppService-->>Controller: ScoringResult(DECLINED, debtor_limit_exceeded)
            Controller-->>Caller: 200 OK (decision: DECLINED, decline_reason: debtor_limit_exceeded)
        else Credit Line Available
            Redis-->>AppService: Pre-reserved OK (Lock acquired)
        end
    end

    rect rgb(240, 255, 240)
        Note over AppService,Bureau: Step 2: Canonical Firmographics & Bureau Ratings
        par Fetch Verified Master Data
            AppService->>MasterData: GET /internal/v1/debtors/{debtorId}
            MasterData-->>AppService: Verified Debtor Profile (age, legal form, NACE)
        and Fetch Credit Bureau Score
            AppService->>Bureau: GET /bureau/scores (Resilience4j 400ms timeout)
            alt Bureau Timeout or Circuit Open
                Bureau-->>AppService: Timeout -> Fallback to 24h Redis cache
            else Bureau Success
                Bureau-->>AppService: CrefoScore: 182, Rating: GUT
            end
        end
    end

    rect rgb(255, 250, 240)
        Note over AppService,ML: Step 3: ML Default Probability Inference (<4ms)
        AppService->>FeatureEng: assemble(orderContext, debtorProfile, bureauData)
        FeatureEng-->>AppService: 35-dimensional FeatureVector
        AppService->>ML: gRPC PredictDefault(FeatureVector)
        ML-->>AppService: Probability of Default (pd_score: 0.0142), model_version
    end

    rect rgb(240, 248, 255)
        Note over AppService,Postgres: Step 4: Dynamic Pricing & Atomic Persistence
        AppService->>PricingEngine: calculatePricingQuote(pd_score, amount, duration)
        PricingEngine-->>AppService: PricingQuote (debtor_rate, margin, merchant_fee)

        AppService->>Postgres: BEGIN TRANSACTION
        AppService->>Postgres: INSERT INTO scoring_decisions (...)
        AppService->>Postgres: INSERT INTO invoice_pricing_quotes (...)
        AppService->>Postgres: UPDATE debtor_risk_profiles SET current_exposure = current_exposure + :amount
        AppService->>Outbox: INSERT INTO outbox_events (risk.score_evaluated)
        AppService->>Postgres: COMMIT TRANSACTION
        
        AppService->>Redis: EVALSHA commit_exposure_reservation(debtor_id, amount)
    end

    AppService-->>Controller: RiskEvaluationResult(APPROVED, quote, headroom)
    Controller-->>Caller: 200 OK (decision: APPROVED, pricing_quote, credit_exposure)
```

---

### 2.2. Query Debtor Risk Profile & Headroom
* **Endpoint:** `GET /internal/v1/debtors/{debtorId}/risk-profile`
* **Purpose:** Inspects real-time credit limit, active exposure, bureau ratings, and blacklist flag.
* **Detailed Operational Logic:**
  1. Checks Redis cache `risk:profile:{debtorId}`. If present, deserializes and returns in <5 ms.
  2. On cache miss, queries `debtor_risk_profiles` in PostgreSQL 16.
  3. If debtor record not found, returns `404 Not Found`.
  4. If found, writes back to Redis with 1-hour TTL and returns `200 OK`.
* **Success Response (`200 OK`):**
  ```json
  {
    "debtor_id": "deb-441092a-bc",
    "risk_band": "AA",
    "total_credit_limit": "15000.00",
    "current_exposure": "4250.00",
    "available_credit_limit": "10750.00",
    "currency": "EUR",
    "is_blacklisted": false,
    "blacklist_reason": null,
    "bureau_data": {
      "provider": "CREDITREFORM",
      "crefo_score": 182,
      "crefo_index": "GUT",
      "cached_until": "2026-11-03T08:00:00Z"
    },
    "last_scored_at": "2026-11-02T19:50:00Z"
  }
  ```

* **Service-Local Sequence Diagram (`GET /internal/v1/debtors/{id}/risk-profile`):**

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Order Service / Back-Office Portal
    participant Controller as DebtorRiskProfileRestController
    participant Repo as DebtorRiskProfileRepository
    participant Redis as Redis 7 (Cache)
    participant Postgres as PostgreSQL 16 (Risk DB)

    Caller->>Controller: GET /internal/v1/debtors/{debtorId}/risk-profile
    Controller->>Repo: findByDebtorId(debtorId)
    Repo->>Redis: GET risk:profile:{debtorId}
    alt Cache Hit (p95 < 5ms)
        Redis-->>Repo: Cached JSON (limits, exposure, bureau snapshot)
    else Cache Miss
        Repo->>Postgres: SELECT * FROM debtor_risk_profiles WHERE debtor_id = :id
        Postgres-->>Repo: DebtorRiskProfile Entity
        Repo->>Redis: SETEX risk:profile:{debtorId} 3600 (JSON)
    end
    Repo-->>Controller: DebtorRiskProfile
    Controller-->>Caller: 200 OK (risk_band, credit_exposure, bureau_data)
```

---

### 2.3. Pre-Checkout Pricing Quotation
* **Endpoint:** `POST /internal/v1/risk/calculate-pricing`
* **Purpose:** Invoked by merchant front-ends and checkout widgets to dynamically display financing rates for different tenors (e.g., 30 vs 90 days) before order creation.
* **Detailed Operational Logic:**
  1. Ingests `debtor_id`, `gross_amount`, and optional duration parameters.
  2. Queries Redis for cached debtor risk band. If debtor is a first-time buyer without history, applies neutral baseline risk tier (`BBB`).
  3. Resolves merchant factoring contract terms (`MerchantPricingAgreementStore`).
  4. Evaluates requested payment tenors (14, 30, 60, 90, 120 days). Computes debtor annual interest rate, gross financing surcharge, and merchant factoring fee (disagio).
  5. **Guaranteed Zero Side-Effects:** No credit line reservations in Redis, no external credit bureau lookups, no database writes, and no Kafka domain events.
  6. Returns `200 OK` array of calculated financing terms for frontend widget rendering.
* **Success Response (`200 OK`):**
  ```json
  {
    "debtor_id": "deb-441092a-bc",
    "currency": "EUR",
    "gross_amount": "2380.00",
    "terms_options": [
      {
        "duration_days": 30,
        "debtor_annual_rate": "0.00",
        "financing_surcharge_gross": "0.00",
        "total_repayment_amount": "2380.00",
        "merchant_fee_percent": "2.15"
      },
      {
        "duration_days": 90,
        "debtor_annual_rate": "7.50",
        "financing_surcharge_gross": "44.01",
        "total_repayment_amount": "2424.01",
        "merchant_fee_percent": "3.10"
      }
    ]
  }
  ```

* **Service-Local Sequence Diagram (`POST /internal/v1/risk/calculate-pricing`):**

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Merchant Shop / Checkout Widget
    participant Controller as PricingQuotationRestController
    participant Engine as DynamicPricingEngine
    participant Redis as Redis 7 (Debtor Risk Cache)
    participant Policy as MerchantPricingAgreementStore

    Caller->>Controller: POST /internal/v1/risk/calculate-pricing (debtor_id, gross_amount)
    Controller->>Engine: calculateQuoteOptions(debtor_id, gross_amount)
    Engine->>Redis: GET risk:tier:{debtor_id}
    alt Debtor Risk Band Exists
        Redis-->>Engine: RiskBand (e.g. AA)
    else Debtor Unknown (First-Time Buyer)
        Redis-->>Engine: null (Assigns Baseline Tier BBB)
    end
    Engine->>Policy: getAgreement(merchant_id)
    Policy-->>Engine: Merchant Agreement (rates, allowed tenors)
    
    loop For each Duration (30, 60, 90, 120 days)
        Engine->>Engine: Calculate Debtor Interest & Surcharge
        Engine->>Engine: Calculate Merchant Factoring Disagio
    end
    Note over Engine: Zero Side-Effects (No Redis Locks, No DB Writes, No Bureau Inquiries)
    Engine-->>Controller: PricingOptionsResult
    Controller-->>Caller: 200 OK (terms_options array)
```

---

### 2.4. Manual Review Decision Override
* **Endpoint:** `POST /internal/v1/risk/reviews/{reviewId}/decision`
* **Purpose:** Executed by human risk underwriters in the Billie Back-Office Portal.
* **Detailed Operational Logic:**
  1. Human underwriter reviews high-value order or borderline case in Back-Office Portal.
  2. Submits decision payload (`APPROVED` or `DECLINED`, new `approved_credit_limit`, underwriter ID, and audit justification).
  3. Verifies review status in `manual_risk_reviews`. If already completed, returns `409 Conflict`.
  4. Executes PostgreSQL transaction:
     - Updates `manual_risk_reviews` status to `COMPLETED` and sets decided timestamp.
     - Updates `scoring_decisions` with final outcome.
     - If approved: creates or increases `total_credit_limit` on `debtor_risk_profiles`.
     - Inserts `order.approved` or `order.declined` event into `outbox_events`.
     - Commits transaction.
  5. If approved: updates Redis atomic credit limit counter.
  6. Transactional Outbox publisher reads event and pushes to Kafka topic `order-events` (picked up by Order Service and merchant webhook).
  7. Returns `200 OK`.
* **Request Body:**
  ```json
  {
    "decision": "APPROVED",
    "approved_credit_limit": "25000.00",
    "underwriter_id": "und_sarah_berlin",
    "justification": "Audited FY2025 financial statements verified with positive cash flow"
  }
  ```
* **Success Response (`200 OK`):**
  ```json
  {
    "review_id": "rev-33910-bc",
    "status": "COMPLETED",
    "decision": "APPROVED",
    "decided_at": "2026-11-02T20:15:00Z"
  }
  ```

* **Service-Local Sequence Diagram (`POST /internal/v1/risk/reviews/{id}/decision`):**

```mermaid
sequenceDiagram
    autonumber
    actor Underwriter as Human Risk Underwriter
    participant UI as Billie Back-Office Portal
    participant Controller as ManualReviewRestController
    participant Service as ManualReviewApplicationService
    participant Postgres as PostgreSQL 16 (Risk DB)
    participant Redis as Redis 7 (Exposure Ledger)
    participant Outbox as Transactional Outbox Scheduler
    participant Kafka as Apache Kafka (order-events)

    Underwriter->>UI: Reviews financial statements, clicks Approve
    UI->>Controller: POST /internal/v1/risk/reviews/{reviewId}/decision (decision: APPROVED, limit: 25000)
    Controller->>Service: processReviewDecision(command)
    
    rect rgb(240, 248, 255)
        Note over Service,Postgres: Atomic Database Update & Outbox Emission
        Service->>Postgres: BEGIN TRANSACTION
        Service->>Postgres: UPDATE manual_risk_reviews SET status = 'COMPLETED', decision = 'APPROVED'
        Service->>Postgres: UPDATE scoring_decisions SET decision = 'APPROVED'
        Service->>Postgres: UPDATE debtor_risk_profiles SET total_credit_limit = 25000.00
        Service->>Postgres: INSERT INTO outbox_events (event_type: 'order.approved')
        Service->>Postgres: COMMIT TRANSACTION
    end

    Service->>Redis: EVALSHA update_limit_and_reserve(debtor_id, limit, amount)
    Service-->>Controller: ReviewDecisionResult(COMPLETED)
    Controller-->>UI: 200 OK (status: COMPLETED)

    rect rgb(255, 250, 240)
        Note over Outbox,Kafka: Asynchronous Notification via Outbox
        Outbox->>Postgres: Poll PENDING outbox_events
        Outbox->>Kafka: Publish order.approved (order-events)
        Outbox->>Postgres: Mark outbox event PUBLISHED
    end
```

---

## 3. Asynchronous Messaging Contracts (Apache Kafka)

### 3.1. Inbound Events Consumed by `risk-decisioning-service`

#### A. `payment.reconciled` (from Settlement & Treasury Subdomain)
* **Topic:** `payment-events`
* **Partition Key:** `debtor_id`
* **Processing Logic:** Immediately decrements active credit exposure in Redis and PostgreSQL, releasing credit headroom for future buyer checkouts.
* **Detailed Execution Steps:**
  1. `KafkaPaymentListener` consumes message from `payment-events`.
  2. Extracts `debtor_id` and `reconciled_principal_amount`.
  3. Executes atomic Lua script in Redis (`decrement_exposure`):
     - `current_exposure = math.max(0.00, current_exposure - reconciled_amount)`
     - Restores available credit headroom.
  4. Updates PostgreSQL `debtor_risk_profiles` within database transaction:
     ```sql
     UPDATE debtor_risk_profiles 
     SET current_exposure = GREATEST(0.00, current_exposure - :reconciled_principal_amount),
         updated_at = NOW(),
         version = version + 1
     WHERE debtor_id = :debtor_id;
     ```
  5. Inserts event `debtor.credit_limit_updated` into `outbox_events`.
  6. Acknowledges Kafka offset (manual ack mode).
* **Payload Schema:**
  ```json
  {
    "event_id": "evt-771920",
    "event_type": "payment.reconciled",
    "timestamp": "2026-11-02T19:35:00Z",
    "claim_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "debtor_id": "deb-441092a-bc",
    "allocated_amounts": {
      "fees": "42.50",
      "interest": "18.30",
      "principal": "2380.00"
    },
    "reconciled_principal_amount": "2380.00",
    "currency": "EUR"
  }
  ```

* **Sequence Diagram (Processing `payment.reconciled`):**

```mermaid
sequenceDiagram
    autonumber
    participant Kafka as Apache Kafka (payment-events)
    participant Listener as KafkaPaymentListener
    participant Service as RepaymentReconciliationService
    participant Redis as Redis 7 (Atomic Ledger)
    participant Postgres as PostgreSQL 16 (Risk DB)
    participant Outbox as Transactional Outbox
    participant RiskTopic as Apache Kafka (risk-events)

    Kafka->>Listener: Consume payment.reconciled (debtor_id, principal: 2380.00)
    Listener->>Service: processRepayment(event)
    
    Service->>Redis: EVALSHA decrement_exposure(debtor_id, 2380.00)
    Redis-->>Service: Updated Exposure & Headroom (OK)

    rect rgb(240, 248, 255)
        Note over Service,Postgres: Database Sync & Outbox Emission
        Service->>Postgres: BEGIN TRANSACTION
        Service->>Postgres: UPDATE debtor_risk_profiles SET current_exposure = current_exposure - 2380.00
        Service->>Postgres: INSERT INTO outbox_events (event_type: 'debtor.credit_limit_updated')
        Service->>Postgres: COMMIT TRANSACTION
    end

    Listener->>Kafka: Commit Offset (Manual Acknowledgment)

    opt Asynchronous Outbox Dispatch
        Outbox->>Postgres: Poll PENDING outbox_events
        Outbox->>RiskTopic: Publish debtor.credit_limit_updated
        Outbox->>Postgres: Mark event PUBLISHED
    end
```

#### B. `dca.escalated` (from Dunning & Collections Subdomain)
* **Topic:** `dunning-events`
* **Partition Key:** `debtor_id`
* **Processing Logic:** When a delinquent debt reaches Day 28 and is escalated to external debt collection, this event triggers permanent debtor blacklisting and credit limit freeze.
* **Detailed Execution Steps:**
  1. `KafkaDunningListener` consumes message from `dunning-events`.
  2. Invokes `DebtorBlacklistService.escalateToDca(debtor_id, claim_id, dca_partner)`.
  3. Executes atomic Redis script:
     - Sets `is_blacklisted = true`.
     - Freezes `available_credit_limit = 0.00`.
  4. Updates PostgreSQL `debtor_risk_profiles`:
     ```sql
     UPDATE debtor_risk_profiles 
     SET is_blacklisted = TRUE,
         blacklist_reason = 'DCA_ESCALATION_' || :dca_partner,
         blacklisted_at = NOW(),
         updated_at = NOW(),
         version = version + 1
     WHERE debtor_id = :debtor_id;
     ```
  5. Inserts event `debtor.blacklisted` into `outbox_events`.
  6. Subsequent checkouts across all merchants for this debtor will immediately fail with `risk_policy`.
* **Payload Schema:**
  ```json
  {
    "event_id": "evt-881921",
    "event_type": "dca.escalated",
    "timestamp": "2026-11-02T19:40:00Z",
    "claim_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "debtor_id": "deb-441092a-bc",
    "merchant_id": "mer-00129",
    "outstanding_balance": "2440.80",
    "dca_partner": "COEO_INKASSO_GMBH"
  }
  ```

* **Sequence Diagram (Processing `dca.escalated`):**

```mermaid
sequenceDiagram
    autonumber
    participant Kafka as Apache Kafka (dunning-events)
    participant Listener as KafkaDunningListener
    participant Service as DebtorBlacklistService
    participant Redis as Redis 7 (Exposure & Blacklist)
    participant Postgres as PostgreSQL 16 (Risk DB)
    participant Outbox as Transactional Outbox
    participant RiskTopic as Apache Kafka (risk-events)

    Kafka->>Listener: Consume dca.escalated (debtor_id, dca_partner: COEO)
    Listener->>Service: blacklistDebtorOnDca(event)
    
    Service->>Redis: EVALSHA freeze_and_blacklist(debtor_id, 'DCA_ESCALATION')
    Redis-->>Service: Locked (Credit line frozen to 0.00)

    rect rgb(240, 248, 255)
        Note over Service,Postgres: Database Update & Audit Log
        Service->>Postgres: BEGIN TRANSACTION
        Service->>Postgres: UPDATE debtor_risk_profiles SET is_blacklisted = true, blacklisted_at = NOW()
        Service->>Postgres: INSERT INTO outbox_events (event_type: 'debtor.blacklisted')
        Service->>Postgres: COMMIT TRANSACTION
    end

    Listener->>Kafka: Commit Offset (Manual Acknowledgment)

    opt Asynchronous Outbox Dispatch
        Outbox->>Postgres: Poll PENDING outbox_events
        Outbox->>RiskTopic: Publish debtor.blacklisted
        Outbox->>Postgres: Mark event PUBLISHED
    end
```

#### C. `debtor.sanction_flagged` (from Debtor Master Data Subdomain)
* **Topic:** `debtor-master-events`
* **Partition Key:** `debtor_id`
* **Processing Logic:** If a daily batch watchlist re-check in Master Data detects a counterparty match against EU/OFAC lists, freeze debtor credit lines instantly.
* **Detailed Execution Steps:**
  1. `KafkaDebtorMasterListener` consumes `debtor.sanction_flagged`.
  2. Invokes `SanctionsEnforcementService.enforceSanctionLock(debtor_id)`.
  3. Purges Redis debtor profile cache to prevent cached approvals.
  4. Atomically marks debtor as sanctioned and blacklisted in Redis and PostgreSQL:
     ```sql
     UPDATE debtor_risk_profiles 
     SET is_blacklisted = TRUE,
         blacklist_reason = 'SANCTION_WATCHLIST_MATCH',
         blacklisted_at = NOW(),
         total_credit_limit = 0.00,
         updated_at = NOW()
     WHERE debtor_id = :debtor_id;
     ```
  5. Inserts `debtor.sanction_locked` into `outbox_events`.
* **Payload Schema:**
  ```json
  {
    "event_id": "evt-991204",
    "event_type": "debtor.sanction_flagged",
    "timestamp": "2026-11-02T02:15:00Z",
    "debtor_id": "deb-441092a-bc",
    "match_source": "EU_CFSP_WATCHLIST",
    "kyb_status": "SANCTION_BLOCKED"
  }
  ```

* **Sequence Diagram (Processing `debtor.sanction_flagged`):**

```mermaid
sequenceDiagram
    autonumber
    participant Kafka as Apache Kafka (debtor-master-events)
    participant Listener as KafkaDebtorMasterListener
    participant Service as SanctionsEnforcementService
    participant Redis as Redis 7 (Cache & Blacklist)
    participant Postgres as PostgreSQL 16 (Risk DB)
    participant Outbox as Transactional Outbox
    participant RiskTopic as Apache Kafka (risk-events)

    Kafka->>Listener: Consume debtor.sanction_flagged (debtor_id, match: EU_CFSP)
    Listener->>Service: lockSanctionedDebtor(event)
    
    Service->>Redis: DEL risk:profile:{debtor_id} (Purge Cache)
    Service->>Redis: EVALSHA freeze_credit_line(debtor_id, 'SANCTION_BLOCKED')
    Redis-->>Service: OK (Limit 0.00, Blacklisted)

    rect rgb(240, 248, 255)
        Note over Service,Postgres: Database Sanction Freeze
        Service->>Postgres: BEGIN TRANSACTION
        Service->>Postgres: UPDATE debtor_risk_profiles SET is_blacklisted = true, total_credit_limit = 0.00
        Service->>Postgres: INSERT INTO outbox_events (event_type: 'debtor.sanction_locked')
        Service->>Postgres: COMMIT TRANSACTION
    end

    Listener->>Kafka: Commit Offset (Manual Acknowledgment)

    opt Asynchronous Outbox Dispatch
        Outbox->>Postgres: Poll PENDING outbox_events
        Outbox->>RiskTopic: Publish debtor.sanction_locked
        Outbox->>Postgres: Mark event PUBLISHED
    end
```

---

### 3.2. Outbound Events Published by `risk-decisioning-service`

All outbound events are persisted to the `outbox_events` table within the active database transaction to guarantee **at-least-once** delivery via the Transactional Outbox pattern.

#### A. `risk.score_evaluated`
* **Topic:** `risk-events`
* **Partition Key:** `debtor_id`
* **Payload Schema:**
  ```json
  {
    "event_id": "evt-559102",
    "event_type": "risk.score_evaluated",
    "timestamp": "2026-11-02T19:50:00Z",
    "scoring_id": "sc-9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "merchant_id": "mer-00129",
    "debtor_id": "deb-441092a-bc",
    "decision": "APPROVED",
    "credit_exposure": {
      "requested_amount": "2380.00",
      "total_credit_limit": "15000.00",
      "new_exposure": "4250.00",
      "available_headroom": "10750.00"
    },
    "pricing_quote": {
      "quote_id": "quo-881920-aa",
      "debtor_interest_rate_annual": "0.00",
      "contractual_interest_margin_percent": "9.00",
      "merchant_factoring_fee_percent": "2.15",
      "payment_duration_days": 30
    },
    "model_version": "catboost_b2b_v2.4",
    "pd_score": 0.0142
  }
  ```

#### B. `debtor.credit_limit_updated`
* **Topic:** `risk-events`
* **Partition Key:** `debtor_id`
* **Payload:** Contains updated `total_credit_limit`, `current_exposure`, and `available_credit_limit`.

---

## 4. Intra-Subdomain & External Integration Contracts

### 4.1. Protobuf gRPC Contract (`credit_scoring.proto`)
The Java service communicates with the Python ML model server via HTTP/2 Protobuf over a persistent connection pool.

```protobuf
syntax = "proto3";

package com.billie.risk.ml.v1;

option java_multiple_files = true;
option java_package = "com.billie.risk.infrastructure.grpc";
option java_outer_classname = "CreditScoringProto";

service CreditScoringService {
  rpc PredictDefault (ScoringFeatureVector) returns (ScoringPrediction);
}

message ScoringFeatureVector {
  string scoring_id = 1;
  string debtor_id = 2;
  string merchant_id = 3;
  
  // Debtor Firmographics
  int32 company_age_months = 4;
  string legal_form = 5;               // e.g. "GMBH", "AG", "UG", "EK"
  string nace_industry_code = 6;       // e.g. "46.51" (Wholesale of computers)
  int32 registered_capital_eur = 7;
  
  // Credit Bureau Metrics
  int32 crefo_score = 8;               // 100 to 600 (Creditreform)
  int32 dnb_failure_score = 9;         // 1 to 100 (Dun & Bradstreet)
  bool has_negative_markers = 10;
  
  // Billie Historical Interaction & Exposure
  int32 historical_orders_count = 11;
  double historical_gmv_eur = 12;
  int32 completed_on_time_invoices = 13;
  int32 dunning_escalations_count = 14;
  double current_active_exposure_eur = 15;
  
  // Transaction & Order Specifics
  double requested_amount_eur = 16;
  int32 payment_duration_days = 17;    // 14, 30, 60, 90, 120
  string basket_category = 18;
  
  // Behavioral Telemetry & Velocity
  int32 distinct_merchants_30d = 19;
  int32 checkout_attempts_24h = 20;
  bool is_vpn_or_proxy = 21;
}

message ScoringPrediction {
  string scoring_id = 1;
  double probability_of_default = 2;   // Probability [0.0, 1.0]
  string risk_band = 3;                // "AAA", "AA", "A", "BBB", "BB", "B", "CCC", "D"
  string model_version = 4;            // e.g. "catboost_b2b_v2.4_sha256_9a"
  int64 inference_time_micros = 5;
  map<string, double> feature_attributions = 6; // SHAP values for top features
}
```

---

### 4.2. External Credit Bureau Integration: Creditreform (CrediCONNECT REST API)
* **Integration Strategy:** In-process HTTP client with **Resilience4j Circuit Breaker** and Redis 24-hour cache.
* **Endpoint:** `POST https://api.creditreform.de/v2/assessments`
* **Request Payload:**
  ```json
  {
    "company_identification": {
      "crefo_id": "1029481029",
      "registration_number": "HRB 192841",
      "court": "Charlottenburg",
      "company_name": "TechSupply Solutions GmbH",
      "address": {
        "street": "Friedrichstraße 120",
        "postal_code": "10117",
        "city": "Berlin",
        "country": "DEU"
      }
    },
    "product_type": "RISIKOCHECK_PRO",
    "reason_for_inquiry": "CREDIT_DECISION_COMMERCIAL"
  }
  ```
* **Response Payload:**
  ```json
  {
    "crefo_score": 182,
    "rating_index": "GUT",
    "credit_limit_recommendation_eur": 50000.00,
    "negative_indicators": [],
    "solvency_status": "SOLVENT",
    "insolvency_proceedings": false
  }
  ```
* **Resilience4j Circuit Breaker Configuration:**
  ```yaml
  resilience4j.circuitbreaker:
    instances:
      creditreformBureau:
        slidingWindowSize: 50
        failureRateThreshold: 50.0
        slowCallRateThreshold: 75.0
        slowCallDurationThreshold: 400ms
        waitDurationInOpenState: 15s
        fallbackMethod: fallbackBureauScore
  ```
* **Degraded Fallback Logic (`fallbackBureauScore`):** If Creditreform times out (>400 ms) or enters OPEN state, the service queries the local Redis cache. If no cached report exists, it activates **Conservative Cold Underwriting Rules** (caps maximum first-time transaction amount to €1,500.00 and requires minimum company registration age > 24 months).

---

## 5. Core Financial & Algorithmic Engines


> [!danger]
> This part has not been reviewed yet. 


### 5.1. Real-Time Credit Limit Assignment Algorithm
Upon successful scoring of a corporate debtor, Billie assigns an initial or updated revolving credit limit ($CL$):

$$CL = \min \left( CL_{\max}, \, \text{Estimated Monthly Turnover} \times \omega \times \Phi(PD) \right)$$

Where:
* $CL_{\max}$: Global maximum exposure cap for un-audited counterparties (€50,000.00).
* $\omega$: Industry risk weighting coefficient (e.g., Wholesale IT = 0.35, Construction = 0.15).
* $\Phi(PD)$: Solvency decay multiplier derived from CatBoost default probability:
  $$\Phi(PD) = \max \left( 0.0, \, 1 - \frac{PD}{0.05} \right)$$
  *(Counterparties with $PD \ge 5.0\%$ receive $CL = 0.00$ and are declined).*

---

### 5.2. Atomic Exposure Ledger (Redis Distributed Script)
To guarantee zero double-spending during rapid, concurrent checkouts across multiple merchant stores, credit checks and reservations are executed atomically inside Redis using a custom Lua script:

```lua
-- check_and_reserve_exposure.lua
-- KEYS[1]: exposure_key (e.g. "debtor:exposure:deb-441092a-bc")
-- ARGV[1]: requested_amount (cents)
-- ARGV[2]: total_credit_limit (cents)
-- ARGV[3]: reservation_ttl_seconds (e.g. 900 for 15-minute checkout lock)

local current_exposure = tonumber(redis.call('GET', KEYS[1]) or '0')
local requested_amount = tonumber(ARGV[1])
local credit_limit = tonumber(ARGV[2])

if (current_exposure + requested_amount) <= credit_limit then
    local new_exposure = current_exposure + requested_amount
    redis.call('SET', KEYS[1], tostring(new_exposure))
    return {1, new_exposure, credit_limit - new_exposure} -- Success: 1, new_exp, available
else
    return {0, current_exposure, credit_limit - current_exposure} -- Rejected: 0, current_exp, available
end
```


> [!danger]
> Check the deduplication logic, whether it should belong here

---

### 5.3. Dynamic Risk-Based Invoice Pricing & Debtor Interest Engine
Billie prices risk dynamically per invoice, rather than using a static, rigid interest rate:

#### 1. Debtor-Facing Financing Interest Rate (Tenor Pricing):
For standard 30-day terms, buyers enjoy interest-free BNPL ($0.00\%$), subsidized by the merchant take-rate. For extended tenors (60, 90, 120 days), Billie applies a risk-graded interest rate tailored to the debtor's default probability ($PD$):

$$\text{Debtor Effective Annual Rate} = R_{\text{refi}} + \text{Risk Premium}(PD) + \text{Tenor Surcharge}(\Delta t)$$

$$\text{Financing Surcharge Amount} = \text{Principal Gross} \times \frac{\text{Debtor Effective Annual Rate}}{365} \times \text{Tenor Days}$$

* $R_{\text{refi}}$: Billie's marginal debt facility refinancing cost (e.g., 4.25%).
* $\text{Risk Premium}(PD)$: Dynamic margin scaled by CatBoost risk band (AA: +1.50%, BBB: +3.75%, BB: +6.00%).
* $\text{Tenor Surcharge}(\Delta t)$: Term liquidity premium (+0.50% for 60d, +1.25% for 90d, +2.00% for 120d).

#### 2. Contractual Late Payment Dunning Margin:
* **Enterprise Custom Override:** If the merchant contract includes a specialized customer-relationship policy, the late dunning margin is set according to the agreement (e.g., $0.00\%$ or $+3.00\%$).
* **Statutory German Baseline Fallback:** If unspecified, defaults to **German BGB § 288 Abs. 2** ($\text{Base Rate} + 9.00\%$).
* The calculated margin is emitted in the `pricing_quote` and stored in the invoice claim for execution by the Dunning Engine.

#### 3. Dynamic Merchant Factoring Fee (Take-Rate / Disagio):
Deducted by the Settlement & Treasury service upon capture:

$$\text{Merchant Factoring Fee \%} = \text{Base Fee}_{\text{Merchant Tier}} + \text{Loss Allowance}(PD) + \text{Term Surcharge}(\Delta t)$$

* For high-volume Tier-1 merchants: base fee ~1.50%.
* For standard merchants with higher portfolio risk: up to 3.80% – 4.50%.

---

### 5.4. Fraud Velocity Screening Algorithm
The service tracks multi-merchant order velocity inside sliding time windows in Redis:
* **Bust-Out Rule:** If a single debtor attempts purchases across $\ge 3$ distinct merchants within 60 minutes, or exceeds 200% of their average historical monthly volume in a single day, the transaction is diverted to state `WAITING` for manual human fraud review.
* **Device Telemetry Match:** If an IP address originates from a known data-center VPN or TOR exit node, automated scoring is automatically declined (`decline_reason = risk_policy`).

---

## 6. Persistence Schema & PostgreSQL 16 Flyway DDL

```sql
-- V1__create_risk_decisioning_schema.sql

-- 1. Debtor Risk Profiles & Headroom
CREATE TABLE debtor_risk_profiles (
    debtor_id UUID PRIMARY KEY,
    risk_band VARCHAR(10) NOT NULL, -- 'AAA', 'AA', 'A', 'BBB', 'BB', 'B', 'CCC', 'D'
    total_credit_limit NUMERIC(15, 2) NOT NULL DEFAULT 0.00,
    current_exposure NUMERIC(15, 2) NOT NULL DEFAULT 0.00,
    currency VARCHAR(3) NOT NULL DEFAULT 'EUR',
    
    -- Status & Controls
    is_blacklisted BOOLEAN NOT NULL DEFAULT FALSE,
    blacklist_reason VARCHAR(255),
    blacklisted_at TIMESTAMPTZ,
    
    -- External Bureau Snapshots
    crefo_score INT,
    dnb_failure_score INT,
    bureau_cached_until TIMESTAMPTZ,
    
    -- Technical
    version BIGINT NOT NULL DEFAULT 0,
    last_scored_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_exposure_limit CHECK (current_exposure >= 0.00)
);

CREATE INDEX idx_debtor_risk_exposure ON debtor_risk_profiles (debtor_id, is_blacklisted);

-- 2. Immutable Scoring Audit Log
CREATE TABLE scoring_decisions (
    decision_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL,
    merchant_id UUID NOT NULL,
    debtor_id UUID NOT NULL REFERENCES debtor_risk_profiles(debtor_id),
    
    -- Evaluation Output
    decision VARCHAR(20) NOT NULL, -- 'APPROVED', 'DECLINED', 'WAITING'
    decline_reason VARCHAR(50),
    probability_of_default NUMERIC(6, 5) NOT NULL,
    model_version VARCHAR(50) NOT NULL,
    
    -- Financial Request
    requested_amount NUMERIC(15, 2) NOT NULL,
    payment_duration_days INT NOT NULL,
    currency VARCHAR(3) NOT NULL DEFAULT 'EUR',
    
    -- ML & Firmographic Feature Snapshots
    feature_snapshots JSONB NOT NULL,
    telemetry_snapshots JSONB NOT NULL,
    
    evaluated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_scoring_decisions_order ON scoring_decisions (order_id);
CREATE INDEX idx_scoring_decisions_debtor_date ON scoring_decisions (debtor_id, evaluated_at DESC);

-- 3. Dynamic Pricing Quotes
CREATE TABLE invoice_pricing_quotes (
    quote_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    decision_id UUID NOT NULL REFERENCES scoring_decisions(decision_id),
    order_id UUID NOT NULL UNIQUE,
    debtor_id UUID NOT NULL,
    merchant_id UUID NOT NULL,
    
    -- Dynamic Pricing Results
    payment_duration_days INT NOT NULL,
    debtor_interest_rate_annual NUMERIC(5, 4) NOT NULL DEFAULT 0.0000,
    contractual_interest_margin_percent NUMERIC(5, 4) NOT NULL DEFAULT 0.0900,
    financing_fee_gross NUMERIC(15, 2) NOT NULL DEFAULT 0.00,
    merchant_factoring_fee_percent NUMERIC(5, 4) NOT NULL,
    currency VARCHAR(3) NOT NULL DEFAULT 'EUR',
    
    valid_until TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Manual Underwriter Review Queue
CREATE TABLE manual_risk_reviews (
    review_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL UNIQUE,
    debtor_id UUID NOT NULL REFERENCES debtor_risk_profiles(debtor_id),
    scoring_id UUID NOT NULL REFERENCES scoring_decisions(decision_id),
    
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- 'PENDING', 'APPROVED', 'DECLINED'
    assigned_underwriter_id VARCHAR(100),
    review_reason VARCHAR(100) NOT NULL,
    underwriter_notes TEXT,
    
    decided_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_manual_reviews_status ON manual_risk_reviews (status, created_at ASC);

-- 5. Transactional Outbox Table
CREATE TABLE outbox_events (
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(50) NOT NULL,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    topic VARCHAR(100) NOT NULL,
    partition_key VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- 'PENDING', 'PUBLISHED', 'FAILED'
    retry_count INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);

CREATE INDEX idx_risk_outbox_unprocessed 
ON outbox_events (created_at ASC) 
WHERE status = 'PENDING';
```

---

## 7. Hexagonal / Clean Architecture Project Structure

Implemented in **Java 17** with **Spring Boot 3.3**, strict ports-and-adapters architecture:

```
risk-decisioning-service/
├── src/
│   ├── main/
│   │   ├── java/com/billie/risk/
│   │   │   ├── domain/
│   │   │   │   ├── model/
│   │   │   │   │   ├── DebtorRiskProfileAggregate.java
│   │   │   │   │   ├── ScoringDecision.java
│   │   │   │   │   ├── InvoicePricingQuote.java
│   │   │   │   │   ├── CreditExposure.java
│   │   │   │   │   ├── RiskBand.java
│   │   │   │   │   └── DeclineReason.java
│   │   │   │   ├── service/
│   │   │   │   │   ├── DynamicPricingEngine.java
│   │   │   │   │   ├── CreditLimitCalculator.java
│   │   │   │   │   └── FraudVelocityEvaluator.java
│   │   │   │   └── port/
│   │   │   │       ├── in/
│   │   │   │       │   ├── EvaluateRiskUseCase.java
│   │   │   │       │   ├── CalculatePricingUseCase.java
│   │   │   │       │   ├── ReconcileRepaymentUseCase.java
│   │   │   │       │   └── ManualReviewUseCase.java
│   │   │   │       └── out/
│   │   │   │           ├── DebtorRiskProfileRepositoryPort.java
│   │   │   │           ├── AtomicExposureLedgerPort.java
│   │   │   │           ├── MlInferencePort.java
│   │   │   │           ├── CreditBureauPort.java
│   │   │   │           └── RiskEventPublisherPort.java
│   │   │   ├── application/
│   │   │   │   ├── service/
│   │   │   │   │   ├── RiskEvaluationApplicationService.java
│   │   │   │   │   └── ManualReviewApplicationService.java
│   │   │   │   └── dto/
│   │   │   │       ├── RiskEvaluationCommand.java
│   │   │   │       └── PricingQuoteResult.java
│   │   │   └── infrastructure/
│   │   │       ├── adapter/
│   │   │       │   ├── in/
│   │   │       │   │   ├── rest/
│   │   │       │   │   │   ├── RiskEvaluationRestController.java
│   │   │       │   │   │   └── ManualReviewRestController.java
│   │   │       │   │   └── kafka/
│   │   │       │   │       ├── PaymentReconciledKafkaConsumer.java
│   │   │       │   │       ├── DcaEscalatedKafkaConsumer.java
│   │   │       │   │       └── SanctionFlaggedKafkaConsumer.java
│   │   │       │   └── out/
│   │   │       │       ├── redis/
│   │   │       │       │   ├── RedisAtomicExposureAdapter.java
│   │   │       │       │   └── LuaScriptConfiguration.java
│   │   │       │       ├── grpc/
│   │   │       │       │   ├── RiskMlClientGrpcAdapter.java
│   │   │       │       │   └── GrpcClientChannelConfig.java
│   │   │       │       ├── bureau/
│   │   │       │       │   ├── CreditreformBureauAdapter.java
│   │   │       │       │   ├── DunAndBradstreetAdapter.java
│   │   │       │       │   └── BureauCircuitBreakerConfig.java
│   │   │       │       ├── persistence/
│   │   │       │       │   ├── DebtorRiskProfileJpaEntity.java
│   │   │       │       │   ├── ScoringDecisionJpaEntity.java
│   │   │       │       │   └── SpringDataRiskRepositories.java
│   │   │       │       └── kafka/
│   │   │       │           ├── TransactionalOutboxScheduler.java
│   │   │       │           └── KafkaRiskEventPublisherAdapter.java
│   │   │       └── config/
│   │   │           ├── SecurityConfig.java
│   │   │           └── MetricsConfig.java
│   │   └── resources/
│   │       ├── db/migration/
│   │       │   └── V1__create_risk_decisioning_schema.sql
│   │       ├── lua/
│   │       │   └── check_and_reserve_exposure.lua
│   │       └── application.yml
│   └── proto/
│       └── credit_scoring.proto
└── pom.xml
```
