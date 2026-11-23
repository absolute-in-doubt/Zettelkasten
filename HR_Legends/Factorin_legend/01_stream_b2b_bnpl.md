# Стрим 1: B2B BNPL & Embedded Finance

> [!important] Основной стрим легенды Java-разработчика
> Данный стрим является ключевым в опыте кандидата. Он отвечает за предоставление корпоративным покупателям (ЮЛ и ИП) возможности покупки товаров с отсрочкой или рассрочкой платежа в B2B интернет-магазинах, на дистрибьюторских порталах и оптовых маркетплейсах.
> 
> **Связь с Billie:** Архитектура сервисов стрима строилась с учетом паттернов европейского лидера B2B BNPL **Billie** (checkout widget, real-time risk decisioning, revolving limit allocation, factoring purchase/capture), адаптированных под реалии российского финтеха (интеграция с банками-партнерами, уступка по нормам 43 главы ГК РФ, подписание через ПЭП/УКЭП).

---

## 1. Миссия и границы домена (Domain Boundaries)

Стрим **B2B BNPL & Embedded Finance** отвечает за пользовательский и партнерский путь оформления покупки «в кредит/рассрочку за счет фактора»:
- Встраивание платежного виджета Factorin в процесс оформления заказа мерчанта.
- Мгновенная проверка доступности лимита и условий кредитования (<1.5 секунды).
- Двухфазная модель обработки заказов: **Authorize** (холд кредитного лимита при заказе) -> **Capture** (активация факторинга и запуск выплаты поставщику при подтверждении отгрузки).
- Управление револьверными кредитными лимитами компаний-покупателей.
- Юридически значимое подписание электронного договора факторинговой уступки через SMS/OTP (ПЭП).

### Что НЕ входит в границы стрима:
- Стримом **не** рассчитываются скоринговые модели риска (делегировано в [[02_stream_risk_scoring_underwriting|Стрим 2: Risk Scoring & Underwriting]]).
- Стрим **не** ведет двойную бухгалтерскую запись и не отправляет межбанковские переводы (делегировано в [[04_stream_ledger_clearing_settlement|Стрим 4: Ledger, Clearing & Settlement]]).
- Стрим **не** взаимодействует напрямую с приватным блокчейном Ethereum (делегировано в [[06_stream_dlt_notary_boundary|Стрим 6: DLT Notary]]).

---

## 2. Архитектура микросервисов стрима

```mermaid
flowchart TD
    subgraph External["Мерчант / Покупатель"]
        Widget["BNPL Checkout Widget (JS/React)"]
        Merchant_Backend["Merchant Core / E-Commerce Backend"]
    end

    subgraph BNPL_Core["Контур B2B BNPL Стрима"]
        Orchestrator["bnpl-checkout-orchestrator<br/>(BFF & Saga Runner)"]
        Order_Svc["bnpl-order-service<br/>(Order Lifecycle & State Machine)"]
        Limit_Svc["credit-limit-service<br/>(Revolving Limits Engine)"]
        Profile_Svc["buyer-profile-service<br/>(KYB / Contacts / Roles)"]
        Contract_Svc["financing-contract-service<br/>(Oferta, Legal & OTP Sign)"]
    end

    subgraph Downstream["Смежные стримы"]
        Underwriting["[[02_stream_risk_scoring_underwriting|underwriting-engine]]"]
        Ledger["[[04_stream_ledger_clearing_settlement|double-entry-ledger-service]]"]
        DLT["[[06_stream_dlt_notary_boundary|dlt-notary-gateway]]"]
        Comms["[[07_stream_dunning_collections|communication-service]]"]
    end

    Widget -->|1. Pre-score & Terms| Orchestrator
    Widget -->|2. Authorize & Sign OTP| Orchestrator
    Merchant_Backend -->|3. Capture (Shipment dispatched)| Orchestrator
    Merchant_Backend -->|Cancel / Refund| Orchestrator

    Orchestrator -->|Evaluate Limit / Score| Underwriting
    Orchestrator -->|Check & Hold Limit| Limit_Svc
    Orchestrator -->|Get Buyer Context| Profile_Svc
    Orchestrator -->|Generate Docs & Verify OTP| Contract_Svc
    Orchestrator -->|Manage Order State| Order_Svc

    Contract_Svc -->|Send OTP SMS| Comms

    Order_Svc -->|Kafka: bnpl.order.captured| Ledger
    Order_Svc -->|gRPC: Verify & Register Invoice| DLT
    Order_Svc -->|Kafka: bnpl.order.authorized| Limit_Svc
```

---

## 3. Детальное описание микросервисов

### 3.1. `bnpl-checkout-orchestrator`
- **Назначение:** Точка входа (BFF) для клиентского виджета и API мерчантов. Реализует паттерн API Gateway / Orchestrator, управляя шагами чекаута и предотвращая рассинхронизацию между сервисами.
- **Стек:** Java 21, Spring Boot 3.2, Spring WebFlux (для реактивной обработки параллельных вызовов скоринга и профиля), Resilience4j.
- **Особенности:**
  - Поддерживает сессии чекаута в Redis с TTL 30 минут.
  - Проверяет цифровую подпись мерчанта (HMAC-SHA256) в заголовках запросов.
  - Агрегирует доступные варианты рассрочки: 30 дней (0% переплаты), 60 дней (комиссия 1.5%), 90 дней (3 равных платежа).

### 3.2. `bnpl-order-service`
- **Назначение:** Центральный сервис жизненного цикла BNPL-заказа. Ведет конечный автомат (State Machine) сделки.
- **Стек:** Java 17, Spring Boot 3, Spring Data JPA, PostgreSQL, Spring Statemachine, Debezium + Kafka (Transactional Outbox).
- **Состояния заказа (Order States):**
  - `DRAFT` -> `PRE_APPROVED` -> `AUTHORIZED` (лимит захолдирован) -> `CAPTURED` (товар отгружен, факторинг активирован) -> `REPAID` (задолженность погашена дебитором).
  - Терминальные состояния: `EXPIRED`, `CANCELLED` (до отгрузки), `REFUNDED` (возврат товара).

### 3.3. `credit-limit-service`
- **Назначение:** Сервис высоконагруженного управления револьверными лимитами покупателей.
- **Стек:** Java 21, Spring Boot, **jOOQ** (вместо Hibernate для прямого контроля SQL-блокировок и отсутствия overhead сессии), PostgreSQL, Redis + Redisson.
- **Структура баланса лимита:**
  $$\text{Total Limit} = \text{Available Limit} + \text{Reserved (Hold)} + \text{Utilized (Drawn Debt)}$$

> [!tip] Архитектурное решение: Распределенная блокировка и Redisson
> Во избежание гонок (race condition), когда бухгалтер покупателя одновременно оформляет два заказа в разных вкладках браузера или на разных B2B-витринах, сервис берет распределенную блокировку в Redis по ключу `lock:limit:buyer:{buyerInn}` с коротким TTL (3 секунды).
> В базе данных PostgreSQL используется строгая проверка инварианта:
> `CHECK (available_amount >= 0 AND reserved_amount >= 0 AND utilized_amount >= 0)`
> Обновление выполняется атомарным SQL-запросом через jOOQ с проверкой `available_amount >= :requiredAmount`.

### 3.4. `buyer-profile-service`
- **Назначение:** Хранение и верификация мастер-данных компании-покупателя, доверенных лиц (директора, бухгалтера, менеджеров по закупкам), привязанных номеров телефонов и банковских реквизитов.
- **Стек:** Java 17, Spring Boot, PostgreSQL, Spring Data JPA, Redis Cache.

### 3.5. `financing-contract-service`
- **Назначение:** Формирование юридически обязывающих документов (Заявление на предоставление финансирования, Уведомление об уступке денежного требования по ст. 824 ГК РФ, График платежей).
- **Стек:** Java 17, Spring Boot, Apache PDFBox / OpenHTMLtoPDF (быстрая генерация PDF из HTML-шаблонов), PostgreSQL.
- **Подписание:** Реализует протокол простой электронной подписи (ПЭП) по 63-ФЗ: генерация криптографически стойкого одноразового кода (6 цифр, SHA-256 с солью), отправка через SMS, проверка и фиксация в аудит-логе (IP, User-Agent, таймстамп, хэш документа).

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-BNPL-01: Пре-скоринг и расчет условий в виджете чекаута

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Покупатель (ЮЛ / ИП)
    participant Widget as BNPL Checkout Widget
    participant Orch as bnpl-checkout-orchestrator
    participant Limit as credit-limit-service
    participant Risk as [[02_stream_risk_scoring_underwriting|underwriting-engine]]
    participant Profile as buyer-profile-service

    Buyer->>Widget: Открывает чекаут магазина, вводит ИНН
    Widget->>Orch: POST /v1/checkout/pre-score (INN, CartAmount, MerchantId)
    
    activate Orch
    Orch->>Profile: GET /v1/profiles/by-inn/{inn}
    Profile-->>Orch: Profile Data (Found / Not Found)
    
    Orch->>Limit: GET /v1/limits/available?buyerInn={inn}&merchantId={mId}
    
    alt Лимит найден и >= CartAmount
        Limit-->>Orch: {available: 1500000, currency: "RUB"}
    else Лимита нет или недостаточно
        Orch->>Risk: POST /v1/underwriting/instant-score (INN, Amount, MerchantId)
        activate Risk
        Risk-->>Orch: {approved: true, assignedLimit: 2000000, riskTier: "LOW"}
        deactivate Risk
        Orch->>Limit: POST /v1/limits/assign (BuyerInn, 2000000, Initial)
    end
    
    Orch->>Orch: Формирует матрицу условий (30 дней / 60 дней / 90 дней)
    Orch-->>Widget: HTTP 200 OK (PaymentTermsOptions, BuyerContext)
    deactivate Orch
    
    Widget-->>Buyer: Отображает опции рассрочки ("0% на 30 дней", "3 платежа по X руб")
