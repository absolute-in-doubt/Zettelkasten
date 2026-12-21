
05-11-2026 14:23

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Transactions - Oracle DB


Все как обычно:

- `COMMIT`
- `ROLLBACK`
- `SAVEPOINT`

> [!note]
> В Oracle нет `BEGIN` -он тут используется в другом контексте, а не типа `BEGIN TRANSACTION`.
> Все транзакции начинаются автматически.


### Коммит и автокоммит транзакций

Транзакции начинаются автоматически в DML (Data Modification language) и DDL (Data Definition Language.)

Но коммитятся они автоматически только:
- В случае закрытия терминала работы с БД через `EXIT` или `QUIT` - graceful shutdown

- **Running Any DDL Statement:** If an open transaction is pending and you run a DDL command (such as `CREATE TABLE`, `ALTER TABLE`, `DROP`, `TRUNCATE`, or `GRANT`), Oracle issues an **implicit `COMMIT` immediately before AND immediately after** the DDL statement executes.
	
```sql
INSERT INTO emp (emp_id, salary) VALUES (101, 5000); -- Transaction started
CREATE TABLE temp_log (id NUMBER); -- Implicit COMMIT! INSERT is now permanent! 
ROLLBACK;                          -- Too late, does nothing to the INSERT        
```


- **Client-Side Autocommit Settings:** Many GUI tools have an **Autocommit** feature enabled by default or toggled via a toolbar button:
		
	- **SQL*Plus:** Defaults to `SET AUTOCOMMIT OFF`, but if configured as `SET AUTOCOMMIT ON`, it sends a `COMMIT` after every single statement.
    
	- **Toad / SQL Developer / DBeaver:** Check your connection or editor toolbar. If the "Autocommit" checkbox/button is toggled ON, the client tool intercepts your `INSERT` and immediately fires a separate `COMMIT` to the server on your behalf.

> [!danger]
> В Oracle DDL - автоматически начинают транзакцию ( как и DML) и а (в отличие от DML) - автокоммитят.  => В Oracle нельзя откатить DDL.
>
>Но в Postgres это возможно.


---
### Rollback of failed DML operations that are parts of a broader transaction (Statement-Level Rollback: The Invisible Savepoint)


> [!danger] **Не так как в Postgres**
>
>In PostgreSQL, if **any single statement fails** inside an explicit transaction block, the **entire transaction is immediately poisoned (aborted)**. You cannot continue executing new queries, and you cannot commit the earlier successful statements.
> 


Whenever you execute a DML statement (`INSERT`, `UPDATE`, `DELETE`, `MERGE`), Oracle implicitly sets a silent savepoint right before executing it:

```sql
-- What Oracle does under the hood:
[IMPLICIT SAVEPOINT]
UPDATE emp SET salary = salary * 1.1 WHERE deptno = 20;
```

If that statement fails midway—for example:

- It updates 50 rows, but row 51 violates a `CHECK (salary <= 10000)` constraint or a unique index.
    
- A foreign key error is thrown.
    
- A "value too large for column" error occurs.


Oracle rolls back **only the work done by that specific statement**. All 50 rows updated prior to hitting the error on row 51 are restored to their original state.

However, **any successful statements executed earlier in that same transaction remain intact and uncommitted in memory.**

```sql
INSERT INTO orders (order_id, customer_id) VALUES (1, 100); -- (1) SUCCEEDS

[IMPLICIT SAVEPOINT <some_marker>]
UPDATE accounts SET balance = balance - 'XYZ';               -- (2) FAILS (invalid number)
ROLLBACK TO SAVEPOINT <some_marker>
-- Oracle undoes only statement (2). 
-- Statement (1) is STILL active and pending in the transaction!
```


|**Event**|**What Gets Rolled Back?**|
|---|---|
|DML constraint violation (e.g., unique key, check constraint)|**Only that one DML statement** (earlier statements remain pending).|
|Syntax error|**Nothing** (the statement never executed; earlier statements remain).|
|Deadlock (`ORA-00060`)|**Only the statement that caused the deadlock.**|
|You execute `ROLLBACK;`|**The entire transaction.**|
|You execute `ROLLBACK TO SAVEPOINT my_pt;`|**Everything done after that savepoint.**|
|Client process crashes / connection drops|**The entire transaction** (cleaned up by PMON).|
|Server crash / power failure|**The entire transaction** (cleaned up during crash recovery).|



----
#### [[Transactions - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

- [[Субтранзакции - SQL]]