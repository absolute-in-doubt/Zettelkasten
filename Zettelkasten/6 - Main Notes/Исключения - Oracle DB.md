
10-11-2026 13:55

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Исключения - Oracle DB


Исключение в  PL/SQL - переменная, возбуждаемыя во время выполнения.

Может выкидываться:
- Сервером Orcale
- явно разработчиком

```sql
EXCEPTION
	WHEN exception1 [OR exception2 ...] THEN
		statement1
		...
	[WHEN exception3 [OR exception4 ...] THEN]
		statement1
		...
	[WHEN OTHERS THEN
		statement1;
		...
	]
```


![[Pasted image 20261110141704.png]]

---
### Default exceptions 

![[Pasted image 20261110135953.png]]



---
### Непредопределенные исключения

Многие исключения, выбрасываемые Oracle DB не имеют литерала, атолько код ошибки. Чтобы такие исключения обработать нужно их сначала определить:

```sql
DECLARE
	-- объявляем исключение
	e_products_ivalid EXCEPTION; 
	
	-- связываем экземпляр исключения с кодом ошибки
	PRAGMA EXCEPTION_INIT ( e_products_invalid, -2292);
	v_message VARCHAR2(50);
BEGIN
	...
EXCEPTION
	WHEN e_products_invalid THEN
		:g_message := 'Product code specified is not valid';
	...
END;
```



---
### Пользовательское исключение

```sql
DECLARE
	e_amount_remaining EXCEPTION;
	...
BEGIN
	...
	RAISE e_amount_remaining;
	...
EXCEPTION 
	WHEN e_amount_remaining THEN
		:g_message := 'There is still an amount in stock'
	...
	WHEN OTHERS THEN
		ROLLBACK;
		v_error_code := SQLCODE;
		v_error_message := SQLERRM;
		INSERT INTO error 
			VALUES (v_error_code, v_error_messages);
	
END;
```


---
### Проброс исключений наверх

Процедура, которая позволяет посылать пользовательские сообщения об исключениях из хранимых процедур:

```sql
RAISE_APPLICATION_ERROR (error_number, message[ , {TRUE | FALSE}}]);
```


```sql
...
DELETE FROM emp
WHERE mgr = v_mgr;

IF SQL%NOTFOUND THEN
	RAISE_APPLICATION_ERROR(-20202, 'This is not a valid manager');
END IF;
```

----
#### [[Исключения - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

