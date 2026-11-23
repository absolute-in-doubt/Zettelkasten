# Subdomain Definition Document (SDD-06)
## Counterparty & Debtor Master Data Subdomain (Supporting Domain)

**Classification:** Supporting Subdomain (Enterprise Customer Master Data Management / MDM & KYB)  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Domain_decompositions\6_Debtor_Master_Data_Subdomain.md`  
**Reference SDD:** [`Billie_B2B_BNPL_SDD.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Billie_B2B_BNPL_SDD.md)  

---

## 1. Subdomain Scope & Strategic Role

The **Counterparty & Debtor Master Data** subdomain is the single source of truth (SSOT) for all business entities (B2B buyers / corporate debtors) operating on the Billie platform.

In B2B commerce, the buyer is not an authenticated user with login credentials, but a **corporate legal entity** (*juristische Person*). This subdomain manages the identification, registry verification, deduplication, and regulatory compliance (KYB / Sanctions) of all corporate counterparties.

### Key Responsibilities & In-Process Architecture:
All operations in this subdomain are implemented within a **single deployable microservice** (`debtor-master-service`):
1. **Canonical Legal Entity Management:** Maintaining canonical profiles of debtor companies (`debtor_id`, official commercial name, legal form, registration number, tax identifiers).
2. **In-Process Commercial Register Verification:** Connecting directly to national trade registers (*Handelsregister*, Companies House, SIREN) to verify that the entity legally exists.
3. **In-Process Entity Resolution & Deduplication:** In-memory fuzzy string matching (Lucene/Levenshtein) and tax ID resolution to prevent duplicate debtor records when distinct merchants submit varied company spellings.
4. **In-Process Tax & VAT Validation:** Real-time validation of European VAT IDs (*USt-IdNr*) against the EU VIES web service.
5. **In-Process KYB & International Sanctions Screening (Gatekeeper):**
   * **Checkout Gatekeeper:** Screens new debtors against official EU/OFAC/UN sanctions watchlists and PEP databases. **If a company is sanctioned, the transaction is rejected immediately by Order Service and NEVER reaches Risk Decisioning.**
   * **Scheduled Re-Screening Batch:** A daily in-process batch job updates local sanctions delta lists and re-screens existing debtors.
6. **Postal Address Authority:** Provides verified registered office addresses (*ladungsfähige Anschrift*) for Dunning physical mail dispatch.
7. **Legal Forms Catalog:** Serves the public dictionary of allowed legal forms (`GET /api/v2/legal-forms`).

### 1.1. Architectural Distinction: Debtor Master Data vs. Merchant Master Data
A core design boundary of the platform is that **Merchant data is strictly excluded from Debtor Master Data**:
* **Debtors (B2B Buyers):** Debtors are unauthenticated external counterparties. During checkout or ERP order placement, their company name, registration number, address, and VAT ID are dynamically submitted. The `debtor-master-service` is an **Identity Resolution Engine** executing real-time registry queries, Lucene fuzzy deduplication, and sanctions screening. Debtors have no API accounts, no login credentials, and no platform agreements.
* **Merchants (B2B Sellers):** Merchants are authenticated, contracted partners who sign commercial factoring agreements (*Factoringvertrag*) with Billie. Their data lives across dedicated bounded contexts:
  * **IAM & Gateway (`iam_db` / Keycloak):** OAuth 2.0 Client credentials (`client_id`, `client_secret`), API scopes (`orders:write`), webhook endpoint URLs, and HMAC secret keys.
  * **Settlement & Treasury (`treasury_ledger`):** Merchant payout bank accounts (SEPA IBAN/BIC), payout batching rules, and reserve balances.
  * **Risk Decisioning (`MerchantPricingAgreement`):** Negotiated factoring discount fees (*Disagio* %), permitted payment tenors (14–120 days), and credit exposure caps.
  * **Commercial Operations:** Legal KYB on merchant directors, signed factoring contracts, and refinancing bank pool assignments (VVRB, Raisin Bank, Varengold Bank).

---

## 2. C4 Service-Level Architecture Diagram (Container Level)

```mermaid
C4Container
    title Container Diagram - Debtor Master Data Subdomain (Service Level)

    Container_Ext(gateway, "API Gateway", "Spring Cloud Gateway", "Routes public calls")
    Container_Ext(order_service, "Order & Capture Service", "Java / Spring Boot", "Order ingestion & checkout")
    Container_Ext(risk_service, "Risk Decisioning Service", "Java / Spring Boot", "Credit scoring & exposure")
    Container_Ext(treasury_service, "Settlement & Treasury Service", "Kotlin / Spring Boot", "Virtual IBAN allocation")
    Container_Ext(dunning_service, "Dunning & Collections Service", "Kotlin / Spring Boot", "Postal dunning letters")

    System_Ext(handelsregister, "Commercial Registers", "German Handelsregister, European Registers")
    System_Ext(vies, "EU VIES System", "VAT Identification Service")
    System_Ext(sanctions_feed, "Sanctions & PEP Providers", "World-Check / EU Sanctions Feeds")
    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event backbone")

    Container_Boundary(master_data_subdomain, "Debtor Master Data Bounded Context") {
        Container(debtor_master_service, "Debtor Master Data Service", "Kotlin / Spring Boot 3", "Unified microservice containing in-process registry crawler, entity deduplication, and KYB/sanctions screener with scheduled re-screening batch")
        ContainerDb(debtor_master_db, "Debtor Master DB", "PostgreSQL", "Stores canonical legal entities, trade register proofs, VIES tokens, KYB logs")
        ContainerDb(debtor_cache, "Debtor Cache", "Redis 7", "Cached registry search results, normalized address tokens, Lucene fuzzy index")
    }

    Rel(gateway, debtor_master_service, "Routes GET /api/v2/legal-forms", "HTTPS")
    Rel(order_service, debtor_master_service, "1. Resolve or create debtor (POST /internal/v1/debtors/lookup-or-create)", "gRPC / Internal REST")
    
    Rel(debtor_master_service, handelsregister, "Queries commercial register (in-process client)", "HTTPS / XML")
    Rel(debtor_master_service, vies, "Verifies VAT ID (in-process client)", "SOAP / REST")
    Rel(debtor_master_service, sanctions_feed, "Downloads daily sanctions delta feed (batch job)", "HTTPS")

    Rel(debtor_master_service, debtor_master_db, "Persists canonical entity & KYB audit", "JPA / PostgreSQL")
    Rel(debtor_master_service, debtor_cache, "Reads/writes resolved company profiles", "Redis")
    Rel(debtor_master_service, kafka, "Publishes debtor.created / debtor.sanction_flagged", "Kafka TLS")

    Rel(risk_service, debtor_master_service, "Reads company age & legal structure (for non-sanctioned debtors)", "Internal REST / Cache")
    Rel(treasury_service, debtor_master_service, "Resolves legal company name for Virtual IBAN", "Internal REST")
    Rel(dunning_service, debtor_master_service, "Fetches registered office address for postal mail (Day 21)", "Internal REST")
```

---

## 3. Communication Channels & Protocols

### 3.1. Inbound Channels
| Channel Type | Protocol / Technology | Sender Domain | Purpose / Payload | SLA / Performance Target |
| :--- | :--- | :--- | :--- | :--- |
| **Public REST** | HTTPS (`GET /api/v2/legal-forms`) | Merchant Shop / ERP | Retrieves list of valid legal form codes by country (e.g. `GmbH`, `AG`, `UG`, `e.K.`). | p95 < 20 ms (Redis cached) |
| **Internal Sync** | gRPC / Internal REST (`POST /internal/v1/debtors/lookup-or-create`) | Order & Capture Subdomain | Resolves raw checkout input into a canonical `debtor_id`. Runs KYB/sanctions gatekeeping. | p95 < 250 ms |
| **Internal Sync** | Internal REST (`GET /internal/v1/debtors/{debtorId}`) | Risk, Treasury, Dunning | Fetches verified company profile. Dunning uses this **only** to get postal address for physical mail. | p95 < 15 ms (Redis cached) |

### 3.2. Outbound Channels
| Channel Type | Protocol / Technology | Receiver Domain | Purpose / Payload | Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **Sync Client** | In-process HTTPS / XML | External: Handelsregister & Directories | Fetches official register extract, incorporation date, and legal structure. | Circuit breaker (600ms timeout) |
| **Sync Client** | In-process SOAP / HTTPS | External: EU VIES | Validates European VAT ID format and cross-border validity. | Algorithmic checksum fallback |
| **Batch Client** | Scheduled HTTPS Job | External: Sanctions Watchlists | Ingests daily EU/OFAC sanctions delta lists into local PostgreSQL lookup table. | Daily automated cron |
| **Async Topic** | Kafka Topic: `debtor-master-events` | Risk, Order, Treasury | Events: `debtor.created`, `debtor.sanction_flagged`. | At-least-once (Transactional Outbox) |

---

## 4. Checkout Gatekeeper Flow: Sanctions vs Risk Evaluation

The following sequence illustrates why a sanctioned client **never reaches Risk Decisioning**:

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Business Buyer
    participant Order as Order & Capture Service
    participant Master as Debtor Master Data Service
    participant Risk as Risk Decisioning Service

    Buyer->>Order: Submits Checkout (Company Name, HRB, VAT ID)
    Order->>Master: POST /internal/v1/debtors/lookup-or-create
    
    rect rgb(240, 248, 255)
        Note over Master: In-Process Master Data Execution
        Master->>Master: 1. Deduplicate & resolve company
        Master->>Master: 2. Verify Handelsregister & EU VIES
        Master->>Master: 3. Screen against EU/OFAC Sanctions List
    end

    alt Debtor is Sanctioned (Match Found)
        Master-->>Order: Returns status: SANCTIONED (kyb_status = BLOCKED)
        Order-->>Buyer: Checkout Declined: "Compliance Policy Decline"
        Note over Order,Risk: Execution STOPPED. Risk Engine is NEVER called!
    else Debtor is Clean (kyb_status = VERIFIED)
        Master-->>Order: Returns canonical debtor_id + verified company profile
        Order->>Risk: POST /internal/v1/risk/evaluate (debtor_id, amount)
        Risk-->>Order: Scoring Decision: APPROVED / DECLINED
        Order-->>Buyer: Order Confirmed
    end
```

---

## 5. Decomposition into Service-Level Use Cases

### SUC-MD-01: Company Registry Lookup & KYB Gatekeeper
* **Service Endpoint:** `POST /internal/v1/debtors/lookup-or-create`
* **Service Responsibility:**
  1. Resolves company via in-memory Lucene fuzzy matching.
  2. If new: verifies existence via in-process `HandelsregisterClient` and `ViesClient`.
  3. **Runs in-process sanctions screener:** checks company name and legal representatives against local sanctions database.
  4. If sanctioned: sets `kyb_status = SANCTION_BLOCKED` and emits `debtor.sanction_flagged`.
  5. If clean: sets `kyb_status = VERIFIED`, persists canonical entity, and returns `debtor_id`.

### SUC-MD-02: Public Legal Forms Catalog
* **Service Endpoint:** `GET /api/v2/legal-forms`
* **Service Responsibility:**
  Returns dictionary of legal forms (`GmbH`, `AG`, `UG`, `eK`, `GbR`) cached in Redis.

### SUC-MD-03: Scheduled Sanctions Delta Re-Screening (Nightly Batch)
* **Trigger:** Nightly Quartz / Spring Scheduled Cron (02:00 UTC).
* **Service Responsibility:**
  1. Ingests latest consolidated sanctions XML/CSV from EU Financial Sanctions Database and OFAC.
  2. Updates local `sanctions_watchlists` table.
  3. Runs re-screening batch over all active debtors in `debtor_master_db`.
  4. If an existing debtor is newly sanctioned:
     - Updates `kyb_status = SANCTION_BLOCKED`.
     - Publishes Kafka event `debtor.sanction_flagged`.
     - Risk Subdomain consumes this event and immediately freezes credit line (`is_blacklisted = true`).

### SUC-MD-04: Registered Office Address Provider for Dunning
* **Service Endpoint:** `GET /internal/v1/debtors/{debtorId}`
* **Service Responsibility:**
  Returns the verified official legal registered office address (*ladungsfähige Anschrift*) of the company. This is used by Dunning & Collections **only on Day 21** to dispatch the formal 3rd Dunning letter by postal mail.

---

## 6. Domain Model & Aggregates

```mermaid
classDiagram
    class DebtorCompanyAggregate {
        +UUID debtorId
        +String canonicalName
        +LegalForm legalForm
        +RegistrationNumber registrationNumber
        +VatId vatId
        +CompanyAddress registeredOffice
        +KybStatus kybStatus
        +Instant createdAt
        +Instant updatedAt
        +isSanctioned() boolean
        +markSanctionBlocked(String reason)
        +markVerified(String auditToken)
    }

    class RegistrationNumber {
        +String registerType
        +String courtName
        +String number
    }

    class VatId {
        +String countryCode
        +String rawNumber
        +boolean isViesValidated
    }

    class CompanyAddress {
        +String street
        +String houseNumber
        +String postalCode
        +String city
        +String countryCode
    }

    DebtorCompanyAggregate "1" *-- "1" RegistrationNumber
    DebtorCompanyAggregate "1" *-- "1" VatId
    DebtorCompanyAggregate "1" *-- "1" CompanyAddress
```

---

## 7. Resilience & Fault Tolerance

1. **In-Process Performance:**
   * Because entity resolution, address parsing, and sanctions checks run in-memory within the same JVM process, total resolution latency is under 150 ms (or <10 ms for cached returning debtors).
2. **VIES & Handelsregister Circuit Breaker:**
   * External calls are protected by Resilience4j. If the government portal times out (>600 ms), the service falls back to algorithmic checksums and schedules an async re-verification task.
