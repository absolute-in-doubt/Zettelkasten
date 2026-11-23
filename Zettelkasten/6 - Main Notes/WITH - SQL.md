
12-08-2026 11:50

Status:

Tags: [[SQL]]

---
# `WITH` (CTE — Common Table Expression)


#### Summary

**Идея:** именованный промежуточный результат внутри **одного SQL-запроса**. Делает сложные запросы читаемее; используется с `SELECT/INSERT/UPDATE/DELETE`.

```sql
WITH active_users AS (
    SELECT *
    FROM users
    WHERE active = true
)
SELECT *
FROM active_users
WHERE age > 18;
```

**Что знать:**

- Несколько CTE: `WITH a AS (...), b AS (...)`.
    
- CTE может использовать предыдущие CTE.
    
- `WITH ... RETURNING` — удобно для атомарных операций и **Inbox/Outbox polling**.
    
- `WITH RECURSIVE` — обход деревьев/графов.
    
- CTE **не обязательно материализуется**: PostgreSQL может inline-ить его.
    
- `MATERIALIZED` — принудительная материализация.
    
- `NOT MATERIALIZED` — разрешить inline.
    
- CTE ≠ `TEMP TABLE`: CTE существует только в рамках одного statement.
    

**Senior nuance:** не стоит автоматически считать CTE оптимизационным преимуществом — иногда он улучшает читаемость, но материализация или особенности оптимизации могут ухудшить performance.


```sql
WITH 
    -- 1. First CTE: Filter currency dimensions
    active_currencies AS (
        SELECT id, dimcode, name
        FROM DIMENSION
        WHERE dimtype_code = 'CURRENCY'
          AND status = 'ACTIVE'
    ),
    
    -- 2. Second CTE: References the first CTE and uses a window function
    ranked_rates AS (
        SELECT 
            c.dimcode AS currency_code,
            c.name AS currency_name,
            a.value,
            a.dateattr,
            ROW_NUMBER() OVER (
                PARTITION BY c.dimcode 
                ORDER BY a.dateattr DESC
            ) AS rn
        FROM active_currencies c
        JOIN attribute a ON c.id = a.dimension_id
        WHERE a.attrtype_code = 'RATEBUY'
    )

-- 3. Final Main SELECT: Pulls the final results from the second CTE
SELECT 
    currency_code AS "Currency shortname",
    currency_name AS "Currency name",
    value AS "Latest Buy Rate",
    dateattr AS "Rate Date"
FROM ranked_rates
WHERE rn = 1
ORDER BY currency_code;
```





----
#### [[WITH - SQL - Flashcards|Link to flashcards]]



---
### References:

