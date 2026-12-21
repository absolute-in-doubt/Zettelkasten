
04-11-2026 16:37

Status:

Tags: [[SQL]]

---
# Non-equal JOINs - Oracle DB

![[Pasted image 20261104163754.png|596]]


```sql
SELECT e.anem, e.sal, s.grade
FROM emp e, salgrade s
WHERE e.sal
	BETWEEN s.losal AND s.hisal
```

P.S. ес че можно и по нормальному через `JOIN ... ON ...` писать.


----
#### [[Non-equal JOINs - Oracle DB - Flashcards|Link to flashcards]]



---
### References:

