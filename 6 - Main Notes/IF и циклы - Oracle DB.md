
09-11-2026 15:01

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# IF и циклы - Oracle DB



```sql
IF condition THEN
	statements
[ELSIF condition THEN
	statements,]
[ELSE 
	statements;]
END IF;
```


---
## Циклы



### Простой цикл

```sql
LOOP
	statement1;
	...
	EXIT [WHEN condition];
END LOOP;
```


### `FOR`

```SQL
FOR counter IN [REVERSE] lower_bound..upper_bound LOOP
	statement1;
	...
END LOOP;
```

Пример:
```sql
FOR i IN 3..3 LOOP statement1; END LOOP;
```

такой циклы выполнится всего один раз.


### `WHILE`

```sql
WHILE condition LOOP
	statement1;
	...
END LOOP;
```


---
#### Вложенные циклы, метки, выход по метке

(Oracle syntax)
```sql
BEGIN
	<<Outer_loop>>
	LOOP
		v_counter := v_counter+1;
	EXIT WHEN  v_counter > 10;
		<<Inner_loop>>
		LOOP
			...
			-- Leave both looops
			EXIT Outer_loop WHEN total_done = 'YES';
			
			--Leave inner loop only
			EXIT WHEN inner_done = 'YES';
			
		END LOOP Inner_loop;
	END LOOP Outer_loop;
END;
```

----
#### [[IF и циклы - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

