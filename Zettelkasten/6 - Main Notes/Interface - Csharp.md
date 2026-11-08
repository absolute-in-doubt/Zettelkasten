
05-11-2026 18:55

Status:

Tags: [[Csharp Core]]

---
# Interface - Csharp


Naming convention: should start with `I`:

- `IPrinter`


- Interfaces can extend other interfaces


```C#
interface IEquatable<T> {
	bool Equals(T obj);
}
```

> [!warning]
> All interface methods are implicitly public -> *no access modifier* needed

`IEquatable` - C# default interface. 





В C# интерфейсы **~={red}могут объявлять properties=~**, определяя, какие аксессоры (`get`, `set` или `init`) обязан реализовать класс или структура.

```C#
public interface IUser
{
    // Свойство только для чтения
    string Id { get; }

    // Свойство для чтения и записи
    string Name { get; set; }

    // Свойство с инициализатором (C# 9+)
    DateTime CreatedAt { get; init; }
}
```

Класс, реализующий этот интерфейс, обязан предоставить реализацию объявленных свойств:

```C#
public class User : IUser
{
    public string Id { get; }
    public string Name { get; set; }
    public DateTime CreatedAt { get; init; }

    public User(string id)
    {
        Id = id;
    }
}
```

#### Важные нюансы

1. ~={red}**Интерфейс не может содержать backing fields (поля данных):**=~ Объявление `{ get; set; }` в интерфейсе — это не авто-свойство с выделенной памятью, а лишь сигнатура методов-аксессоров `get_PropertyName()` и `set_PropertyName()`.
    
2. ~={orange}**Default Interface Methods (начиная с C# 8.0):**=~ Интерфейс может содержать реализацию свойства по умолчанию, но только если она вычисляется на лету (так как полей состояния у интерфейса быть не может):
    
```C#
public interface IDiscountable
{
	decimal Price { get; }

	// Свойство с реализацией по умолчанию
	decimal DiscountedPrice => Price * 0.9m;
}
```
    
3. ~={orange}**Модификаторы доступа в свойствах (начиная с C# 8.0):**=~ В интерфейсах можно ограничивать доступ к отдельным аксессорам (например, `protected` или `internal`), если используется реализация по умолчанию:
    
```C#
public interface IConfig
{
	string Key { get; }
	internal string Secret { get; set; } // Доступно только внутри сборки
}
```



---
#### Interface implementation

C# positional notation:

Base class and interfaces are comma separated and the base class is mentioned first:

```C#
class NewClass : BaseClass, ISomeInterface1, ...
```


---
### Using interface reference type to reference implementation instances:

```C#
IList<int> numbers = new List<int>();
```



----
#### [[Interface - Csharp - Flashcards|Link to flashcards]]



---
### References:

