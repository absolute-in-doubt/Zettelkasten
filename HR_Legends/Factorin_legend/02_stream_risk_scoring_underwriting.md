# Стрим 2: Risk Scoring & Underwriting

> [!important] Контекст стрима и роль
> Стрим **Risk Scoring & Underwriting** является «мозгом» кредитных решений платформы Factorin. Его главная задача — за доли секунды (SLA < 1200 мс) оценить кредитоспособность юридического лица или ИП, выявить риски банкротства и мошенничества, а также рассчитать персонализированный револьверный лимит финансирования.
> 
> **Сравнение с Billie:** В Billie ядро андеррайтинга опирается на интеграции со Schufa, Creditreform, Dun & Bradstreet и реестром неплатежеспособности (Insolvenzregister). В Factorin аналогичный пайплайн адаптирован под российские открытые и коммерческие источники данных (СПАРК/Контур.Фокус, ФНС, ФССП, Картотека арбитражных дел КАД, Федресурс, БКИ).

---

## 1. Миссия и границы домена (Domain Boundaries)

Стрим решает следующие задачи:
- Сверхбыстрое обогащение профиля компании из внешних и внутренних источников данных.
- Проверка жестких стоп-факторов (Hard Stops): банкротство, ликвидация, приостановление операций по счетам ФНС, массовые директора/учредители.
- Расчет вероятности дефолта (Probability of Default, PD) и присвоение риск-грейда (A, B, C, D).
- Расчет максимального кредитного лимита (Credit Line Sizing) и условий отсрочки.
- Фоновый мониторинг портфеля дебиторов и обработка негативных событий (Stop-signals).

### Что НЕ входит в границы стрима:
- Стрим **не** хранит остатки зарезервированных и использованных денег по заказам (этим занимается `credit-limit-service` в [[01_stream_b2b_bnpl|Стриме 1]]).
- Стрим **не** взаимодействует с конечным пользователем через UI.

---

## 2. Архитектура сервисов стрима

```mermaid
flowchart TD
    subgraph Inbound["Входящие запросы"]
        BNPL_Orch["[[01_stream_b2b_bnpl|bnpl-checkout-orchestrator]]"]
        Core_Factoring["[[03_stream_core_factoring_scf|auction-quotation-engine]]"]
        Scheduler["Risk Cron Job (Daily Limit Refresh)"]
    end

    subgraph Risk_Stream["Контур Risk & Underwriting"]
        Engine["underwriting-engine<br/>(Pipeline Coordinator & Decision Maker)"]
        Enrichment["data-enrichment-service<br/>(External Data Aggregator & ACL)"]
        Rules["risk-rules-engine<br/>(Hard Stops & Policy Rules)"]
        Fraud["fraud-prevention-service<br/>(Velocity & Graph Anomaly)"]
        Feature_Store[("Redis Feature Cache & Stale Data")]
    end

    subgraph External_APIs["Внешние провайдеры данных"]
        FNS["ФНС / ЕГРЮЛ"]
        SPARK["СПАРК / Контур.Фокус API"]
        FSSP["ФССП (Исполнительные производства)"]
        KAD["КАД Арбитр (Судебные иски)"]
        FEDRESURS["Федресурс (Банкротства/Лизинг)"]
        BKI["БКИ (НБКИ / ОКБ)"]
    end

    BNPL_Orch -->|POST /v1/underwriting/instant-score| Engine
    Core_Factoring -->|POST /v1/underwriting/batch-evaluate| Engine
    Scheduler -->|Trigger Portfolio Scan| Engine

    Engine -->|1. Fetch Features| Enrichment
    Enrichment <--> Feature_Store
    Enrichment --> FNS
    Enrichment --> SPARK
    Enrichment --> FSSP
    Enrichment --> KAD
    Enrichment --> FEDRESURS
    Enrichment --> BKI

    Engine -->|2. Check Hard Stops| Rules
    Engine -->|3. Evaluate Fraud Flags| Fraud
    Engine -->|4. Calculate PD & Limit| Engine
    
    Engine -->> BNPL_Orch: Decision (Approved/Declined, LimitAmount, RiskTier)
```

---

## 3. Детальное описание микросервисов

### 3.1. `underwriting-engine`
- **Назначение:** Главный диспетчер скорингового пайплайна. Управляет SLA времени ответа, объединяет результаты проверок правил, скоринговой модели и антифрода в итоговый кредитный вердикт.
- **Стек:** Java 21, Spring Boot 3.2, Virtual Threads (Project Loom для параллелизации внешних сетевых вызовов), PostgreSQL, Micrometer.
- **Логика расчета лимита:**
  $$\text{Assigned Limit} = \min\left(\text{Revenue} \times \text{Multiplier}_{\text{Tier}}, \text{MaxCap}_{\text{Merchant}}, \text{BureauLimit}\right)$$
  - Tier A (Низкий риск): мультипликатор до 15% месячной выручки, отсрочка до 90 дней.
  - Tier B (Средний риск): до 10% месячной выручки, отсрочка до 60 дней.
  - Tier C (Повышенный риск): до 5% месячной выручки, отсрочка до 30 дней.
  - Tier D (Высокий риск): отказ (Decline).

### 3.2. `data-enrichment-service`
- **Назначение:** Шлюз и слой адаптации (Anti-Corruption Layer) к десятку внешних B2B-реестров.
- **Стек:** Java 17, Spring WebFlux / Reactor-Netty, Redis, Resilience4j (Circuit Breakers + Timeouts).
- **Особенности:**
  - Кэширование агрегированных векторов признаков (Feature Vectors) в Redis со специфическим TTL для каждого типа данных:
    - Регистрационные данные ЕГРЮЛ: 7 дней.
    - Годовая бухгалтерская отчетность: 30 дней.
    - Исполнительные производства ФССП: 12 часов.
    - Блокировки счетов ФНС (БАНКИНФОРМ): 6 часов.

> [!important] Архитектурное решение: Latency Budget & Fallback Strategies
> При оформлении заказа в B2B интернет-магазине пользователь не может ждать дольше 1.5 секунд. При этом внешние государственные API (например, ФССП или картотека арбитражных судов) периодически отвечают медленно (>3-5 секунд) или падают с 500 ошибками.
> Для решения этой проблемы реализована концепция **Graceful Degradation**:
> 1. На каждый внешний запрос устанавливается жесткий таймаут (от 400 до 800 мс).
> 2. Если сервис возвращает таймаут, из Redis извлекаются `Stale Data` (данные предыдущей проверки).
> 3. Если данных нет вообще, активируется **Conservative Fallback Policy**:
>    - Критические проверки (банкротство, прекращение деятельности) не могут быть пропущены: сделка либо отклоняется, либо идет на ручную верификацию.
>    - Второстепенные проверки (сумма мелких судебных исков) игнорируются, но одобренный кредитный лимит срезается на 50% (Risk Haircut) до завершения ночного фонового аудита.

### 3.3. `risk-rules-engine`
- **Назначение:** Быстрый детерминированный движок проверки бизнес-правил (Hard Stops) на основе декларативных таблиц решений.
- **Стек:** Java 21, Drools / Spring Expression Language (SpEL), in-memory evaluation (<5 мс).
- **Ключевые стоп-факторы:**
  - Статус компании в ЕГРЮЛ: ликвидируется, в процессе реорганизации, исключена.
  - Наличие сообщений о намерении обратиться в суд с заявлением о банкротстве на Федресурсе.
  - Срок жизни бизнеса: менее 6 месяцев (для ИП) или менее 3 месяцев (для ООО).
  - Приостановление операций по счетам по решениям налоговых органов (ФНС 115-ФЗ).
  - Сумма активных производств ФССП превышает 20% от годовой выручки компании.

### 3.4. `fraud-prevention-service`
- **Назначение:** Выявление схем мошенничества и перехвата чужих юридических лиц (Corporate Identity Theft).
- **Стек:** Java 17, Spring Boot, Redis, Neo4j / PostgreSQL (анализ графовых связей).
- **Проверки:**
  - **Velocity Checks:** Превышение частоты заказов по одному ИНН с разных IP/устройств в течение часа.
  - **Signatory Verification:** Проверка соответствия введенного в виджете номера телефона известным контактам руководства (сверка с базой открытых контактов тендеров, ЕГРЮЛ и предыдущих заявок).
  - **Device & Geo Mismatch:** Заказ на доставку партии дорогостоящей электроники в гаражный массив при юридическом адресе в бизнес-центре другого региона.

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-RISK-01: Моментальный скоринг и выделение лимита при чекауте

```mermaid
sequenceDiagram
    autonumber
    participant Orch as [[01_stream_b2b_bnpl|bnpl-checkout-orchestrator]]
    participant Engine as underwriting-engine
    participant Enrich as data-enrichment-service
    participant Rules as risk-rules-engine
    participant Fraud as fraud-prevention-service

    Orch->>Engine: POST /v1/underwriting/instant-score<br/>(BuyerInn, Amount, MerchantId, SignerPhone, DeviceInfo)
    
    activate Engine
    Note over Engine: Запуск таймера Latency Budget (1200 ms)
    
    par Обогащение данных
        Engine->>Enrich: Parallel Fetch Features (INN)
        Enrich-->>Engine: Financials, Registries, FSSP, Bankruptcy status
    and Антифрод анализ
        Engine->>Fraud: Evaluate Anomaly Flags (Phone, Device, Geo)
        Fraud-->>Engine: FraudScore: 0.08 (Low Risk)
    end
    
    Engine->>Rules: Evaluate Hard Stops (Enriched Data)
    alt Сработал стоп-фактор (Банкротство / Блокировка счетов)
        Rules-->>Engine: STOP (Code: BANKRUPTCY_PROCEEDING)
        Engine-->>Orch: {approved: false, reasonCode: "HARD_STOP_ACTIVE"}
    else Стоп-факторов нет
        Rules-->>Engine: PASSED
        Engine->>Engine: Запуск скоринговой модели (Logistic Regression / XGBoost ONNX)
        Note over Engine: PD: 1.8% -> Risk Tier: A<br/>Calculate Credit Limit: 3 000 000 RUB
        Engine-->>Orch: {approved: true, assignedLimit: 3000000, riskTier: "A"}
    end
    deactivate Engine
```

---

### UC-RISK-02: Фоновый мониторинг портфеля и обработка стоп-сигналов (Stop-Signals)

- **Контекст:** Покупатель получил револьверный лимит 2 млн руб. Спустя месяц в отношении него кредиторы подали заявление о банкротстве в Арбитражный суд.
- **Поток:**
  1. `data-enrichment-service` слушает шину обновлений ЕФРСБ (Федресурс) и КАД Арбитр.
  2. При обнаружении публикации о банкротстве по ИНН публикуется событие `risk.stop_signal.detected (BuyerInn, Reason: BANKRUPTCY_PETITION)`.
  3. `underwriting-engine` принимает событие и переводит риск-статус компании в `FROZEN`.
  4. `underwriting-engine` публикует директиву в Kafka: `risk.credit_limit.freeze`.
  5. [[01_stream_b2b_bnpl|credit-limit-service]] мгновенно обнуляет `available_amount`, блокируя оформление новых заказов в рассрочку.
  6. [[07_stream_dunning_collections|dunning-orchestrator]] получает уведомление для взятия текущей непогашенной задолженности на усиленный контроль.

---

## 5. Модель данных кредитного профиля (Data Schema)

```mermaid
erDiagram
    BUYER_RISK_PROFILE ||--o{ RISK_DECISION_AUDIT : history
    BUYER_RISK_PROFILE ||--o{ ENRICHED_FEATURE_SNAPSHOT : snapshots

    BUYER_RISK_PROFILE {
        uuid id PK
        string inn UK
        string risk_tier "A, B, C, D"
        decimal calculated_limit
        decimal probability_of_default
        string status "ACTIVE, FROZEN, BLOCKED"
        timestamp last_scored_at
        timestamp next_review_at
    }

    RISK_DECISION_AUDIT {
        uuid id PK
        uuid profile_id FK
        string trigger_event "CHECKOUT, BATCH_SCAN, STOP_SIGNAL"
        string decision "APPROVED, REJECTED, REVIEW"
        string reject_reasons
        decimal requested_amount
        decimal approved_limit
        int latency_ms
        timestamp created_at
    }

    ENRICHED_FEATURE_SNAPSHOT {
        uuid id PK
        uuid profile_id FK
        decimal annual_revenue
        decimal net_profit
        decimal active_fssp_sum
        int litigation_cases_count
        boolean tax_arrears_flag
        boolean bankruptcy_flag
        string raw_data_payload_json
        timestamp fetched_at
    }
```

---

## 6. Важные инженерные решения

> [!tip] Pre-scoring и прогрев кэша (Warm-up) для Top-клиентов
> Чтобы при оформлении заказа чекаут работал со скоростью <100 мс, ночной batch-джоб анализирует базу покупателей подключенных B2B-магазинов. Для активных компаний заранее рассчитываются скоринговые баллы и заносятся в Redis. Когда такой клиент приходит на сайт, система мгновенно возвращает пре-одобренный лимит без синхронных походов во внешние реестры.

> [!note] Использование ONNX Runtime в Java для инференса ML-моделей
> Модели вероятности дефолта обучаются Data Science командой на Python (XGBoost / LightGBM) и экспортируются в формат **ONNX**. Микросервис `underwriting-engine` загружает модель через библиотеку `onnxruntime-java`. Это позволяет выполнять инференс нейросетевых и градиентных моделей прямо в памяти JVM за 2–4 миллисекунды без сетевых накладных расходов на вызовы Python-микросервисов.
