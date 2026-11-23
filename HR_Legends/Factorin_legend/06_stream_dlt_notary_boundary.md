# Стрим 6: DLT Notary & Registry Boundary

> [!important] Позиционирование разработчика в интервью
> **Ключевой факт легенды:** Java-разработчик **НЕ занимался блокчейн-разработкой** (не писал смарт-контракты на Solidity, не настраивал консенсус Proof-of-Authority и не администрировал ноды).
> 
> **Роль Java-инженера:** Проектирование и разработка **интеграционного слоя (Anti-Corruption Layer / Gateway)** между классическими высоконагруженными Java-микросервисами и распределенной сетью. Разработчик спроектировал отказоустойчивый gRPC/Kafka шлюз (`dlt-notary-gateway`), абстрагирующий внутреннюю сложность блокчейна, а также обеспечил асинхронную обработку событий консенсуса, защиту от сетевых задержек и локальное кэширование soft-locks.

---

## 1. Бизнес-роль распределенного реестра (DLT) в Factorin

Исторически факторинг страдал от фундаментальной проблемы: **мошенничество с двойным финансированием (Double Financing)**. Недобросовестный поставщик мог взять одну и ту же накладную на 10 млн рублей и одновременно отправить ее на финансирование в Сбер Факторинг, Альфа-Банк и МТС Банк. 

Банки-конкуренты не готовы отдавать свои коммерческие базы данных единому централизованному оператору. Решение Factorin — **децентрализованный распределенный реестр (Private Ethereum / DLT)**:
- Каждый крупный банк и оператор разворачивает собственный узел сети (Node).
- В смарт-контракте реестра фиксируется только криптографический слепок (хэш) сделки.
- Ни один банк не может профинансировать накладную, если ее хэш уже заблокирован в смарт-контракте другим участником сети.

```
+----------------------------------------------------------------------------------------------------+
|                                    МАТРИЦА ЗАЩИТЫ ОТ ДВОЙНОГО ЗАЛОГА                              |
|                                                                                                    |
|    Накладная: Поставщик А -> Покупатель Б, № 1024, Сумма: 5 000 000 руб                            |
|    Композитный ключ: SHA256("7701234567" + "7709876543" + "1024" + "2026-05-12")                  |
|    Результат: 0x8f2a9b3c4d...                                                                      |
|                                                                                                    |
|    [Банк 1 (Сбер)]       ---> Проверяет 0x8f2a... в DLT -> Статус: СВОБОДЕН -> Захватывает залог! |
|    [Банк 2 (Альфа-Банк)] ---> Проверяет 0x8f2a... в DLT -> Статус: ЗАНЯТ (Банк 1) -> ОТКАЗ!     |
+----------------------------------------------------------------------------------------------------+
```

---

## 2. Архитектура интеграционного шлюза (DLT Gateway)

```mermaid
flowchart TD
    subgraph Java_Microservices["Java Microservices Domain (Зона ответственности разработчика)"]
        BNPL_Order["[[01_stream_b2b_bnpl|bnpl-order-service]]"]
        Core_Factoring["[[03_stream_core_factoring_scf|auction-quotation-engine]]"]
        Kafka[("Apache Kafka Event Bus")]
    end

    subgraph DLT_Gateway_Boundary["Стрим 6: DLT Boundary Services (Java 21 / Spring Boot)"]
        Gateway["dlt-notary-gateway<br/>(gRPC Service & Optimistic Soft Locks)"]
        Sync_Worker["dlt-sync-worker<br/>(Web3j Event Listener & Kafka Producer)"]
        Redis_Lock[("Redis Soft-Lock Cache")]
    end

    subgraph DLT_Infrastructure["DLT Infrastructure (Зона ответственности Blockchain-команды)"]
        JSON_RPC["Ethereum JSON-RPC Node Endpoint"]
        Smart_Contracts[("Smart Contracts (Registry, Notary, Multi-Sig)")]
        Private_Network[("Private Ethereum Network / PoA Nodes")]
    end

    BNPL_Order -->|gRPC: VerifyAndLockInvoice| Gateway
    Core_Factoring -->|gRPC: CheckInvoiceStatus| Gateway

    Gateway <-->|Soft-Lock (TTL 30 sec)| Redis_Lock
    Gateway -->|Web3j EthSendTransaction| JSON_RPC
    JSON_RPC --> Smart_Contracts
    Smart_Contracts --- Private_Network

    Smart_Contracts -.->|On-Chain Events: InvoiceLocked| JSON_RPC
    JSON_RPC -.->|Web3j Flowable / WebSocket| Sync_Worker
    Sync_Worker -->|Kafka: dlt.invoice.locked| Kafka
```

---

## 3. Детальное описание микросервисов

### 3.1. `dlt-notary-gateway`
- **Назначение:** Высокопроизводительный gRPC-фасад для всех внутренних сервисов Factorin. Предоставляет простой API:
  - `CheckInvoiceAvailability(hash)`
  - `LockInvoiceForFinancing(hash, participantId, amount)`
  - `ReleaseInvoiceLock(hash)`
- **Стек:** Java 21, Spring Boot 3, gRPC / Protobuf, **Web3j** (легковесная Java-библиотека для формирования JSON-RPC вызовов к Ethereum-нодам), Redis, Resilience4j.
- **Особенности:**
  - Абстрагирует сложность работы с Nonce, Gas Price (в приватной сети gas price = 0 или фиксирован) и подписью транзакций корпоративным ключом платформы.
  - Управляет пулом соединений к нескольким локальным нодам через Round-Robin с контролем задержки синхронизации блоков.

### 3.2. `dlt-sync-worker`
- **Назначение:** Фоновый сервис непрерывного мониторинга событий смарт-контрактов (On-Chain Events).
- **Стек:** Java 17, Spring Boot, Web3j WebSocket Subscriptions, Apache Kafka Producer.
- **Логика работы:**
  - Подписывается на события `event InvoiceLocked(bytes32 indexed invoiceHash, address indexed lender, uint256 amount)`.
  - Отслеживает подтверждение блока (Block Confirmations, например, 2 блока для исключения коротких форков).
  - Транслирует событие в стандартный топик Kafka `dlt.invoice.locked` в формате JSON / Avro.

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-DLT-01: Синхронная проверка и блокировка накладной перед захватом заказа

```mermaid
sequenceDiagram
    autonumber
    participant Order as [[01_stream_b2b_bnpl|bnpl-order-service]]
    participant GW as dlt-notary-gateway
    participant Redis as Redis Soft-Locks
    participant Node as Ethereum JSON-RPC Node

    Order->>GW: gRPC: VerifyAndLock(InvoiceHash: 0x8f2a...)
    activate GW
    
    GW->>Redis: GET lock:invoice:0x8f2a...
    alt Soft-Lock уже установлен
        Redis-->>GW: Lock exists (Status: PENDING)
        GW-->>Order: gRPC Status: ALREADY_LOCKED
    else Soft-Lock свободен
        GW->>Redis: SET lock:invoice:0x8f2a... WITH TTL 30s
        
        GW->>Node: eth_call: checkAvailability(0x8f2a...)
        Node-->>GW: Status: AVAILABLE
        
        GW->>Node: eth_sendRawTransaction: lockInvoice(0x8f2a..., lenderId)
        Node-->>GW: TxHash: 0xabc123... (Submitted to Mempool)
        
        GW-->>Order: gRPC OK: LOCKED_OPTIMISTIC (TxHash: 0xabc123...)
    end
    deactivate GW
```

---

### UC-DLT-02: Освобождение залога при полном погашении долга (Release)

- **Триггер:** Покупатель полностью выплатил долг по графику платежей; получен сигнал из [[04_stream_ledger_clearing_settlement|Стрима 4: Ledger & Settlement]].
- **Поток:**
  1. `bnpl-order-service` вызывает `gRPC: ReleaseInvoiceLock(InvoiceHash)`.
  2. `dlt-notary-gateway` подписывает и отправляет в блокчейн-ноду транзакцию вызова функции `releaseInvoice(bytes32 hash)`.
  3. Смарт-контракт меняет статус записи с `LOCKED` на `SETTLED`.
  4. Накладная считается полностью погашенной и закрытой в едином межбанковском пространстве.

---

## 5. Важные инженерные решения

> [!important] Как подружить блокчейн-консенсус (3-5 секунд) со скоростью чекаута (100 мс)
> В чекауте B2B BNPL пользователь не может ждать несколько секунд, пока блокчейн смайнит блок и завершит консенсус.
> **Решение (Паттерн двухфазного оптимистичного локирования):**
> 1. В момент вызова gRPC шлюз мгновенно ставит распределенный **Soft-Lock в Redis** с коротким TTL (30 секунд). Это занимает 2 миллисекунды.
> 2. Шлюз проверяет состояние в локальном кэше ноды и асинхронно отправляет транзакцию в mempool приватного блокчейна.
> 3. Заказ переходит в статус `PENDING_NOTARIZATION` и чекаут мгновенно отвечает покупателю успехом.
> 4. `dlt-sync-worker` ловит подтверждение транзакции из блокчейна через 2 секунды и переводит статус заказа в `FINAL_CAPTURED`. Если транзакция отклонена (крайне редкий случай коллизии) — срабатывает компенсирующая сага отмены.

> [!tip] Изоляция Nonce при многопоточной отправке транзакций в Web3j
> В Ethereum каждая транзакция от одного кошелька должна иметь строго инкрементальный порядковый номер (`nonce`). При параллельных запросах от сотен заказов в секунду отправка через стандартный `eth_getTransactionCount` приводит к ошибкам `nonce too low` или `replacement transaction underpriced`.
> **Решение:** В `dlt-notary-gateway` был реализован **In-Memory Nonce Manager** на базе `AtomicLong` с синхронизацией через Redis при старте сервиса, что позволило паковать и отправлять до 800 транзакций в секунду с одного сервисного адреса платформы без конфликтов.
