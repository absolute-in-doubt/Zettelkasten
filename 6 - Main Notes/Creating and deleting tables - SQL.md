
15-09-2025 19:35

Status: #baby - no flashcards yet

Tags: [[SQL]]

---
# Creating and deleting tables

## Creating a table

Синтаксис:
```sql
CREATE TABLE [IF NOT EXISTS] table_name (
     column_1 data type,
    [column_2 data type,]
    ...
    [column_n data type,]
);
```


> [!note] 
> Если имя таблицы clashes with some Postgres keywords -> используем двойные кавычки:
> ```sql
> CREATE TABLE "Order" (
> ...
> )
> ```
> (слово `Order` - является ключевым в Postgres)

## [[Column definition options (Constraints) - SQL]]


---
### Deleting a table

- `DROP`
```sql
DROP TABLE dept30;
```

---
### Усечение таблицы (полная очистка)

Это можно сделать при помощи `DELETE` - обычное удаление.

Но оптимальнее - через `TRUNCATE` - Instead of deleting rows individually, `TRUNCATE` performs a storage-level pointer operation:

- **In Oracle:** Oracle deallocates the table's data extents and resets the **High Water Mark (HWM)** back to zero (the beginning of the segment). The space previously occupied by the rows is returned to the tablespace (unless you specify `TRUNCATE TABLE ... REUSE STORAGE`).
    
- **In PostgreSQL:** Postgres allocates a new, empty storage file (a new disk relfilenode) for the table's data heap and unlinks/drops the old physical file behind the scenes, leaving the catalog entry (`pg_class` OID, permissions, schema) unchanged.
    
- **In MySQL (InnoDB):** InnoDB reinitializes the table's `.ibd` tablespace or page allocation and drops secondary indexes, recreating clean, empty index b-trees.

> [!warning]
> `TRUNCATE` - DDL. А в Oracle DDL автокоммитятся и их нельзя откатить.
>
> Но в Postgres - DDL можно откатывать.


----
#### [[Creating and deleting tables - Flashcards|Link to flashcards]]



---
### References:

- [[Updating tables -SQL]]

- [[Creating Table from another table - Oracle DB]]
- [[Renaming tables - Oracle DB]]
