# Интеграции, шлюзы и внешние протоколы

> [!important] Технические спецификации и контракты
> Данный документ содержит детальные описания сетевых протоколов, форматов данных и контрактов взаимодействия стрима **B2B Dunning & Collection** с внешними и общебанковскими системами.
> 
> Особое внимание уделено интеграции с открытым API платежного шлюза **Freedom Pay** (`docs.freedompay.kz`), протоколам взаимодействия с ядром банка (АБС Colvir), государственным шлюзом Республики Казахстан (**Smart Bridge / АИС ОИП**) и общебанковским хабом коммуникаций.

---

## 1. Интеграция с Freedom Pay API (`docs.freedompay.kz`)

Платформа использует открытое API шлюза Freedom Pay (`https://api.freedompay.kz`) для проведения безакцептных рекуррентных списаний с привязанных карт заемщиков и удержания части ежедневной выручки торгового эквайринга.

```mermaid
flowchart LR
    Dunning["auto-recovery-engine"] -->|HTTP REST + HMAC-SHA256| FPay_Adapter["freedom-pay-adapter"]
    FPay_Adapter -->|POST /v1/gateway/payments/recurring| FreedomPay_API["Freedom Pay Gateway (api.freedompay.kz)"]
    FreedomPay_API -.->|Async Webhook: pg_result_url| FPay_Adapter
```

### 1.1. Рекуррентное списание по токену карты (Server-to-Server Gateway API)
При получении кредита или факторингового лимита директор ТОО или ИП привязывает корпоративную или личную банковскую карту. Freedom Pay сохраняет токен (`recurring_profile_id`).

* **Эндпоинт:** `POST https://api.freedompay.kz/v1/gateway/payments/recurring`
* **Обязательные заголовки:**
  * `X-Request-Id`: `018d9e2a-7b3c-7000-8000-123456789abc` (UUIDv7 для идемпотентности)
  * `Content-Type`: `application/json`

#### Пример запроса (Request Payload):
```json
{
  "pg_merchant_id": "542910",
  "pg_order_id": "RECOVERY_CASE_88192_T1",
  "pg_amount": "150000.00",
  "pg_currency": "KZT",
  "pg_description": "Погашение просроченной задолженности по договору займа № KZ-FR-2025/110",
  "pg_recurring_profile_id": "rec_prof_9a8b7c6d5e4f3a2b",
  "pg_user_id": "BIN_980140001234",
  "pg_result_url": "https://dunning.freedombank.kz/api/v1/callbacks/freedom-pay/result",
  "pg_salt": "k9x8w7v6u5t4s3r2",
  "pg_sig": "e4d3c2b1a0f9e8d7c6b5a4... (HMAC-SHA256)"
}
```

> [!note] Формирование контрольной подписи (pg_sig)
> В соответствии со спецификацией `docs.freedompay.kz`, подпись вычисляется путем сортировки всех параметров запроса по алфавиту имен ключей, объединения значений через разделитель `;` с добавлением имени вызванного скрипта и секретного ключа мерчанта (`merchant_secret_key`), после чего хэшируется по алгоритму SHA-256 / MD5:
> $$\text{SignatureBase} = \text{"recurring"} + ";" + \text{pg\_amount} + ";" + \dots + ";" + \text{SecretKey}$$

#### Пример успешного ответа (Response Payload):
```json
{
  "pg_status": "ok",
  "pg_payment_id": "781920412",
  "pg_redirect_url": null,
  "pg_card_pan": "440563******1198",
  "pg_auth_code": "891234",
  "pg_payment_date": "2026-05-12 14:32:01",
  "pg_sig": "b5a4c3d2e1f0..."
}
```

#### Классификация ошибок Freedom Pay и политики повторов (Retry Policy):
- `Код 101 / 102 (Технические сбои шлюза / Timeouts):` Exponential Backoff через 15 минут, 1 час, 3 часа.
- `Код 201 (Недостаточно средств):` Перенос попытки на следующий день в окно зачисления выручки (19:00–21:00).
- `Код 301 / 302 (Карта просрочена / Заблокирована банком-эмитентом):` Инвалидация токена карты в базе; исключение рельса из каскада; отправка Push-уведомления заемщику о необходимости привязать новую карту.

---

### 1.2. Сплитование эквайринговой выручки (Settlement Partitions)
Для клиентов, использующих торговый или интернет-эквайринг Freedom Pay, платформа взыскания использует механизм удержания доли ежедневной выручки (Merchant Cash Advance deduction).

* **Эндпоинт:** `POST https://api.freedompay.kz/api/v5/partner/settlement-partitions/`
* **Назначение:** До того как Freedom Pay отправит накопленный суточный эквайринг на расчетный счет мерчанта, платформа Dunning выставляет холд на сумму долга (или фиксированный процент, например, 30% от суточного оборота).
* **Схема:** Удержанная сумма напрямую зачисляется на транзитный счет банка в АБС Colvir для погашения просроченного транша.

---

## 2. Интеграция с АБС Colvir Banking System

АБС Colvir — ядро банка, где ведутся финансовые счета 1-го и 2-го порядка, балансы кредитных договоров и история начислений.

```mermaid
sequenceDiagram
    autonumber
    participant Dunning as auto-recovery-engine
    participant Adapter as colvir-abs-adapter
    participant Queue as IBM MQ / Kafka Core Queue
    participant Colvir as Colvir Core Engine (Oracle DB)

    Dunning->>Adapter: POST /v1/operations/direct-debit (ClientBIN, Amount, ContractId)
    activate Adapter
    Note over Adapter: Проверка доступности Colvir (Circuit Breaker)
    
    alt Ночное закрытие дня (EoD Processing: 23:00 - 02:00)
        Adapter->>Queue: Поместить команду в буферную очередь (Outbox)
        Adapter-->>Dunning: HTTP 202 Accepted (Queued for EoD completion)
    else Colvir доступен
        Adapter->>Colvir: Call Colvir Stored Procedure / API (PL/SQL Gateway)
        Colvir->>Colvir: Дебет: 2200 (Текущий счет клиента)<br/>Кредит: 1400 (Ссудный счет просроченного долга)
        Colvir-->>Adapter: Operation Success (TxRef: COLV-2026-99120)
        Adapter-->>Dunning: HTTP 200 OK
    end
    deactivate Adapter
```

### Режимы интеграции:
1. **Синхронный (REST API Colvir):** Используется для мгновенного чтения балансов счетов (`GET /v2/accounts/balance`) и блокировки средств.
2. **Асинхронный (Транзакционные очереди IBM MQ):** Используется для проведения тяжелых проводок безакцептного списания. Гарантирует, что даже во время технологического окна закрытия дня (End of Day Processing) запросы на списание не потеряются, а будут исполнены в порядке очереди на старте следующего банковского дня.

---

## 3. Интеграция с GovTech Республики Казахстан (Smart Bridge)

Взаимодействие с государственными базами данных осуществляется через защищенный правительственный шлюз **Smart Bridge** с авторизацией по mTLS и подписью сообщений с использованием алгоритмов ГОСТ РК (НУЦ РК).

### 3.1. Шлюз АИС ОИП (Министерство юстиции РК)
* **Протокол:** REST JSON поверх mTLS с шифрованием тела сообщения.
* **Метод:** `POST /smartbridge/ais-oip/enforcement-search`
* **Формат запроса:**
```json
{
  "request_header": {
    "sender_id": "FREEDOM_BANK_KZ",
    "request_timestamp": "2026-05-12T10:15:30Z"
  },
  "search_criteria": {
    "iin_bin": "980140001234",
    "entity_type": "LEGAL_ENTITY"
  }
}
```

* **Формат ответа (Извлечение ограничений):**
```json
{
  "response_status": "FOUND",
  "records": [
    {
      "case_number": "1049/26-77",
      "chsi_fio": "Касымов Аскар Болатович",
      "chsi_license": "№ 1800412",
      "status": "EXECUTIVE_PROCEEDING_ACTIVE",
      "claim_amount_kzt": "4200000.00",
      "restrictions": [
        {
          "type": "ACCOUNT_ARREST",
          "decree_date": "2026-04-28",
          "banks_affected": ["ALL_SECOND_TIER_BANKS"]
        },
        {
          "type": "TRAVEL_BAN",
          "affected_iin": "850214300128"
        }
      ]
    }
  ]
}
```

---

### 3.2. ЕНИС (Единая нотариальная информационная система)
* **Назначение:** Совершение **Исполнительной надписи нотариуса** онлайн (ст. 92-1 Закона РК «О нотариате»).
* **Формат пакета:** XML-контейнер стандарта ЕНИС, подписанный служебной УКЭП банка, содержащий:
  1. Электронную копию кредитного договора, подписанную ЭЦП заемщика.
  2. Расчет задолженности (справка-расчет из АБС Colvir).
  3. Доказательство направления досудебного уведомления (трекинг Казпочты или протокол доставки SMS/WhatsApp).
* **Результат:** Электронный исполнительный документ с уникальным QR-кодом и регистрационным номером в едином реестре нотариальных действий, который автоматически транслируется в палату ЧСИ.

---

## 4. Контракты общебанковского хаба коммуникаций (Notification Hub)

Стрим Dunning **не отправляет SMS и сообщения в мессенджеры самостоятельно**, а формирует команды в формате Apache Avro в топик `enterprise.notifications.commands`:

```json
{
  "notification_id": "notif_uuidv7_88192a",
  "recipient": {
    "iin_bin": "980140001234",
    "phone_number": "+77015551234",
    "email": "cfo@company.kz"
  },
  "routing_policy": {
    "primary_channel": "WHATSAPP_BUSINESS",
    "fallback_channels": ["FREEDOM_BUSINESS_PUSH", "SMS"],
    "fallback_delay_seconds": 300
  },
  "template": {
    "template_code": "B2B_DUNNING_PRE_DUE_3D",
    "parameters": {
      "company_name": "ТОО 'Астана Логистик'",
      "amount_kzt": "1 450 000",
      "due_date": "15.05.2026",
      "payment_link": "https://ffin.kz/pay/b2b?token=e981a2"
    }
  },
  "priority": "HIGH"
}
```

* **Обратная связь:** Хаб коммуникаций возвращает событие `enterprise.notifications.events` с фактом статуса (`DELIVERED`, `READ`, `FAILED`). Таймер эскалации в Camunda отсчитывается **строго от факта фактической доставки (`DELIVERED`)**, исключая ложные эскалации при сбоях у мобильных операторов.
