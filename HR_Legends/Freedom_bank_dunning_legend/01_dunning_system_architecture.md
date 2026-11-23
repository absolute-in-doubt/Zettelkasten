# Архитектура сервисов и доменная модель B2B Dunning

> [!important] Контекст микросервисной архитектуры
> Платформа **B2B Dunning & Collection** в Freedom Bank построена по принципам **Domain-Driven Design (DDD)** и **Event-Driven Architecture (EDA)**.
> 
> Сервисы платформы полностью изолированы от тяжелого монолитного ядра АБС Colvir и взаимодействуют с ним и другими общебанковскими системами через специализированные **Anti-Corruption Layers (ACL-адаптеры)**. Это позволяет запускать высокоскоростные сценарии автосписания, цифровой реструктуризации и мониторинга государственных реестров без риска перегрузки банковского ядра.

---

## 1. Карта микросервисов и связей платформы

```mermaid
flowchart TD
    subgraph Inbound_Triggers["Входящие триггеры и события"]
        Risk_EWS["Risk / Early Warning System<br/>(сигнал просрочки: risk.overdue.detected)"]
        Colvir_Event["Colvir Core Banking Scheduler<br/>(остаток по графику не внесен в дату T)"]
        Ops_UI["Freedom Business Operator Desk<br/>(ручное управление делом)"]
        Borrower_UI["Freedom Business Portal / Mobile<br/>(клиент запрашивает реструктуризацию)"]
    end

    subgraph Dunning_Core_Domain["Контур B2B Dunning & Collection (Зона ответственности стрима)"]
        Case_Svc["debt-case-service<br/>(Aggregate Root: DebtCase & State Machine)"]
        Orchestrator["dunning-workflow-orchestrator<br/>(Camunda BPMN Saga Runner)"]
        Recovery_Engine["auto-recovery-engine<br/>(Waterfall Sweeping & Direct Debit)"]
        Restructuring_Svc["b2b-restructuring-service<br/>(Offer Generator, Terms & Amortization)"]
        Encumbrance_Svc["legal-encumbrance-service<br/>(GovTech Monitor: АИС ОИП / КГД / ПКБ)"]
        Notary_Svc["legal-notary-handover-service<br/>(ЕНИС Нотариат & ЧСИ Dossier)"]
        Audit_Svc["dunning-audit-service<br/>(Immutable Audit & Legal Trail)"]
    end

    subgraph Shared_Bank_Adapters["Общебанковские интеграционные адаптеры (ACL Layer)"]
        Colvir_Adapter["colvir-abs-adapter<br/>(REST/MQ к АБС Colvir: балансы, списания)"]
        FPay_Adapter["freedom-pay-adapter<br/>(Client to docs.freedompay.kz Gateway API)"]
        Notif_Adapter["notification-platform-adapter<br/>(Enterprise Hub: Push, SMS, WhatsApp)"]
        Gov_Adapter["govtech-smartbridge-adapter<br/>(Шлюз Smart Bridge к АИС ОИП, КГД, ЕНИС)"]
    end

    subgraph External_Bank_Core["Общебанковские и внешние платформы"]
        ABS[("АБС Colvir Core Banking")]
        FPay_API["Freedom Pay API (api.freedompay.kz)"]
        Notif_Hub["Enterprise Notification Platform"]
        State_Registries[("Госреестры: АИС ОИП, КГД, ЕНИС")]
    end

    %% Trigger flows
    Risk_EWS -->|Kafka: risk.overdue.detected| Case_Svc
    Colvir_Event -->|Kafka: colvir.contract.overdue| Case_Svc
    Ops_UI --> Case_Svc
    Borrower_UI --> Restructuring_Svc

    %% Core orchestration
    Case_Svc -->|Kafka: dunning.case.opened| Orchestrator
    Case_Svc -->|Kafka: dunning.stage.escalated| Orchestrator
    Orchestrator -->|Команда на списание долга| Recovery_Engine
    Orchestrator -->|Команда сформировать оффер| Restructuring_Svc
    Orchestrator -->|Запрос проверки арестов| Encumbrance_Svc
    Orchestrator -->|Эскалация в Legal -День 60+| Notary_Svc

    %% Adapter calls
    Recovery_Engine --> Colvir_Adapter
    Recovery_Engine --> FPay_Adapter
    Orchestrator --> Notif_Adapter
    Encumbrance_Svc --> Gov_Adapter
    Notary_Svc --> Gov_Adapter

    %% Outbound connections
    Colvir_Adapter <--> ABS
    FPay_Adapter <--> FPay_API
    Notif_Adapter <--> Notif_Hub
    Gov_Adapter <--> State_Registries

    %% Feedback loops
    Recovery_Engine -.->|Kafka: dunning.payment.collected| Case_Svc
    Encumbrance_Svc -.->|Kafka: encumbrance.hold.detected| Case_Svc
    Restructuring_Svc -.->|Kafka: restructuring.terms.applied| Case_Svc
```

---

## 2. Детальная спецификация микросервисов стрима

### 2.1. `debt-case-service` (Агрегат проблемного актива)
- **Назначение:** Единый источник правды (Source of Truth) по статусу и контексту взыскания для каждого проблемного договора (кредит ТОО, микрокредит ИП, факторинговый транш поставщика, займ селлера).
- **Стек:** Java 21, Spring Boot 3.2, PostgreSQL 16 (база `cases_db`), **jOOQ** (для аналитических выборок портфеля), Flyway, Spring gRPC.
- **Ключевые обязанности:**
  - Открытие дела (`DebtCase`) по сигналу просрочки и присвоение стадии (DPD).
  - Ведение версионированного состояния агрегата (`aggregateVersion` для контроля порядка событий).
  - Управление блокировкой дела: исключительное владение сущностью `DebtCaseLock` (3NF) в `cases_db` (PostgreSQL), атомарная выдача и освобождение аренд (Leases) по gRPC с защитой через Fencing Token.
  - Публикация событий через Transactional Outbox (Debezium CDC).

### 2.2. `dunning-workflow-orchestrator` (Движок сценариев взыскания)
- **Назначение:** Оркестрация долгоживущих процессов урегулирования задолженности (Sagas) на основе нотации BPMN.
- **Стек:** Java 21, Spring Boot 3, **Camunda Platform 7/8**, PostgreSQL.
- **Стадии процесса (Dunning Pipeline):**
  1. **Pre-Due (T-5 .. T-1):** Проверка достаточности средств на счетах в АБС Colvir, мягкое превентивное напоминание через WhatsApp / Freedom Business Push.
  2. **Soft Dunning (DPD 1 .. 30):** Активация автосписания (Auto-Recovery), регулярные повторы попыток, предложение онлайн-реструктуризации.
  3. **Medium Dunning (DPD 31 .. 60):** Выставление Платежных требований-поручений (ПТП) в другие банки через КЦМР, мониторинг арестов счетов в АИС ОИП, блокировка кредитных лимитов во всех сервисах Freedom.
  4. **Hard & Legal (DPD 61+):** Подготовка пакета на совершение исполнительной надписи нотариуса (ЕНИС), передача в палату ЧСИ.

### 2.3. `auto-recovery-engine` (Многоканальный движок списания)
- **Назначение:** Высокопроизводительное автоматическое списание задолженности с использованием всех доступных банку финансовых рельсов.
- **Стек:** Java 21, Spring Boot, PostgreSQL, Resilience4j, Redis.

> [!tip] Архитектурный паттерн: Waterfall Sweeping (Каскадное автосписание)
> Для максимальной эффективности возврата средств и минимизации комиссионных издержек `auto-recovery-engine` применяет строгую каскадную иерархию (Waterfall Priority):
> 
> 1. **Рельс 1 (Внутренние текущие счета в Freedom Bank):** Списание в АБС Colvir со счетов ТОО/ИП в тенге (KZT) по праву безакцептного списания по договору займа. Комиссия 0%, исполнение моментальное.
> 2. **Рельс 2 (Валютные счета клиента):** При нехватке KZT — безакцептная конвертация с валютных счетов (USD, EUR, RUB) по курсу банка в АБС Colvir.
> 3. **Рельс 3 (Выручка эквайринга Freedom Pay):** Для клиентов-мерчантов — списание через эндпоинт `/api/v5/partner/settlement-partitions/` из ежедневного пула накопленного эквайринга до выплаты на расчетный счет.
> 4. **Рельс 4 (Рекуррентные токены карт Freedom Pay):** Для ИП и директоров, привязавших карты при оформлении — списание через Server-to-Server Gateway API Freedom Pay (`/v1/gateway/payments/recurring`).
> 5. **Рельс 5 (Межбанковские ПТП):** При длительной просрочке — выставление требований к счетам должника в Kaspi, Halyk, Forte через КЦМР НБРК.

### 2.4. `b2b-restructuring-service` (Сервис цифровой реструктуризации)
- **Назначение:** Расчет условий урегулирования задолженности и онлайн-заключение допсоглашений.
- **Стек:** Java 17, Spring Boot, PostgreSQL.
- **Инструменты реструктуризации:**
  - Кредитные каникулы (отсрочка выплаты основного долга на срок до 6 месяцев с уплатой только процентов).
  - Пролонгация договора (увеличение срока займа для снижения ежемесячного аннуитетного платежа).
  - Списание штрафных санкций и пеней при условии единовременного погашения просроченного основного долга.
- **Подписание:** Интеграция с сервисом ЭЦП / SMS-OTP через eGov/Digital ID.

### 2.5. `legal-encumbrance-service` (Мониторинг государственных обременений)
- **Назначение:** Защита интересов банка от внешних юридических ограничений, наложенных сторонними кредиторами или налоговыми органами.
- **Стек:** Java 21, Virtual Threads, Spring Boot, PostgreSQL, Redis.
- **Интеграционные шины:**
  - **АИС ОИП МЮ РК:** Выявление возбужденных исполнительных производств, наложенных арестов на банковские счета должника частными судебными исполнителями (ЧСИ).
  - **КГД МФ РК:** Проверка решений о приостановлении расходных операций по счетам из-за налоговой задолженности или несдачи отчетности.
  - **ПКБ / ГКБ:** Получение дефолтных триггеров по займам клиента в других БВУ (банках второго уровня).

### 2.6. `legal-notary-handover-service` (Автоматизированный нотариат и ЧСИ)
- **Назначение:** Перевод дела на стадию принудительного исполнения без длительных судебных тяжб.
- **Стек:** Java 17, Spring Boot, Apache PDFBox, Zip4j.
- **Особенности:**
  - Формирование структурированного электронного заявления на совершение **Исполнительной надписи нотариуса** по нормам Закона РК «О нотариате».
  - Передача в ЕНИС (Единая нотариальная информационная система).
  - После регистрации надписи — автоматическая выгрузка исполнительного документа в систему Республиканской палаты ЧСИ для возбуждения производства в АИС ОИП.

---

## 3. Слой общебанковских адаптеров (Anti-Corruption Layer)

> [!important] Принцип изоляции банковского ядра (The Core Banking Decoupling)
> Сервисы стрима Dunning **никогда** не вызывают базу данных АБС Colvir напрямую через SQL или DB-линки. 
> Все взаимодействия инкапсулированы в модуле `colvir-abs-adapter`, который преобразует доменные команды Dunning в безопасные внутренние сервисные вызовы (REST / IBM MQ / SOAP). Если АБС Colvir встает на ночное закрытие банковского дня (End of Day Processing), адаптер буферизует команды списания в очереди с гарантией последующей обработки.

### Спецификация адаптеров:

| Адаптер | Целевая система | Протокол | Назначение |
|---|---|---|---|
| **`colvir-abs-adapter`** | АБС Colvir Banking System | REST / IBM MQ / WSDL | Запрос сальдо счетов заемщика, выставление блокировок, безакцептное списание (Internal Direct Debit), проведение частичных и полных погашений, актуализация графика. |
| **`freedom-pay-adapter`** | Платежный шлюз Freedom Pay (`api.freedompay.kz`) | HTTPS REST (HMAC-SHA256 подпись) | Выполнение рекуррентных списаний по токенам карт (`/v1/gateway/payments/recurring`), удержание доли эквайринговой выручки (`/api/v5/partner/settlement-partitions`), получение вебхуков статуса. |
| **`notification-platform-adapter`** | Enterprise Notification Platform | Apache Kafka / REST | Формирование команд отправки уведомлений (`cmd.send_notification`) в мультиканальный шлюз (Push в Freedom Business, SMS через местных операторов Kcell/Beeline/Tele2, WhatsApp Business API). |
| **`govtech-smartbridge-adapter`** | Государственный шлюз РК (Smart Bridge) | HTTPS / mTLS / XML ГОСТ | Асинхронные batch-запросы в АИС ОИП (Министерство юстиции РК), ЕНИС (Нотариат) и КГД МФ РК. |

---

## 4. Доменная модель данных (ER-диаграмма)

```mermaid
erDiagram
    DEBT_CASE ||--o| DEBT_CASE_LOCK : protected_by
    DEBT_CASE ||--|{ RECOVERY_ATTEMPT : executes
    DEBT_CASE ||--o{ RESTRUCTURING_PROPOSAL : undergoes
    DEBT_CASE ||--o{ LEGAL_ENCUMBRANCE_RECORD : monitored_for
    DEBT_CASE ||--o| NOTARY_ENFORCEMENT_CASE : escalated_to

    DEBT_CASE {
        uuid id PK
        string case_number UK
        string contract_number
        string product_type "SME_LOAN, FACTORING_TRANCHE, OVERDRAFT, MCA"
        string borrower_bin_iin
        string borrower_name
        decimal principal_overdue
        decimal interest_overdue
        decimal penalty_amount
        decimal total_overdue_amount
        int dpd "Days Past Due"
        string dunning_stage "PRE_DUE, SOFT, MEDIUM, HARD, LEGAL"
        string status "NEW, ACTIVE, LOCKED_IN_PROCESS, REST_OFFERED, DISPUTED, SETTLED, RESTRUCTURED_CLOSED, DEFAULTED_LEGAL"
        int aggregate_version
        timestamp opened_at
        timestamp last_action_at
    }

    DEBT_CASE_LOCK {
        uuid debt_case_id PK,FK
        string lock_type "RECOVERY_SWEEP, RESTRUCTURING, LEGAL_HANDOVER, DISPUTE_HOLD"
        string owner_service "auto-recovery-engine, b2b-restructuring-service, etc."
        uuid fencing_token UK
        timestamp acquired_at
        timestamp expires_at
    }

    RECOVERY_ATTEMPT {
        uuid id PK
        uuid debt_case_id FK
        string rail "COLVIR_INTERNAL, FREEDOM_PAY_CARD, FREEDOM_PAY_ACQUIRING, PTP_INTERBANK"
        decimal requested_amount
        decimal collected_amount
        string status "PENDING, SUCCESS, PARTIAL, FAILED"
        string external_transaction_id
        string failure_reason
        timestamp executed_at
    }

    RESTRUCTURING_PROPOSAL {
        uuid id PK
        uuid debt_case_id FK
        string proposal_type "GRACE_PERIOD, EXTENSION, PENALTY_WAIVER"
        decimal original_monthly_payment
        decimal new_monthly_payment
        int grace_period_months
        int new_term_months
        string status "DRAFT, OFFERED, ACCEPTED, SIGNED_EDS, REJECTED, EXPIRED"
        timestamp offered_at
        timestamp signed_at
    }

    LEGAL_ENCUMBRANCE_RECORD {
        uuid id PK
        uuid debt_case_id FK
        string registry_type "AIS_OIP, KGD_TAX, PKB_DEFAULT"
        string enforcement_id "Номер ИП ЧСИ / Уведомления КГД"
        string authority_name "ФИО ЧСИ / УГД по району"
        decimal claim_amount
        string restriction_type "ACCOUNT_ARREST, TRAVEL_BAN, ASSET_SEIZURE"
        string status "ACTIVE, RELEASED"
        timestamp detected_at
    }

    NOTARY_ENFORCEMENT_CASE {
        uuid id PK
        uuid debt_case_id FK
        string enis_registration_number
        string notary_fio
        decimal notarial_fee
        string chsi_fio
        string ais_oip_production_number
        string status "SUBMITTED_ENIS, ENDORSED, SENT_TO_CHSI, PROCEEDING_OPENED"
        timestamp endorsed_at
    }
```

---

## 5. Модель состояний агрегата DebtCase (State Machine)

Жизненный цикл проблемного актива управляется конечным автоматом, в котором все мутации финансового состояния и запуск саг требуют валидного перехода:

```mermaid
stateDiagram-v2
    [*] --> NEW: risk.overdue.detected / colvir.contract.overdue

    state NEW {
        [*] --> ENRICHING_DATA
        ENRICHING_DATA --> ACTIVE: MDM Profile Loaded & Triage Completed
    }

    state ACTIVE {
        [*] --> PRE_DUE: T-5 .. T-1 days
        PRE_DUE --> SOFT_DUNNING: DPD 1 .. 30
        SOFT_DUNNING --> MEDIUM_DUNNING: DPD 31 .. 60
        MEDIUM_DUNNING --> HARD_COLLECTIONS: DPD 61+
    }

    %% Critical locks and transient transitions
    ACTIVE --> LOCKED_IN_PROCESS: AcquireLock(RECOVERY_SWEEP)
    LOCKED_IN_PROCESS --> ACTIVE: ReleaseLock (Partial or Failed Sweep)
    LOCKED_IN_PROCESS --> SETTLED: ReleaseLock & 100% Repaid

    ACTIVE --> REST_OFFERED: AcquireLock(RESTRUCTURING) & Offer Sent
    REST_OFFERED --> ACTIVE: Restructuring Expired / Rejected (ReleaseLock)
    REST_OFFERED --> RESTRUCTURED_CLOSED: Signed with EDS & ABS Schedule Updated

    ACTIVE --> DISPUTED: AcquireLock(DISPUTE_HOLD) by Debtor Complaint
    DISPUTED --> ACTIVE: Dispute Resolved (ReleaseLock)

    ACTIVE --> DEFAULTED_LEGAL: AcquireLock(LEGAL_HANDOVER) & Handed to CHSI

    %% Terminal states
    SETTLED --> [*]
    RESTRUCTURED_CLOSED --> [*]
    DEFAULTED_LEGAL --> [*]
```

---

## 6. Спецификация бизнес-блокировки DebtCaseLock (3NF)

> [!important] Концепция: Единый эксклюзивный мьютекс с типизацией
> **У нас ОДНА блокировка на `DebtCase`, а не несколько параллельных!**
> Финансовый инвариант: денежное обязательство неделимо. Нельзя одновременно списывать средства с карты должника и одновременно согласовывать с ним новый график реструктуризации или направлять долг нотариусу. Любое изменение суммы долга в процессе согласования аннулирует условия допсоглашения.
> 
> Поэтому `DEBT_CASE_LOCK` — это **строго 1-к-(0..1) отношение** к `DEBT_CASE`. В каждый момент времени у дела может быть **не более одного** активного держателя блокировки.

### Спецификация блокировки:
* **Название сущности:** `DebtCaseLock` (таблица `debt_case_lock`).
* **Где хранится:** База данных `cases_db` (PostgreSQL), принадлежащая сервису `debt-case-service`. Никакие другие сервисы не имеют прямого SQL-доступа к этой таблице.
* **Взаимодействие:** Исключительно через gRPC API сервиса `debt-case-service` (`AcquireLock`, `ReleaseLock`, `HeartbeatLock`).
* **Защита от зомби-процессов:** Каждой выдаче присваивается `fencing_token` (UUIDv7) и жесткий `expires_at` (TTL). Если сервис-владелец упал, блокировка автоматически считается истекшей, исключая вечный дедлок.

### Матрица использования блокировки по Use Cases:

| Тип блокировки (`lock_type`) | Кем берется (`owner_service`) | При каком событии / сценарии | TTL (Lease Time) | Поведение при отказе в локе |
|---|---|---|---|---|
| **`RECOVERY_SWEEP`** | `auto-recovery-engine` | Старт каскада автосписания (Colvir + Freedom Pay). | 60 секунд (с продлением по heartbeat). | Пропуск раунда списания до освобождения дела. |
| **`RESTRUCTURING`** | `b2b-restructuring-service` | Клиент открыл оффер каникул/пролонгации в приложении и начал подписание. | 5 рабочих дней (время на подписание ЭЦП). | Клиент получает сообщение: *«Идет обработка текущего платежа, попробуйте через 1 минуту»*. |
| **`LEGAL_HANDOVER`** | `legal-notary-handover-service` | Формирование справки-расчета для ЕНИС и отправка нотариусу. | 24 часа. | Перенос отправки до завершения активной транзакции. |
| **`DISPUTE_HOLD`** | `dispute-service` / Оператор | Покупатель подал претензию на брак товара по факторингу. | 14 календарных дней (Grace). | Полная заморозка автосписаний и начисления штрафов. |

---

## 7. Ключевые архитектурные решения стрима

> [!important] Идемпотентность и защита от повторных списаний
> В условиях автоматического списания по нескольким каналам (счета Colvir + карты Freedom Pay) критически недопустимо списать долг дважды.
> 1. Перед запуском раунда списания `auto-recovery-engine` вызывает `debt-case-service.AcquireLock(RECOVERY_SWEEP)` и получает `fencing_token`.
> 2. Каждый внешний вызов в Freedom Pay API (`/v1/gateway/payments/recurring`) сопровождается уникальным `X-Request-Id` (UUIDv7) и параметром `pg_order_id`, привязанным к конкретной попытке взыскания (`recovery_attempt_id`).
> 3. При получении подтверждения списания остаток задолженности в `DebtCase` уменьшается атомарно, блокировка снимается, а последующие каскадные шаги Waterfall немедленно аннулируются.

> [!note] Оптимистическое версионирование агрегата (Saga Aggregate Version)
> Каждое изменение статуса дела или его суммы инкрементирует поле `aggregate_version`. Если параллельно приходят событие от ЧСИ об аресте счетов и вебхук от Freedom Pay об успешном списании, второе событие выполняет оптимистическую проверку:
> `UPDATE debt_case SET ... WHERE id = :id AND aggregate_version = :expectedVersion;`
> Это предотвращает состояние гонки (Race Condition) между разнородными асинхронными источниками событий.
