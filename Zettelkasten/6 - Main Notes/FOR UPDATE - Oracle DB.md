
10-11-2026 13:14

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# FOR UPDATE - Oracle DB

```sql
SELECT ...
FROM ...
FOR UPDATE [OF column_reference] [NOWAIT]
```

- `NOWAIT` - генерирует ошибку Oracle, если строки уже были заблокированы другим сеансом.

Указание столбца не влияет на производительность, а нуно просто для повышения читаемости кода.






---
#### [[FOR UPDATE - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

