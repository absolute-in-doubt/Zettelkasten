
26-10-2025 13:32

Status: #baby 

Tags: [[SQL]]

---
# Sequences & SERIALs - SQL

Объект в БД, который выдаёт ~={orange}целые=~ чила по порядку.


```sql
CREATE SEQUENCEE sequence_name
	[INCREMENT BY n]
	[START WITH n]
	[{MAXVALUE n | NOMAXVALUE}]
	[{MINVALUE n | NOMINVALUE }]
	[{CYCLE | NOCYCLE}]
	[{CACHE n | NOCACHE}]	
```

- `CYCLE` - указывает, продолжается ли циклическая генерация чисел после достижения максимального или минимального значения. (По умолчанию - `NOCYCLE`)

- `CACHE n` - количество чисел, которое сервер Oracle генерирует предварительно и хранит в памяти. По умолчанию сервер Oracle хранит в кэш-памяти 20 значений.

```sql
--создание последовательности:
CREATE SEQUENCE first_sequence;


--удаление последовательности:
DROP SEQUENCE first_sequence;
```


**В Postgres:**

```sql
--получение следующего значения последовательности:
SELECT nextval('first_sequence');

SELECT currval('first_sequence')
```

**В Oracle:**
```sql
first_sequence.NEXTVAL

first_sequence.CURRVAL
```

> [!danger]
> В случае отката транзакции, содержащей вызов `nextval`, число в sequence не откатывается -> число теряется.

#### Изменение последовательности 

```sql
ALTER SEQUENCE dept_deptno
	INCREMENT BY 1
	MAXVALUE 9999999
	NOCACHE
	NOCYCLE;
```

Изменение последовательности влияет только на числа, генерируемые после изменения.
ЧТобы начать последовательность с другого числа, необходимо удалить ее из словаря и создать заново.


#### Удаление последовательности

 ```sql
 DROP SEQUENCE dept_deptno;
 ```



---
## Автоинкремент



> [!note] 
> Автоинкремент работает только с целыми типами (`SMALLINT`, `INT`, `BIGINT`) через:
> - `SERIAL`,
> - `BIGSERIAL` 
> - `GENERATED ... AS IDENTITY`.
> 
> Если нужно автоинкрементировать **нецелевой тип**, например `NUMERIC`, `DECIMAL`, `DOUBLE PRECISION` — придётся делать это вручную.


---
### SERIAL

Синтаксический сахар (это макрос):

- Создаёт колонку `id integer NOT NULL`.
- Создаёт последовательность (sequence) с именем вроде `users_id_seq`.
- Назначает для `id` значение по умолчанию `nextval('users_id_seq'::regclass)`.

Пример использования:
```sql
CREATE TABLE users (
id SERIAL PRIMARY KEY,
name text
);
```
	
### GENERATED ... AS IDENTITY 

Более **современный SQL-стандартный** способ.  Под капотом  тоже использует sequence, но поведение более «чистое» и управляемое.

Пример использования:
```sql
CREATE TABLE users (
id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
name text
);
```

----
#### [[Sequences & SERIALs - SQL - Flashcards|Link to flashcards]]



---
### References:

