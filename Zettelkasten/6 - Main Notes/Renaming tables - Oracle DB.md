
06-11-2026 09:15

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# RENAME - Oracle DB


### `RENAME`

```sql
RENAME dept TO department;
```


Это чисто Oracle local команда для переименования таблиц. В Postgres это происходит через:

```sql
ALTER TABLE old_name RENAME TO new_name;
```


> [!example] **Note**
> Oracle поддерживает и стандартный синтаксис через `ALTER TABLE`:
> ```sql
> ALTER TABLE old_name RENAME TO new_name;
> ```



----
#### [[RENAME - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

