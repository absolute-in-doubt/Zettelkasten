# Стрим 7: Dunning, Servicing & Collections

> [!important] Контекст стрима и роль
> Стрим **Dunning, Servicing & Collections** отвечает за сопровождение дебиторской задолженности, профилактику просрочек и взыскание долгов по сделкам B2B BNPL и факторинга.
> 
> **Сравнение с Billie:** В Billie встроен многоэтапный автоматизированный конвейер Dunning (Friendly Reminders -> 1st/2nd Mahnung с начислением Verzugszinsen -> передача дела коллекторскому агентству или страховой компании Allianz Trade). В Factorin реализована аналогичная цепочка, адаптированная под российскую правовую практику (досудебный претензионный порядок по АПК РФ, начисление неустойки по ст. 395/330 ГК РФ, формирование судебных пакетов документов с УКЭП).

---

## 1. Миссия и границы домена (Domain Boundaries)

Стрим решает следующие задачи:
- Мониторинг приближающихся сроков оплаты и превентивные уведомления (Friendly Reminders) бухгалтерии покупателя.
- Автоматизированный процесс Soft Collection (1–30 дней просрочки): мультиканальные напоминания (Email, SMS, ЭДО, звонки робота).
- Расчет и начисление договорной неустойки (пеней и штрафов) за каждый день просрочки.
- Управление претензиями и спорами по качеству товара (Dispute Management) с временной заморозкой процессов взыскания.
- Эскалация в Hard Collection (31–60+ дней): формирование юридически обязывающей досудебной претензии и передача дела в юридический отдел или банк-партнер.

### Что НЕ входит в границы стрима:
- Стрим **не** принимает платежи напрямую (получает события `ledger.payment.matched` от [[04_stream_ledger_clearing_settlement|Стрима 4: Ledger & Settlement]]).
- Стрим **не** инициирует судебные заседания вручную.

---

## 2. Архитектура сервисов стрима

```mermaid
flowchart TD
    subgraph Triggers["Триггеры стрима"]
        Schedule_Due["Наступление срока оплаты (Due Date - 3 days)"]
        Overdue_Event["Наступление просрочки (Due Date + 1 day)"]
        Dispute_Trigger["Жалоба покупателя на брак / недопоставку"]
    end

    subgraph Dunning_Core["Контур Dunning & Collections"]
        Orchestrator["dunning-orchestrator<br/>(Camunda BPMN State Machine & Penalty Engine)"]
        Comms_Svc["communication-service<br/>(Email, SMS, WhatsApp, Diadoc EDI)"]
        Dispute_Svc["dispute-management-service<br/>(Investigation & Grace Pause)"]
        Legal_Svc["legal-handover-service<br/>(Automated Legal Dossier Generator)"]
    end

    subgraph External_Integrations["Интеграции"]
        Legal_Dept["Юристы банка / Арбитраж"]
        Customer_Ops["Операторы контакт-центра"]
        EDI_GW["[[05_stream_integration_edi_gateway|edi-connector-service]]"]
        Ledger["[[04_stream_ledger_clearing_settlement|double-entry-ledger-service]]"]
    end

    Schedule_Due --> Orchestrator
    Overdue_Event --> Orchestrator
    Dispute_Trigger --> Dispute_Svc

    Orchestrator <--> Dispute_Svc
    Orchestrator -->|Запрос отправки уведомлений| Comms_Svc
    Comms_Svc --> EDI_GW
    
    Orchestrator -->|Команда начисления пеней| Ledger
    Orchestrator -->|Эскалация (День 60+)| Legal_Svc
    
    Legal_Svc --> Legal_Dept
    Orchestrator -->|Задачи на ручной обзвон| Customer_Ops
```

---

## 3. Детальное описание микросервисов

### 3.1. `dunning-orchestrator`
- **Назначение:** Оркестрация долгих жизненных циклов урегулирования задолженности на базе BPMN-процессов.
- **Стек:** Java 21, Spring Boot 3, **Camunda Platform 7/8**, PostgreSQL, Spring Data JPA.
- **Этапы жизненного цикла взыскания (Dunning Stages):**
  1. `PRE_DUE` (T-5, T-2 дня до оплаты): Дружелюбное напоминание со ссылкой на быструю оплату через СБП или реквизиты платежки.
  2. `SOFT_DUNNING_STAGE_1` (Дни 1–14): Ежедневное начисление пеней (например, 0.1% в день). Уведомления через SMS и Email с копией генеральному директору.
  3. `SOFT_DUNNING_STAGE_2` (Дни 15–30): Официальное уведомление через систему ЮЗЭДО (Диадок) с фиксацией факта доставки. Автоматическая блокировка лимита покупателя по всей сети Factorin.
  4. `HARD_COLLECTIONS` (Дни 31–60): Подготовка досудебной претензии, привлечение выездных специалистов или звонков операторов.
  5. `LEGAL_DEFAULT` (День 60+): Признание дефолта, передача права требования банку-фактору (при факторинге с регрессом) или в суд.

