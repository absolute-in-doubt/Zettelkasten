
05-11-2026 20:37

Status:

Tags: [[Csharp Core]]

---
# Type casting - Csharp



Чтобы привести reference of derived class хранимую в reference to a parent class используем `as`:
```C#
// Returns null if conversion fails
JetPlane jet1 = airplane1 as JetPlane;
```

или cast:
```C#
// Throws exception when conversion fails
JetPlane jet1 = (JetPlane) airplane1;
```


----
#### [[Type casting - Csharp - Flashcards|Link to flashcards]]



---
### References:

