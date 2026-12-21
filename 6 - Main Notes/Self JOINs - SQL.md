
04-11-2026 16:43

Status:

Tags: [[SQL]]

---
# Self JOINs - SQL


Например есть таблица работников, где есть поле `mgr` - которое по сути является id работник из этой же таблицы. (Иерархия в  рамках одной таблицы).

```sql
SELECT worker.name || ' works for ' || manager.name
	FROM emp worker, emp manager
	WHERE worker.mgr = manager.employee_id;
```

По сути два раза берем одну и ту же таблицу с разными именами.

----
#### [[Self JOINs - SQL - Flashcards|Link to flashcards]]



---
### References:

