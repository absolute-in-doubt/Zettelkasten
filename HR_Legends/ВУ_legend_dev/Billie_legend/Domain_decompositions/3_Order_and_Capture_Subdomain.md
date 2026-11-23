# Subdomain Definition Document (SDD-03)
## Order & Capture Lifecycle Subdomain (Supporting Domain)

**Classification:** Supporting Subdomain  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Domain_decompositions\3_Order_and_Capture_Subdomain.md`  
**Reference SDD:** [`Billie_B2B_BNPL_SDD.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Billie_B2B_BNPL_SDD.md)  

---

## 1. Subdomain Scope & Strategic Role

The **Order & Capture Lifecycle** subdomain serves as the central operational backbone for commercial transactions between European B2B merchants and buyers. It manages the entire lifecycle of purchases from initial checkout initiation through fulfillment, shipment capture, and subsequent returns or post-order adjustments.

### Key Responsibilities:
1. **Front-End Checkout Orchestration:** Handling checkout widget sessions and Hosted Payment Page (HPP) sessions where buyers give consent to Billie's terms.
2. **Back-End M2M Order Ingestion:** Ingesting direct orders from merchant ERPs/eCommerce backends without widget interaction.
3. **Order State Machine Management:** Enforcing transitions across all official Billie order states (`waiting`, `declined`, `created`, `authorized`, `authorization_cancelled`, `pre_waiting`, `partially_shipped`, `shipped`, `cancelled`, `complete`).
4. **Shipment Captures & Invoicing:** Processing partial or full fulfillment captures against authorized orders, triggering Virtual IBAN generation and invoice accounting.
5. **Refunds & Credit Notes:** Processing cancellations before shipment and issuing credit notes / refunds after shipment.

---

## 2. C4 Architecture Diagram (Container & Component Level)

```mermaid
C4Container
    title Container Diagram - Order & Capture Lifecycle Subdomain

    Person(merchant, "Merchant Backend / Shop", "eCommerce integration (Shopware, Magento, Custom)")
    Person(buyer, "Buyer Browser", "Interact with Billie Widget")
    Container_Ext(gateway, "API Gateway", "Spring Cloud Gateway", "Authenticates & routes requests")
    Container_Ext(debtor_master, "Debtor Master Data Service", "Kotlin / Spring Boot", "KYB, Handelsregister & Sanctions Gatekeeper")
    Container_Ext(risk_service, "Risk Decisioning Subdomain", "Java / Spring", "Real-time AI underwriting")
    Container_Ext(treasury_service, "Settlement & Treasury", "Spring Boot", "Virtual IBAN & Payout Engine")
    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event backbone")

    Container_Boundary(order_subdomain, "Order & Capture Bounded Context") {
        Component(checkout_mgr, "Checkout Session Manager", "Kotlin / Spring Boot", "Handles widget sessions & buyer consent")
        Component(order_service, "Order Management Service", "Java 17 / Spring Boot", "Manages order aggregates & lifecycle")
        Component(capture_service, "Capture & Invoice Service", "Java 17 / Spring Boot", "Processes shipment captures & credit notes")
        Component(order_state_machine, "Order State Transition Engine", "Spring StateMachine", "Guarantees valid state progressions")
        ComponentDb(order_db, "Order & Capture Store", "PostgreSQL", "Orders, line items, captures, credit notes")
        ComponentDb(session_cache, "Session Hot Cache", "Redis 7", "Temporary checkout session tokens (TTL 1h)")
    }

    Rel(buyer, gateway, "1. Submits widget consent", "HTTPS")
    Rel(merchant, gateway, "2. Calls Order/Capture REST APIs", "HTTPS Bearer")
    Rel(gateway, checkout_mgr, "Routes /checkout-sessions", "Internal REST")
    Rel(gateway, order_service, "Routes /orders", "Internal REST")
    Rel(gateway, capture_service, "Routes /invoices", "Internal REST")

    Rel(checkout_mgr, session_cache, "Reads/writes widget session state")
    Rel(order_service, debtor_master, "0. Resolves canonical company & runs KYB/Sanctions gatekeeper", "Internal REST (POST /internal/v1/debtors/lookup-or-create)")
    Rel(checkout_mgr, risk_service, "Synchronous risk evaluation call", "Internal REST (POST /internal/v1/risk/evaluate; Connect: 100ms, Read: 800ms)")
    Rel(order_service, risk_service, "Synchronous risk evaluation call", "Internal REST (POST /internal/v1/risk/evaluate; Fallback: WAITING)")
    Rel(order_service, treasury_service, "Requests unique Virtual IBAN", "Internal REST")

    Rel(order_service, order_state_machine, "Validates order transitions")
    Rel(capture_service, order_state_machine, "Advances order to shipped / partially_shipped")

    Rel(order_service, order_db, "Persists order state & history", "JPA / PostgreSQL")
    Rel(capture_service, order_db, "Persists captures & credit notes", "JPA / PostgreSQL")

    Rel(order_service, kafka, "Publishes order-events (order.created, order.cancelled)", "Kafka TLS")
    Rel(capture_service, kafka, "Publishes invoice-events (invoice.created, invoice.paid_out)", "Kafka TLS")
    Rel(kafka, order_service, "Consumes payment-events (payment.reconciled)", "Kafka TLS")
```

