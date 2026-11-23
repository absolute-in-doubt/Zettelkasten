
04-11-2026 15:36

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# NVL  - Oracle DB

используется для преобразования неопределенного значения (NULL) в действительное.

![[Pasted image 20261104153903.png]]



### Сравнение с `COALESCE`


- **`NVL` ~={orange}evaluates both arguments=~** regardless of whether the first argument is `NULL`. If the fallback expression is an expensive function call, subquery, or PL/SQL function, it runs every single time:

```sql
-- expensive_function() runs even if emp_bonus is NOT NULL
SELECT NVL(emp_bonus, expensive_function(emp_id)) FROM employees;
```


- **`COALESCE` short-circuits**. It evaluates expressions left to right and stops the moment it encounters the first non-null value:

```sql
-- expensive_function() ONLY executes if emp_bonus IS NULL
SELECT COALESCE(emp_bonus, expensive_function(emp_id)) FROM employees;
```

`COALESCE` принимает **один или более аргументов** (обычно два и более) и возвращает **первое не-`NULL` выражение** слева направо. Если все аргументы равны `NULL`, функция вернет `NULL`.



`+` **Argument Capacity**

- `NVL` only accepts two expressions:
    

```sql
NVL(col1, col2)
```


- `COALESCE` chains multiple fallbacks without nested syntax:
	
```sql
COALESCE(work_phone, mobile_phone, home_phone, 'No Phone')
```



----
#### [[NVL функция - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

