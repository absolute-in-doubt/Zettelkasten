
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
#### [[DECODE - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

