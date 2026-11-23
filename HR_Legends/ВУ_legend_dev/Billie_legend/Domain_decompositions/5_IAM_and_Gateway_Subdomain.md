# Subdomain Definition Document (SDD-05)
## IAM & Merchant Integration Gateway Subdomain (Generic Domain)

**Classification:** Generic Subdomain  
**Parent System:** Billie B2B BNPL Platform  
**Location in Repository:** `C:\Users\нео\Documents\Obsidian Vaults\HR_Legends\ВУ_legend_dev\Billie_legend\Domain_decompositions\5_IAM_and_Gateway_Subdomain.md`  
**Reference SDD:** [`Billie_B2B_BNPL_SDD.md`](file:///C:/Users/нео/Documents/Obsidian%20Vaults/HR_Legends/ВУ_legend_dev/Billie_legend/Billie_B2B_BNPL_SDD.md)  

---

## 1. Subdomain Scope & Strategic Role

The **IAM & Merchant Integration Gateway** subdomain serves as the secure outer perimeter and event distribution hub of the Billie platform. It insulates internal domain services from public internet traffic and provides standardized connectivity for thousands of European eCommerce platforms, ERPs, and partner networks (Klarna, Adyen, Mollie, Shopware, WooCommerce).

### Key Responsibilities:
1. **Edge API Gateway & Routing:** Exposing and reverse-proxying `https://paella.billie.io/api/v2` (Production) and `https://paella-sandbox.billie.io/api/v2` (Sandbox).
2. **OAuth 2.0 Authentication & Token Lifecycle:** Implementing RFC 6749 Client Credentials flow, issuing RS256-signed JWTs, token validation, and instant token revocation.
3. **Edge Security & Rate Limiting:** Enforcing distributed rate limiting (Redis Token Bucket), TLS termination, and schema validation.
4. **Resilient Outbound Webhook Dispatching:** Listening to internal Kafka domain events and delivering guaranteed, at-least-once webhooks to merchant endpoints with HMAC-SHA256 signature verification and exponential backoff retry policies.

---

## 2. C4 Architecture Diagram (Container & Component Level)

```mermaid
C4Container
    title Container Diagram - IAM & Merchant Integration Gateway Subdomain

    Person(merchant, "Merchant Backend / Shop", "Shopware, WooCommerce, ERP")
    Container_Ext(kafka, "Apache Kafka", "Message Broker", "Event backbone")
    Container_Ext(internal_services, "Internal Domain Services", "Order, Treasury, Dunning, Risk", "Downstream microservices")

    Container_Boundary(gateway_subdomain, "Gateway & IAM Bounded Context") {
        Component(edge_gateway, "Edge API Gateway", "Spring Cloud Gateway / Netty", "Reverse proxy, rate limiter, routing")
        Component(auth_server, "IAM & Authorization Server", "Keycloak / Quarkus", "OAuth 2.0 Client Credentials, JWKS issuer, RFC 7009 revocation out of the box")
        Component(webhook_dispatcher, "Outbound Webhook Dispatcher", "Kotlin / Spring Boot", "Kafka event consumer & HTTP dispatcher")
        Component(webhook_retry_mgr, "Webhook Retry & Dead-Letter Queue", "Java 17 / Kafka", "Exponential backoff retry scheduler")
        ComponentDb(iam_db, "IAM & Gateway Store", "PostgreSQL", "Merchant credentials, scopes, webhook subscriptions")
        ComponentDb(gateway_cache, "Gateway Hot Cache", "Redis 7", "Revoked token blacklist, rate limit buckets")
    }

    Rel(merchant, edge_gateway, "1. Inbound REST API calls", "HTTPS TLS 1.3")
    Rel(merchant, auth_server, "2. Requests OAuth token (POST /oauth/token)", "HTTPS")

    Rel(edge_gateway, auth_server, "Validates JWT tokens", "In-memory RSA public key / Redis")
    Rel(edge_gateway, gateway_cache, "Checks token blacklist & rate limits")
    Rel(edge_gateway, internal_services, "Reverse-proxies valid requests", "Internal REST / gRPC")

    Rel(kafka, webhook_dispatcher, "3. Consumes domain events (order, invoice, dunning, payment)", "Kafka TLS")
    Rel(webhook_dispatcher, iam_db, "Resolves merchant webhook endpoint & secret")
    Rel(webhook_dispatcher, merchant, "4. Dispatches signed Webhook POST", "HTTPS JSON (HMAC-SHA256)")
    Rel(webhook_dispatcher, webhook_retry_mgr, "Enqueues failed deliveries", "Kafka retry topic")
    Rel(webhook_retry_mgr, webhook_dispatcher, "Retries with exponential backoff")
```

---

## 3. Communication Channels & Protocols

### 3.1. Inbound Channels
| Channel Type | Protocol / Technology | Sender Domain | Purpose / Payload |
| :--- | :--- | :--- | :--- |
| **Public HTTPS** | REST (`POST /api/v2/oauth/token`) | External: Merchants / Partners | OAuth 2.0 token request (`grant_type=client_credentials`, `client_id`, `client_secret`) proxied to Keycloak. |
| **Public HTTPS** | REST (`GET /api/v2/oauth/authorization`) | External: Merchants / Partners | Token introspection & scope validation. |
| **Non-Public Admin** | REST (`POST /internal/v1/oauth/token/revoke`) | Internal: Operations / Security Portal | Non-public endpoint triggering Keycloak RFC 7009 token revocation (`/protocol/openid-connect/revoke`). |
| **Public HTTPS** | REST (`paella.billie.io/api/v2/*`) | External: Merchants / Partners | All public endpoints for orders, checkouts, captures, credit notes. |
| **Async Topic** | Kafka Topic: `order-events` | Order & Capture Subdomain | `order.created`, `order.shipped`, `order.cancelled`, `order.waiting`, `order.paid_out`. |
| **Async Topic** | Kafka Topic: `invoice-events` | Order & Capture Subdomain | `invoice.created`, `invoice.paid_out`, `invoice.late`. |
| **Async Topic** | Kafka Topic: `dunning-events` | Dunning & Collections | Internal domain events (`dunning.started`, `dunning.stage_advanced`, `dunning.paused`, `dunning.resumed`, `dca.escalated`, `claim.settled`, `claim.written_off`) mapped to outbound webhook events (`dunning`, `promise_to_pay`, `instalment_plan`, `dispute`, `dunning_paused`, `dca`, `closed`, `archived`). |
| **Async Topic** | Kafka Topic: `payment-events` | Settlement & Treasury | Internal domain events (`payment.reconciled`, `payment.clawback`) mapped to outbound webhook events (`payment`, `clawback`). |

### 3.2. Outbound Channels
| Channel Type | Protocol / Technology | Receiver Domain | Purpose / Payload | Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **Internal Proxy** | gRPC / High-Performance HTTP/2 | Downstream Billie Microservices | Reverse-proxies verified requests with injected `X-Merchant-Id` and `X-Scope` headers. | Latency overhead < 5 ms |
| **Webhook Delivery** | HTTPS POST (`application/json`) | Merchant Webhook Endpoints | Dispatches event notifications signed with `X-Api-Key` or HMAC signature. | At-least-once (72h retry window) |

---

## 4. Decomposition into Service-Level Use Cases (API Endpoints & Handlers)

### SUC-IG-01: OAuth 2.0 Client Credentials Token Generation
* **Service Endpoint:** `POST /api/v2/oauth/token`
* **Request Format:** JSON (or `application/x-www-form-urlencoded`):
  `{"grant_type": "client_credentials", "client_id": "{uuid}", "client_secret": "{secret}"}`
* **Service Responsibility:**
  1. Edge Gateway forwards the authentication request to **Keycloak** (running in the Kubernetes cluster with dedicated PostgreSQL backing).
  2. Keycloak validates the merchant client credentials against its encrypted database.
  3. Keycloak issues an RS256-signed JWT access token:
     - `iss`: `https://paella.billie.io`
     - `sub`: merchant client UUID
     - `exp`: 8 hours (28,800 seconds)
     - `scope`: `orders:read orders:write captures:write webhooks:manage`
* **Response:**
  ```json
  {
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 28800,
    "scope": "orders:write captures:write"
  }
  ```

### SUC-IG-02: Bearer Token Introspection & Validation
* **Service Endpoint:** `GET /api/v2/oauth/authorization`
* **Headers:** `Authorization: Bearer {token}`
* **Service Responsibility:**
  1. Validates cryptographic signature using cached Keycloak JWKS public keys (`/protocol/openid-connect/certs`).
  2. Verifies token expiry and tenant scopes.
  3. Returns `200 OK` with `client_id`, `user_id`, and granted permissions.

### SUC-IG-03: Access Token Revocation (*Non-Public / Internal Admin*)
* **Service Endpoint:** `POST /internal/v1/oauth/token/revoke`
* **Classification:** **Non-Public / Administrative Only** (Billie's public API does not expose token revocation; external tokens expire after 8 hours or trigger 401s. This internal endpoint is used exclusively by Billie Security & Operations to instantly revoke compromised merchant credentials).
* **Service Responsibility:**
  1. Billie Back-Office submits merchant client ID and token.
  2. Edge Gateway dispatches to Keycloak's native RFC 7009 revocation endpoint (`POST /realms/{realm}/protocol/openid-connect/revoke`).
  3. Keycloak marks the token/session revoked out of the box, immediately invalidating subsequent API calls with `401 Unauthorized`.
  4. Returns `204 No Content`.

### SUC-IG-04: API Request Routing, Rate Limiting & Edge Validation
* **Service Route:** Any request hitting `https://paella.billie.io/api/v2/*`
* **Pipeline Filters:**
  1. **Rate Limiter Filter:** Uses Redis sliding window token bucket per `merchant_id` (default: 100 requests/second with burst up to 200). If exceeded, returns `429 Too Many Requests` with `Retry-After` header.
  2. **Authentication Filter:** Verifies Bearer JWT, extracts `merchant_id`, strips external authentication headers, and injects validated `X-Merchant-ID` into internal downstream request.
  3. **Idempotency Filter:** For mutating calls (`POST /orders`, `POST /invoices`), checks `Idempotency-Key` header against Redis. If duplicate request is detected within 60 seconds, returns cached response.
  4. **Downstream Routing:** Routes to appropriate microservice (e.g. `/orders/**` -> Order Service, `/invoices/**` -> Capture Service).

### SUC-IG-05: Reliable Outbound Webhook Delivery Engine
* **Trigger:** Kafka message received from any domain topic.
* **Service Handler:** `WebhookDispatcher.onDomainEvent(DomainEvent event)`
* **Delivery Workflow:**
  1. Resolves active `WebhookSubscription` for target `merchant_id`.
  2. Formats payload according to official Billie Webhook Specification:
     ```json
     {
       "event": "order_shipped",
       "order_id": "merchant-po-4410",
       "order_uuid": "5ffdc1ad-7898-46f9-b604-499e03b4fcf7",
       "invoice_uuid": "03f74b37-3a04-4f76-aa88-221d01520e08",
       "created_at": "2026-11-02 16:20:10",
       "amount": "95.20",
       "open_amount": "0.00"
     }
     ```
  3. Authenticates and signs delivery according to merchant configuration: injects `Authorization: Basic {merchant_api_key}`, `X-Api-Key`, or cryptographic signature `X-Billie-Signature: sha256={HMAC-SHA256}`.
  4. Dispatches HTTP POST with a 5-second connection/read timeout.
  5. **Retry Policy:** If merchant server returns non-2xx or times out:
     - Enqueues event into Kafka retry topic: `webhook.retry.1` (5 min), `webhook.retry.2` (30 min), `webhook.retry.3` (2 hours), up to 72 hours.
     - Exponential backoff with jitter to prevent thundering herd.
     - Final failure is moved to Dead-Letter Queue (DLQ) with alert to merchant dashboard.

---

## 5. Domain Model & Webhook State Machine

```mermaid
classDiagram
    class MerchantCredential {
        +UUID merchantId
        +String clientId
        +String clientSecretHash
        +Set~String~ allowedScopes
        +MerchantEnvironment environment
        +boolean isActive
    }

    class WebhookSubscription {
        +UUID subscriptionId
        +UUID merchantId
        +String targetUrl
        +String hmacSecretKey
        +Set~String~ subscribedEvents
        +boolean isEnabled
    }

    class WebhookDeliveryLog {
        +UUID deliveryId
        +UUID eventId
        +String eventType
        +int attemptNumber
        +int httpStatusCode
        +Instant attemptedAt
        +DeliveryStatus status
        +String responseBodySnippet
    }

    MerchantCredential "1" --> "*" WebhookSubscription : configures
    WebhookSubscription "1" --> "*" WebhookDeliveryLog : produces
```

---

## 6. Security & Infrastructure Hardening

1. **Zero Trust Perimeter:**
   * Downstream microservices are deployed inside an isolated VPC Kubernetes cluster and only accept traffic from the Edge Gateway via mutual TLS (mTLS).
2. **Timing Attack Protection:**
   * Client secret verification utilizes constant-time byte comparisons (`MessageDigest.isEqual`) to prevent cryptographic side-channel timing attacks.
3. **Webhook Replay Prevention:**
   * Webhook payloads include a timestamp header (`X-Billie-Timestamp`). Merchants can verify that the timestamp is within 5 minutes of local time to prevent replay attacks.
