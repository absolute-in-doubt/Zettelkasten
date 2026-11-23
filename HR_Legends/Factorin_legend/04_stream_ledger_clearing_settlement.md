# Стрим 4: Financial Ledger, Clearing & Settlement

> [!important] Финансовое ядро платформы
> Стрим **Financial Ledger, Clearing & Settlement** обеспечивает абсолютную финансовую достоверность операций платформы Factorin. Здесь сходятся денежные потоки B2B BNPL, классического факторинга и взаиморасчетов между покупателями, поставщиками и банками.
> 
> **Сравнение с Billie:** В Billie ядром учета выступает double-entry ledger с привязкой виртуальных IBAN (vIBANs) под каждого покупателя/счет, что позволяет автоматически матчить входящие платежи через SEPA. В Factorin реализована аналогичная схема: учет ведется через мультивалютный неизменяемый леджер, а прием платежей от российских дебиторов организован через **номинальные счета** (ст. 860.1 ГК РФ) с виртуальными кодами идентификации (УИН/лицевые субсчета) и мгновенные B2B-переводы через **СБП B2B**.

---

## 1. Миссия и границы домена (Domain Boundaries)

Стрим решает следующие задачи:
- Ведение строгого неизменяемого бухгалтерского учета всех финансовых операций (двойная запись: Дебет / Кредит).
- Гарантия балансового инварианта: сумма дебетовых проводок всегда строго равна сумме кредитовых проводок ($\sum \text{Debit} = \sum \text{Credit}$).
- Генерация и привязка виртуальных реквизитов (номинальных субсчетов / УИН) для каждого заказа или покупателя.
- Автоматический матчинг и разнесение входящих банковских выписок (Reconciliation) в режиме реального времени.
- Оркестрация исходящих выплат (Disbursement) мерчантам и поставщикам в режиме T+0 (через СБП B2B или банковский Host-to-Host).

### Что НЕ входит в границы стрима:
- Стрим **не** принимает решения о выдаче кредитов и не рассчитывает процентные ставки.
- Стрим **не** инициирует звонки или отправку претензий должникам (этим занимается [[07_stream_dunning_collections|Стрим 7: Dunning & Collections]]).

---

## 2. Архитектура сервисов стрима

```mermaid
flowchart TD
    subgraph Inbound_Events["События бизнес-стримов"]
        BNPL_Order["[[01_stream_b2b_bnpl|bnpl.order.captured]]"]
        SCF_Tranche["[[03_stream_core_factoring_scf|scf.tranche.funded]]"]
        Refund_Event["bnpl.order.refunded"]
    end

    subgraph Ledger_Core["Контур Ledger & Settlement"]
        Ledger_Svc["double-entry-ledger-service<br/>(Immutable Journal & Chart of Accounts)"]
        Recon_Svc["virtual-account-reconciliation-service<br/>(Bank Statement Matching Engine)"]
        Payout_Svc["payout-orchestration-service<br/>(Batching, Anti-Fraud & T+0 Execution)"]
        Bank_Rail["bank-rail-adapter<br/>(Host-to-Host, СБП B2B, ISO 20022 CAMT/PAIN)"]
    end

    subgraph External_Banking["Банковская инфраструктура"]
        Nominal_Bank["Банк номинального счета (МТС Банк / Альфа)"]
        SBP_Switch["Шлюз СБП B2B (ЦСП)"]
        Bank_H2H["Host-to-Host АБС банков"]
    end

    subgraph Downstream_Notifications["Уведомления смежников"]
        Kafka[("Apache Kafka Event Bus")]
        Limit_Svc["[[01_stream_b2b_bnpl|credit-limit-service]]"]
    end

    BNPL_Order --> Ledger_Svc
    SCF_Tranche --> Ledger_Svc
    Refund_Event --> Ledger_Svc

    Ledger_Svc -->|Команда на выплату поставщику| Payout_Svc
    Payout_Svc --> Bank_Rail
    Bank_Rail --> SBP_Switch
    Bank_Rail --> Bank_H2H

    Nominal_Bank -->|Входящие выписки / Webhooks| Bank_Rail
    Bank_Rail --> Recon_Svc
    Recon_Svc -->|Проводка погашения долга| Ledger_Svc

    Recon_Svc -->|Kafka: ledger.payment.matched| Kafka
    Kafka --> Limit_Svc
```

---

## 3. Детальное описание микросервисов

### 3.1. `double-entry-ledger-service`
- **Назначение:** Неизменяемый журнал финансовых проводок. Ни одна запись в леджере не может быть изменена или удалена (`UPDATE` и `DELETE` заблокированы на уровне прав роли БД). Корректировки выполняются исключительно компенсирующими проводками (сторно).
- **Стек:** Java 21, Spring Boot 3, **jOOQ** (для высокопроизводительных транзакционных выборок), PostgreSQL.
- **План счетов платформы (Chart of Accounts):**
  - `1000`: Номинальный счет платформы (Cash on Nominal Account).
  - `1200`: Дебиторская задолженность покупателей по BNPL (Receivables from Debtors).
  - `2000`: Кредиторская задолженность перед мерчантами (Payable to Merchants).
  - `2100`: Обязательства перед банками-фондерами (Payable to Funding Banks).
  - `3000`: Комиссионный доход платформы (Platform Fee Income).
  - `3100`: Процентные доходы банка-фактора (Interest Income).

### 3.2. `virtual-account-reconciliation-service`
- **Назначение:** Высокоскоростное автоматическое сопоставление (Reconciliation) входящих банковских платежей с открытыми инвойсами дебиторов.
- **Стек:** Java 17, Spring Boot, PostgreSQL, Redis, Apache Lucene (для нечеткого поиска по назначению платежа при ошибках бухгалтеров).
- **Механизм матчинга:**
  1. **Strict Matching (Точное совпадение по УИН / субсчету):** Покупатель перевел деньги с указанием уникального УИН в поле 22 платежки или на индивидуальный виртуальный лицевой счет. Точность 100%, авто-разнесение за <50 мс.
  2. **Heuristic / Fuzzy Matching:** Если УИН не указан, алгоритм сопоставляет ИНН плательщика, точную сумму задолженности и номер договора/накладной.

> [!tip] Алгоритм распределения платежа (Waterfall Payment Allocation)
> Когда покупатель вносит сумму, недостаточную для полного закрытия задолженности (или, наоборот, с переплатой), сервис применяет строгий порядок погашения требований:
> 1. Судебные и операционные издержки (если были).
> 2. Начисленные штрафы и пени за просрочку.
> 3. Начисленные проценты / комиссии факторинга.
> 4. Тело основного долга (Principal Debt) — от самых старых траншей к новым (FIFO).
> Остаток сверх долга зачисляется на авансовый счет дебитора с мгновенным увеличением доступного кредитного лимита.

### 3.3. `payout-orchestration-service`
- **Назначение:** Управление очередями выплат мерчантам и поставщикам. Формирование платежных поручений, проверка лимитов ликвидности и отправка в банковские каналы.
- **Стек:** Java 21, Virtual Threads, Spring Boot, Camunda Platform (для саг выполнения многоэтапных траншей), PostgreSQL.
- **Режимы выплат:**
  - **Instant T+0 (СБП B2B):** Зачисление денег на расчетный счет мерчанта за 15 секунд в режиме 24/7/365.
  - **Банковский рейс (Host-to-Host):** Пакетная отправка реестра платежей через прямое интеграционное соединение с банком каждые 30 минут.

### 3.4. `bank-rail-adapter`
- **Назначение:** Адаптер интеграции с банковскими шлюзами и расчетными центрами.
- **Стек:** Java 17, Spring Integration, Bouncy Castle (криптография ГОСТ / RSA для подписи платежных поручений), mTLS.
- **Поддерживаемые форматы:** ISO 20022 (PAIN.001, CAMT.053), 1C-DirectBank, REST API МТС Банка и Альфа-Банка.

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-LEDGER-01: Формирование проводок при захвате заказа (Capture)

```mermaid
sequenceDiagram
    autonumber
    participant Kafka as Apache Kafka
    participant Ledger as double-entry-ledger-service
    participant Payout as payout-orchestration-service

    Note over Kafka: Событие: bnpl.order.captured<br/>Order: 1 000 000 RUB, MerchantFee: 2.5% (25 000 RUB)
    Kafka->>Ledger: Consume bnpl.order.captured
    
    activate Ledger
    Note over Ledger: Формирование сбалансированной транзакции (Balanced Journal Entry):<br/>Дт 1200 (Дебиторская задолженность покупателя): 1 000 000 RUB<br/>Кт 2000 (Кредиторка перед мерчантом): 975 000 RUB<br/>Кт 3000 (Доход платформы): 25 000 RUB
    
    Ledger->>Ledger: Проверка инварианта: Sum(Debit) == Sum(Credit) -> 1 000 000 == 1 000 000
    Ledger->>Ledger: Атомарная запись транзакции и проводок в PostgreSQL
    
    Ledger->>Payout: POST /v1/payouts/schedule (MerchantId, Amount: 975 000, BankDetails)
    deactivate Ledger
    
    Payout-->>Payout: Создана выплата в статусе SCHEDULED_T0
```

