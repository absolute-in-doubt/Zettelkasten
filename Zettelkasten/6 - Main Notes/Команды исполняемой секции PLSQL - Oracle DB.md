
09-11-2026 13:18

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Команды исполняемой секции PLSQL - Oracle DB


> [!note]
> В исполняемой секции доступны все однострочные функции SQL, кроме `DECODE` и групповых функций (но групповые можно в `SELECT` блоках внутри PL/SQL блоков)


> [!tip]
> По сути в блоках можно использовать как `SELECT`, так и DML, DDL (`CREAATE TABLE, ALTER TABLE, DROP TABLE`).
> 
> Но нельзя DCL - управление доступами: `GRANT`, `REVOKE`


---
### Работа с `SELECT`

В исполняемой секции нельзя просто вывести результат SELECT на экран. Для этого придется скопировать результат в [[Переменные PLSQL - Oracle DB#Связанные переменные `VARIABLE`|связанные переменные]] и уже оттуда сделать `PRINT`:

```sql
VARIABLE g_sal emp.sal%TYPE;

DECLARE 
 v_sal emp.sal%TYPE;
BEGIN
	SELECT sal
	INTO v_sal
	FROM emp
	WHERE empno = 7369;
	
	:g_sal = v_sal;
END;

PRINT g_sal;
```

> [!note]
> `SELECT` запросы в блоке PL/SQL должны возвращать ИСКЛЮЧИТЕЛЬНО ОДНУ строку и помещать результат в переменные при помощи `INTO`.
>
>Если запрос вообще не вернет строк - тоже ошибка.
>
>PL\SQL обрабатывает ошибки работы с `SELECT` и их можно обрабатывать в блоке `EXCEPTION`. В данном случае это будут `NO_DATA_FOUND` и `TOO_MANY_ROWS` ислючения.


---
### DML


`UPDATE`

```sql
DECLARE
	v_sal_increase emp.sal%TYPE = 2000;
BEGIN
	UPDATE emp
		SET  sal = sal + sal + v_sal_increase
		WHERE job = 'ANALYST';
END;
```




----
#### [[Команды исполняемой секции PLSQL - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

