
04-11-2026 15:15

Status:

Tags: [[ORACLE DB]] [[Java+]]

---
# Преобразование типов (явное & неявное) - Oracle DB


### Неявное преобразование

![[Pasted image 20261104151633.png]]



### Явное преобразование (строчными функциями)

![[Pasted image 20261104151726.png]]



#### `TO_CHAR`


- `TO_CHAR(date, 'fmt')` - позволяет изменить строчное представление дат со стандартного  `DD-MON-YY` в формат, заданный пользователем.

```sql
TO_CHAR(hire_date, 'MM/YY')
```


- `TO_CHAR(123456.7, 'FM999,999.00')` 
	- `FM` - removes leading spaces and trailing zeros
	- `9` - digit position (suppresses leading zeros)
	-  `0` - digit position (forces leading/trailing zeros)

May also use `$` - currency sign in the end formatting:

```sql
TO_CHAR(123456.7, '$ 999,999.00')
```


> [!note] 
> В составе элемента `'fmt'` может быть часть `fm` - она обозначает, что из строки даты должны быть убраны все конечные пробелы и ведущие нули;
> ```sql
> TO_CHAR(hire_date, 'fmDD Month YYYY')
>
># 17 November 1981
> ```


![[Pasted image 20261104152810.png]]


![[Pasted image 20261104152814.png]]


`+` `TO_CHAR(number, 'fmt')` может использоваться для приведение чисел к строкам


---

### `TO_NUMBER` & `TO_DATE`


![[Pasted image 20261104152818.png|538]]


```sql
SELECT TO_NUMBER(val DEFAULT 0 ON CONVERSION ERROR) AS num_val
  FROM my_table;
```



##### `TO_DATE`

Помогает, если нужно для сравнения использовать дату, а она у нас не в том формате в виде строки.

```sql
SELECT ename, hiredate
	FROM emp
	WHERE hiredate = TO_DATE('February 22, 1981', 'Month dd, YYYY')
```






----
#### [[Преобразование типов (явное & неявное) - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