```

- **Предусловия:** Покупатель находится в корзине интернет-магазина, сумма заказа известна.
- **Основной поток:**
  1. Виджет передает ИНН покупателя и сумму корзины в `bnpl-checkout-orchestrator`.
  2. Оркестратор проверяет наличие существующего и неизрасходованного лимита в `credit-limit-service`.
  3. Если лимита нет, синхронно запрашивается [[02_stream_risk_scoring_underwriting|underwriting-engine]] (SLA ответа < 1200 мс).
  4. При одобрении создается или обновляется кредитный лимит покупателя.
  5. Оркестратор рассчитывает доступные финансовые продукты (Net 30, Net 60, Installments 90) с точными датами платежей и комиссиями (для мерчанта или покупателя).
- **Постусловия:** Клиент видит персонализированные варианты BNPL и кнопку «Оформить».

---

### UC-BNPL-02: Авторизация заказа и двухфазное холдирование лимита (Authorize)

> [!note] Паттерн двухфазной авторизации (Authorize & Capture)
> B2B-заказы физически не отгружаются мгновенно (требуется сборка на складе, логистика, оформление УПД).
> Поэтому в момент подтверждения покупателем заказа деньги **не переводятся мерчанту**, а кредитный лимит покупателя **только резервируется (HOLD)**. Это защищает покупателя от процентов до момента получения товара, а платформу — от лишних межбанковских транзакций в случае отмены заказа.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Покупатель
    participant Widget as BNPL Widget
    participant Orch as bnpl-checkout-orchestrator
    participant Contract as financing-contract-service
    participant Limit as credit-limit-service
    participant Order as bnpl-order-service
    participant Kafka as Apache Kafka

    Buyer->>Widget: Выбирает "Отсрочка 60 дней", жмет "Оформить"
    Widget->>Orch: POST /v1/checkout/sessions/{id}/submit-otp-request
    Orch->>Contract: POST /v1/contracts/prepare (Terms, SessionData)
    Contract-->>Buyer: Отправляет SMS с 6-значным кодом ПЭП
    
    Buyer->>Widget: Вводит код из SMS (123456)
    Widget->>Orch: POST /v1/checkout/sessions/{id}/confirm (OTP: 123456)
    
    activate Orch
    Orch->>Contract: POST /v1/contracts/verify-and-sign (SessionId, OTP)
    Contract-->>Orch: Sign Success (DocumentId, SignHash)
    
    Orch->>Limit: POST /v1/limits/hold (BuyerInn, Amount, OrderRef)
    activate Limit
    Note over Limit: Redisson Lock -> Check Available -> Move to Reserved
    Limit-->>Orch: Hold Success (ReservationId: res_981)
    deactivate Limit
    
    Orch->>Order: POST /v1/orders (OrderDetails, ReservationId, DocId)
    Order->>Order: Save Order in State AUTHORIZED
    Order->>Kafka: Publish Event: bnpl.order.authorized
    Order-->>Orch: Order Created (OrderId: ord_5521)
    
    Orch-->>Widget: Success! Redirect to Merchant Thank You Page
    deactivate Orch
```

- **Предусловия:** Клиент выбрал график платежей, договор оферты сгенерирован.
- **Основной поток:**
  1. Покупатель верифицирует свой номер телефона через SMS-код.
  2. `financing-contract-service` проверяет код, формирует неизменяемый хеш подписанного документа и сохраняет аудит-лог.
  3. `credit-limit-service` выполняет операцию `HOLD`: уменьшает `available_amount` и увеличивает `reserved_amount`. Резервации присваивается TTL (по умолчанию 72 часа).
  4. `bnpl-order-service` создает запись заказа в статусе `AUTHORIZED`.
  5. В Kafka отправляется событие `bnpl.order.authorized`. Мерчант получает вебхук о готовности заказа к сборке.

---

### UC-BNPL-03: Захват заказа и активация факторинга (Capture)

> [!important] Момент перехода права требования (Цессия)
> В момент вызова `Capture` мерчант подтверждает фактическую передачу товара и прикладывает реквизиты товарной накладной (УПД/ТОРГ-12).
> В этот момент заказ переходит в статус `CAPTURED`. Запускаются три критических действия:
> 1. Кредитный лимит переходит из `RESERVED` в `UTILIZED` (фактический долг дебитора).
> 2. В [[06_stream_dlt_notary_boundary|DLT Notary]] регистрируется хэш накладной (защита от двойного факторинга в других банках).
> 3. В [[04_stream_ledger_clearing_settlement|Ledger Service]] отправляется событие для немедленной выплаты средств мерчанту за вычетом комиссии (T+0 Settlement).

```mermaid
sequenceDiagram
    autonumber
    participant Merchant as Merchant Backend
    participant Orch as bnpl-checkout-orchestrator
    participant DLT as [[06_stream_dlt_notary_boundary|dlt-notary-gateway]]
    participant Order as bnpl-order-service
    participant Limit as credit-limit-service
    participant Kafka as Apache Kafka

    Merchant->>Orchestrator: POST /v1/orders/{orderId}/capture<br/>(InvoiceNumber, InvoiceDate, SignedUPDUrl)
    
    activate Orchestrator
    Orchestrator->>DLT: POST /v1/notary/verify-and-lock<br/>(SupplierINN, BuyerINN, InvNumber, Date)
    alt Уже профинансировано в другом банке / накладная занята
        DLT-->>Orchestrator: HTTP 409 Conflict (ALREADY_PLEDGED)
        Orchestrator-->>Merchant: Ошибка захвата: Накладная уже находится в залоге!
    else Проверка успешна
        DLT-->>Orchestrator: HTTP 200 OK (DLT Registration Hash: 0x8f2a...)
    end
    
    Orchestrator->>Order: POST /v1/orders/{orderId}/mark-captured (DLTProof, InvDetails)
    Order->>Order: Transition State: AUTHORIZED -> CAPTURED
    
    Orchestrator->>Limit: POST /v1/limits/commit-hold (ReservationId)
    activate Limit
    Note over Limit: Move from Reserved to Utilized
    Limit-->>Orchestrator: Commit OK
    deactivate Limit
    
    Order->>Kafka: Publish Event: bnpl.order.captured (OrderId, PayoutAmount, Fee, DueDate)
    Orchestrator-->>Merchant: HTTP 200 OK (Captured, Payout Scheduled)
    deactivate Orchestrator
```

- **Обработка ошибок:** Если DLT-нотариат сообщает о дубликате накладной, ордер бракуется, лимит освобождается, а в службу безопасности уходит алерт о подозрении на мошенничество.

---

### UC-BNPL-04: Отмена заказа до отгрузки (Void / Cancel)

- **Триггер:** Мерчант или покупатель отменяют заказ до передачи в доставку (или истек TTL 72 часа).
- **Поток:**
  1. Вызов эндпоинта `POST /v1/orders/{orderId}/void`.
  2. `bnpl-order-service` меняет статус заказа на `CANCELLED`.
  3. `credit-limit-service` немедленно отменяет резерв: `reserved_amount -= Amount`, `available_amount += Amount`.
  4. Публикуется событие `bnpl.order.voided`. Никаких финансовых проводок в леджере не формируется.

---

### UC-BNPL-05: Частичный возврат товаров (Partial Refund / Credit Note)

- **Контекст:** Покупатель принял партию стройматериалов на 500 000 руб, но вернул бракованную часть на 100 000 руб. Мерчант оформляет Универсальный Корректировочный Документ (УКД).
- **Поток:**
  1. Мерчант отправляет `POST /v1/orders/{orderId}/refund` с суммой возврата 100 000 руб и ссылкой на УКД.
  2. `bnpl-order-service` пересчитывает график платежей дебитора.
  3. `credit-limit-service` уменьшает `utilized_amount` дебитора на 100 000 руб, освобождая доступный лимит.
  4. В леджер отправляется событие `bnpl.order.partially_refunded`. В леджере регистрируется дебиторская задолженность мерчанта перед платформой (компенсируется из последующих выплат мерчанту).

---

### UC-BNPL-06: Погашение задолженности дебитором (Settlement & Limit Restoration)

- **Триггер:** Входящее событие из Kafka `ledger.payment.matched` от [[04_stream_ledger_clearing_settlement|Стрима 4: Ledger, Clearing & Settlement]].
- **Поток:**
  1. `credit-limit-service` слушает топик платежей.
  2. При получении подтверждения, что покупатель перевел деньги по графику на номинальный счет:
     $$\text{utilized\_amount} \leftarrow \text{utilized\_amount} - \text{PaidAmount}$$
     $$\text{available\_amount} \leftarrow \text{available\_amount} + \text{PaidAmount}$$
  3. `bnpl-order-service` отмечает соответствующие транши заказа как `PAID`.
  4. При полном погашении заказ переходит в статус `REPAID`.

---

## 5. Доменная модель данных (ER Diagram)

```mermaid
erDiagram
    BUYER_PROFILE ||--o{ CREDIT_LIMIT : has
    BUYER_PROFILE ||--o{ BNPL_ORDER : places
    BNPL_ORDER ||--|{ ORDER_ITEM : contains
    BNPL_ORDER ||--|| FINANCING_AGREEMENT : bound_to
    BNPL_ORDER ||--o{ PAYMENT_SCHEDULE_ITEM : divided_into
    CREDIT_LIMIT ||--o{ LIMIT_RESERVATION : tracks

    BUYER_PROFILE {
        uuid id PK
        string inn UK
        string kpp
        string company_name
        string ceo_name
        string signatory_phone
        boolean kyb_verified
        timestamp created_at
    }

    CREDIT_LIMIT {
        uuid id PK
        uuid buyer_id FK
        uuid merchant_id FK
        decimal total_limit
        decimal available_amount
        decimal reserved_amount
        decimal utilized_amount
        string currency
        int version
    }

    LIMIT_RESERVATION {
        uuid id PK
        uuid limit_id FK
        uuid order_id FK
        decimal amount
        string status "ACTIVE, COMMITTED, RELEASED"
        timestamp expires_at
    }

    BNPL_ORDER {
        uuid id PK
        string order_number
        uuid merchant_id
        uuid buyer_id FK
        decimal total_amount
        decimal fee_amount
        string status "DRAFT, AUTHORIZED, CAPTURED, REPAID, CANCELLED, REFUNDED"
        string payment_term "NET_30, NET_60, INSTALLMENTS_3"
        string dlt_notary_hash
        timestamp created_at
    }

    FINANCING_AGREEMENT {
        uuid id PK
        uuid order_id FK
        string document_type "FACTORING_CESSION"
        string pdf_storage_path
        string otp_code_hash
        string signer_phone
        string signer_ip
        timestamp signed_at
    }

    PAYMENT_SCHEDULE_ITEM {
        uuid id PK
        uuid order_id FK
        int installment_number
        decimal due_amount
        date due_date
        string status "PENDING, PAID, OVERDUE"
    }
```

---

## 6. Ключевые решения и особенности реализации

> [!important] Оптимистическая блокировка + jOOQ против дедлоков
> Для таблицы `CREDIT_LIMIT` используется поле `version`. При параллельных вызовах нескольких инстансов `credit-limit-service` выполняется:
> ```sql
> UPDATE credit_limit 
> SET available_amount = available_amount - :amount,
>     reserved_amount = reserved_amount + :amount,
>     version = version + 1
> WHERE id = :id AND version = :expectedVersion AND available_amount >= :amount;
> ```
> Если затронуто 0 строк — выбрасывается `OptimisticLockingFailureException`, и запрос повторяется через экспоненциальный retry (Resilience4j).

> [!tip] Transactional Outbox для событий Kafka
> При смене статуса заказа на `CAPTURED` критически важно уведомить финансовый леджер. Чтобы исключить рассинхрон при падении брокера Kafka, `bnpl-order-service` сохраняет событие в таблицу `outbox_table` внутри той же транзакции базы данных. Debezium читает WAL PostgreSQL и гарантированно публикует событие в Kafka.
