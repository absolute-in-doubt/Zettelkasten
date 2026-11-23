 
12-11-2026 08:26

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Аналитические функции - (Window Functions в Oracle)

Аналитические функции выполняют расчеты по набору строк (окну), связанному с текущей строкой, сохраняя детализацию исходных данных (в отличие от `GROUP BY`).

## 1. Общий синтаксис

```sql
function_name([arguments]) OVER (
    [PARTITION BY partition_column, ...]
    [ORDER BY sort_column [ASC | DESC], ...]
    [windowing_clause]
)
````

- **`PARTITION BY`** — разбивает данные на логические группы (окна), аналогично `GROUP BY`, но без схлопывания строк.
    
      
    
- **`ORDER BY`** — задает порядок сортировки строк _внутри_ каждого окна (критично для функций вроде `FIRST_VALUE`, `ROW_NUMBER`, `LAG`).
    
      
    

## 2. Основные оконные функции

### FIRST_VALUE() / LAST_VALUE()

Возвращают первое или последнее значение из упорядоченного окна.

  > [!note]
  > Сама по себе функция `FIRST_VALUE()` возвращает **только одно конкретное значение** (одну ячейку/колонку), а не всю строку целиком.

- **Пример:** Получить самое первое (раннее) значение `value` для каждого `dimension_id` по дате.
    
    
```sql
SELECT DISTINCT 
	dimension_id,
	FIRST_VALUE(value) OVER (
		PARTITION BY dimension_id 
		ORDER BY dateattr ASC
	) AS first_val
FROM attribute;
```
    

### ROW_NUMBER()

Присваивает каждой строке уникальный последовательный номер внутри раздела, начиная с 1. Часто используется для дедупликации.

  

- **Пример:** Пронумеровать строки по дате для каждого измерения.
    
    
```sql
SELECT 
	dimension_id, 
	dateattr, 
	value,
	ROW_NUMBER() OVER (
		PARTITION BY dimension_id 
		ORDER BY dateattr DESC
	) AS rn
FROM attribute;
```
    

### LAG() / LEAD()

Позволяют «заглянуть» на несколько строк назад (`LAG`) или вперед (`LEAD`) в пределах окна без необходимости делать self-join таблицы.

  

- **Пример:** Посмотреть значение из предыдущей по дате строки.
    
```sql
SELECT 
	dateattr, 
	value,
	LAG(value, 1) OVER (ORDER BY dateattr) AS prev_value
FROM attribute;
```
    

### Сумма и агрегаты в окне (`SUM() OVER`)

Позволяют считать накопительные итоги (running total).

  

- **Пример:** Накопительный итог суммы по датам.
    
```sql
SELECT 
	dateattr, 
	value,
	SUM(value) OVER (
		ORDER BY dateattr 
		ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
	) AS running_total
FROM attribute;
```
----
#### [[Аналитические запросы - SQL - Flashcards|Link to flashcards]]



---
### References:

