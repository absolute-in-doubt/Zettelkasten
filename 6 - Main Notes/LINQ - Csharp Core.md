
06-11-2026 16:00

Status:

Tags: [[Csharp Core]] 

---
# LINQ - Csharp Core

Language Integrated Query

Allows to query and manipulate data idependent of data soures.


#### Threee ways to write a query:

- Query syntax
	

```csharp
var result = from s in Students where s.Honor select s;
```


- Method syntax
	
```csharp
var result = Students.Where(s => s.Honor);
```

- Mixed Syntax


All those types of writing a query translate into thee same method calls => the same performance.

> [!tip]
> Prefer query syntax over method syntax


---
### Standard Query Operators

Most Standard Query Operators are extension methods that operate on sequences like `IEnumerable<T>`


Some standard query operators:
![[Pasted image 20261106160738.png]]


##### `Select`

allows to specify the columns (fields) that should be included in the result.

```csharp
//Query syntax
from s in Students
select s.Name


//Method syntax
Student s.Select(x => x.Name)
```

Let's imagine we wan't to list the graduation year students only. => We need to return both name and year. 

1) we may create a struct: `new NameYear(x.Name, x.Year)`. **BUT**, it would have to be declared somewhere.

2) **Better approach:** use anonymous datatypes


```csharp
from s in Students
select s.Name
```


----
#### [[LINQ - Csharp Core - Flashcards|Link to flashcards]]



---
### References:

