
09-11-2026 12:35

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Переменные PLSQL - Oracle DB

- Скалярные типы - те, что у столбцов в таблицах

- Составные - позволяют определять группы полей и манипулировать ими в блоках

- Ссылочные - содержат указатели 

- LOB (большие объекты) - указывают местоположение больших объектов


```sql
Declare
	v_hiredate DATE;
	v_deptno NUMBER(2) NOT NULL := 10;
	v_location VARCHAR2(13) := 'Atlanta';
	c_comm CONSTANT NUMBER := 1400;
```

- `CONSTANT` - ключевое слово

> [!note]
> Если не задать значение переменной - по умоляанию она будет `NULL`. 
> Переменные, где прописываем `NOT NULL` - нужно инициализировать обязательно


Альтернативно можно присвоить значение через `DEFAULT`:

```sql
DECLARE
	v_mgr NUMBER(4) DEFAULT 7839;
```


---
### [[Типы данных - Oracle DB|Скалярные типы данных]]

---
### Атрибут `%TYPE`

Используем для объявления переменной на базе:
- столбца таблицы
- уже объявленной переменной

```sql
DECLARE 
	v_ename emp.ename%TYPE;
	v_balance NUMBER(7,2);
	v_min_balance v_balance%TYPE;
```


---
### Составные типы данных



#### Записи `RECORD` 

Это группа взаимосвязанных элементов данных (полей), каждое из которых имеет свой тип данных и имя. ЗАпись - НЕ ЭКВИВАЛЕНТ строки из таблицы. Она, например, может содержать не все поля, что содержит одна запись таблицы.

```sql
TYPE type_name IS RECORD
	(field_declaration [field_declaration])
identifierr type_name
```

Где `field_declaration` обозначает следующее:
```sql
field_name ( field_type | variable%TYPE | table_column%TYPE | table%ROWTYPE) [[NOT NULL] [ DEFAULT expr]]
```


**Example:**

```sql
TYPE emp_record_type IS RECORD (
		empno NUMBER(4) NOT NULL := 100,
		ename emp.ename%TYPE,
		job VARCHAAR2(10),
		sal NUMBER(7,2)
	);
	emp_record emp_record_type;	
```


**Обращение к record и ее изменение:**

```sql
record_name.field_name

emp_record.job := 'CLERK';
```


#### Таблицы `TABLE`

Это НЕ ТАБЛИЦА базы данных. Это отдельный тип переменных PL/SQL.

![[Pasted image 20261110104640.png]]

Таблицы включают два компонента:

- Главный ключ типа `BINARY_INTEGER`

- Столбец со скалярным типом данных или типом данных `RECORD`

```sql
TYPE type_name IS TABLE OF
	{ column_type | variable$TYPE | table.column%TYPE} [NOT NULL]
	[INDEX BY BINARY_INTEGER];
identifier type_name;
```

```sql
TYPE ename_table_type IS TABLE OF emp.name%TYPE
	INDEX BY BINARY_INTEGER;
ename_rable ename_table_type;
```

![[Pasted image 20261110104719.png]]


```sql
DECLARE
	TYPE dept_table_type IS TABLE OF dept%ROWTYPE
		INDEX BY BINARY_INTEGER
	dept_table dept_table_type
```




#### Методы таблиц PL/SQL

![[Pasted image 20261110105838.png]]

Синтаксис:

```sql
table_name.METHOD_NAME [ {parameters} ]
```



```sql
DECLARE 
    TYPE ename_table_type IS TABLE OF 
        top_dogs_ex.name%TYPE
        INDEX BY BINARY_INTEGER;
    TYPE sal_table_type IS TABLE OF
        emp_ex.salary%TYPE -- Fixed table name reference
        INDEX BY BINARY_INTEGER;
        
    v_ename_table ename_table_type;
    v_sal_table sal_table_type;
    v_index BINARY_INTEGER := 1;
BEGIN
    -- Use BULK COLLECT to fetch multiple rows into the collections
    SELECT first_name || ' ' || last_name, salary
        BULK COLLECT INTO v_ename_table, v_sal_table
        FROM emp_ex; -- Fixed table name reference
        
    -- Loop through the collections using their populated index range
    WHILE v_ename_table.EXISTS(v_index) LOOP
        
        INSERT INTO top_dogs_ex (name, salary) 
            VALUES (v_ename_table(v_index), v_sal_table(v_index));
    
        v_index := v_index + 1;
    
    END LOOP;
    
    COMMIT; -- Optional, depending on your session requirements
END;
/
```


---
### Атрибут `%ROWTYPE`

Используется для объявления переменной на основе совокупности столбцов в таблице или представлении.

```sql
DECLARE 
	emp_record emp%ROWTYPE
```


---
### Указатель на курсор

Это динамическая переменная, которая ожет указывать на разные курсоры:

```sql
TYPE CursType REF CURSOR;
```

Использование:

```sql
DECLARE
	myCursor CursType;
BEGIN
	OPEN myCursor FRO SELECT * FROM employees;
END
```


---
### Связанные переменные `VARIABLE`

- **Переменные в блоке `DECLARE`** — это внутренние переменные движка **PL/SQL**. Они существуют только во время выполнения конкретного анонимного блока, процедуры или функции.

```sql
DECLARE
    v_total NUMBER; -- Создана внутри блока
BEGIN
    v_total := 100 * 1.2;
    DBMS_OUTPUT.PUT_LINE(v_total);
END;
/
-- Здесь v_total уже не существует!
-- Следующий блок или запрос SELECT к ней обратиться не сможет.
```
    
- **`VARIABLE` (или `VAR`)** — это не команда PL/SQL вовсе. Это команда **клиентского окружения** (SQL*Plus, SQL Developer, PL/SQL Developer и т.д.) для создания так называемых **bind-переменных (переменных связывания)** хост-среды.

```sql
-- 1. Объявляется клиентом (вне блока PL/SQL, без точки с запятой в SQL*Plus)
VARIABLE b_total NUMBER

-- 2. Заполняется внутри одного блока PL/SQL (обращение через двоеточие)
BEGIN
    :b_total := 100 * 1.2;
END;
/

-- 3. Доступна в обычном SQL-запросе после завершения блока
SELECT * FROM orders WHERE amount > :b_total;

-- 4. Можно сразу распечатать средствами клиента
PRINT b_total;
```


#### `VARIABLE` manual setting (like `ACCEPT`)

```sql
SELECT * 
FROM emp_ex
WHERE salary > :min_salary;
```

SQL Developer automatically scans your script, detects the colon, and instantly pops up a small dialog box asking you to enter a value for `min_salary`. Once you type it in and click OK, it passes that value securely into the query as a true bind variable.

---

### Передача переменных

- `IN`

- `OUT`

- `IN OUT`


----
#### [[Переменные PLSQL - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

