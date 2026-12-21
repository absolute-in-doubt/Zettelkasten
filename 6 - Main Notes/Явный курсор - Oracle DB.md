
10-11-2026 13:21

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Явный курсор - Oracle DB


Явные курсоры используются для индивидуальной обработки каждой строки, возвращаемой многомтрочной командой `SELECT`.

Программа PL/SQL открывает курсор, обрабатывает строки, возвращаемые запросом, а затем закрывает курсор. Курсор отмечает текущую позицию в наборе результатов.

**Функциии неявного курсора:**

- Поочередная обработка строк, возвращаемых запросом.

- Отслеживание текущей обрабатываемой строки

- Ручное управление курсорами в блоке PL/SQL программистом



![[Pasted image 20261110113318.png]]


> [!danger] *Note*
> В отличие от неявного курсора, если явный курсор не возвращает ни одной строки - исключение не возбуждается.


**Синтаксис**

```sql
CURSOR cursor_name IS
	select_statement;
```

> [!note]
> `INTO` при объявлении курсора не используется

> [!tip]
> Можно использовать  `ORDER BY`, если нужна обработка в определенном порядке.



**Пример:**

```sql
DECLARE
	CURSOR c1 IS
		SELECT empno, ename
		FROM emp;
		
	CURSOR c2 IS
	select *
		FROM dept
		WHERE deptno = 10;
BEGIN
	OPEN c1; -- открываем курсор
	LOOP
		FETCH defined_cursor INTO defined_variables
		EXIT WHEN ...;
		
		...
		-- Process retrieved data
		..
	END LOOP;
	
	CLOSE defined_name;
END;
```



Конкретно про `FETCH` stage:

```sql
FETCH c1 INTO v_empno, v_ename;
```

---
### Курсор с параметрами

```sql
DECLARE 
	CURSOR c1 (v_deptno NUMBER, v_job VARCHAR2) IS
		SELECT empno, ename
		FROM emp
		WHERE deptno = v_deptno
			AND job = v_job;
BEGIN
	OPEN c1(10, 'CLERK');
	
```


#### Использование курсора в цикле

```sql
DECLARE 
	CURSOR c1 (v_deptno NUMBER, v_job VARCHAR2) IS
		SELECT ...
BEGIN
	FOR emp_record IN c1(10, 'ANALYST') LOOP ...
```


---
### Атрибуты явного курсора


![[Pasted image 20261110114507.png]]


- `%ROWCOUNT` - позволяет выбрать точное количество строк

- `%NOTFOUND` - удобен для установки условия выхода из цикла

![[Pasted image 20261110114727.png|529]]



> [!warning]
> До первой выборки значение `%NOTFOUND` не опрделено (`NULL`). Следовательно если не будет ни одной успешной операции `FETCH`- ВЫХОД ИЗ ЦИКЛА НИКОГДА НЕ ПРОИЗОЙДЕТ.
> 
>Это объясняется тем, что команда `EXIT WHEN` только в случае, если выполняется условие `WHEN`.  Для подстраховки можно использовать следующую команду `EXIT`:
>```sql
>EXIT WHEN c1%NOTFOUND OR c1%NOTFOUND IS NULL;
>```


---
### [[Переменные PLSQL - Oracle DB#Записи `RECORD`|Курсоры и `RECORDS`]]


Удобно использовать `RECORD` для хранения результата запроса курсора:

```sql
CURSOR c1 IS
	SELECT empno, ename
		FROM emp;
	emp_record c1%ROWTYPE;
BEGIN
	OPEN c1;
	
	FETCH c1 INTO  emp_record;
END;
```



---
## Изменение данных через явный курсор

Для изменения строки, где сейчас находится курсор - удобно использовать `WHERE CURRENT OF cursor`.

Но предварительно, в курсоре стоит прописать `FOR UPDATE`, тобы не было lost update.


```sql
DECLARE
	CURSOR c1 IS
		SELECT ... 
		FROM ...
		FOR UPDATE NOWAIT;
BEGIN
	...
	FOR emp_record IN c1 LOOP
		UPDATE ...
			WHERE CURRENT OF c1;
		...
	END LOOP;
	COMMIT;
END;
```


----
#### [[Явный курсор - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

