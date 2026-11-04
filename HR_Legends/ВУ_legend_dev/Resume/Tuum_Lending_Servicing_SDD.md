# System Definition Document (SDD)
## Tuum Lending Core & Distressed Debt Servicing Subsystem

> [!info] **Document Metadata**
> - **Platform:** Tuum Cloud-Native Core Banking Platform (Lending Module)
> - **Subsystem:** Post-Origination Servicing, Collections & Legacy Core Migration Engine (ROP)
> - **Target Application:** Pet Project Implementation Blueprint & Architectural Reference for Technical Interviews
> - **Security Standard:** Tuum Employee Authentication (`X-Auth-Token`) + Multi-Tenant RBAC
> - **Integration Model:** REST (OpenAPI 3.0) + Event-Driven Messaging (Apache Kafka)

---

## 1. Authentication & RBAC Architecture (Tuum Standard)

Tuum operates as a strictly multi-tenant core banking engine. Authentication and authorization are decoupled from core business logic using an API Gateway / Auth Provider pattern.

### 1.1 Employee Authentication Flow
Bank operators, collection specialists, and risk analysts authenticate through the central employee authorization endpoint:

- **Endpoint:** `POST /api/v1/employees/authorise`
- **Documentation Reference:** [Tuum Authenticate Employee API](https://docs.tuum.com/tuum-developer-docs/api-cookbooks/authentication/authenticate-employee)
- **Request Payload:**
  ```json
  {
    "username": "operator.lisbon@tuum-bank.com",
    "password": "SecurePassword123!"
  }
  ```
- **Response Payload:**
  ```json
  {
    "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresAt": "2026-11-01T20:19:38Z",
    "employee": {
      "id": "emp_98231a4e-1284-4bf8-921d-91b4528172c1",
      "tenantId": "tenant_pt_millennium_01",
      "username": "operator.lisbon",
      "firstName": "João",
      "lastName": "Silva"
    }
  }
  ```

### 1.2 Transport Header: `X-Auth-Token`
All subsequent calls across Tuum APIs and our servicing subsystem **must** supply the bearer JWT in the dedicated header:
```http
X-Auth-Token: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 1.3 JWT Payload & Claims Structure
```json
{
  "sub": "emp_98231a4e-1284-4bf8-921d-91b4528172c1",
  "iss": "https://auth.tuumplatform.com",
  "tenant_id": "tenant_pt_millennium_01",
  "roles": [
    "COLLECTIONS_SPECIALIST"
  ],
  "privileges": [
    "lending:case:read",
    "lending:case:write",
    "lending:restructure:start",
    "lending:promise:create",
    "documents:download"
  ],
  "exp": 1793564378
}
```

### 1.4 Role-Privilege Matrix (RBAC)

| Role Code | Description | Key Privileges |
|---|---|---|
| `COLLECTIONS_SPECIALIST` | Frontline contact center operator | `lending:case:read`, `lending:promise:create`, `lending:soft:remind` |
| `RESTRUCTURING_OFFICER` | Senior underwriter handling loan concessions | `lending:case:write`, `lending:restructure:start`, `lending:terms:propose` |
| `LEGAL_COMPLIANCE_OFFICER` | Bailiff & judicial attachment specialist | `legal:hold:read`, `legal:hold:override`, `documents:compliance:export` |
| `MIGRATION_ADMIN` | Technical lead overseeing legacy cutovers | `migration:batch:create`, `migration:batch:cutover`, `audit:read` |
| `SYSTEM_SERVICE_ACCOUNT` | Internal mTLS / Kafka consumer identity | `system:internal:reconcile`, `system:outbox:relay` |

### 1.5 Spring Security Implementation (Pet Project Recipe)
In our Spring Boot microservices, we implement an `OncePerRequestFilter`:
1. Intercepts incoming requests and reads the `X-Auth-Token` header.
2. Validates RSA-256 signature against Tuum Auth JWKS.
3. Extracts `tenant_id`, `sub`, and `privileges`, constructing a `UsernamePasswordAuthenticationToken` with `SimpleGrantedAuthority`.
4. Enforces method-level security:
   ```java
   @PreAuthorize("hasAuthority('lending:restructure:start') and #tenantId == authentication.principal.tenantId")
   @PostMapping("/api/v1/debt-cases/{caseId}/restructuring/start")
   public ResponseEntity<RestructuringStartResponse> startRestructuring(
           @PathVariable UUID caseId,
           @RequestHeader("X-Tenant-Id") String tenantId) { ... }
   ```

---

## 2. System-Wide Use Cases (SUC)

System-wide use cases represent end-to-end business workflows crossing multiple service boundaries.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             SYSTEM-WIDE USE CASES (SUC)                          │
├─────────────────┬─────────────────┬──────────────────┬───────────────────────────┤
│ SUC-1:          │ SUC-2:          │ SUC-3:           │ SUC-4:                    │
│ Early Soft      │ Multi-Week Debt │ Judicial Legal   │ Strangler Fig Legacy      │
│ Collection with │ Restructuring   │ Hold Screening & │ Core Banking Migration &  │
│ Promise-to-Pay  │ Saga (Camunda)  │ Account Freeze   │ Dual-Phase Reconciliation │
└─────────────────┴─────────────────┴──────────────────┴───────────────────────────┘
```

- **SUC-1: Early Soft Collection with Promise-to-Pay (PTP)**  
  When a borrower misses a loan repayment (DPD 1–30), the system initiates an automated, non-invasive recovery path. It dispatches cascading notifications (Push → SMS) and provides the customer with a self-service option in the mobile app to submit a structured *Promise to Pay* (committing to clear arrears by date $T$). The system halts aggressive collection and sets an automated monitoring timer.
- **SUC-2: Multi-Week Debt Restructuring Saga (Hard Collection)**  
  For chronic arrears (DPD 30–90+), the platform runs an asynchronous, legally binding restructuring workflow. An operator crafts a concession offer (interest rate reduction, term extension, penalty waiver). The customer reviews and digitally signs the new terms. Upon acceptance, the system atomically versions the Tuum Loan Contract (`contractVersion++`), reschedules future amortizations, and lifts account penalties. If the customer rejects or the 14-day SLA expires, the saga triggers compensating rollbacks.
- **SUC-3: Judicial Legal Hold Screening & Account Restriction**  
  The bank polls government bailiff / court enforcement registries to discover external attachments against borrowers. Upon detecting a freeze, the system verifies account balances, calculates protected minimum income quotas, flags the customer's credit cases, and notifies debt recovery officers.
- **SUC-4: Strangler Fig Legacy Core Banking Migration**  
  Decommissions legacy Oracle PL/SQL banking cores by migrating thousands of active credit contracts into Tuum. Extraction batches undergo structural and semantic validation, automated dual-phase reconciliation (`INITIAL_PARITY` upon ingest and daily `LEGACY_FROZEN_CHECK` comparing legacy to itself), and a 14-day zero-drift cutover gate.
- **SUC-5: Certified Statement Generation & Archival**  
  Generates official debt settlement statements, balance certificates, and restructuring agreements via a two-phase HTML/CSS Thymeleaf assembly and headless PDF rendering engine, archived with AES-256 in S3.
- **SUC-6: AI-Assisted Case Triage & Workout Policy Recommendation**  
  Leverages Spring AI and RAG over regulatory workout manuals to recommend concession parameters to bank operators.

---

## 3. Mapping System Use Cases to Service Use Cases

A single System-Wide Use Case decomposes into an ordered sequence of Service-Level Use Cases (**Many-to-One** relationship).

```mermaid
classDiagram
    class SUC_1 {
        <<System Use Case>>
        SUC-1: Soft Collection & Promise to Pay
    }
    class UC_DCS_1 {
        <<debt-case-service>>
        UC-DCS-1: Create Delinquency Case
    }
    class UC_CNS_1 {
        <<collection-notification-service>>
        UC-CNS-1: Send Cascading Reminders
    }
    class UC_DCS_2 {
        <<debt-case-service>>
        UC-DCS-2: Ingest Promise to Pay
    }
    class UC_RWS_1 {
        <<restructuring-workflow-service>>
        UC-RWS-1: Camunda PTP Timer & Escalate
    }

    SUC_1 <.. UC_DCS_1 : Step 1
    SUC_1 <.. UC_CNS_1 : Step 2
    SUC_1 <.. UC_DCS_2 : Step 3
    SUC_1 <.. UC_RWS_1 : Step 4
```

### 3.1 Traceability Matrix

| System-Wide Use Case | Execution Order | Microservice | Service Use Case (UC) | Trigger / Contract |
|---|---|---|---|---|
| **SUC-1: Soft Collection & PTP** | 1.1 | `debt-case-service` | `UC-DCS-1` (Open Delinquency Case) | Event: `tuum.loan.overdue-detected` |
| | 1.2 | `collection-notification-service` | `UC-CNS-1` (Cascade Push → SMS) | Event: `tuum.debt.case.opened` |
| | 1.3 | `debt-case-service` | `UC-DCS-2` (Submit Promise to Pay) | REST: `POST .../promises` |
| | 1.4 | `restructuring-workflow-service` | `UC-RWS-1` (PTP Timer & Evaluation) | Event: `tuum.debt.soft.promise-created` |
| **SUC-2: Restructuring Saga** | 2.1 | `restructuring-workflow-service` | `UC-RWS-2` (Acquire Workflow Lock) | REST: `POST .../lock` to `debt-case-service` |
| | 2.2 | `collection-notification-service` | `UC-CNS-2` (Deliver Terms Proposal) | Kafka Cmd: `cmd.proposeTerms` |
| | 2.3 | `collection-notification-service` | `UC-CNS-3` (Capture Client Digital Sign) | REST: `POST .../accept` from Client App |
| | 2.4 | `debt-case-service` | `UC-DCS-4` (Apply New Contract Terms) | Kafka Cmd: `cmd.applyNewTerms` |
| | 2.5 | `debt-case-service` | `UC-DCS-5` (Close Out Old Delinquency Case) | Kafka Cmd: `cmd.closeOldCase` |
| | 2.6 (Fail) | `debt-case-service` | `UC-DCS-6` (Compensate Terms Rollback) | Kafka Cmd: `cmd.compensateApplyNewTerms` |
| **SUC-3: Legal Hold Screening** | 3.1 | `legal-holds-integration-service`| `UC-LHS-1` (Scheduled Bailiff Poll) | Internal Quartz / Redis Rate Limiter |
| | 3.2 | `legal-holds-integration-service`| `UC-LHS-2` (ACL Event Translation) | Produces: `tuum.legal.hold.detected` |
| | 3.3 | `debt-case-service` | `UC-DCS-3` (Flag Debt Case Restrictions) | Consumes: `tuum.legal.hold.detected` |
| **SUC-4: Legacy Core Migration** | 4.1 | `legacy-collection-migration-service`| `UC-MIG-1` (Extract & Validate Batch) | REST: `POST /api/v1/migration/batches` |
| | 4.2 | `legacy-collection-migration-service`| `UC-MIG-2` (Initial Parity Ingestion) | Consumes: `tuum.debt.case.opened` |
| | 4.3 | `legacy-collection-migration-service`| `UC-MIG-3` (Nightly Frozen Check) | Nightly Spring Batch (Live vs Snapshot) |
| | 4.4 | `legacy-collection-migration-service`| `UC-MIG-4` (Cutover Gate Validation) | REST: `POST .../cutover` (409 if drift > 0) |

---

## 4. End-to-End Sequence Diagrams (Saga & PTP Workflows)

### 4.1 SUC-1: Soft Collection & Promise to Pay Flow

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Mobile Client
    participant DCS as debt-case-service
    participant Outbox as DCS Outbox Relay
    participant Kafka as Apache Kafka
    participant CNS as collection-notification-service
    participant RWS as restructuring-workflow-service (Camunda)

    Note over DCS: Risk Engine detects missed payment
    DCS->>DCS: Create DebtCase (status=NEW, aggregateVersion=1)
    DCS->>Outbox: INSERT outbox_events (tuum.debt.case.opened)
    Outbox->>Kafka: Publish tuum.debt.case.opened
    Kafka->>CNS: Consume case.opened
    CNS->>Customer: Send Push / SMS with PTP Link

    Customer->>DCS: POST /api/v1/debt-cases/{id}/promises {amount, dueDate}
    Note over DCS: Validate: dueDate <= now + 14d
    DCS->>DCS: INSERT PromiseToPay (status=ACTIVE)
    DCS->>Outbox: INSERT outbox_events (promise-created)
    Outbox->>Kafka: Publish tuum.debt.soft.promise-created
    Kafka->>RWS: Correlate message to Camunda process
    Note over RWS: Camunda sets Timer to dueDate

    alt Customer pays before dueDate
        Kafka->>DCS: tuum.payments.payment-cleared
        DCS->>DCS: UPDATE PromiseToPay status=FULFILLED
        DCS->>Outbox: Publish promise-fulfilled
        Kafka->>RWS: Message: promise-fulfilled -> Process Ends (SUCCESS)
    else Timer expires (No payment)
        Note over RWS: Timer Triggered -> Mark Broken
        RWS->>Kafka: Publish tuum.debt.soft.promise-broken
        Kafka->>DCS: UPDATE status=IN_PROGRESS (Escalate to Hard Collection)
    end
```

---

### 4.2 SUC-2: Restructuring Saga Flow (Happy Path + Compensation)

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Bank Underwriter
    participant RWS as restructuring-workflow-service (Camunda)
    participant DCS as debt-case-service
    participant Kafka as Apache Kafka
    participant CNS as collection-notification-service
    actor Customer as Mobile Client

    Operator->>RWS: POST /api/v1/restructuring/{caseId}/start
    RWS->>DCS: POST /api/v1/debt-cases/{caseId}/lock (Synchronous)
    alt Lock already held (Race condition / duplicate click)
        DCS-->>RWS: HTTP 409 Conflict
        RWS-->>Operator: 409 "Active process already running"
    else Lock acquired
        DCS-->>RWS: HTTP 200 OK (lockedAt, activeProcessInstanceId)
        Note over RWS: Start Camunda BPMN Instance
        RWS->>Kafka: cmd.proposeTerms {interestRate, termMonths, waiver}
        Kafka->>CNS: Consume cmd.proposeTerms
        CNS->>Customer: Push: "New Restructuring Terms Offered"
        CNS-->>Kafka: evt.termsProposed

        Customer->>CNS: POST /api/v1/notifications/{id}/accept
        CNS->>Kafka: evt.clientResponded {status: ACCEPTED}
        Kafka->>RWS: Correlate evt.clientResponded

        RWS->>Kafka: cmd.applyNewTerms {newTerms, contractVersion=2}
        Kafka->>DCS: Consume cmd.applyNewTerms (Inbox Pattern)
        Note over DCS: Apply terms, bump contractVersion, set RESTRUCTURED
        DCS->>Kafka: evt.newTermsApplied {success: true}
        Kafka->>RWS: Correlate evt.newTermsApplied

        RWS->>Kafka: cmd.closeOldCase
        Kafka->>DCS: Release Lock & Close Case (CLOSED)
        RWS-->>Operator: Restructuring Completed (SUCCESS)
    end
```

---

## 5. API Endpoints Registry & Integration Contracts

### 5.1 Tuum Core Banking Standard Endpoints
These are standard Tuum endpoints that our subsystem connects with:

| Method | Path | Description | Headers |
|---|---|---|---|
| `POST` | `/api/v1/employees/authorise` | Authenticates employee, issues JWT | `Content-Type: application/json` |
| `GET` | `/api/v1/loan-contracts/{id}` | Retrieves master core loan contract | `X-Auth-Token: <JWT>` |
| `POST` | `/api/v1/loan-contracts/{id}/amend` | Applies contract version change | `X-Auth-Token: <JWT>` |
| `GET` | `/api/v1/accounts/{id}/balance` | Checks account balances and holds | `X-Auth-Token: <JWT>` |

---

### 5.2 Subsystem Custom REST API Endpoints

#### `debt-case-service` (Port: 8081)
- `GET /api/v1/debt-cases/{id}` — Get case status, debt breakdown, aggregateVersion.
- `POST /api/v1/debt-cases/{id}/lock` — **Synchronous atomic lock**.
  - Request: `{ "processInstanceId": "camunda_proc_99812" }`
  - Response: `200 OK` or `409 Conflict`.
- `DELETE /api/v1/debt-cases/{id}/lock` — Release lock upon completion/rollback.
- `POST /api/v1/debt-cases/{id}/promises` — Submit customer Promise to Pay (SUC-1).
  - Request:
    ```json
    {
      "amount": 1250.00,
      "dueDate": "2026-11-15",
      "source": "CLIENT_MOBILE_APP"
    }
    ```

#### `restructuring-workflow-service` (Port: 8082)
- `POST /api/v1/restructuring/{caseId}/start` — Triggers Camunda restructuring saga.
- `GET /api/v1/restructuring/{caseId}/status` — Returns active BPMN state and pending tasks.

#### `legal-holds-integration-service` (Port: 8083)
- `POST /api/v1/legal-holds/check-requests` — Initiates asynchronous screening for a customer ID.
- `GET /api/v1/legal-holds/{clientId}` — Retrieves active court attachments and stale indicators.

#### `legacy-collection-migration-service` (Port: 8084)
- `POST /api/v1/migration/batches` — Creates migration batch (`sourceRange`, `riskClass`).
- `GET /api/v1/migration/batches/{id}/reconciliation-report` — Diffs, classification breakdown.
- `POST /api/v1/migration/batches/{id}/cutover` — Executes cutover (enforces zero data drift gate).

---

### 5.3 Apache Kafka Topics & Event Contracts

All messages adhere to a standardized envelope with strict versioning:

```json
{
  "eventId": "evt_7831fa-3b1a-4d4b-91b4-118491823192",
  "eventType": "CaseOpened",
  "schemaVersion": 1,
  "aggregateId": "case_98213-4bf8-11ec",
  "aggregateVersion": 1,
  "occurredAt": "2026-11-01T18:20:00Z",
  "payload": { ... }
}
```

| Topic Name | Partition Key | Producer | Consumers |
|---|---|---|---|
| `tuum.lending.case.opened` | `caseId` | `debt-case-service` | `workflow-service`, `migration-service` |
| `tuum.lending.case.status-changed` | `caseId` | `debt-case-service` | `notification-service`, `migration-service` |
| `tuum.debt.soft.promise-created` | `caseId` | `debt-case-service` | `restructuring-workflow-service` |
| `tuum.debt.restructuring.cmd.proposeTerms` | `caseId` | `workflow-service` | `collection-notification-service` |
| `tuum.debt.restructuring.evt.termsProposed` | `caseId` | `notification-service`| `restructuring-workflow-service` |
| `tuum.debt.restructuring.cmd.applyNewTerms` | `caseId` | `workflow-service` | `debt-case-service` (Inbox) |
| `tuum.debt.restructuring.evt.newTermsApplied`| `caseId` | `debt-case-service` | `restructuring-workflow-service` |
| `tuum.debt.restructuring.cmd.compensateApplyNewTerms` | `caseId` | `workflow-service` | `debt-case-service` (Inbox) |
| `tuum.legal.hold.detected` | `clientId` | `legal-holds-service` | `debt-case-service`, `notification-service` |
| `tuum.migration.case.migrated` | `caseId` | `migration-service` | `debt-case-service` |

---

## 6. Pet Project Implementation Blueprint

To build this subsystem as a portfolio project demonstrating senior-level competence:

### 6.1 Recommended Repository Structure (Multi-Module Maven)
```
tuum-lending-servicing/
├── docker-compose.yml              # Postgres 15, Kafka, Redis, WireMock, Mailhog
├── contracts/                      # JSON Schemas for all Kafka topics
├── auth-security-starter/          # Shared library: X-Auth-Token JWT filter & RBAC
├── debt-case-service/              # Core Lending Servicing & Transactional Outbox
├── restructuring-workflow-service/ # Camunda 7/8 BPMN Saga Orchestrator
├── legal-holds-service/            # Resilience4j Circuit Breaker + Redis Rate Limiter
├── migration-service/              # Strangler Fig pipeline & Dual Reconciliation
└── notification-service/           # Manual Kafka commit & Redis idempotency
```

### 6.2 Key Verification Tests to Write
1. **Concurrency Test (`RestructuringWorkflowLockTest`):** Launch 20 concurrent threads attempting to call `/lock` for the same `caseId`. Verify that exactly one returns HTTP 200, and 19 return HTTP 409.
2. **Saga Compensation Test (`RestructuringSagaFailureIT`):** Mock a network crash during `cmd.applyNewTerms`. Verify Camunda boundary timer fires and dispatches idempotent compensation commands without leaving orphaned locks.
3. **Outbox Zero-Loss Test (`TransactionalOutboxRelayIT`):** Publish 10,000 status transitions while restarting the database container. Verify all 10,000 events are eventually delivered to Kafka with zero loss.
4. **Contract Compatibility Test:** Validate event envelopes against `contracts/*.schema.json` in the Maven `verify` lifecycle phase.
