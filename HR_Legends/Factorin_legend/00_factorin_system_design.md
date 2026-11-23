# Factorin: High-Level System Design & Architecture Overview

> [!important] Легенда и позиционирование
> Данный пакет документов описывает целевую архитектуру платформы **Factorin**, декомпозицию на продуктово-технологические стримы, структуру микросервисов и детализированные юзкейсы.
> 
> **Профиль разработчика:** Senior / Lead Java Backend Developer.
> **Основной фокус:** **Стрим B2B BNPL & Embedded Trade Finance** (сервисы чекаута, динамических лимитов, оркестрации факторинговой рассрочки, интеграции со скорингом и финансовым леджером).
> **Блокчейн-контекст:** Разработчик **не занимался блокчейн-разработкой**. Слой DLT (Private Ethereum / Hyperledger) в архитектуре Factorin вынесен в изолированный инфраструктурный контур («DLT Notary / Shared Registry»), с которым Java-сервисы взаимодействуют исключительно через gRPC/Kafka-адаптер как с внешним сервисом нотариата для защиты от двойного финансирования.
> **Связь с Billie (Германия):** Архитектура B2B BNPL в Factorin концептуально идентична архитектуре европейских лидеров (Billie, Hokodo, Mondu), но адаптирована под правовое поле РФ/СНГ (ГК РФ ст. 824 о факторинге, 63-ФЗ об ЭДО/УКЭП, номинальные счета, СПАРК/ФНС/БКИ).

---

## 1. Бизнес-контекст и роль Factorin

**Factorin** — это открытая цифровая финтех-платформа (B2B-маркетплейс торгового финансирования и оборотного капитала), входящая в экосистему МТС. Платформа решает ключевую проблему B2B-торговли: **кассовые разрывы между поставщиками и покупателями**.

```
+----------------------------------------------------------------------------------------------------+
|                                      ЭКОСИСТЕМА FACTORIN                                          |
|                                                                                                    |
|   +--------------------------+   Поставка товаров    +--------------------------+                 |
|   |   Поставщики / Селлеры   | --------------------> |   Покупатели / Дебиторы  |                 |
|   |   (МСБ, FMCG, Дистриб.)  |                       |   (Ритейл, B2B-клиенты)  |                 |
|   +--------------------------+                       +--------------------------+                 |
|                │                                                   │                              |
|   Мгновенная   │                                                   │ Отсрочка платежа             |
|   оплата (Т+0) │                                                   │ (30-90 дней)                 |
|                ▼                                                   ▼                              |
|   +--------------------------------------------------------------------------------------------+  |
|   |                                     FACTORIN PLATFORM                                      |  |
|   |   [ B2B BNPL Checkout ] <---> [ Scoring & Limits ] <---> [ Multi-Bank Liquidity Engine ]   |  |
|   +--------------------------------------------------------------------------------------------+  |
|                                                ▲                                                  |
|                               Фондирование     │     Реестр сделок                                |
|                               и ликвидность    │     (защита от двойного учета)                   |
|                                                ▼                                                  |
|                      +-----------------------------------+    +--------------------+              |
|                      |   Банки и Факторинговые компании  |    | DLT Shared Network |              |
|                      |  (МТС Банк, Альфа, Сбер, ВТБ...)  |    | (Private Ethereum) |              |
|                      +-----------------------------------+    +--------------------+              |
+----------------------------------------------------------------------------------------------------+
```

### Ключевые продукты платформы:
1. **B2B BNPL & Embedded Finance (Флагманский продукт стрима):** Оплата с отсрочкой (Net 30/60/90) или в рассрочку частями прямо в корзине B2B e-commerce, на маркетплейсах или при выставлении инвойса. Покупатель получает товар сразу, продавец получает 100% средств мгновенно за вычетом комиссии, а финансирование обеспечивает банк-партнер.
2. **Классический и агентский реверсивный факторинг:** Финансирование поставок крупных торговых сетей («Магнит», «Дикси», X5 и др.) с котировочным аукционом между 30+ банками.
3. **Динамическое дисконтирование (Dynamic Discounting):** Досрочная оплата счетов покупателем из собственных свободных средств со скидкой.

