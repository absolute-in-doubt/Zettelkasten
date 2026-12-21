
05-11-2026 18:02

Status:

Tags: [[Csharp Core]]

---
# Nullable types - Csharp


Nullable types are instances of the [[Structs - Csharp|struct]] `System.Nullable<T>`

**Ways to declare a nullable type:**

- `System.Nullable<T> myVariable`

- `T? myVariable`

> [!warning]
> `T` - обязан быть `System.ValueType`
> 
> По сути для `ReferenceTypes` это и не надо. Они и так могут хранить null.

```C#
System.Nullable<bool> finished;
bool? finished; // may be true, false, null

System.Nullable<Point> point;
Point? p1;
```


### Properties

`System.Nullable<T>` has 2 **read-only** properties:

- `HasValue` - if the value is present returns `true`, if not - returns `false`

- `Value` - returns the value of the variable if one was assigned. If thee variable was null - an exception is thrown.


#### Method

- `GetValueOrDefault()` - if a null returns this ValueType's default value

- `GetValueOrDefault(T defaultValue)` - here we can specify the default value


----
### Null-coalescing Operator - `??`

It's a binary operator that returns:
- the left-hand operand if the operand is not null; 
- otherwise it returns the right hand operand.

```C#
int x = a ?? b; 

// if a == null  then  x == a
// else x == b
```


`??` <=> `GetValueOrDefault(T defaultValue)`

---
### Examples

```C#
int? x = null;

int n1 = x.Value; //an exception is thrown

//Alternative
if(x.HasValue) 
	n1 = x;
else
	n1 = -1;

int? x = null;

int n1 = x.GetValueOrDefault(-1);
```


```C#
int? x = null;

//int y = x; cannot assign int? to int

int y = x ?? -1;
```


----
#### [[Nullable types - Csharp - Flashcards|Link to flashcards]]



---
### References:

