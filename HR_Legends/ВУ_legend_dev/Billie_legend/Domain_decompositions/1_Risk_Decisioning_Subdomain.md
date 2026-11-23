# Subdomain Definition Document (SDD-01)
## Risk Decisioning & AI Underwriting Subdomain (Core Domain)

**Classification:** Core Subdomain (Proprietary Competitive Advantage)  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Domain_decompositions\1_Risk_Decisioning_Subdomain.md`  
**Reference SDD:** [`Billie_B2B_BNPL_SDD.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Billie_B2B_BNPL_SDD.md)  

---

## 1. Subdomain Scope & Strategic Role

The **Risk Decisioning & AI Underwriting** subdomain is the core financial engine of Billie. Because Billie guarantees **100% absorption of default and fraud risk** and pays merchants upfront, this subdomain evaluates creditworthiness in real time during checkout (<800 ms) with minimal false positives and near-zero fraud penetration.

Furthermore, this subdomain is responsible for **Dynamic Risk-Based Pricing & Debtor Interest Rate Calculation**: it calculates the exact, risk-adjusted interest rate and financing fee for a specific invoice for a specific corporate client (Debtor), as well as the dynamic merchant factoring discount fee and the contractual dunning margin forwarded to the Dunning Engine.

### Architectural Organization: Two Specialized Microservices
To balance high-reliability financial orchestration with agile data science iteration, this subdomain is divided into **two specialized deployable microservices**:
1. **`Risk Decisioning Service` (Java 17 / Spring Boot 3):**
   * Orchestrates the business rules, credit limit enforcement, and financial exposure ledger.
   * Manages in-process credit bureau integrations (Creditreform, Dun & Bradstreet) with Resilience4j circuit breakers and Redis caching.
   * Assembles raw data into mathematical feature vectors and coordinates the final business decision.
   * **Dynamic Pricing Engine:** Calculates the risk-adjusted interest rate, financing surcharges, and contractual dunning margins for each debtor and invoice tenor (14–120 days), alongside the merchant factoring fee.
2. **`Risk ML Scoring Service` (Python 3.11 / FastAPI or Triton Inference Server):**
   * Dedicated high-performance model serving microservice maintained by the Data Science team.
   * Hosts production gradient-boosted decision tree models (CatBoost / XGBoost / LightGBM) optimized for tabular credit risk.
   * Scales independently on compute-optimized Kubernetes nodes and communicates with the Java service over low-latency **gRPC** (<4 ms).

> [!NOTE]
> **Pre-Condition on Sanctions & Compliance:**  
> International sanctions screening (OFAC, EU Sanctions, PEP) is handled upstream by the **Debtor Master Data Service**. If a company is sanctioned, the transaction is rejected immediately. The Risk Decisioning Subdomain evaluates **only legally cleared counterparties**.

---

## 2. C4 Service-Level Architecture Diagram (Container Level)

```mermaid
C4Container
    title Container Diagram - Risk Decisioning Subdomain (Service Level)

    Container_Ext(order_service, "Order & Capture Service", "Java / Spring Boot", "Orchestrates orders & captures")
    Container_Ext(debtor_master_service, "Debtor Master Data Service", "Kotlin / Spring Boot", "Verified company registry & KYB")
    System_Ext(bureau_ext, "External Credit Bureaus", "Creditreform, Dun & Bradstreet, Schufa")
    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event backbone")

    Container_Boundary(risk_subdomain, "Risk Decisioning Bounded Context") {
        Container(risk_service, "Risk Decisioning Service", "Java 17 / Spring Boot 3", "Orchestrates scoring workflows, calculates risk-adjusted interest rates & fees for debtor/invoice, enforces credit limits in Redis/PostgreSQL, handles bureau integrations, and publishes Kafka events")
        Container(ml_service, "Risk ML Scoring Service", "Python 3.11 / FastAPI / Triton", "Serves trained CatBoost/XGBoost default prediction models; scales independently on compute nodes")
        ContainerDb(risk_db, "Risk DB", "PostgreSQL", "Debtor risk profiles, scoring decisions, exposure ledgers, manual review logs")
        ContainerDb(risk_cache, "Risk Cache", "Redis 7", "Atomic debtor exposure counters, bureau report cache (24h TTL)")
    }

    Rel(order_service, risk_service, "1. Synchronous scoring request (POST /internal/v1/risk/evaluate)", "Internal REST (Connect: 100ms, Read: 800ms, Fallback: WAITING)")
    Rel(risk_service, debtor_master_service, "2. Fetches verified company profile (legal form, age)", "Internal REST / Cache")
    
    Rel(risk_service, bureau_ext, "3. Queries external bureau (in-process client with Circuit Breaker)", "HTTPS / JSON")
    Rel(risk_service, risk_cache, "Reads/writes bureau cache & atomic exposure counters", "Redis Protocol")
    Rel(risk_service, ml_service, "4. Evaluates feature vector (Inference)", "gRPC / Protobuf (<4ms)")
    Rel(risk_service, risk_db, "5. Persists scoring decision & audit trail", "JPA / PostgreSQL")
    
    Rel(risk_service, kafka, "Publishes risk events (risk.score_evaluated)", "Kafka TLS")
    Rel(kafka, risk_service, "Consumes payment events (payment.reconciled) to restore credit limit", "Kafka TLS")
    Rel(kafka, risk_service, "Consumes dunning events (dca.escalated) to blacklist debtor", "Kafka TLS")
    Rel(kafka, risk_service, "Consumes debtor events (debtor.sanction_flagged) to freeze credit line", "Kafka TLS")
```

---

## 3. Communication Channels & Protocols

### 3.1. Inbound Channels
| Channel Type | Protocol / Technology | Sender Domain | Purpose / Payload | SLA / Performance Target |
| :--- | :--- | :--- | :--- | :--- |
| **Sync API** | Internal REST (`POST /internal/v1/risk/evaluate`) | Order & Capture Subdomain | Synchronous scoring & dynamic pricing during checkout. Timeouts: Connect 100 ms, Read 800 ms, Circuit Breaker 1200 ms with fallback to `waiting`. (gRPC reserved for future optimization). | p95 < 800 ms, p99 < 1200 ms |
| **Sync API** | Internal REST (`GET /internal/v1/debtors/{debtorId}/risk-profile`) | Order / Back-Office | Retrieves credit limit, current exposure, risk rating, and blacklist status. | p95 < 50 ms (Redis cached) |
| **Sync API** | Internal REST (`POST /internal/v1/risk/reviews/{id}/decision`) | Back-Office (Underwriters) | Manual review approval/rejection (`order_approved` / `order_declined`). | Human operator SLA (< 2 hours) |
| **Async Topic** | Kafka Topic: `payment-events` | Settlement & Treasury | Event `payment.reconciled`: restores debtor available credit limit in real time. | Near-real-time (< 2 seconds) |
| **Async Topic** | Kafka Topic: `dunning-events` | Dunning & Collections | Event `dca.escalated`: immediately blacklists debtor and freezes credit line. | Immediate (< 1 second) |
| **Async Topic** | Kafka Topic: `debtor-master-events` | Debtor Master Data | Event `debtor.sanction_flagged`: freezes debtor line if newly sanctioned in batch check. | Immediate (< 1 second) |

### 3.2. Intra-Subdomain Channels (Java Service <-> Python ML Service)
| Channel Type      | Protocol / Technology                                   | Sender / Receiver                                   | Purpose / Payload                                                                                                  | SLA / Performance Target |
| :---------------- | :------------------------------------------------------ | :-------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :----------------------- |
| **Internal gRPC** | HTTP/2 Protobuf (`CreditScoringService/PredictDefault`) | Risk Decisioning Service -> Risk ML Scoring Service | Transmits compiled feature vector (35+ dimensions); returns Probability of Default (`pd_score`) and model version. | p95 < 4 ms, p99 < 10 ms  |