---

## 2. Карта стримов платформы (Stream Breakdown)

Платформа разделена на слабосвязанные доменные стримы (Team Topologies: Stream-aligned teams, Platform teams, Complicated subsystem teams):

| № | Стрим | Роль команды | Основные сервисы |
|---|---|---|---|
| **01** | **[[01_stream_b2b_bnpl\|B2B BNPL & Embedded Finance]]** | **Core Stream (Фокус легенды)**: виджет чекаута, оркестрация BNPL-заказа, управление револьверными лимитами, скоринг покупателей у мерчанта, сессии финансирования. | `bnpl-checkout-orchestrator`, `bnpl-order-service`, `credit-limit-service`, `buyer-profile-service`, `financing-contract-service` |
| **02** | **[[02_stream_risk_scoring_underwriting\|Risk Scoring & Underwriting]]** | Принятие кредитных решений в реальном времени (<1.5 сек), интеграция с внешними источниками данных, расчет дефолтных рисков. | `underwriting-engine`, `data-enrichment-service`, `fraud-prevention-service`, `risk-rules-engine` |
| **03** | **[[03_stream_core_factoring_scf\|Core Factoring & Supply Chain Finance]]** | Реестры поставок для enterprise-ритейла, аукционы котировок между банками, факторинг без регресса/с регрессом. | `invoice-registry-service`, `auction-quotation-engine`, `delivery-verification-service`, `factor-gateway` |
| **04** | **[[04_stream_ledger_clearing_settlement\|Financial Ledger, Clearing & Settlement]]** | Двусторонняя бухгалтерская книга (Double-entry), управление номинальными счетами, матчинг входящих платежей, выплаты мерчантам. | `double-entry-ledger-service`, `virtual-account-reconciliation-service`, `payout-orchestration-service`, `bank-rail-adapter` |
| **05** | **[[05_stream_integration_edi_gateway\|Integrations, ERP & EDI Gateway]]** | Внешние шлюзы для мерчантов (REST/Webhooks), интеграции с 1С/SAP, обмен УПД через операторов ЮЗЭДО (Диадок, СБИС). | `edi-connector-service`, `erp-adapter-service`, `merchant-webhook-service`, `document-signing-service` |
| **06** | **[[06_stream_dlt_notary_boundary\|DLT Notary & Registry Boundary]]** | Изолированный слой защиты от повторной уступки накладных. Java-сервисы взаимодействуют через gRPC-клиент. | `dlt-notary-gateway`, `dlt-sync-worker`, `smart-contract-stub-service` |
| **07** | **[[07_stream_dunning_collections\|Dunning, Servicing & Collections]]** | Обслуживание просроченной задолженности, автоматические нотификации, расчет пеней, передача дел факторам. | `dunning-orchestrator`, `communication-service`, `legal-handover-service` |

---

## 3. Глобальная архитектура системы (Global Architecture)

```mermaid
flowchart TB
    subgraph Clients["Клиентский слой & Интеграции"]
        B2B_Store["B2B Интернет-магазин / Маркетплейс"]
        Buyer_UI["Виджет оплаты частями (BNPL Modal)"]
        Merchant_Portal["Личный кабинет поставщика"]
        Factor_Portal["Кабинет банка / фактора"]
        ERP["1С / SAP Корпоративных клиентов"]
    end

    subgraph Edge["Edge Layer"]
        API_GW["Kong API Gateway / Spring Cloud Gateway"]
        Auth_Service["Keycloak / OIDC (JWT + RBAC + mTLS)"]
    end

    subgraph BNPL_Stream["Стрим 1: B2B BNPL & Embedded Finance (USER FOCUS)"]
        BNPL_Orch["bnpl-checkout-orchestrator"]
        BNPL_Order["bnpl-order-service"]
        Credit_Limit["credit-limit-service"]
        Buyer_Profile["buyer-profile-service"]
        Fin_Contract["financing-contract-service"]
    end

    subgraph Risk_Stream["Стрим 2: Risk Scoring & Underwriting"]
        Underwriting["underwriting-engine"]
        Data_Enrich["data-enrichment-service"]
        Fraud_Svc["fraud-prevention-service"]
        External_Bureaus[("СПАРК / ФНС / ФССП / БКИ")]
    end

    subgraph Core_Factoring["Стрим 3: Core Factoring & SCF"]
        Invoice_Reg["invoice-registry-service"]
        Auction_Engine["auction-quotation-engine"]
        Delivery_Verif["delivery-verification-service"]
    end

    subgraph Ledger_Stream["Стрим 4: Ledger, Clearing & Settlement"]
        Ledger_Core["double-entry-ledger-service"]
        Reconciliation["virtual-account-reconciliation-service"]
        Payout_Svc["payout-orchestration-service"]
        Bank_Rails["bank-rail-adapter (СБП B2B, ISO 20022, Host-to-Host)"]
    end

    subgraph Integration_Stream["Стрим 5: Integrations & EDI"]
        EDI_Gateway["edi-connector-service (Диадок, СБИС)"]
        Webhook_Svc["merchant-webhook-service"]
        Sign_Svc["document-signing-service (УКЭП / ПЭП)"]
    end

    subgraph DLT_Boundary["Стрим 6: DLT Boundary (EXTERNAL FOR JAVA DEV)"]
        DLT_Gateway["dlt-notary-gateway (gRPC/Kafka)"]
        DLT_Nodes[("Private Ethereum / Hyperledger Nodes")]
    end

    subgraph Dunning_Stream["Стрим 7: Dunning & Collections"]
        Dunning_Orch["dunning-orchestrator"]
        Comms_Svc["communication-service"]
    end

    subgraph Event_Bus["Распределенная шина событий"]
        Kafka[("Apache Kafka Cluster + Schema Registry")]
    end

    %% Client calls
    B2B_Store -->|Checkout API| API_GW
    Buyer_UI -->|Pre-score & Select Terms| API_GW
    Merchant_Portal --> API_GW
    Factor_Portal --> API_GW
    ERP -->|EDI / REST| API_GW

    API_GW --> Auth_Service
    API_GW --> BNPL_Orch
    API_GW --> Invoice_Reg
    API_GW --> Merchant_Portal

    %% BNPL Stream Orchestration
    BNPL_Orch -->|REST/gRPC| Credit_Limit
    BNPL_Orch -->|REST/gRPC| Underwriting
    BNPL_Orch -->|Events| Kafka
    BNPL_Order -->|Events| Kafka
    Credit_Limit -->|Events| Kafka
    Fin_Contract --> Sign_Svc

    %% Risk Stream
    Underwriting --> Data_Enrich
    Underwriting --> Fraud_Svc
    Data_Enrich --> External_Bureaus

    %% Event consumption
    Kafka --> Ledger_Core
    Kafka --> Payout_Svc
    Kafka --> Webhook_Svc
    Kafka --> DLT_Gateway
    Kafka --> Dunning_Orch

    %% Boundary calls
    DLT_Gateway --> DLT_Nodes
    Reconciliation --> Ledger_Core
    Payout_Svc --> Bank_Rails
```

---

## 4. Сравнительный анализ: Billie (Германия) vs Factorin (РФ/СНГ)

Поскольку бэкграунд сформирован на основе понимания архитектуры **Billie**, ниже представлена матрица прямого маппинга концепций:

| Концептуальный блок                      | Решение в Billie (Германия / ЕС)                                                                                | Решение в Factorin (РФ / СНГ)                                                                                                     | Архитектурная импликация в Factorin                                                                                                        |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Точка интеграции**                     | JS Widget на checkout + REST API мерчанта (Shopify, Magento, Spryker).                                          | BNPL Modal SDK (React/TS) + Merchant Partner REST API.                                                                            | Единый протокол авторизации мерчантов (API Key + HMAC SHA256), двухфазная схема `Authorize` -> `Capture`.                                  |
| **Идентификация покупателя (KYB)**       | Поиск по Handelsregister (HRB/HRA), VAT ID (USt-IdNr), Creditreform Company ID.                                 | Поиск по ИНН / ОГРН, проверка ЕГРЮЛ/ЕГРИП через ДаДата / СПАРК.                                                                   | Быстрый автокомплит реквизитов юрлица в чекауте по ИНН за <200 мс.                                                                         |
| **Оценка кредитного риска**              | Запросы в Schufa, Creditreform, Dun & Bradstreet, Bürgel, Insolvenzregister.                                    | Запросы в НБКИ / ОКБ, Картотеку арбитражных дел (КАД), ФССП, Реестр банкротств (Федресурс).                                       | Микросервис скоринга `data-enrichment-service` с кэшированием фич в Redis и fallback-политиками при таймаутах внешних API.                 |
| **Уступка права требования (Factoring)** | German Civil Code (BGB § 398 ff. Abtretung), True Sale Factoring с банком-партнером (Raisin Bank).              | ГК РФ ст. 824-833 (Договор факторинга / уступка денежного требования), акцепт через ПЭП (СМС/OTP).                                | Генерация электронного соглашения об уступке и подписание кодом из SMS уполномоченным лицом покупателя.                                    |
| **Платежи и сбор средств**               | Виртуальные IBAN (vIBAN via Banking-as-a-Service, например Solarisbank/Raisin), SEPA Direct Debit (Core/B2B).   | Номинальный счет фактора/платформы с выделенными виртуальными субреквизитами (УИН / лицевой счет) + СБП B2B.                      | Автоматический парсинг входящих банковских выписок (формат 1С / ISO 20022 CAMT.053) и мгновенный матчинг платежа с инвойсом.               |
| **Защита от повторного факторинга**      | Проверка реестров и закрытые межбанковские соглашения (или кредитное страхование Euler Hermes / Allianz Trade). | **Private Ethereum Distributed Ledger (DLT Notary)**: фиксация криптографического хеша накладной/сделки в распределенном реестре. | `dlt-notary-gateway` проверяет уникальность композитного ключа `hash(BuyerINN, SupplierINN, DocNumber, DocDate)` до выдачи финансирования. |
| **Ликвидность / Фондирование**           | Синдикаты и кредитные линии (Credit Facility SPV от Citibank, Raisin Bank).                                     | Пул банков-факторов (МТС Банк, Альфа-Банк, Сбер Факторинг) + собственный баланс платформы.                                        | Маршрутизация сделки на наиболее выгодного фактора через встроенный смарт-роутинг ликвидности.                                             |

---

## 5. Технологический стек Java-экосистемы Factorin

Все сервисы разрабатываются в соответствии с парадигмой **Cloud-Native Twelve-Factor App**:

- **Язык и среда исполнения:** Java 17 / 21 LTS (активное использование Records, Pattern Matching, Virtual Threads / Project Loom для I/O-bound интеграций).
- **Фреймворк:** Spring Boot 3.2+, Spring Cloud (Spring Cloud OpenFeign, Spring Cloud Consul / Kubernetes Service Discovery).
- **Слой данных:** PostgreSQL 15+ (Spring Data JPA + Hibernate для транзакционных сервисов, **jOOQ** для высоконагруженных выборок в сервисе леджера и лимитов).
- **Миграции БД:** Flyway (строгие миграции с версионированием и предварительной проверкой обратной совместимости).
- **Кэширование и распределенные блокировки:** Redis 7+ (Redisson для распределенных локов при списании револьверных лимитов, Spring Data Redis для кэширования профилей покупателей).
- **Асинхронный брокер сообщений:** Apache Kafka (Apache Avro + Confluent Schema Registry). Строгое соблюдение идемпотентности консьюмеров.
- **Оркестрация бизнес-процессов:** Camunda Platform 7/8 (BPMN-процессы длинных финансовых саг: онбординг, согласование финансирования, сложный возврат товаров).
- **Безопасность:** Spring Security, OAuth2 / OIDC, Keycloak (JWT токены с RBAC/ABAC проверками), mTLS для межсервисного взаимодействия.
- **Observability:** OpenTelemetry Java Agent, Micrometer, Prometheus, Grafana, Jaeger/Tempo (distributed tracing с пробросом `traceparent` сквозь HTTP и Kafka Headers), ELK Stack.
- **Инфраструктура и деплой:** Docker, Kubernetes (K8s / OpenShift), Helm, ArgoCD (GitOps).

---

## 6. Ключевые архитектурные паттерны платформы

> [!tip] Transactional Outbox Pattern
> Во всех критических финансовых сервисах (`bnpl-order-service`, `credit-limit-service`, `double-entry-ledger-service`) исключена проблема двойной записи (Dual-Write). Изменение состояния в БД и запись в таблицу `outbox_events` происходят в единой транзакции PostgreSQL. Далее Debezium CDC (Change Data Capture) транслирует события в Apache Kafka с гарантией **at-least-once**.

> [!important] Двухфазная схема бронирования лимита (Reserve & Commit)
> При заказе в B2B BNPL реальное списание средств и уступка права требования происходят только в момент отгрузки/приемки товара. В момент чекаута выполняется резервирование лимита (`HOLD`), который имеет TTL (например, 72 часа). После подписания УПД / акта приемки бронь переходит в статус `COMMITTED`, а при отмене заказа лимит возвращается в пул мгновенно (`RELEASED`).

> [!note] Идемпотентность финансовых операций
> Все мутирующие API эндпоинты (`/v1/orders/authorize`, `/v1/orders/capture`, `/v1/payouts/execute`) принимают обязательный заголовок `X-Idempotency-Key` (UUIDv4). Состояние обработки ключа хранится в Redis с распределенной блокировкой на время выполнения, что исключает дублирование списаний и выплат при сетевых ретраях.

---

## 7. Навигация по документации стримов

Подробное описание архитектуры, сервисов, доменных моделей и юзкейсов каждого стрима представлено в отдельных файлах:

1. **[[01_stream_b2b_bnpl|Стрим 1: B2B BNPL & Embedded Finance]]** — *Основной стрим легенды*. Чекаут, корзина, резервирование лимитов, оформление рассрочки.
2. **[[02_stream_risk_scoring_underwriting|Стрим 2: Risk Scoring & Underwriting]]** — Движок оценки кредитного риска дебиторов, обогащение из внешних источников, антифрод.
3. **[[03_stream_core_factoring_scf|Стрим 3: Core Factoring & Supply Chain Finance]]** — Реестры поставок, факторинговый аукцион, реверсивный факторинг.
4. **[[04_stream_ledger_clearing_settlement|Стрим 4: Financial Ledger, Clearing & Settlement]]** — Главная бухгалтерская книга, номинальные счета, разнесение выписок, выплаты.
5. **[[05_stream_integration_edi_gateway|Стрим 5: Integrations, ERP & EDI Gateway]]** — Шлюзы интеграции (Диадок, СБИС, 1С, SAP), электронная цифровая подпись (УКЭП).
6. **[[06_stream_dlt_notary_boundary|Стрим 6: DLT Notary & Registry Boundary]]** — Инфраструктурный слой распределенного реестра (Private Ethereum) и gRPC-адаптер нотариата.
7. **[[07_stream_dunning_collections|Стрим 7: Dunning, Servicing & Collections]]** — Процессы софт- и хард-коллекшн, работа с дебиторской задолженностью.
