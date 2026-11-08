
05-11-2026 13:13

Status:

Tags: [[ORACLE DB]] [[Базы данных]]

---
# SQL Plus short command summary - Oracle DB


### 1. Buffer & Editing Commands

SQL*Plus maintains a single-statement memory buffer holding the most recently executed SQL statement (PL/SQL blocks are not kept in the buffer).

  

- **`LIST`** (or **`L`**): Displays the current buffer contents.
    
    
- **`LIST n`**: Displays строку из буфера number $n$.
    
      
    
- **`RUN`** (or **`/`**): Executes the statement currently stored in the buffer without retyping it.
    
      
    
- **`EDIT`** (or **`ED`**): Opens the buffer contents in the OS default text editor (e.g., Notepad on Windows, `vi`/`nano` on Linux). Saving and closing updates the buffer.
    
      
    
- **`SAVE <filename> [REPLACE | APPEND]`**: Writes the buffer contents to a `.sql` file.
	
```sql
SAVE my_query.sql REPLACE
```
    
- **`GET <filename>`**: Loads a `.sql` file from disk into the SQL*Plus buffer without executing it.


---

### 2. Running Scripts & SQL Files

- **`START <filename>`** or **`@<filename>`**: Loads and immediately executes the specified `.sql` script.
    
```sql
@/path/to/script.sql
@script.sql
```
    
- **`@@<filename>`**: Runs a nested script located in the **same directory** as the calling script (essential for modular batch scripts).



---
### 3. Session & Environment Configuration (`SET`)

Use `SET` to control formatting, feedback, and execution behavior:

  

- **`SET SERVEROUTPUT ON`**: Enables display of `DBMS_OUTPUT.PUT_LINE` messages.
    
      
    
- **`SET LINESIZE <n>`**: Sets horizontal line width in characters (e.g., `SET LINESIZE 200` prevents wrap-around).
    
      
    
- **`SET PAGESIZE <n>`**: Sets rows per page before repeating column headers (`0` turns off headers/pagination entirely, ideal for data exports).
    
      
    
- **`SET FEEDBACK OFF | ON`**: Toggles the row count confirmation (e.g., _"10 rows selected"_).
    
      
    
- **`SET ECHO ON | OFF`**: Displays (`ON`) or hides (`OFF`) the commands inside a script as they execute.
    
      
    
- **`SET VERIFY OFF | ON`**: ~={orange}Toggles confirmation text when substitution variables (`&var`) are replaced.=~
    
      
    
- **`SET TIMING ON | OFF`**: Displays elapsed query execution time.




---
### 4. Output Spooling & Export

- **`SPOOL <filename>`**: Directs all screen output to a text/log file.
    
    
- **`SPOOL OFF`**: Closes the file and stops recording.
    
    
```sql
SET PAGESIZE 0 FEEDBACK OFF LINESIZE 500
SPOOL report.csv
SELECT emp_id || ',' || salary FROM emp;
SPOOL OFF
```



---
### 5. Variables & Interactivity

- **`DEFINE <var> = <value>`**: Declares a session user variable.

```sql
DEFINE myVar = 'some text'

DEFINE myVar; --выведет значение и тип переменной в output

DEFINE; -- выведет значения всех переменных в буфере
```

    
- **`UNDEFINE <var>`**: Deletes a session variable.
    
    
- **`&variable`**: Prompts the user for a value each time it appears.
	

> [!note] 
> при подстановке переменных, которые должны иметь ***строчный*** тип или тип ***даты*** при проверке в WHERE из надо заключать в одинарные кавычки `''`:
> ```sql
> SELECT name, deptno, salary*12
> 	FROM emp
> 	WHERE job = '&job_title'
> ```


> [!example] 
> Подставные значения можно также использовать с функциями:
> ```sql
> UPPER(`&job_title`)
> ```

> [!example]
> Подставные значения могут быть не только при проверке в `WHERE`, но и например использоваться для задания названия столбца в output SELECT и замещать целов выражение в `WHERE`:
> ```sql
> SELECT employee_id, &column_name
> 	FROM emp
> 	WHERE  & condition;
> ```

- **`&&variable`**: Prompts once and persists the value across the entire session.
      
    
- **`PROMPT <message>`**: Prints custom text directly to the console.
      
    
- **`ACCEPT <var> [NUMBER | CHAR] PROMPT '<text>'`**: Prompts the user with custom text and stores input into a defined variable.

```sql
ACCEPT dept PROMPT 'Provide the department name'

SELECT *
FROM emp
WHERE dname = UPPER('&dept')
```


---
### 6. Session & Object Inspection

- **`DESCRIBE <object_name>`** (or **`DESC`**): Displays the column definitions, data types, and nullability of a table, view, or package signature.
    
    
- **`SHOW USER`**: Prints the currently connected database username.
    
    
- **`SHOW ERRORS`** (or **`SHO ERR`**): Displays compilation error messages for the most recent PL/SQL procedure, function, or package.
      
    
- **`CONNECT <user>/<password>@<tns_alias>`** (or **`CONN`**): Switches connections or connects as a different user.
      
    
- **`EXIT`** (or **`QUIT`**): Disconnects and terminates the SQL*Plus session (automatically commits pending work unless configured otherwise).

----
#### [[SQL Plus short command summary - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

