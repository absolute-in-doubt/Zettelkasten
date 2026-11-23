# Детальные Use Cases и Sequence-диаграммы B2B Dunning

> [!important] Контекст реализации сценариев
> Данный документ детализирует ключевые юзкейсы пост-продажного сопровождения и взыскания B2B-задолженности в Freedom Bank.
> Сценарии построены по аналогии с лучшими практиками банковских платформ сопровождения проблемных активов (ROP), но учитывают казахстанскую финтех-специфику: взаимодействие с АБС Colvir, платежным шлюзом Freedom Pay, шлюзом Smart Bridge (АИС ОИП / ЧСИ) и нотариатом ЕНИС.

---

## UC-DUN-01: Открытие проблемного дела по сигналу риска или АБС

```mermaid
sequenceDiagram
    autonumber
    participant EWS as Risk / Early Warning System
    participant ABS as АБС Colvir Core Banking
    participant CaseSvc as debt-case-service
    participant MDM as Master Data Management (CRM)
    participant Orch as dunning-workflow-orchestrator
    participant Notif as notification-platform-adapter

    alt Триггер от предиктивной риск-системы
        EWS->>CaseSvc: Kafka: risk.overdue.detected (ContractId, OverdueAmount, DPD: 1)
    else Триггер от закрытия банковского дня АБС
        ABS->>CaseSvc: Kafka: colvir.contract.overdue (ContractId, BalanceSnapshot)
    end
    
    activate CaseSvc
    CaseSvc->>CaseSvc: Проверка: есть ли уже активный DebtCase по данному ContractId?
    alt Дело уже открыто
        CaseSvc->>CaseSvc: Обновить сумму задолженности и DPD (Инкремент aggregateVersion)
    else Новое дело
        CaseSvc->>MDM: GET /v1/customers/by-bin/{bin} (Получение профиля ТОО/ИП, контакты директора)
        MDM-->>CaseSvc: Customer Master Profile
        
        CaseSvc->>CaseSvc: Создать DebtCase (Status: NEW -> ACTIVE, Stage: SOFT_DUNNING, Version: 1)
        CaseSvc->>CaseSvc: Запись в outbox_table (Transactional Outbox)
        
        CaseSvc->>Orch: Kafka: dunning.case.opened (CaseId, ContractId, OverdueAmount, DPD)
    end
    deactivate CaseSvc

    activate Orch
    Orch->>Orch: Старт BPMN-процесса Camunda: B2B_Dunning_Saga
    Orch->>Notif: cmd.sendNotification (Channel: WHATSAPP, Template: OVERDUE_SOFT_D1)
    deactivate Orch
```

- **Предусловия:** Заемщик (ТОО или ИП) не обеспечил достаточный остаток на счете в дату планового платежа по кредиту или факторинговому траншу.
- **Основной поток:**
  1. `debt-case-service` принимает сигнал из Kafka.
  2. Выполняется дедупликация: если дело уже существует, обновляется сумма просрочки. Если нет — создается новый агрегат `DebtCase`.
  3. Из общебанковского MDM запрашиваются актуальные данные компании (БИН, наименование, ФИО первого руководителя, телефон, корпоративный email).
  4. Стартует экземпляр процесса в Camunda (`dunning-workflow-orchestrator`).
  5. В общебанковскую платформу нотификаций уходит команда на отправку уведомления бухгалтеру и директору через WhatsApp Business API.

---

## UC-DUN-02: Многоуровневое каскадное автосписание (Waterfall Sweeping)

> [!note] Особенности интеграции с Freedom Pay
> В данном сценарии задействуется шлюз `freedom-pay-adapter`, вызывающий Server-to-Server Gateway API Freedom Pay (`api.freedompay.kz`).
> Для ИП и микробизнеса используется списание по токену привязанной карты (`/v1/gateway/payments/recurring`), а для мерчантов — холд эквайринговой выручки (`/api/v5/partner/settlement-partitions`).

```mermaid
sequenceDiagram
    autonumber
    participant Orch as dunning-workflow-orchestrator
    participant Engine as auto-recovery-engine
    participant CaseSvc as debt-case-service
    participant Colvir as colvir-abs-adapter
    participant FPay as freedom-pay-adapter

    Orch->>Engine: cmd.executeRecoverySweep (CaseId, TotalDebt: 500 000 KZT)
    activate Engine

    %% Шаг 0: Захват эксклюзивного лога с получением Fencing Token
    Engine->>CaseSvc: gRPC: AcquireLock (CaseId, LockType: RECOVERY_SWEEP, TTL: 60s)
    activate CaseSvc
    CaseSvc-->>Engine: Lock Acquired (Status: LOCKED_IN_RECOVERY, FencingToken: f_88192)
    deactivate CaseSvc
    
    %% Шаг 1: Списание со счетов в Colvir
    Engine->>Colvir: POST /v1/accounts/direct-debit (ClientBIN, Amount: 500 000 KZT)
    activate Colvir
    Colvir-->>Engine: Списано частично: 200 000 KZT (Остаток долга: 300 000 KZT)
    deactivate Colvir
    
    %% Шаг 2: Списание доли эквайринга Freedom Pay
    Engine->>FPay: POST /api/v5/partner/settlement-partitions (MerchantId, Amount: 300 000 KZT)
    activate FPay
    FPay-->>Engine: Удержано из выручки: 150 000 KZT (Остаток долга: 150 000 KZT)
    deactivate FPay
    
    %% Шаг 3: Рекуррентное списание с карты через Freedom Pay
    Engine->>FPay: POST /v1/gateway/payments/recurring (CardToken, Amount: 150 000 KZT)
    activate FPay
    FPay-->>Engine: HTTP 200 OK: pg_status="ok", payment_id="fp_99218"
    deactivate FPay
    
    %% Финализация и освобождение блокировки
    Engine->>CaseSvc: POST /v1/debt-cases/{id}/apply-recovery (TotalCollected: 500 000 KZT, FencingToken: f_88192)
    activate CaseSvc
    CaseSvc->>CaseSvc: Остаток долга = 0 -> Status: SETTLED
    CaseSvc->>CaseSvc: Удалить DebtCaseLock & Outbox: dunning.case.settled
    CaseSvc-->>Engine: DebtCase Settled OK
    deactivate CaseSvc
    
    Engine-->>Orch: Sweep Completed Successfully (100% Collected)
    deactivate Engine
```

- **Альтернативный поток (Недостаток средств на всех рельсах):**
  - Если собрана только часть суммы, остаток задолженности уменьшается на фактически списанный объем.
  - Экземпляр Camunda переходит в состояние ожидания (Timer Event на 24 часа) для повторного ночного раунда Waterfall.

---

## UC-DUN-03: Цифровая реструктуризация B2B-займа (Restructuring Saga)

> [!important] Блокировка дела и компенсационный механизм
> Процесс реструктуризации кредита в банке требует координации клиента, операционного бэк-офиса и АБС.
> На время процесса реструктуризации на `DebtCase` накладывается блокировка (`DebtCaseLock` с типом `RESTRUCTURING`). Все автоматические списания временно приостанавливаются.
> Если клиент отказался или истек срок акцепта (SLA 5 рабочих дней), срабатывает компенсационная транзакция: лок снимается, дело возвращается в стандартный конвейер Dunning со статусом `ACTIVE` без потери истории.

```mermaid
sequenceDiagram
    autonumber
    actor Borrower as Клиент (Директор ТОО)
    participant Portal as Freedom Business Portal
    participant Restruct as b2b-restructuring-service
    participant CaseSvc as debt-case-service
    participant Orch as dunning-workflow-orchestrator
    participant Colvir as colvir-abs-adapter

    Borrower->>Portal: Подает заявку на отсрочку платежа (Кредитные каникулы на 3 мес)
    Portal->>Restruct: POST /v1/restructuring/apply (CaseId, RequestedType: GRACE_PERIOD)
    
    activate Restruct
    Restruct->>CaseSvc: gRPC: AcquireLock (CaseId, LockType: RESTRUCTURING, TTL: 5_DAYS)
    CaseSvc-->>Restruct: Lock Acquired (Status: REST_OFFERED, FencingToken: f_44210)
    
    Restruct->>Restruct: Расчет нового графика амортизации долга
    Restruct->>Restruct: Генерация PDF Дополнительного соглашения
    Restruct-->>Portal: Оффер сформирован: Новый платеж X KZT, каникулы до 01.09
    
    Borrower->>Portal: Подписывает Допсоглашение через ЭЦП НУЦ РК (eGov QR)
    Portal->>Restruct: POST /v1/restructuring/confirm-signature (SignedXML, CertDetails)
    
    Restruct->>Colvir: POST /v1/loans/apply-restructuring-schedule (ContractId, NewScheduleData)
    activate Colvir
    Colvir-->>Restruct: Schedule Updated in ABS (Status: ACTIVE_RESTRUCTURED)
    deactivate Colvir
    
    Restruct->>CaseSvc: POST /v1/debt-cases/{id}/complete-restructuring (FencingToken: f_44210)
    activate CaseSvc
    CaseSvc->>CaseSvc: Status: RESTRUCTURED_CLOSED, Удалить DebtCaseLock
    CaseSvc->>CaseSvc: Outbox: dunning.case.restructured
    deactivate CaseSvc
    
    Restruct-->>Portal: Реструктуризация успешно завершена!
    deactivate Restruct
```

---

## UC-DUN-04: Мониторинг внешних обременений и арестов счетов (АИС ОИП / КГД)

