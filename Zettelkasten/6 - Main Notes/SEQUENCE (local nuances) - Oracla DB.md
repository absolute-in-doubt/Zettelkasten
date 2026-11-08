
06-11-2026 12:44

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# SEQUENCE (local nuances) - Oracla DB


![[Pasted image 20261106124445.png]]

Выглядит это следующим образом:

```sql
sequence_name.NEXTVAL

sequence_name.CURRVAL
```


Пример запроса данных из последовательности:

```sql
SELECT dept_seq.CURRVAL
	FROM DUAL;
```

`DUAL` - специальная абстрактная таблица.



----
#### [[SEQUENCE (local nuances) - Oracla DB - Flashcards|Link to flashcards]]



---
### References:

- [[Sequences & Автоинкремент - SQL]]