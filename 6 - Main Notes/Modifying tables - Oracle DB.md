
05-11-2026 15:52

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Modifying tables - Oracle DB


> [!note] 
> В Oracle не работает ANSI SQL синтаксис для изменения колонок:
> ```sql
> ALTER TABLE Employees
>ALTER COLUMN name SET NOT NULL;
> ```

```sql
ALTER TABLE Employees
MODIFY (name NOT NULL);


-- Without parentheses:
ALTER TABLE Employees
MODIFY name NOT NULL;

-- Modifying multiple columns at once:
ALTER TABLE Employees
MODIFY (
    name VARCHAR2(100) NOT NULL,
    salary NUMBER(10,2) DEFAULT 0
);
```


#### How to remove certain constraints?

Via overrideing them:

```sql
ALTER TABLE Employees
MODIFY name NULL;
```


> [!warn]
> Синтаксис добавления столбцлв работает по ANSI:
> ```sql
> ALTER TABLE some_table
> ADD (column_name datatype [DEFAULT expr]
> ...)
> ```


---
### Добавление колонок

Тоже через жопу. Не через ANSI SQL:

```sql
ALTER TABLE table_name
	ADD (column_name datatype [DEFAULT expr], 
		[, column_name datatype ...])
```


```sql
ALTER TABLE table_name
	ADD last_name VARCHAR2(50);
```

----
#### [[Modifying tables - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

- [[Updating tables -SQL]]