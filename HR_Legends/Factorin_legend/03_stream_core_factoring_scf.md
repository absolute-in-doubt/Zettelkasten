# Стрим 3: Core Factoring & Supply Chain Finance

> [!important] Контекст стрима и роль
> Стрим **Core Factoring & Supply Chain Finance (SCF)** — исторический фундамент платформы Factorin. Он автоматизирует классический и реверсивный факторинг для крупнейших федеральных торговых сетей («Магнит», «Дикси», X5 и др.), их тысяч поставщиков (FMCG, агрохолдинги, производители) и более чем 30 банков и факторинговых компаний.
> 
> **Связь с B2B BNPL:** Механика BNPL для бизнеса — это технологическая эволюция факторинга: от пакетной обработки реестров поставок в ритейле к мгновенному финансированию единичных заказов в e-commerce. Стрим Core Factoring обеспечивает пулы ликвидности от институциональных инвесторов и банков, которые также фондируют сделки B2B BNPL.

---

## 1. Миссия и границы домена (Domain Boundaries)

Стрим решает следующие задачи:
- Прием, валидация и нормализация реестров поставок и электронных накладных (УПД/ТОРГ-12).
- Автоматическая верификация поставок со стороны покупателя-ритейлера (подтверждение факта приемки товара без претензий через ERP или ЮЗЭДО).
- Проведение электронных котировочных аукционов (B2B Auction Engine) среди банков за право профинансировать реестр поставок по наименьшей процентной ставке.
- Реализация программ **Динамического дисконтирования (Dynamic Discounting)**: досрочная оплата поставщикам за счет свободной ликвидности самого покупателя.
- Формирование пакетов уступки прав требования и передача их на регистрацию в [[06_stream_dlt_notary_boundary|DLT Notary]] для исключения двойного залога.

### Что НЕ входит в границы стрима:
- Стрим **не** обслуживает чекаут интернет-магазинов (зона ответственности [[01_stream_b2b_bnpl|Стрима 1: B2B BNPL]]).
- Стрим **не** занимается проводками по счетам и прямыми банковскими переводами (зона ответственности [[04_stream_ledger_clearing_settlement|Стрима 4: Ledger & Settlement]]).

---

## 2. Архитектура сервисов стрима

```mermaid
flowchart TD
    subgraph External_Actors["Участники экосистемы"]
        Supplier["Поставщик (FMCG / МСБ)"]
        Retailer_ERP["ERP Ритейлера (SAP / 1С / Oracle)"]
        Banks["30+ Банков и Факторов (Сбер, Альфа, МТС, ВТБ)"]
    end

    subgraph SCF_Core["Контур Core Factoring & SCF"]
        Registry_Svc["invoice-registry-service<br/>(Master Invoices & Validation)"]
        Verif_Svc["delivery-verification-service<br/>(ERP Acceptance Bridge)"]
        Auction_Svc["auction-quotation-engine<br/>(Competitive Bidding & Matching)"]
        Discounting_Svc["dynamic-discounting-service<br/>(Early Payment by Buyer)"]
        Factor_GW["factor-gateway<br/>(Multi-Bank Integration Hub)"]
    end

    subgraph Platform_Services["Смежные платформенные сервисы"]
        EDI["[[05_stream_integration_edi_gateway|edi-connector-service]]"]
        DLT["[[06_stream_dlt_notary_boundary|dlt-notary-gateway]]"]
        Ledger["[[04_stream_ledger_clearing_settlement|double-entry-ledger-service]]"]
        Kafka[("Apache Kafka Event Bus")]
    end

    Supplier -->|Загрузка реестра накладных| Registry_Svc
    EDI -->|УПД с отметкой приемки| Registry_Svc
    Retailer_ERP -->|API: Акцепт приемки партии| Verif_Svc
    
    Registry_Svc --> Verif_Svc
    Verif_Svc -->|Kafka: invoice.verified| Auction_Svc
    Verif_Svc -->|Kafka: invoice.verified| Discounting_Svc

    Banks <-->|Ставки / Котировки в реальном времени| Auction_Svc
    Auction_Svc -->|Победитель определен| Factor_GW
    Factor_GW -->|Выдача транша| Banks

    Factor_GW -->|gRPC: Регистрация уступки| DLT
    Factor_GW -->|Kafka: tranche.funded| Ledger
```

