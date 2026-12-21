
05-11-2026 15:47

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Creating Table from another table - Oracle DB


```sql
CREATE TABLE dept30
AS
	SELECT employee_id, name, sal*12 "ANNUAL", hire_date
	FROM emp
		WHERE deptno = 30;
```


----
#### [[Creating Table from another table - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

- [[Creating and deleting tables - SQL]]