---

## 3. Communication Channels & Protocols

### 3.1. Inbound Channels
| Channel Type | Protocol / Technology | Sender Domain | Purpose / Payload |
| :--- | :--- | :--- | :--- |
| **Public REST** | HTTPS (`POST /api/v2/checkout-sessions`) | Merchant Shop Frontend | Initiates Billie checkout widget session with basket & debtor data. |
| **Public REST** | HTTPS (`PUT /api/v2/checkout-sessions/{id}/confirm`) | Merchant Shop Frontend | Confirms widget authorization upon buyer consent. |
| **Public REST** | HTTPS (`POST /api/v2/orders`) | Merchant Backend | Direct M2M order placement with line items and VAT info. |
| **Public REST** | HTTPS (`GET /api/v2/orders/{id}`) | Merchant Backend | Queries order status, debtor details, and allocated Virtual IBAN. |
| **Public REST** | HTTPS (`POST /api/v2/orders/{id}`) | Merchant Backend | Updates order amount or external PO reference pre-shipment. |
| **Public REST** | HTTPS (`POST /api/v2/orders/{id}/cancel`) | Merchant Backend | Cancels order pre-shipment, voids reservation. |
| **Public REST** | HTTPS (`POST /api/v2/invoices`) | Merchant Backend | Full or partial shipment capture against order. |
| **Public REST** | HTTPS (`POST /api/v2/invoices/{id}/credit-notes`) | Merchant Backend | Post-capture partial refund / credit note issuance. |
| **Public REST** | HTTPS (`DELETE /api/v2/invoices/{id}`) | Merchant Backend | Full capture cancellation / return. |
| **Async Topic** | Kafka Topic: `risk-events` | Risk Subdomain | Event `risk.manual_review_completed` (`order_approved` / `order_declined`). |
| **Async Topic** | Kafka Topic: `payment-events` | Settlement & Treasury | Event `payment.reconciled`: marks invoice/order as `complete`. |

### 3.2. Outbound Channels
| Channel Type    | Protocol / Technology                                        | Receiver Domain              | Purpose / Payload                                                                                                                                                               |
| :-------------- | :----------------------------------------------------------- | :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Sync Client** | Internal REST (`POST /internal/v1/debtors/lookup-or-create`) | Debtor Master Data Subdomain | Resolves canonical company identity, validates Handelsregister & EU VIES, and screens sanctions (gatekeeper).                                                                   |
| **Sync Client** | Internal REST (`POST /internal/v1/risk/evaluate`)            | Risk Decisioning Subdomain   | Synchronous scoring & dynamic pricing. Timeouts: Connect 100 ms, Read 800 ms, Circuit Breaker 1200 ms with fallback to `waiting` state. (gRPC planned for future optimization). |
| **Sync Client** | Internal REST (`POST /internal/v1/treasury/vibans/allocate`) | Settlement & Treasury        | Allocates debtor-specific Virtual IBAN for order invoices. (*Note: Endpoint hosted by Settlement & Treasury Subdomain*).                                                        |
| **Async Topic** | Kafka Topic: `order-events`                                  | Gateway, Treasury, Risk      | Event `order.created`, `order.waiting`, `order.cancelled`, `order.shipped`.                                                                                                     |
| **Async Topic** | Kafka Topic: `invoice-events`                                | Treasury, Dunning, Gateway   | Event `invoice.created`, `invoice.shipped`, `invoice.late`, `invoice.cancelled`.                                                                                                |

> [!NOTE] Subdomain Boundary Clarification
> All `/internal/v1/treasury/*` endpoints (such as `POST /internal/v1/treasury/vibans/allocate`) belong strictly to the **Settlement & Treasury Subdomain** (`debtor-treasury-service`). The Order & Capture Service acts purely as an internal HTTP client invoking them during order creation.

---

## 4. Decomposition into Service-Level Use Cases (API Endpoints & Handlers)

### SUC-OC-01: Front-End Checkout Session Creation & Widget Confirmation
* **Mapped Endpoints:**
  * `POST /api/v2/checkout-sessions`
  * `PUT /api/v2/checkout-sessions/{sessionId}/confirm`
  * `POST /api/v2/hpp-checkout-sessions`
  * `GET /api/v2/checkout-sessions/{sessionId}/authorization`
* **Service Responsibility:**
  1. Generates ephemeral session ID in Redis cache with 1-hour expiration.
  2. Embeds merchant config, allowed payment methods (Billie Pay After Delivery / Direct Debit), and order context.
  3. Upon buyer confirmation in widget (`PUT .../confirm`), calls Debtor Master Data (`POST /internal/v1/debtors/lookup-or-create`) for identity/sanctions screening and Risk Decisioning (`POST /internal/v1/risk/evaluate`) synchronously.
  4. If approved: calls Settlement & Treasury (`POST /internal/v1/treasury/vibans/allocate`) to obtain a dedicated Virtual IBAN, persists `OrderAggregate` in state `authorized` (or `created`), and returns `200 OK` (with order `uuid` and `payment_details.iban`).
  5. If rejected: returns decline reason (`debtor_limit_exceeded`, `risk_policy`, `debtor_not_identified`, `risk_scoring_failed`, `debtor_address`).
  6. Endpoint `GET /api/v2/checkout-sessions/{sessionId}/authorization`: Serves as a public query/polling endpoint for merchant backends to retrieve authorization details or poll when an order enters the `waiting` state for manual compliance review.

### SUC-OC-02: Backend Direct Order Creation (M2M)
* **Mapped Endpoints:**
  * `POST /api/v2/orders`
  * `GET /api/v2/legal-forms`
* **Payload Specification:**
  ```json
  // POST /api/v2/orders
  {
    "external_code": "PO-2026-99120",
    "amount": { "net": "2000.00", "tax": "380.00", "gross": "2380.00", "currency": "EUR" },
    "duration": 30, // payment term: 7 to 120 days
    "debtor": {
      "name": "Acme Industrial Supplies GmbH",
      "legal_form": "GmbH",
      "registration_number": "HRB 987654",
      "vat_id": "DE334455667",
      "billing_address": { "street": "Hauptstr.", "house_number": "10", "postal_code": "80331", "city": "München", "country": "DE" }
    },
    "delivery_address": { "street": "Lagerstr.", "house_number": "5", "postal_code": "80331", "city": "München", "country": "DE" },
    "line_items": [
      { "external_id": "SKU-01", "name": "Heavy Duty Pallet", "quantity": 10, "net_price": "200.00", "gross_price": "238.00", "tax_rate": "19.00" }
    ]
  }
  ```
* **Service Responsibility:**
  1. Validates legal form against supported country list (`GET /api/v2/legal-forms`).
  2. Calls Risk Engine synchronously (<800ms).
  3. If accepted, creates `OrderAggregate` in state `created`.
  4. Calls Treasury Service to obtain unique Virtual IBAN (`payment_details.iban`).
  5. Publishes `order.created` event via Transactional Outbox.

### SUC-OC-03: Pre-Shipment Order Amendments & Voiding
* **Mapped Endpoints:**
  * `GET /api/v2/orders/{id}`
  * `POST /api/v2/orders/{id}`
  * `POST /api/v2/orders/{id}/cancel`
* **Service Responsibility:**
  1. `POST /api/v2/orders/{id}`: Supports lowering the authorized amount prior to shipment (Billie policy allows lowering order amounts, but not raising them without a new risk check).
  2. `POST /api/v2/orders/{id}/cancel`: Transitions order to `canceled`. Immediately emits Kafka event `order.cancelled`, releasing debtor's reserved credit line in Risk Subdomain.

### SUC-OC-04: Shipment Capture & Invoice Generation
* **Mapped Endpoints:**
  * `POST /api/v2/invoices`
  * `GET /api/v2/invoices/{captureId}`
  * `POST /api/v2/invoices/{captureId}/update-details`
* **Payload Specification:**
  ```json
  // POST /api/v2/invoices
  {
    "order_id": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
    "amount": { "net": "2000.00", "tax": "380.00", "gross": "2380.00", "currency": "EUR" },
    "invoice_number": "INV-2026-00441",
    "invoice_url": "https://merchant.com/invoices/INV-2026-00441.pdf",
    "shipping_information": { "carrier": "DHL Express", "tracking_number": "1234567890" }
  }
  ```
* **Service Responsibility:**
  1. Verifies order is in `created` or `partially_shipped` state.
  2. Creates `Capture` and `Invoice` entity in state `New`.
  3. Computes maturity due date = `shipment_date + order.duration` (e.g. +30 days).
  4. Transitions order to `partially_shipped` (if amount < total) or `shipped` (if fully captured).
  5. Publishes event `order.shipped` and `invoice.created` to Kafka.
  6. Payout Saga is triggered in Treasury Subdomain to disburse funds to merchant.

### SUC-OC-05: Post-Capture Credit Notes & Refunds
* **Mapped Endpoints:**
  * `POST /api/v2/invoices/{captureId}/credit-notes`
  * `DELETE /api/v2/invoices/{captureId}`
* **Service Responsibility:**
  1. Validates that refunded amount does not exceed original captured gross amount.
  2. Generates `CreditNote` record linked to original invoice.
  3. Deducts refunded amount from invoice `open_amount`. If `open_amount == 0`, marks invoice `Canceled`.
  4. Publishes Kafka event: `invoice.credit_note_issued` or `invoice.cancelled`.
  5. Treasury Subdomain debits the refunded amount from the merchant's next settlement batch.

---

## 5. Domain Model & Order State Machine

```mermaid
stateDiagram-v2
    [*] --> pre_waiting: Widget Session Initiated
    pre_waiting --> authorized: Buyer Consent Received
    pre_waiting --> declined: Risk Check Failed (Immediate)
    
    [*] --> created: M2M Order (Direct Approval)
    authorized --> created: Merchant Confirms Authorization
    
    pre_waiting --> waiting: Borderline Risk (Manual Review Needed)
    waiting --> created: Underwriter Approves (order_approved)
    waiting --> declined: Underwriter Rejects (order_declined)
    
    created --> partially_shipped: Partial Shipment Captured (/invoices)
    partially_shipped --> shipped: Full Balance Captured
    created --> shipped: Full Shipment Captured
    
    created --> canceled: Merchant Cancels Before Shipment
    
    shipped --> complete: Debtor Settles Invoice (Repayment via VIBAN)
    partially_shipped --> complete: Fully Settled
    
    declined --> [*]
    canceled --> [*]
    complete --> [*]
```

### Core Aggregates & Entities:
* **`OrderAggregate`:** Holds `orderId`, `merchantId`, `debtorDetails`, `grossAmount`, `authorizedAmount`, `capturedAmount`, `orderState`, `paymentTermDays`, `lineItems`, `virtualIban`.
* **`Capture`:** Sub-entity representing an actual partial or full fulfillment batch. Contains `captureId`, `invoiceNumber`, `amount`, `trackingNumber`, `invoiceUrl`.
* **`CreditNote`:** Sub-entity representing a return/refund. Contains `creditNoteId`, `captureId`, `refundAmount`, `lineItemReductions`.

---

## 6. Resilience & Saga Compensations

1. **Shipment Capture Saga (Dual Write Protection):**
   * When `POST /invoices` succeeds, the order state change and invoice creation are executed within a single ACID transaction in `order_db` using the **Transactional Outbox Pattern**.
   * Kafka dispatches `order.shipped` to Treasury Subdomain. If Treasury payout fails temporarily, retry topics (`order.shipped.retry`) handle retries without failing the merchant's capture request.
2. **Idempotency on Capture Creation:**
   * Every invoice creation accepts an `Idempotency-Key` or relies on `(order_id, invoice_number)` unique constraints to prevent double captures if network drops during API request.
