
09-11-2026 14:17

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Курсоры PLSQL - Oracle DB



Курсор - частная рабочая область SQL.

Есть два типа курсоров:

- Явные

- Неявные

![[Pasted image 20261110112610.png]]

Сервер Oracle создает неявный курсор для синтаксического разбора и выполнения команд SQL пользователя.

---
### Атрибуты неявного курсора

![[Pasted image 20261109142016.png]]

```sql
VARIABLE rows_deleted VARCHAR2(20)

DECLARE 
	v_ordir NUMBER := 605;
BEGIN
	DELETE FROM item
	WHERE ordid = v_ordid;
	
	:rows_deleted := (SQL%ROWSCOUNT || ' rows deleted');
END;

PRINT rows_deleted;
```



----
#### [[Курсоры PLSQL - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