---

## 3. Детальное описание микросервисов

### 3.1. `invoice-registry-service`
- **Назначение:** Мастер-каталог всех товарных накладных, актов приема-передачи и реестров поставок. Отвечает за дедупликацию, проверку контрольных сумм и контроль уникальности накладных.
- **Стек:** Java 17, Spring Boot 3, PostgreSQL, Flyway, Redis.
- **Особенности:**
  - Обработка больших пакетов: способность принимать реестры до 50 000 накладных в едином ZIP/XML архиве с параллельной потоковой обработкой (StAX XML Parser + Spring Batch).
  - Формирование уникального цифрового слепка документа:
    $$\text{InvoiceFingerprint} = \text{SHA256}(\text{SupplierINN} + \text{BuyerINN} + \text{DocNumber} + \text{DocDate} + \text{Amount})$$

### 3.2. `delivery-verification-service`
- **Назначение:** Автоматическое сопоставление данных накладной от поставщика с данными о приемке на складе покупателя (Goods Receipt Note в SAP/1С).
- **Стек:** Java 21, Spring Boot, PostgreSQL, Kafka Streams (join потока накладных поставщиков и потока акцептов торговой сети).
- **Бизнес-логика:** Выявление расхождений (недопоставки, бой товара, ценовые споры). К финансированию допускаются только накладные со статусом `ACCEPTED_WITHOUT_DISPUTE`.

### 3.3. `auction-quotation-engine`
- **Назначение:** Высоконагруженный движок проведения конкурентных аукционов за финансирование.
- **Стек:** Java 21, Virtual Threads, In-Memory Matching Engine, Redis, PostgreSQL.
- **Режимы аукциона:**
  1. **Быстрый аукцион (Time-Window Auction):** Реестр выставляется на торги на 15 минут. Факторы присылают процентные ставки (годовые). Побеждает предложение с наименьшей эффективной ставкой.
  2. **Авто-аллокация по лимитам (Direct Routing):** Если у поставщика есть согласованные генеральные соглашения с конкретными банками, транш уходит в банк с наибольшим доступным лимитом и наименьшей базовой ставкой.

> [!important] Архитектурное решение: Мультитенантная изоляция коммерческой тайны
> Банки-конкуренты (например, Альфа-Банк, Сбер Факторинг и МТС Банк) работают на единой платформе Factorin. Раскрытие информации о ставках конкурентов или клиентской базе поставщиков недопустимо по требованиям антимонопольного законодательства и банковской тайны.
> 1. В `auction-quotation-engine` реализован строгий **Blind Auction Pattern**: банки видят только агрегированные параметры реестра (общая сумма, срок отсрочки, риск-грейд дебитора-ритейлера), но не видят ставок других участников.
> 2. Данные заявок шифруются на уровне колонок БД с использованием раздельных ключей шифрования для каждого финансового института (Vault Transit Secrets Engine).

### 3.4. `dynamic-discounting-service`
- **Назначение:** Автоматизация расчетов досрочной оплаты за счет собственной ликвидности покупателя.
- **Стек:** Java 17, Spring Boot, PostgreSQL.
- **Формула расчета дисконта (Dynamic APR):**
  $$\text{DiscountAmount} = \text{InvoiceTotal} \times \left( \frac{\text{AnnualRate}}{365} \right) \times (\text{StandardDueDate} - \text{EarlyPaymentDate})$$
  - Если ритейлер имеет свободные остатки на счетах, ему выгоднее профинансировать поставщика под 18-22% годовых доходности, чем держать средства на депозите в банке.

### 3.5. `factor-gateway`
- **Назначение:** Интеграционный хаб с банковскими бэк-офисами (АБС / Факторинговые системы).
- **Стек:** Java 21, Spring Integration, Apache Camel, mTLS, ISO 20022 XML / JSON REST.

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-SCF-01: Загрузка реестра накладных и автоматическая верификация приемки

```mermaid
sequenceDiagram
    autonumber
    actor Supplier as Поставщик
    participant Reg as invoice-registry-service
    participant Verif as delivery-verification-service
    participant Retailer as ERP Торговой сети (Магнит/X5)
    participant Kafka as Apache Kafka

    Supplier->>Reg: POST /v1/invoices/batch (500 УПД)
    Reg->>Reg: Валидация форматов и расчет SHA256 Fingerprint
    Reg->>Verif: POST /v1/verification/check-invoices (BatchId)
    
    Verif->>Retailer: Запрос подтверждения приемки (GRN Matching)
    Retailer-->>Verif: 480 УПД принято полностью, 20 имеют вычеты по браку
    
    Verif->>Reg: Обновить статусы: 480 VERIFIED, 20 DISPUTED
    Verif->>Kafka: Publish Event: scf.invoices.verified (BatchId, TotalSum: 48 500 000 RUB)
    Reg-->>Supplier: Реестр проверен: Доступно к финансированию 48.5 млн руб
```

---

### UC-SCF-02: Котировочный аукцион между банками за финансирование транша

```mermaid
sequenceDiagram
    autonumber
    actor Supplier as Поставщик
    participant Auction as auction-quotation-engine
    participant Bank1 as Банк А (Сбер)
    participant Bank2 as Банк Б (МТС Банк)
    participant Bank3 as Банк В (Альфа)
    participant DLT as [[06_stream_dlt_notary_boundary|dlt-notary-gateway]]
    participant FactorGW as factor-gateway

    Supplier->>Auction: Запуск аукциона на лот 48.5 млн руб (Срок: 45 дней)
    Auction->>Auction: Открытие торгового окна на 15 минут
    
    par Банки присылают котировки ставки
        Bank1->>Auction: Котировка 19.2% годовых
    and
        Bank2->>Auction: Котировка 18.7% годовых
    and
        Bank3->>Auction: Котировка 18.9% годовых
    end
    
    Note over Auction: Таймер истек. Определение победителя.<br/>Банк Б победил со ставкой 18.7%!
    
    Auction->>DLT: Регистрация уступки денежного требования в пользу Банка Б
    DLT-->>Auction: Хэш транзакции записан в распределенный реестр
    
    Auction->>FactorGW: Передать транш на выплату в Банк Б
    FactorGW-->>Bank2: Выпустить финансирование на счет поставщика
```

---

## 5. Доменная модель реестров и аукционов

```mermaid
erDiagram
    INVOICE_BATCH ||--|{ INVOICE_DOCUMENT : contains
    INVOICE_DOCUMENT ||--o{ AUCTION_LOT_ITEM : included_in
    AUCTION_LOT ||--|{ AUCTION_LOT_ITEM : aggregates
    AUCTION_LOT ||--o{ BANK_QUOTATION_BID : receives

    INVOICE_DOCUMENT {
        uuid id PK
        string invoice_number
        date invoice_date
        string supplier_inn
        string buyer_inn
        decimal total_amount
        decimal verified_amount
        string status "DRAFT, VERIFIED, IN_AUCTION, FUNDED, PAID"
        string dlt_registry_hash
    }

    AUCTION_LOT {
        uuid id PK
        string lot_number
        decimal aggregate_amount
        timestamp window_starts_at
        timestamp window_ends_at
        string status "OPEN, CLOSED, ASSIGNED, CANCELLED"
        uuid winning_factor_id FK
        decimal winning_rate
    }

    BANK_QUOTATION_BID {
        uuid id PK
        uuid lot_id FK
        uuid factor_id FK
        decimal proposed_rate
        timestamp submitted_at
        boolean is_winning
    }
```

---

## 6. Ключевые проектные решения

> [!tip] Потоковая дедупликация и Kafka Idempotence
> При одновременной загрузке накладных через API и через операторов ЭДО (Диадок) одна и та же накладная может поступить дважды с разницей в секунды.
> В `invoice-registry-service` используется распределенный фильтр Блума (Redis Bloom Filter) по составному ключу `hash(SupplierINN + InvoiceNumber + InvoiceDate)`. Это позволяет отсекать до 99.9% дубликатов на сетевом слое без выполнения тяжелых `SELECT` запросов в PostgreSQL.
