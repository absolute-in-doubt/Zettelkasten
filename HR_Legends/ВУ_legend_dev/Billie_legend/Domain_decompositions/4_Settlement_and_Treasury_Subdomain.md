# Subdomain Definition Document (SDD-04)
## Settlement & Treasury Subdomain (Supporting Domain)

**Classification:** Supporting Subdomain  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Domain_decompositions\4_Settlement_and_Treasury_Subdomain.md`  
**Reference SDD:** [`Billie_B2B_BNPL_SDD.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Billie_B2B_BNPL_SDD.md)  

---

## 1. Subdomain Scope & Strategic Role

The **Settlement & Treasury** subdomain manages the entire flow of funds within Billie:
1. **Virtual IBAN (VIBAN) Generation & Routing:** Issuing dedicated, unique German/European Virtual IBANs (backed by banking and BaaS partners such as Raisin Bank, Solarisbank, and Deutsche Bank, supported by Billie's €200M/month refinancing facility led by VVRB, Raisin Bank, and Varengold Bank) per debtor and order.
2. **Instant Merchant Payouts:** Immediately transferring gross order amounts to merchant bank accounts upon goods shipment (`order_shipped`), fulfilling Billie's core value proposition of eliminating merchant cash flow delays.
3. **Automated Bank Statement Ingestion & Reconciliation:** Processing incoming SEPA credit transfers, ingesting Camt.053 / MT940 statements, and automatically matching payments against open invoices using VIBANs and fuzzy reference matching.
4. **Misdirected Payment Handling:** Reconciling cases where buyers mistakenly pay merchants directly instead of Billie (`/confirm-payment`).
5. **Clawback & Chargeback Reversals:** Handling SEPA direct debit chargebacks and updating receivable balances.

---

## 2. C4 Architecture Diagram (Container & Component Level)

```mermaid
C4Container
    title Container Diagram - Settlement & Treasury Subdomain

    Person(merchant, "Merchant", "Receives instant payouts")
    Person(debtor, "Debtor (Buyer)", "Transfers funds to Virtual IBAN")
    System_Ext(partner_bank, "Banking Partner / Clearing", "Solarisbank / Deutsche Bank (EBICS / SEPA API)")
    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event backbone")
    Container_Ext(order_service, "Order & Capture Subdomain", "Java / Spring", "Captures & invoice states")

    Container_Boundary(treasury_subdomain, "Settlement & Treasury Bounded Context") {
        Component(viban_manager, "Virtual IBAN Pool Manager", "Kotlin / Spring Boot", "Generates & assigns unique VIBANs")
        Component(payout_engine, "Merchant Payout Engine", "Java 17 / Spring Batch", "Batches and dispatches SEPA credit transfers")
        Component(statement_ingestor, "Camt.053 Statement Ingestion Worker", "Spring Integration / SFTP", "Parses daily & intraday bank XML statements")
        Component(reconciliation_matcher, "Payment Matching & Reconciler", "Java 17 / Hibernate", "Matches wire transfers to open invoices via VIBAN")
        Component(clawback_handler, "Direct Debit & Clawback Handler", "Java 17", "Processes bank return codes & chargebacks")
        ComponentDb(treasury_ledger, "Double-Entry Treasury Ledger", "PostgreSQL", "Accounts, entries, payouts, statements, reconciliations")
    }

    Rel(order_service, viban_manager, "1. Requests VIBAN allocation", "Internal REST")
    Rel(viban_manager, partner_bank, "Provisions Virtual IBAN ranges", "Banking API")

    Rel(kafka, payout_engine, "2. Consumes order.shipped / invoice.created", "Kafka TLS")
    Rel(payout_engine, partner_bank, "Dispatches SEPA payout batch to merchant", "EBICS / Pain.001 XML")
    Rel(payout_engine, treasury_ledger, "Records debit on Billie treasury account", "SQL ACID")
    Rel(payout_engine, kafka, "Publishes order.paid_out / invoice.paid_out", "Kafka TLS")

    Rel(debtor, partner_bank, "3. Buyer wires invoice payment to Virtual IBAN", "SEPA Credit Transfer")
    Rel(partner_bank, statement_ingestor, "Delivers Camt.053 XML statement files", "SFTP / Webhook")
    Rel(statement_ingestor, reconciliation_matcher, "Feeds raw bank statement lines")
    Rel(reconciliation_matcher, treasury_ledger, "Matches VIBAN to invoice, settles balance", "SQL ACID")
    Rel(reconciliation_matcher, kafka, "Publishes payment.reconciled (triggers dunning close & credit restore)", "Kafka TLS")

    Rel(partner_bank, clawback_handler, "Transmits SEPA R-transactions / chargebacks")
    Rel(clawback_handler, kafka, "Publishes payment.clawback", "Kafka TLS")
```

---

## 3. Communication Channels & Protocols

### 3.1. Inbound Channels
| Channel Type | Protocol / Technology | Sender Domain | Purpose / Payload |
| :--- | :--- | :--- | :--- |
| **Sync API** | Internal REST (`POST /internal/v1/treasury/vibans/allocate`) | Order & Capture Subdomain | Allocates and reserves a unique Virtual IBAN for an accepted order. |
| **Public REST** | HTTPS (`POST /api/v2/invoices/{captureId}/confirm-payment`) | Merchant Backend | Merchant confirms buyer mistakenly wired funds to merchant account. |
| **Async Topic** | Kafka Topic: `order-events` | Order & Capture Subdomain | Event `order.shipped`: triggers immediate merchant payout calculation. |
| **Bank Feed** | EBICS / SFTP / Webhook | Banking Partners | Ingests daily `camt.053.001.02` (End-of-Day) and `camt.052` (Intraday) XML feeds. |
| **Bank Feed** | EBICS / Webhook | Banking Partners | Ingests `pain.002` (payment initiation status) and `camt.054` (debit/credit notification). |

### 3.2. Outbound Channels
| Channel Type | Protocol / Technology | Receiver Domain | Purpose / Payload |
| :--- | :--- | :--- | :--- |
| **Banking API** | EBICS / HTTPS REST (Pain.001 SEPA) | Partner Banks | Submits SEPA Credit Transfer payout batches to merchants. |
| **Async Topic** | Kafka Topic: `payment-events` | Risk, Dunning, Order, Gateway | Event `payment.reconciled`, `payment.clawback`, `merchant.payout_dispatched`. |

---

## 4. Decomposition into Service-Level Use Cases (API Endpoints & Handlers)

### SUC-ST-01: Virtual IBAN Generation & Allocation
* **Trigger:** Order created or checkout session confirmed.
* **Service Endpoint:** `POST /internal/v1/treasury/vibans/allocate`
* **Service Responsibility:**
  1. Retrieves an available Virtual IBAN from the pre-provisioned pool in `treasury_ledger`.
  2. Binds the VIBAN to `(debtor_id, merchant_id, order_id)`.
  3. Returns bank account details:
     ```json
     {
       "iban": "DE24100202009511167259",
       "bic": "HYVEDEMMXXX",
       "bank_name": "Billie GmbH / Partner Bank",
       "account_holder": "Billie GmbH"
     }
     ```
  4. Guarantees that any payment sent to this IBAN will be uniquely attributed to this debtor without relying on error-prone payment reference text (*Verwendungszweck*).

### SUC-ST-02: Bank Statement Ingestion & Automated Payment Matching
* **Trigger:** New Camt.053 / Camt.052 file received via EBICS / SFTP from partner bank.
* **Service Handler:** `StatementIngestionWorker.processStatement(File camtFile)`
* **Service Responsibility:**
  1. Parses ISO 20022 XML entries.
  2. Extracts: booking date, transaction amount, creditor Virtual IBAN, debtor name, remittance info.
  3. **Tier-1 Matching (Exact VIBAN Match):** Resolves open invoice by the destination Virtual IBAN.
  4. **Tier-2 Matching (Fuzzy Reference Match):** If buyer paid Billie's master IBAN instead of the unique VIBAN, runs regex string matching on the remittance text against order IDs and invoice numbers.
  5. Upon match:
     - Deducts received amount from invoice `open_amount`.
     - Creates immutable ledger balancing entry in `treasury_ledger`.
     - Publishes Kafka event: `payment.reconciled`.
     - If `open_amount == 0`: invoice marked `Complete`.
  6. If unmatched: queues in `manual_reconciliation_queue` for back-office treasury review.

### SUC-ST-03: Instant Merchant Payout Dispatch
* **Trigger:** Kafka message received on `order-events` (`order.shipped`).
* **Service Handler:** `KafkaListener: onOrderShipped(OrderShippedEvent event)`
* **Service Responsibility:**
  1. Calculates gross payout = `captured_amount - billie_merchant_fee` (e.g. 1.5% - 3.5%).
  2. Deducts any outstanding merchant debit balances (from previous returns / credit notes).
  3. Assembles SEPA Credit Transfer (`pain.001.001.03` XML).
  4. Transmits batch to partner bank via EBICS or instant REST payment API.
  5. Emits Kafka event: `order.paid_out` and `invoice.paid_out` (which triggers merchant webhook).

### SUC-ST-04: Direct Payment Misdirection Confirmation
* **Trigger:** Merchant receives payment directly from buyer and notifies Billie.
* **Service Endpoint:** `POST /api/v2/invoices/{captureId}/confirm-payment`
* **Official Request Payload Specification (Billie API v2):**
  ```json
  // POST /api/v2/invoices/{captureId}/confirm-payment
  {
    "paid_amount": 2380.00
  }
  ```
* **Success Response:** `HTTP 204 No Content`
* **Service Responsibility:**
  1. Validates that `captureId` exists and invoice is in `Late` or `Open` (`New`) status.
  2. Reduces invoice `open_amount` by `paid_amount`.
  3. Because the merchant already received the buyer's money (while Billie already paid the merchant upon shipment), the system creates an accounting receivable against the merchant:
     - Debits the merchant's settlement balance for the next payout batch.
  4. Publishes event `payment.reconciled` (stopping dunning immediately without penalty to the buyer).

### SUC-ST-05: Direct Debit Clawback & Return Processing
* **Trigger:** Bank returns SEPA direct debit chargeback (R-transaction, e.g., `AC04` Closed Account, `MD01` No Mandate).
* **Service Handler:** `ClawbackHandler.processRTransaction(RTransactionEvent event)`
* **Service Responsibility:**
  1. Re-opens invoice balance: increases `open_amount` by the clawed-back sum + bank chargeback fee.
  2. Publishes Kafka event: `payment.clawback`.
  3. Webhook Dispatcher sends `clawback` event to merchant.
  4. Dunning Subdomain automatically flags the account and initiates late payment recovery.

---

## 5. Domain Model & Double-Entry Ledger

```mermaid
classDiagram
    class VirtualIbanAggregate {
        +String iban
        +String bic
        +UUID debtorId
        +UUID merchantId
        +UUID orderId
        +VibanStatus status
        +Instant allocatedAt
        +Instant expiresAt
    }

    class LedgerEntry {
        +UUID entryId
        +UUID transactionId
        +String debitAccount
        +String creditAccount
        +Money amount
        +Instant postedAt
        +String referenceCode
    }

    class BankStatementEntry {
        +UUID statementLineId
        +String rawRemittanceInfo
        +Money amount
        +String targetViban
        +MatchingStatus matchingStatus
        +Instant valueDate
    }

    class MerchantPayoutRecord {
        +UUID payoutId
        +UUID merchantId
        +Money grossAmount
        +Money billieFee
        +Money netDisbursed
        +PayoutStatus status
        +String sepaEndToEndId
    }

    VirtualIbanAggregate "1" --> "*" BankStatementEntry : matches
    BankStatementEntry "1" --> "1" LedgerEntry : posts
    MerchantPayoutRecord "1" --> "1" LedgerEntry : posts
```

---

## 6. Financial Integrity & Concurrency Controls

1. **Strict Double-Entry Bookkeeping:**
   * Money cannot appear or disappear: every incoming payment or merchant payout generates equal debit and credit entries in `treasury_ledger`.
2. **Double-Spend & Over-Settlement Prevention:**
   * Payment matching executes inside serializable database transactions (`SELECT ... FOR UPDATE` on `Invoice` and `LedgerEntry`), preventing duplicate Camt.053 file uploads from crediting the same invoice twice.
3. **Idempotent EBICS Processing:**
   * Bank statement files are tracked by cryptographic SHA256 checksum and ISO message ID (`GrpHdr.MsgId`). Duplicate file arrivals are discarded automatically.
