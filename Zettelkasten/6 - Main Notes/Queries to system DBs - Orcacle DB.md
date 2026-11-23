
05-11-2026 15:39

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Queries to system DBs - Orcacle DB


Для просмотра объектов принадлежащих текущему пользователю можно просматривать таблицы словари данных:

- `USER_TABLES` - синоним `TAB`

- `USER_OBJECTS` - синоним `OBJ`

- `USER_CATALOG` - синоним `CAT`

```sql
SELECT *
FROM CAT;
```


---
### Работа с Constraints

Имя ограничния, есди вдруг забыл или оно было присвоено системой (при указании на column-level) можно просмотреть при помощи таблиц:

- `USER_CONSTRAINTS`

- `USER_CONS_COLUMNS`

```sql
SELECT constraint_name, constraint_type, search_condition
	FROM user_constraints
	WHERE table_name = 'EMP';
	
	
SELECT constraint_name, column_name
	FROM user_cons_columns
	WHERE table_name = 'EMF';
```

| **Тип (CONSTRAINT_TYPE)** | **Описание**                                 | **Что проверяет / делает**                                                                                                                    |
| ------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **`P`**                   | **Primary Key** (Первичный ключ)             | Уникально идентифицирует каждую строку в таблице. Запрещает `NULL` и дубликаты.                                                               |
| **`R`**                   | **Referential** (Внешний ключ / Foreign Key) | Обеспечивает ссылочную целостность между таблицами (ссылается на `PK` или `UK` другой таблицы).                                               |
| **`U`**                   | **Unique** (Уникальный ключ)                 | Гарантирует уникальность значений в колонке (или группе колонок), но разрешает значение `NULL`.                                               |
| **`C`**                   | **Check** (Проверка / Not Null)              | Проверяет условие для данных (например, `salary > 0`) или задает ограничение `NOT NULL` (в Oracle `NOT NULL` также отображается как тип `C`). |
| **`V`**                   | **With Check Option** (для представлений)    | Гарантирует, что операции `INSERT` или `UPDATE` через представление не нарушают его условие `WHERE`.                                          |
| **`O`**                   | **With Read Only** (для представлений)       | Запрещает любые изменения (`INSERT`, `UPDATE`, `DELETE`) через данное представление.                                                          |

---
### Работа с `VIEWs`


- `USER_VIEWS`


---
### Работа с Sequences

- `USER_SEQUENCES`

```SQL
SELECT sequence_name, min_value, max_value, increment_by, last_number
	FROM user_sequences;
```


----
### Работа с индексами

- `USER_INDEXES` - содержит имя индекса и информацию о его уникальности.

- `USER_IND_COLUMNS` - содержит имя индекса, имя таблицы и имя столбца

```sql
SELECT ic.index_name, ic.column_name,
	ic.column_position "col_pos",
	ix.uniqueness
	FROM user_indexes ix, user_ind_columns ic
	WHERE  ic.index_name = ix.index_name
		AND ic.table_name = 'EMP';
```

----
#### [[Queries to system DBs - Orcacle DB - Flashcards|Link to flashcards]]



---
### References:

