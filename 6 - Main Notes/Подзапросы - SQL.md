
05-11-2026 10:48

Status:

Tags: [[SQL]]

---
# Подзапросы - SQL


### `JOIN` vs Subquery

- **Use a JOIN when:** 
	- You need to display columns from both tables in your final result, 
	- link records directly (including self-joins for hierarchies).
```sql
-- Finding who manages whom: use SELF JOIN
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM emp e
LEFT JOIN emp m ON e.manager_id = m.emp_id;
```


   
- **Use a Subquery when:** 
	- You are filtering rows based on existence (`EXISTS` / `NOT EXISTS`), 
	- checking against an aggregate value (e.g., `WHERE salary > (SELECT AVG...)`), 
	- pre-aggregating data before joining to avoid duplicate rows.

```sql
-- Guarantees one row per employee without needing DISTINCT or GROUP BY
SELECT emp_name 
FROM emp e
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.emp_id = e.emp_id
);


-- Compare salary against table-level average
SELECT emp_name, salary
FROM emp
WHERE salary > (SELECT AVG(salary) FROM emp);


--preaggregating into the inline view (WITH CTE analog)
SELECT d.dept_name, totals.total_spend
FROM dept d
JOIN (
    SELECT dept_id, SUM(salary) AS total_spend 
    FROM emp 
    GROUP BY dept_id
) totals ON d.dept_id = totals.dept_id;
```


---

> [!warning]
> Если подзапрос вернет неопределенной значение (NULL) любое сравнение с ним вернет неопределенное значение. 
> 
> То есть, если есть риск, что в составе результата подзапроса будет NULL - при сравнении с ним все строки будут отброшены:
> ```sql
> SELECT last_name
> FROM emp
> WHERE employee NOT IN (
> 	SELECT manager_id FROM emp; 
> 	--какие-то employee в поле manager_id имеют NULL
> )
> ```


---
## ~={red}В подзапросе можно использовать поле внешнего запроса для фильтрации=~

```sql
SELECT c.name, 
       (SELECT MAX(o.order_date) 
        FROM orders o 
        WHERE o.customer_id = c.id) AS last_order_date
FROM customers c;
```

`+` Если подзапрос возвращает **ровно одно значение** (скаляр) для каждой строки внешней таблицы, его можно использовать в обычных условиях фильтрации:

```sql
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary) 
    FROM employees 
    WHERE department_id = e.department_id
);
```


----
### Оператор `ANY`

Используется для различных операций с подзапросами.

- < `ANY` - означает "меньше, чем максимум" of the subquery table (**Greater than at least one item**)
- `> ANY` - означает "больше, чем минимум" of the subquery result table (**Less than at least one item**)
- `= ANY` - эквивалентно `IN`


#### Оператор `ALL`

- `> ALL (...)`- Greater than every single item  - эквивалентно `> MAX(...)`

- `< ALL (...)` - Less than every single item - - эквивалентно `< MIN(...)`

- `!= ALL (...)`- Differs from every single item - эквивалентно`NOT IN (...)`


----
#### [[Подзапросы - SQL - Flashcards|Link to flashcards]]



---
### References:

