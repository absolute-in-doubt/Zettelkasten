
05-11-2026 19:02

Status:

Tags: [[Csharp Core]]

---
# Class - Csharp


Помимо базовых частей ккласса, таких как:
- поля  - `camelCase` - редко задаются явно (обычно используют Properties)
- методы
- конструкторы

В C# есть:
- Properties - `PascalCase`
- Events
- Indexers
- Operators
- ...

---
### Inheritance

Classes can extend only one class byt can implement multiple interfaces. - ~={green}same as in Java=~

C# positional notation:

Base class and interfaces are comma separated and the base class is mentioned first:

```C#
class NewClass : BaseClass, ISomeInterface1, ...
```

> [!note]
> По умолчанию в C# классы наследуют `System.Object`.
>
>То есть `class MyClass {...}` ~ `class MyClass : System.Object {...}`



Каждый наследник должен вызывать конструктор parent класса:
- можно вызывать явно через `: base(..)`
	
- неявно

```C#
public class DerivedClass : BaseClass {

	public DerivedClass(string message, int id) : base(id) 
	{
		//constructor code
	}
}
```



---
#### Polymorphism

1. Object of a derived class may be treated as objects of a base class (динамический полиморфизм):
```C#
Jet jet1 = new Jet(...);
//Jet is a derived class of Airplane

Airplane airplane1 = jet1;
```

> [!note] **Type casting**
> Чтобы привести reference of derived class хранимую в reference to a parent class используем `as`:
> ```C#
> // Returns null if conversion fails
> JetPlane jet1 = airplane1 as JetPlane;
> ```
>
>или cast:
>```C#
>// Throws exception when conversion fails
>JetPlane jet1 = (JetPlane) airplane1;
>```

И при вызове методов, доступных в `Airplane` будет вызвана реализация именно хранимого объекта, то есть `Jet`.

> [!danger] **Virtual methods & overriding**
> In C# only virtual class members (methods and properties)  can be overriden.
>
> All `abstract` members, `overridden` members and members of `interfaces` are ~={yellow}implicitly virtual=~
>
>```Csharp
>//class Animal
>public virtual string Move()
>{
>	return "move";
>}
>
> //class Fish
> public override string Move()
> {
> 	return "swim";
> }
>```
>`override` - ~={yellow}**is not optional**=~
>
>**Если мы хотим предотвратить не дать возможность далее переопределять метод, который мы overrided:**
>
>Используем key-word `sealed`:
>
>```cshaarp
>//class Fish
>public override string Move()
>{
>	return "swim";
>}
>```

---
#### Access modifiers

![[Pasted image 20261105202352.png]]

`+` можно совместить `protected internal` - буедт пятый тип - доступен только внутри сборки или наследников в других сборках


~={red}**!!!**=~ Class members and struct members are by default `private` ~={red}**!!!**=~



----
#### [[Class - Csharp - Flashcards|Link to flashcards]]



---
### References:

- [[Interface - Csharp]]