---

### UC-LEDGER-02: Входящая банковская выписка и автоматический матчинг платежа

```mermaid
sequenceDiagram
    autonumber
    actor DebtorBank as Банк дебитора
    participant NominalBank as Банк Номинального счета
    participant Rail as bank-rail-adapter
    participant Recon as virtual-account-reconciliation-service
    participant Ledger as double-entry-ledger-service
    participant Kafka as Apache Kafka

    DebtorBank->>NominalBank: Платежное поручение на 1 000 000 RUB (УИН: 88392019482)
    NominalBank->>Rail: Webhook / ISO 20022 CAMT.053 (Inbound Payment)
    
    Rail->>Recon: POST /v1/reconciliation/process-inflow
    activate Recon
    Recon->>Recon: Извлечение УИН: 88392019482
    Recon->>Recon: Поиск открытого инвойса в базе -> Найден заказ ord_5521
    
    Recon->>Ledger: POST /v1/ledger/postings (Close Receivables)
    activate Ledger
    Note over Ledger: Двойная запись погашения:<br/>Дт 1000 (Номинальный счет): 1 000 000 RUB<br/>Кт 1200 (Дебиторская задолженность): 1 000 000 RUB
    Ledger-->>Recon: Posting Success (TxId: tx_7719)
    deactivate Ledger
    
    Recon->>Kafka: Publish Event: ledger.payment.matched (BuyerInn, Amount: 1 000 000, OrderId: ord_5521)
    deactivate Recon
    
    Note over Kafka: [[01_stream_b2b_bnpl|credit-limit-service]] слушает топик<br/>и мгновенно восстанавливает револьверный лимит покупателя!
```

---

## 5. Доменная модель леджера (Data Schema)

```mermaid
erDiagram
    LEDGER_ACCOUNT ||--o{ LEDGER_ENTRY : contains
    LEDGER_TRANSACTION ||--|{ LEDGER_ENTRY : groups
    VIRTUAL_ACCOUNT ||--o{ INBOUND_PAYMENT : receives
    INBOUND_PAYMENT ||--o{ PAYMENT_MATCHING_RECORD : matched_to

    LEDGER_ACCOUNT {
        uuid id PK
        string account_number UK "e.g. 1200.RUB.BUYER_INN"
        string account_type "ASSET, LIABILITY, EQUITY, REVENUE, EXPENSE"
        string currency
        decimal current_balance
        int version
    }

    LEDGER_TRANSACTION {
        uuid id PK
        string transaction_type "ORDER_CAPTURE, DISBURSEMENT, REPAYMENT, REFUND"
        string idempotency_key UK
        string description
        timestamp posted_at
    }

    LEDGER_ENTRY {
        uuid id PK
        uuid transaction_id FK
        uuid account_id FK
        string direction "DEBIT, CREDIT"
        decimal amount
    }

    VIRTUAL_ACCOUNT {
        uuid id PK
        string virtual_account_number UK
        string uin_code UK
        uuid buyer_id
        uuid order_id
        string status "ACTIVE, CLOSED"
    }

    INBOUND_PAYMENT {
        uuid id PK
        string bank_payment_id
        decimal amount
        string payer_inn
        string purpose_text
        string uin_extracted
        string status "MATCHED, PARTIALLY_MATCHED, UNIDENTIFIED"
        timestamp received_at
    }
```

---

## 6. Ключевые архитектурные решения

> [!important] Консистентность леджера и изоляция транзакций
> Чтобы избежать гонок при одновременных проводках по одному счету (например, массовые выплаты или одновременные зачисления), в `double-entry-ledger-service` используется уровень изоляции **Read Committed с явной пессимистической блокировкой счетов в детерминированном порядке**:
> ```sql
> SELECT * FROM ledger_account 
> WHERE id IN (:debitAccountId, :creditAccountId) 
> ORDER BY id ASC 
> FOR UPDATE;
> ```
> Сортировка по возрастанию ID (`ORDER BY id ASC`) математически гарантирует **отсутствие дедлоков** при параллельных транзакциях.

> [!note] Неизменяемость и криптографический аудит-трейл (Chained Hashes)
> Каждая транзакция леджера содержит поле `prev_tx_hash` и собственный `tx_hash = SHA256(prev_tx_hash + entries_payload + timestamp)`. Это формирует классическую структуру хэш-цепочки (Merkle chain) прямо внутри реляционной БД PostgreSQL. Любая попытка несанкционированного изменения балансов злоумышленником или сбоем БД нарушает контрольную сумму и немедленно детектируется фоновым аудитором целостности.