### 3.3. Outbound Channels
| Channel Type    | Protocol / Technology      | Receiver Domain                     | Purpose / Payload                                                                  | Guarantee                                    |
| :-------------- | :------------------------- | :---------------------------------- | :--------------------------------------------------------------------------------- | :------------------------------------------- |
| **Sync Client** | In-process HTTPS / REST    | External Credit Bureaus             | Queries Creditreform, Dun & Bradstreet, Schufa APIs.                               | Resilience4j circuit breaker (400ms timeout) |
| **Sync Client** | Internal REST / Cache      | Debtor Master Data Domain           | Resolves verified company structure and incorporation date.                        | In-memory / cached                           |
| **Async Topic** | Kafka Topic: `risk-events` | Order Subdomain, Treasury Subdomain | Event `risk.score_evaluated`, `debtor.credit_limit_updated`, `debtor.blacklisted`. | At-least-once (Transactional Outbox)         |

---

## 4. Decomposition into Service-Level Use Cases (API Endpoints & Handlers)

### SUC-RD-01: Real-Time Checkout Risk & Credit Limit Evaluation
* **Trigger:** Order Subdomain receives checkout widget confirmation or back-end M2M order.
* **Service Endpoint:** `POST /internal/v1/risk/evaluate`
* **Service Execution Pipeline:**
  1. **Debtor Profile Lookup:** `risk_service` queries `risk_cache` for existing `DebtorRiskProfile`. If missing, fetches company age and legal form from Debtor Master Data.
  2. **Bureau Data Fetching:** In-process bureau client checks Redis cache (24h TTL); if missed, executes parallel bureau call (400ms hard timeout).
  3. **Exposure Check:** Atomic check in Redis: `(current_exposure + requested_amount) <= total_credit_limit`. If exceeded, terminates immediately with `debtor_limit_exceeded`.
  4. **Feature Engineering:** Compiles 35+ numerical and categorical features (debtor age, industry code, bureau score index, order basket total, repayment history).
  5. **ML gRPC Inference:** Calls `Risk ML Scoring Service` over gRPC (`PredictDefault(FeatureVector)`):
     - Python service executes CatBoost model inference in <4 ms.
     - Returns default probability `pd_score: 0.018` (1.8% risk).
  6. **Business Rule Engine:** Combines `pd_score` with hard rules (fraud thresholds, country policies).
  7. **Dynamic Risk-Based Pricing & Debtor Interest Calculation (`DynamicPricingEngine`):**
     - Evaluates debtor risk rating ($PD$), requested invoice amount, payment duration/tenor (14–120 days), and merchant pricing contract.
     - Computes the **Debtor Interest Rate / Financing Surcharge** specific to this debtor and invoice (e.g. 0.00% for standard 30-day term; risk-graded annual interest for extended 60–120 day terms).
     - Calculates the **Contractual Dunning Margin** (e.g. 9.00% statutory fallback or negotiated enterprise override) forwarded to Dunning Engine.
     - Calculates the **Merchant Factoring Take-Rate** (e.g. 2.15% disagio) forwarded to Treasury for payout deduction.
  8. **Decision & Pricing Output:**
     - `APPROVED`: Risk score meets threshold, credit limit is sufficient, and pricing quote is generated.
     - `DECLINED`: Fails risk score or limit exceeded.
     - `WAITING`: Borderline score requiring manual human underwriter review.
* **Payload Specification:**
  ```json
  // POST /internal/v1/risk/evaluate
  {
    "order_id": "ord-8839120",
    "merchant_id": "mer-00129",
    "debtor_id": "deb-441092a-bc",
    "requested_amount": { "currency": "EUR", "gross": "4250.00" },
    "payment_duration_days": 30
  }
  // Response
  {
    "decision": "APPROVED",
    "scoring_id": "sc-99812-ad",
    "model_version": "catboost_b2b_v2.4",
    "approved_credit_limit": "15000.00",
    "current_exposure": "4250.00",
    "available_credit_limit": "10750.00",
    "pricing_quote": {
      "debtor_interest_rate_annual": "0.00",
      "contractual_interest_margin_percent": "9.00",
      "financing_fee_gross": "0.00",
      "merchant_factoring_fee_percent": "2.15",
      "payment_term_days": 30,
      "currency": "EUR"
    },
    "decline_reason": null,
    "evaluated_at": "2026-11-02T16:15:30Z"
  }
  ```

