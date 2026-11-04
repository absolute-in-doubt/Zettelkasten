
14-02-2026 15:29

Status:

Tags: [[PostgreSQL DB]] [[Базы данных]]

---
# Проблемы долгих транзакций - PostgreSQL



- Стопит фоновые процессы типа Autovacuum. -> приводит к разбуханию таблицы индексов и уменьшает производительность запросов.
	
  Autovacuum - очищает таблицы от старых записей + перестраивает индексы, перестраивает карты оптимизаций (для того, чтобы видеть в каких страницах все строки актуальные).
	- **Нарушение работы Autovacuum**: Они удерживают старые версии строк (MVCC), блокируя процесс очистки "мертвых" данных (vacuum), что вызывает bloat таблиц и индексов — таблицы разрастаются, запросы замедляются из-за чтения лишних страниц.

> [!abstract] **Clarification on why `AUTOVACUUM` can't run:**
> Long-running transactions **hold back the global `OldestXmin` horizon**—the oldest transaction ID still considered active across the entire database. Because Postgres must guarantee that this open transaction can still see a consistent snapshot of the database from when it started, `AUTOVACUUM` is forbidden from cleaning up _any_ dead row modified across the entire database after that transaction began.


- Удержание долгих блокировок на ресурс.


  

- **Heap Pages & Table Bloat:**  
	1. `AUTOVACUUM` (and opportunistic `HOT` page pruning) cannot remove dead tuples newer than the long transaction's snapshot 
	2. `UPDATE` and `DELETE` operations cannot reuse existing 8KB pages. 
	3. Postgres is forced to allocate brand-new pages at the end of the table file, causing rapid disk bloat and forcing sequential scans to read mostly dead space.
    
      
    
- **B-Tree Indexes (Index Bloat & Lookup Penalty):** Every `UPDATE` on a row whose dead versions cannot be vacuumed creates new index entries pointing to the new tuple versions. Furthermore, when an index lookup points to a page with a long chain of unvacuumed `HOT` tuples, every subsequent `SELECT` query must traverse the entire chain of dead tuples on that page to find the single live row.
    
      
    
- **The Visibility Map (Degraded Index-Only Scans):** Pages containing unremovable dead tuples have their "all-visible" bits cleared in the Visibility Map. When a query attempts an **Index-Only Scan**, it can no longer trust the index alone and is forced to perform random I/O jumps back to the heap pages to check tuple visibility (`xmin`/`xmax`). - **~={red}Вся VM красная=~**
    
      
    
- **Shared Buffers (RAM Cache Pollution):** Bloated heap and index pages take up valuable 8KB slots in `shared_buffers`. Instead of caching densely packed live rows in RAM, memory becomes filled with pages containing 80–90% dead tuples, drastically lowering your cache hit ratio and spiking disk I/O.
    
      
    
- **Lock Manager & Query Queues:** A transaction holds all acquired locks until it commits or rolls back. Even an innocent `SELECT` holds an `AccessShareLock` on the tables it touched. If a deployment or maintenance job later tries to run an `ALTER TABLE`, `DROP INDEX`, or `TRUNCATE` (which require an `AccessExclusiveLock`), it will hang waiting for the long transaction—and **every new `SELECT` or `INSERT` on that table will queue up behind the waiting DDL**, causing a sudden connection pile-up and outage.
    
      
    
- **Transaction ID (`XID`) Wraparound & CLOG (`pg_xact`):** If the long transaction has assigned an XID (or holds a snapshot), `AUTOVACUUM` cannot advance `relfrozenxid` past that point. Old commit log segments in `pg_xact` cannot be truncated, and if the transaction stays open for hundreds of millions of subsequent transactions, the database will eventually refuse all writes to prevent XID wraparound data loss.
    
      
    
- **Write-Ahead Log (WAL) & Logical Replication Slots:** While standard physical WAL recycling isn't blocked by an idle transaction alone, if the database uses **Logical Replication or Change Data Capture (CDC)** (like Debezium), logical decoding must buffer and track open transactions in memory/disk (`pg_replslot`) until they commit, stalling slot advancement and filling up the `pg_wal` disk with unrecycled WAL segments.
    
      
    
- **`pg_stat_activity` & Subtransaction (`Subtrans`) SLRU Thrashing:** If a long-running transaction uses savepoints (or `BEGIN ... EXCEPTION` blocks in PL/pgSQL) while concurrent queries are reading the tables it modified, every reader must look up the parent transaction in the `pg_subtrans` memory buffer. Once a long transaction accumulates more than 64 subtransactions, `SubtransControlLock` contention spikes and disk reads to `pg_subtrans` can bring the entire database CPU to a halt.

---
### Проблемы долгих транзакций на репликах

![[Pasted image 20260214145734.png]]

WAL log копится на мастере - т.к. не получаем долго подтверждение от реплики и не можем очистить -> WAL log долго не может очиститься и переполняется -> Master падает.


----





----
#### [[ПРоблемы долгих транзакций - PostgreSQL - Flashcards|Link to flashcards]]



---
### References:

