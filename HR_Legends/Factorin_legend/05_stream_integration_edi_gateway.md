# Стрим 5: Integrations, ERP & EDI Gateway

> [!important] Интеграционный фасад и юридически значимый документооборот
> Стрим **Integrations, ERP & EDI Gateway** обеспечивает бесшовную связность платформы Factorin с корпоративным IT-ландшафтом клиентов и операторами электронного документооборота. 
> 
> В B2B-финансировании ключевым требованием является **юридическая чистота сделки**. Данный стрим автоматизирует получение, парсинг и валидацию электронных накладных (УПД/УКД), проверку квалифицированных электронных подписей (УКЭП по 63-ФЗ), а также гарантированную доставку нотификаций и вебхуков во внешние ERP мерчантов (1С, SAP, МойСклад).

---

## 1. Миссия и границы домена (Domain Boundaries)

Стрим решает следующие задачи:
- Интеграция с крупнейшими аккредитованными операторами ЮЗЭДО (Контур.Диадок, СБИС/Тензор, СФЕРА, E-Com).
- Потоковый парсинг и валидация XML-документов строгой налоговой формы ФНС (Приказ ФНС № 820@ для УПД/УКД).
- Проверка и формирование усиленных квалифицированных электронных подписей (УКЭП) в формате CMS/CAdES-BES с метками доверенного времени (TSP).
- Двусторонняя синхронизация с учетными системами предприятий (1C:Предприятие, SAP ERP, МойСклад).
- Надежная доставка исходящих вебхуков мерчантам с гарантией **at-least-once**, механизмом повторов (Exponential Backoff) и контролем целостности (HMAC-SHA256).

### Что НЕ входит в границы стрима:
- Стрим **не** хранит заказы и не управляет кредитными лимитами.
- Стрим выступает в роли Anti-Corruption Layer (ACL), транслируя специфические форматы внешних систем в унифицированные доменные события Factorin.

---

## 2. Архитектура сервисов стрима

```mermaid
flowchart TD
    subgraph External_Partners["Внешние платформы и операторы"]
        Diadoc["Контур.Диадок API"]
        SBIS["СБИС / Тензор API"]
        Merchant_1C["1C:Предприятие Мерчанта"]
        Merchant_API["REST Webhook Endpoints Мерчанта"]
    end

    subgraph Integration_Core["Контур Integrations & EDI Gateway"]
        EDI_Connector["edi-connector-service<br/>(Diadoc/SBIS Ingestion & XML Parsing)"]
        Crypto_Svc["document-signing-service<br/>(КриптоПро JCP / CAdES / 63-ФЗ)"]
        ERP_Adapter["erp-adapter-service<br/>(1C Direct Connector & OData Bridge)"]
        Webhook_Svc["merchant-webhook-service<br/>(Reliable Webhook Delivery & DLQ)"]
    end

    subgraph Internal_Streams["Внутренние стримы Factorin"]
        BNPL_Stream["[[01_stream_b2b_bnpl|Стрим 1: B2B BNPL]]"]
        SCF_Stream["[[03_stream_core_factoring_scf|Стрим 3: Core Factoring]]"]
        Kafka[("Apache Kafka Event Bus")]
    end

    Diadoc <-->|REST / Polling API| EDI_Connector
    SBIS <-->|REST / Webhooks| EDI_Connector
    EDI_Connector -->|Проверка УКЭП| Crypto_Svc
    EDI_Connector -->|Kafka: edi.upd.ingested| Kafka

    Merchant_1C <-->|REST / 1C Module| ERP_Adapter
    ERP_Adapter -->|Команды в домен| BNPL_Stream

    Kafka -->|События смены статусов заказов| Webhook_Svc
    Webhook_Svc -->|POST Webhook + HMAC| Merchant_API
```

---

## 3. Детальное описание микросервисов

### 3.1. `edi-connector-service`
- **Назначение:** Агрегатор входящих документов из систем ЮЗЭДО. Получает пакеты электронных документов, извлекает вложения (титулы продавца и покупателя), парсит XML и публикует доменные события.
- **Стек:** Java 21, Spring Boot 3, Virtual Threads, StAX (Streaming API for XML), PostgreSQL.
- **Особенности:**
  - Отказ от DOM-парсеров (типа JAXB/DOM4J) в пользу потокового StAX. Это исключает OutOfMemory ошибки при одновременной обработке сотен крупных XML-файлов УПД с десятками тысяч товарных позиций.
  - Извлечение критических атрибутов: ИНН/КПП сторон, номера и даты документа, суммы с НДС/без НДС, факта подписания обеими сторонами.

### 3.2. `document-signing-service`
- **Назначение:** Специализированный микросервис криптографических операций по стандартам ГОСТ Р 34.10-2012 / ГОСТ Р 34.11-2012.
- **Стек:** Java 17, Spring Boot, КриптоПро JCP (Java Cryptography Provider), CAdES API, HSM (Hardware Security Module) / облачные токены.
- **Функции:**
  - Валидация цепочек сертификатов удостоверяющих центров (УЦ), списков отзыва (CRL) и онлайн-проверка через OCSP.
  - Формирование открепленных электронных подписей для реестров уступки и договоров факторинга.

### 3.3. `erp-adapter-service`
- **Назначение:** Мост интеграции для типовых конфигураций «1С:Управление торговлей», «1С:ERP», «МойСклад» и «SAP».
- **Стек:** Java 17, Spring Boot, OpenAPI Generator, PostgreSQL, Redis.
- **Функционал:** Предоставляет стандартизированные API-эндпоинты для модулей расширения 1С: выгрузка накладных, получение статусов одобрения лимитов дебиторов, загрузка реестров платежей.

### 3.4. `merchant-webhook-service`
- **Назначение:** Отказоустойчивая подсистема отправки нотификаций мерчантам о любых событиях (авторизация заказа, отгрузка, выплата, просрочка).
- **Стек:** Java 21, Spring Boot, WebClient / Reactor-Netty, PostgreSQL, Redis.
- **Механизм гарантированной доставки (Reliable Delivery):**
  - Подпись тела запроса секретным ключом мерчанта: заголовок `X-Factorin-Signature: sha256=<HMAC>`.
  - Политика повторов (Exponential Backoff with Jitter): 5 секунд, 1 минута, 15 минут, 1 час, 6 часов.
  - При 5 неудачных попытках событие перемещается в Dead Letter Queue (DLQ) с отображением в Личном кабинете мерчанта и возможностью ручного реплея.

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-INT-01: Прием и парсинг электронного УПД из Контур.Диадок

```mermaid
sequenceDiagram
    autonumber
    participant Diadoc as Контур.Диадок
    participant EDI as edi-connector-service
    participant Crypto as document-signing-service
    participant Kafka as Apache Kafka

    Diadoc->>EDI: Webhook: Документ подписан обеими сторонами (DocId: ddc_9921)
    activate EDI
    EDI->>Diadoc: GET /GetDocument (DocId, Attachments)
    Diadoc-->>EDI: XML-файл УПД (Приказ 820@) + Файлы подписей (.sig)
    
    EDI->>Crypto: POST /v1/crypto/verify-signature (XML, Signatures)
    Crypto->>Crypto: Проверка сертификатов по ГОСТ, проверка CRL/OCSP
    Crypto-->>EDI: Signatures Valid (Merchant УКЭП OK, Buyer УКЭП OK)
    
    EDI->>EDI: StAX XML Streaming Parsing (Сумма: 750 000 RUB, ИНН, Товарные строки)
    
    EDI->>Kafka: Publish Event: edi.upd.verified_and_ingested<br/>(SupplierINN, BuyerINN, DocNumber, Amount, SignatureHash)
    deactivate EDI
    
    Note over Kafka: Событие попадает в [[01_stream_b2b_bnpl|Стрим 1]] для авто-Capture заказа<br/>и в [[03_stream_core_factoring_scf|Стрим 3]] для факторингового реестра
```

---

### UC-INT-02: Гарантированная доставка вебхука мерчанту с защитой HMAC

- **Триггер:** Покупатель оплатил долг; в Kafka опубликовано `ledger.payment.matched`.
- **Поток:**
  1. `merchant-webhook-service` считывает событие из Kafka.
  2. Извлекается webhook URL мерчанта и общий секрет (`webhook_secret`).
  3. Генерируется подпись `HMAC-SHA256(payload, secret)`.
  4. Выполняется HTTP POST на эндпоинт мерчанта с таймаутом 4000 мс.
  5. Если получен HTTP 200 OK — отправка помечается успешной.
  6. Если получен сетевой таймаут или 5xx — задача ставится в очередь повторов Redis с экспоненциальной задержкой.

---

## 5. Важные инженерные решения

> [!important] Контейнеризация КриптоПро JCP в Kubernetes
> Работа с российской криптографией ГОСТ в облачном окружении сопряжена со сложностями лицензирования и нативной привязки.
> Решение: `document-signing-service` изолирован в выделенный Deployment в K8s. В базовый образ Docker монтируется сертифицированный провайдер КриптоПро JCP 2.0. Лицензии провайдера и закрытые ключи сервиса монтируются через защищенные Kubernetes Secrets / HashiCorp Vault. Это избавляет остальные десятки сервисов платформы от необходимости тащить тяжелые нативные зависимости ГОСТ-криптографии.

> [!tip] Защита от шторма вебхуков (Backpressure & Circuit Breaking)
> Если крупный мерчант проводит акцию и оформляет 10 000 заказов в час, а его собственный бэкенд начинает отдавать 503 Service Unavailable, `merchant-webhook-service` не должен перегружать сервер партнера бесконечными ретраями.
> Встроенный Circuit Breaker (Resilience4j) переходит в состояние `OPEN` для конкретного `merchant_id`, приостанавливая отправку на 60 секунд и сбрасывая новые сообщения в промежуточный буфер без потери данных.