- **Контекст:** Если другой кредитор (сторонний банк или контрагент) подал на должника в суд, частный судебный исполнитель (ЧСИ) выносит постановление об аресте банковских счетов через АИС ОИП Министерства юстиции РК. При наличии ареста наши внутренние списания могут блокироваться или подчиняться календарной очередности ст. 748 ГК РК.
- **Поток выполнения:**
  1. Сервис `legal-encumbrance-service` по расписанию (или через событийный вебхук Smart Bridge) отправляет запрос:
     `POST /v1/gov/ais-oip/check-encumbrances` с БИН/ИИН заемщика.
  2. Шлюз Smart Bridge возвращает структурированный ответ:
     - Наличие исполнительного производства (Номер ИП).
     - ФИО и контакты ЧСИ.
     - Сумма взыскания и статус наложения ареста на банковские счета.
  3. `legal-encumbrance-service` преобразует ответ в доменное событие `encumbrance.ais_oip.hold_detected` и сохраняет запись в таблице `LEGAL_ENCUMBRANCE_RECORD`.
  4. `debt-case-service` реагирует на событие:
     - Выставляет признак `has_external_arrest = true`.
     - Корректирует алгоритм автосписания (приоритет отдается списаниям с карт через Freedom Pay, так как карточные рекуррентные списания не блокируются стандартным банковским арестом счета).
  5. Менеджер по проблемным активам получает алерт в панели Freedom Business Desk о необходимости связаться с ЧСИ.

---

## UC-DUN-05: Межбанковское взыскание через Платежные требования-поручения (ПТП)

- **Триггер:** Переход задолженности в стадию Medium Dunning (DPD 31+). Клиент не идет на контакт, остатков на счетах в Freedom Bank нет.
- **Поток:**
  1. В кредитном договоре Freedom Bank содержится пункт о безусловном согласии заемщика на безакцептное списание средств со всех его счетов в любых банках второго уровня РК (БВУ: Halyk, Kaspi, Forte, Jusan, Bereke).
  2. `auto-recovery-engine` формирует пакет электронных **Платежных требований-поручений (ПТП)** по стандарту межбанковского обмена КЦМР НБРК (Казахстанский центр межбанковских расчетов).
  3. Документ подписывается служебной ЭЦП банка и уходит в клиринговый шлюз НБРК.
  4. Сторонние банки обязаны поместить требование в картотеку и списать поступающие средства в пользу Freedom Bank.
  5. При зачислении денег `colvir-abs-adapter` фиксирует межбанковский платеж и отправляет событие `colvir.payment.ptp_received` в `debt-case-service`.

---

## UC-DUN-06: Автоматизированный нотариат (ЕНИС) и передача дела ЧСИ

```mermaid
sequenceDiagram
    autonumber
    participant Orch as dunning-workflow-orchestrator
    participant NotarySvc as legal-notary-handover-service
    participant Colvir as colvir-abs-adapter
    participant GovBridge as govtech-smartbridge-adapter
    participant ENIS as ЕНИС (Нотариат РК)
    participant CHSI as Палата ЧСИ РК (АИС ОИП)

    Note over Orch: Наступил срок DPD 61 (Переход в стадию LEGAL)
    Orch->>NotarySvc: cmd.initiateNotaryEnforcement (CaseId)
    activate NotarySvc
    
    NotarySvc->>Colvir: GET /v1/contracts/{id}/debt-calculation-certificate
    Colvir-->>NotarySvc: Официальный расчет задолженности (Основной долг, Вознаграждение, Пени)
    
    NotarySvc->>NotarySvc: Сборка цифрового пакета (Кредитный договор с ЭЦП, Уведомление об устранении нарушений, Расчет долга)
    NotarySvc->>GovBridge: POST /v1/enis/executive-endorsement/submit (DossierPayload)
    
    GovBridge->>ENIS: Регистрация заявления на совершение исполнительной надписи
    ENIS-->>GovBridge: Исполнительная надпись совершена (Рег. № 2026/ЕН-88192)
    GovBridge-->>NotarySvc: Endorsement Success
    
    NotarySvc->>GovBridge: POST /v1/ais-oip/chsi-orders/distribute (EndorsementId, Region)
    GovBridge->>CHSI: Передача в региональную палату ЧСИ для возбуждения производства
    CHSI-->>GovBridge: Производство возбуждено в АИС ОИП (Дело № 77/26-ЧСИ)
    
    NotarySvc->>Orch: evt.legalEnforcementHandedOver (CHSIProductionNumber)
    deactivate NotarySvc
```

- **Результат:** Банк получает официальное возбужденное исполнительное производство без многомесячного ожидания очного суда. ЧСИ накладывает полный арест на активы должника по всей стране.

---

## UC-DUN-07: Поэтапная миграция legacy-дел (Strangler Fig Pattern)

> [!tip] Паттерн безопасной миграции портфеля
> В Freedom Bank исторически часть проблемных кредитов велась в legacy-модуле взыскания АБС Colvir. 
> Для исключения сбоев был применен паттерн **Strangler Fig**:
> 1. Новая платформа развернута параллельно с legacy.
> 2. Фоновый воркер `legacy-migration-worker` пакетами по 500 дел вычитывает открытые кейсы из legacy-системы.
> 3. Выполняется валидация реквизитов и расчет контрольных сумм.
> 4. В течение 14 дней проводится параллельный прогон (Shadow Run): списания выполняет legacy, а новая система сравнивает статусы и выявляет расхождения (Reconciliation).
> 5. При отсутствии расхождений класс продукта переключается на полный процессинг в новой микросервисной платформе Dunning.