### 3.2. `communication-service`
- **Назначение:** Мультиканальный шлюз отправки уведомлений с контролем частоты контактов (Contact Fatigue Policy).
- **Стек:** Java 17, Spring Boot, PostgreSQL, Redis (Rate Limiting).
- **Каналы:**
  - **Email:** Шаблонизация через Thymeleaf/FreeMarker с вложением готового счета на оплату в PDF.
  - **SMS / Мессенджеры:** Короткие ссылки с авторизацией по токену в мобильную платежную форму.
  - **ЮЗЭДО:** Отправка формализованного нередактируемого PDF-уведомления через Диадок, подписанного УКЭП платформы.

### 3.3. `dispute-management-service`
- **Назначение:** Управление коммерческими спорами между покупателем и мерчантом.
- **Стек:** Java 17, Spring Boot, PostgreSQL.
- **Логика работы:** Если покупатель заявляет: «Партия цемента пришла бракованной, мы оформили акт ТОРГ-2», сервис ставит процесс Dunning на **Grace Hold** (до 14 дней). Начисление пеней приостанавливается до подтверждения возврата мерчантом через [[01_stream_b2b_bnpl|UC-BNPL-05: Partial Refund]].

### 3.4. `legal-handover-service`
- **Назначение:** Полная автоматизация сбора юридического досье для суда или страховой компании.
- **Стек:** Java 21, Spring Boot, Apache PDFBox, Zip4j.
- **Состав автоматического судебного досье (Court Bundle):**
  1. Договор факторинга / Оферта с хэшем ПЭП покупателя.
  2. Уведомление об уступке требования (ст. 824 ГК РФ).
  3. Товарная накладная (УПД), подписанная УКЭП сторон в ЮЗЭДО.
  4. Выписка по лицевому счету из [[04_stream_ledger_clearing_settlement|double-entry-ledger-service]], подтверждающая отсутствие платежа.
  5. Сертификат фиксации факта сделки в распределенном реестре [[06_stream_dlt_notary_boundary|DLT Notary Proof]].
  6. Расчет суммы основного долга и договорной неустойки.

---

## 4. Юзкейсы стрима (Detailed Use Cases)

### UC-DUN-01: Автоматизированный конвейер Soft Dunning

```mermaid
sequenceDiagram
    autonumber
    participant Timer as Camunda Job Executor
    participant Orch as dunning-orchestrator
    participant Comms as communication-service
    participant Ledger as [[04_stream_ledger_clearing_settlement|double-entry-ledger-service]]
    actor Debtor as Бухгалтер покупателя

    Timer->>Orch: Наступил срок DueDate + 1 (Просрочка 1 день)
    activate Orch
    Orch->>Ledger: Проверка остатка задолженности
    Ledger-->>Orch: Задолженность: 500 000 RUB (Не погашено)
    
    Orch->>Orch: Расчет пени: 500 000 * 0.1% = 500 RUB
    Orch->>Ledger: Начислить пени (Дт Штрафы к получению / Кт Доход от пеней)
    
    Orch->>Comms: Отправить уведомление (Email + SMS, Шаблон: OVERDUE_D1)
    Comms-->>Debtor: Email: "Оплата по заказу #1024 просрочена. Сумма с пенями: 500 500 руб"
    
    Note over Orch: Запуск таймера ожидания на 3 дня (Due Date + 4)
    deactivate Orch
```

---

### UC-DUN-02: Регистрация спора по поставке и заморозка взыскания

- **Триггер:** Покупатель в личном кабинете или через виджет нажимает кнопку «Оспорить поставку» и прикладывает скан акта о выявленных расхождениях.
- **Поток:**
  1. `dispute-management-service` получает сигнал `POST /v1/disputes/open`.
  2. Статус спора меняется на `UNDER_INVESTIGATION`.
  3. `dunning-orchestrator` получает событие `dunning.dispute.opened` и ставит BPMN-таймеры на паузу.
  4. Начисление пеней блокируется на 14 календарных дней.
  5. Мерчант получает уведомление в личном кабинете о необходимости подтвердить возврат или отклонить претензию.

---

## 5. Важные инженерные решения

> [!tip] Паттерн Idempotent Daily Accrual (Ежедневное начисление пеней)
> При начислении штрафов за просрочку критически важно исключить повторное начисление пеней за одну и ту же дату при сбоях или рестартах воркеров Camunda.
> В `dunning-orchestrator` используется таблица `penalty_daily_log` с уникальным ограничением `UNIQUE(order_id, accrual_date)`. Попытка повторного начисления за день обрабатывается как `ON CONFLICT DO NOTHING`, что делает операцию строго идемпотентной.

> [!note] Предотвращение коммуникационного спама (Contact Fatigue Limits)
> Чтобы клиенты не отключали уведомления из-за чрезмерной назойливости роботов, в `communication-service` заложены лимиты:
> - Не более 1 SMS в сутки.
> - Не более 2 Email в неделю на стадии Soft Dunning.
> - Полный запрет ночных коммуникаций (с 20:00 до 08:00 по часовому поясу юридического адреса клиента).
