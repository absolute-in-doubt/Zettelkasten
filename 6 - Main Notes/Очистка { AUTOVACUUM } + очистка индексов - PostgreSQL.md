м
14-02-2026 17:24

Status:

Tags: [[PostgreSQL DB]] [[Базы данных]]

---
# AUTOVACUUM - PostgreSQL


![[Pasted image 20260214173400.png]]

`ANALYZE` - предоставляет статистику.


Очистка индексов происходит через VACUUM — как автоматический (autovacuum), так и ручной. При обычном VACUUM индексы очищаются от ссылок на удаленные строки, а при VACUUM FULL индексы полностью перестраиваются.

> [!note] 
> Обычный VACUUM ~={pink}**не отдает**=~ освободившиеся страницы операционной системе -> место не освобождается. It makes space reusable internally by Postgres. 
> 	
> The **only exception** is if one or more pages at the very end of the table file become 100% empty of live tuples _and_ autovacuum can briefly acquire an exclusive lock to truncate those trailing pages off the file.

---

![[Pasted image 20260214173530.png]]


![[Pasted image 20260214173723.png]]

`VACUUM FULL` - опасный - блокирует таблицу (**~={purple}ACCESS EXCLUSIVE LOCK=~**). На проде не делают

`REINDEX [CONCURRENTLY]` - перестраивает только индекс, ключевое слово `CONCURRENTLY` позволяет делать реиндексацию параллельно без блокировок (в фоновом режиме)

 `pg_repack` - сначала строит таблицу, потом переносит. - можно в проде, но осторожно по месту. 

`pg_compactable` - то же самое, что и  `pg_repack`, но делает это частями.


----
### Что конкретно делает AUTOVACUUM?

In PostgreSQL, `AUTOVACUUM` runs background workers that execute two main operations: 
- `VACUUM` (space reclamation and transaction wraparound prevention);
- `ANALYZE` (statistics collection).


`VACUUM` itself does the following:

- Компактирует даннные на страницах. 
	
- Cleans indexes from the links to the stale data
	
- Updates [[Карта свободного пространства & карта видимости  - PostgreSQL#Карта свободного пространства (FSM)|free space map (FSM)]]
	
- Updates [[Карта свободного пространства & карта видимости  - PostgreSQL#Карта видимости (VM)|visibility map (VM)]]
	
- **[[Хранение данных - PostgreSQL#Заморозка ID транзакций (Transaction ID Freezing)|Freezes Old Transaction IDs (Prevents XID Wraparound):]]** Postgres transaction IDs (`xmin`) are 32-bit counters that wrap around after ~2 billion transactions. Autovacuum scans for live tuples older than `vacuum_freeze_min_age` and marks them as "frozen" in their tuple header (`infomask` bits), ensuring they remain permanently visible in the past even after the transaction counter wraps around. It also marks the page as "all-frozen" in the Visibility Map.
    
- **Cleans Up Transaction Status Logs (`pg_xact` / CLOG):** Once all tuples across a database older than a specific transaction ID are frozen, autovacuum truncates old segments of the commit log that are no longer needed.


Обновление статистики `ANALYZE`:

- **Refreshes Planner Statistics (`ANALYZE`):** Autovacuum periodically takes a random sample of live rows across the table's pages to update `pg_statistic` (row counts, most common values, histograms, and correlation), ensuring the query planner chooses optimal index scans and join strategies.



#### Как конкретно AUTOVACUUM очищает страницы и индексы?

Когда строка становится «мёртвой» (удалена или обновлена, и больше ни одна активная транзакция её не видит), `AUTOVACUUM` проходит через три этапа изменения состояния Line Pointer:

1. **`LP_NORMAL` $\rightarrow$ `LP_DEAD` (Первичный проход страницы и дефрагментация):** Когда автовакуум (или механизм быстрой внутристраничной очистки при обычных запросах) находит мёртвую строку, он удаляет сами данные строки, а оставшиеся живые строки сдвигает плотно к концу страницы, освобождая место. Но сам 4-байтный указатель в начале страницы **удалить пока нельзя**, так как на него всё ещё ссылаются индексы! Если бы этот номер отдали новой строке, старый индекс начал бы указывать на совершенно чужие данные. Поэтому указатель переводят в статус `LP_DEAD` (он перестаёт ссылаться на данные на странице и ждёт очистки индексов), а его номер `TID` автовакуум записывает себе в оперативную память.
    
2. **Очистка индексов (Index Vacuuming):** Накопив список мёртвых `TID`, автовакуум читает все индексы таблицы и удаляет из них записи, которые ссылались на эти `LP_DEAD` указатели.
    
3. **`LP_DEAD` $\rightarrow$ `LP_UNUSED` (Вторичный проход страницы):** Только после того, как ни один индекс больше не ссылается на этот указатель, автовакуум возвращается на страницу данных и меняет статус указателя с `LP_DEAD` на `LP_UNUSED`. Теперь этот 4-байтный слот в заголовке страницы полностью свободен — его номер может занять любая новая строка при будущем `INSERT`.



---
## Как часто очищаются индексы

Autovacuum запускается с интервалом `autovacuum_naptime` (по умолчанию 1 минута) и проверяет, какие таблицы нуждаются в очистке. Для конкретной таблицы вакуумирование начинается, когда количество мёртвых строк превышает порог.

$\text{dead\_tuples} > \text{autovacuum\_vacuum\_threshold} + \text{autovacuum\_vacuum\_scale\_factor} \times \text{table\_rows}$

По умолчанию это 50 строк + 20% от размера таблицы. Для интенсивно обновляемых таблиц рекомендуют уменьшать `scale_factor` до 0.02–0.05 (2–5%), чтобы предотвратить раздувание (bloat).

PostgreSQL 17 оптимизировал процесс: VACUUM пропускает очистку индекса, когда в таблице мало мёртвых кортежей, так как стоимость обработки всех индексов может превышать выгоду. При этом важно, чтобы `autovacuum_work_mem` был достаточно большим, чтобы структура с идентификаторами удаляемых строк помещалась в памяти — тогда индексы сканируются за один проход, а не многократно.


---
## Когда индексы не выгодны

Использование индекса неэффективно в следующих сценариях:

|Сценарий|Почему не выгодно|
|---|---|
|**Маленькие таблицы**|Последовательное сканирование (seq scan) быстрее из-за накладных расходов на чтение индекса и дорожку до heap|
|**Частые массовые UPDATE/INSERT**|Каждое обновление индексированной колонки требует обновления индекса; накладные расходы превышают выгоды|
|**Низкая кардинальность** (пол, boolean, статус с 2–3 значениями)|Селективность низкая — индекс вернёт почти всё, лучше seq scan|
|**Неправильный порядок в композитном индексе**|Индекс `(city, status)` не используется для запроса `WHERE status = ?` без условия на `city`|
|**Запросы с высокой селективностью**|Когда выбирается большая часть таблицы, seq scan эффективнее|

Оптимизатор PostgreSQL обычно сам выбирает между индексным и последовательным сканированием на основе статистики. Если принудительное использование индекса (через `SET enable_seqscan = off`) не ускоряет запрос, значит либо индекс действительно неэффективен, либо его оценка стоимости некорректна.


----
#### [[Очистка { AUTOVACUUM } + очистка индексов - PostgreSQL - Flashcards|Link to flashcards]]



---
### References:

