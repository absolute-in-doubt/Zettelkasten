
04-11-2026 15:46

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# DECODE - Oracle DB


Работает аналогично `IF-THEN-ELSE`.

```sql
DECODE( expression,
	search1, result1,
	[search2, result2, ...]
	[, default]
)
```


Она берет `expression`, по очереди сравнивает с каждым `search`, если `expression == search` - возвращает соответствующий `result`:

![[Pasted image 20261104154835.png|584]]


----
### `CASE WHEN`

Для любых условий неравенства (`>`, `<`, `<=`, `>=`, `BETWEEN` и т.д.) в SQL всегда используется конструкция **`CASE`**. Она намного понятнее для чтения и не требует искусственных обходных путей:

SQL

```sql
SELECT 
    CASE 
        WHEN my_field > 0 THEN 'Больше нуля'
        WHEN my_field = 0 THEN 'Равно нулю'
        ELSE 'Меньше нуля'
    END AS result
FROM dual;
```


----
#### [[DECODE - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