### SUC-RD-02: Debtor Exposure Recalculation on Repayment
* **Trigger:** Kafka message received on `payment-events` (`payment.reconciled`).
* **Service Handler:** `KafkaListener: onPaymentReconciled(PaymentReconciledEvent event)`
* **Service Responsibility:**
  1. Identifies debtor by `debtor_id`.
  2. Atomically decrements active exposure in Redis and PostgreSQL:
     ```sql
     UPDATE debtor_risk_profiles 
     SET current_exposure = current_exposure - :reconciledAmount,
         updated_at = NOW()
     WHERE debtor_id = :debtorId;
     ```
  3. Emits event `debtor.credit_limit_updated` to Kafka so merchants immediately see restored buying limit.

### SUC-RD-03: Fraud & Velocity Screening
* **Trigger:** Checkout submission containing client device fingerprint and IP telemetry.
* **Service Handler:** Internal component `FraudScreeningService.screen(OrderEvaluationContext ctx)`
* **Service Responsibility:**
  - Evaluates velocity rules: detects if the same debtor is placing orders across multiple distinct merchants within short time windows (bust-out fraud).
  - Flags high-risk patterns as `risk_policy`.

### SUC-RD-04: Debtor Blacklisting on DCA Handover or Sanction Flag
* **Trigger:** Kafka message on `dunning-events` (`dca.escalated`) or `debtor-master-events` (`debtor.sanction_flagged`).
* **Service Handler:** `KafkaListener: onDcaEscalated(...)` & `KafkaListener: onSanctionFlagged(...)`
* **Service Responsibility:**
  1. Sets `is_blacklisted = true` on `DebtorRiskProfileAggregate`.
  2. Sets `available_credit_limit = 0.00`.
  3. Rejects all subsequent checkout attempts across all merchants for this debtor.

### SUC-RD-05: Manual Underwriter Decision Override
* **Trigger:** Operations Underwriter completes review in Back-Office Portal.
* **Service Endpoint:** `POST /internal/v1/risk/reviews/{reviewId}/decision`
* **Payload:** `{"decision": "APPROVED" | "DECLINED", "reason": "Audited 2025 financial statements"}`
* **Service Responsibility:**
  1. Updates review status in `risk_db`.
  2. Publishes Kafka event: `order.approved` or `order.declined`.
  3. Webhook Dispatcher notifies the merchant eCommerce platform.

### SUC-RD-06: Dynamic Risk-Based Invoice Pricing & Debtor Interest Rate Computation
* **Trigger:** Invoked during the checkout scoring pipeline or stand-alone quote API (`POST /internal/v1/risk/calculate-pricing`).
* **Service Handler:** `DynamicPricingEngine.calculatePricingQuote(DebtorRiskProfile profile, InvoiceTerms terms, MerchantAgreement agreement)`
* **Service Responsibility & Pricing Logic:**
  1. **Debtor Risk Tiering:** Translates CatBoost ML Probability of Default ($PD$) and external bureau score index into standardized risk classes (AAA to CCC).
  2. **Tenor & Capital Holding Cost:** Assesses requested payment term length $\Delta t$ (e.g. 14, 30, 60, 90, or 120 days). Longer durations linearly increase exposure duration and refinancing capital costs.
  3. **Debtor Interest Rate Calculation:**
     $$\text{Debtor Effective Rate} = \text{Base Cost of Capital} + \text{Risk Premium}(PD) + \text{Tenor Surcharge}(\Delta t)$$
     * Standard 30-day invoice terms typically feature subsidized 0.00% buyer interest (cost absorbed by the merchant take-rate).
     * Extended terms (60–120 days) or installment financing apply a risk-adjusted annual interest rate tailored specifically to that debtor's risk grade.
  4. **Contractual Late Dunning Margin Resolution:** Determines the contractual interest margin ($\text{Contractual Margin}$) to be applied by the Dunning Engine if payment is overdue (defaulting to BGB § 288 Abs. 2 $+9.00\%$ baseline unless an enterprise merchant policy override is active).
  5. **Merchant Factoring Take-Rate (Disagio):** Computes the dynamic factoring fee percentage (e.g., 1.50% – 4.50%) deducted upon payout capture by the Settlement & Treasury service.

---

## 5. Domain Model & Aggregates

```mermaid
classDiagram
    class DebtorRiskProfileAggregate {
        +UUID debtorId
        +Money totalCreditLimit
        +Money currentExposure
        +RiskRating riskClass
        +boolean isBlacklisted
        +String blacklistReason
        +Instant lastScoredAt
        +canAfford(Money amount) boolean
        +reserveCredit(Money amount)
        +releaseCredit(Money amount)
        +blacklist(String reason)
    }

    class ScoringDecision {
        +UUID decisionId
        +UUID orderId
        +UUID debtorId
        +DecisionResult result
        +DeclineReason declineReason
        +BigDecimal creditScore
        +String mlModelVersion
        +Instant evaluatedAt
        +Map~String, Object~ featureSnapshots
    }

    class InvoicePricingQuote {
        +UUID quoteId
        +UUID debtorId
        +UUID orderId
        +Integer paymentDurationDays
        +BigDecimal debtorInterestRateAnnual
        +BigDecimal contractualInterestMarginPercent
        +BigDecimal merchantFactoringFeePercent
        +Money financingFeeGross
        +Instant quotedAt
    }

    class RiskPolicy {
        +String policyId
        +String countryCode
        +Money maxExposureLimit
        +BigDecimal minimumScoreThreshold
        +boolean manualReviewAllowed
    }

    DebtorRiskProfileAggregate "1" --> "*" ScoringDecision : decision history
    ScoringDecision "1" --> "1" InvoicePricingQuote : generates
    RiskPolicy "1" --> "*" ScoringDecision : enforces
```

---

## 6. MLOps, Scaling & Resilience Advantages

1. **Independent Resource Allocation & HPA:**
   * The `Risk ML Scoring Service` (Python) is CPU/AVX-512 optimized and scales automatically with Kubernetes Horizontal Pod Autoscaler (HPA) based on inference request velocity.
   * The `Risk Decisioning Service` (Java) scales based on HTTP/gRPC connection pools and database throughput.
2. **Zero-Downtime Model Hot-Swapping (Shadow Scoring):**
   * Data Scientists can deploy new model iterations (e.g. `catboost_v2.5`) alongside active models. The Java service can duplicate feature vectors to run **Shadow Scoring** (evaluating model accuracy on live traffic without impacting real buyer approvals) before cutting over traffic.
3. **Internal Call Timeouts & Latency Budgets (HTTP REST Boundary):**
   * **Order-to-Risk Client Timeout (Spring WebClient / RestTemplate):**
     * Connection Timeout: `100 ms`
     * Read/Socket Timeout: `800 ms` (target SLA)
     * Hard Fallback Ceiling: `1200 ms` (Resilience4j Circuit Breaker threshold)
     * Fallback Behavior: On timeout or 5xx error, the transaction is gracefully transitioned to **`WAITING`** (triggering `order_waiting` webhook for asynchronous 4-eyes manual review), preventing checkout abandonment while strictly protecting Billie from un-scored default risk.
   * **In-Process Bureau Timeout (Creditreform / D&B REST):**
     * Connection Timeout: `100 ms`
     * Read Timeout: `400 ms` (Resilience4j Circuit Breaker threshold). If exceeded, falls back to Redis 24h cache or degraded feature vector scoring.
   * **Debtor Master Data Lookup Timeout (`GET /internal/v1/debtors/{id}`):**
     * Connection Timeout: `50 ms`, Read Timeout: `200 ms`.
   * **Redis Exposure Check:**
     * Command Timeout: `10 ms` (Atomic Lua execution).
   * **Intra-Subdomain ML Worker (Risk Decisioning -> Risk ML Scoring via gRPC):**
     * Deadline: `15 ms` (actual inference runtime < 4 ms).
   * *Future Protocol Evolution:* HTTP REST is chosen for the current baseline; migration to gRPC for service-to-service communication between Order and Risk can be introduced later without changing domain interfaces.
