
06-11-2026 13:49

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# Управление пользователями и ролями - Oracle DB

- `system_piveleges` - нужны для доступа в БД

- `object_priveleges` - нужны для манипулирования содержимым объектов (таблиц например) баз данных


Пример нектороых `system_priveleges`, которые обычно есть у администратора БД:

![[Pasted image 20261106135532.png]]

Разработчик приложения может иметь следующие `system_privileges`:

- `CREATE SESSION` - подключение к этой БД

- `CREATE TABLE`

- `CREATE SEQUENCE`

- `CREATE VIEW`

- `CREATE PROCEDURE`


---
### Создание пользователей

```sql
CREATE USER user
	IDENTIFIED BY password;
```

#### Изменение пароля

```sql
ALTER USER scott
	IDENTIFIED BY lion;
```



#### Предоставление системных привилегий

```sql
GRANT privilege [, privilege, ...]
	TO user [, user, ...]
```

```sql
GRANT create table, create sequence, create view
	TO scott;
```


#### Предоставление объектных привилегий

```sql 
GRANT object_priv [(columns)]
	ON object
	TO {user|role|PUBLIC}
	[WITH GRANT OPTION];
```

- `WITH GRANT OPTION` - позволяет обладателю привилегии предоставлять ее другим пользователям.

```sql
GRANT select
	ON emp
	TO sue, rich
	
	
GRANT update (dname, loc)
	ON dept
	TO scott, manager
```


#### Отзыв привилегий

```sql
REVOKE {privilege [, privilege, ...] | ALL}
	ON object
	FROM {user [, user ....] | role| PUBLIC}
	CASCADE CONSTRAINTS
```

---
# Роли

Роль - именованная совокупность привелегий.

![[Pasted image 20261106140116.png]]


#### Создание роли

```sql
CREATE ROLE role;
```


```sql
CREATE ROLE manager;


GRANT create table, create view
	TO manager;
	
GRANT manager TO BLAKE, CLARK; --BLAKE, CLARK - users
```





----
#### [[Управление пользователями и ролями - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

