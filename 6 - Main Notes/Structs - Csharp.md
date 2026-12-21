
05-11-2026 17:06

Status:

Tags: [[Csharp Core]]

---
# Structs - Csharp

Structs are value types that are typically used to encapsulate **small groups of related variables**.

For example: `Point`, `Circle`.



Structs have similar syntax as classes but they are value types ( extend`System.ValueType`).

`struct` - keyword.

Structs may be ~={green}more efficient=~ because they are ~={green}value types=~.


> [!note]
> Most built-in types are structs with properties and methods.
>
>For example:
>```C#
>int number1 = int.MaxValue; //MaxValue - static property of a struct int
>
>string n1 = number1.ToString(); //calling a struct's method
>
>string eleven = 11.ToString(); // calling a struct's method on a literal, as literal is an instance of the int struct
>
>double d;
>double.TryParse(eleven, out d);  //d = 11.0
>```


```C#
struct Point {
	public int X { get; }
	public int Y { get; }
	
	public Point (int , int y) {
		X = x;
		Y = y;
	}
	
	public override string ToString() {
		retrun string.Format("({0}, {1})", X, Y);
	}
}
```


```C#
static void Main(string[] args){
	Point p1 = new Point(2,3);
	Console.WriteLine(string.Format("p1: {0}", p1)); // p1: (2,3)
	
	Point p2 = new Point();
	Console.WriteLine(string.Format("p2L {0}", p2));
}
```

> [!danger] Warning
> **Unlike classes**, structs **always** have an implicit parameterless constructor that initializes all fields to their default (`0`, `false`, `null`) values.
> 
> In `struct` we don't loose the default constructor the moment we create a new one explicitly




#### Immutable structs 

`struct` не следует мутировать (изменять)

Главная причина — **семантика передачи по значению (Value Semantics)** и неочевидные скрытые копирования (_defensive copying_). Изменяемые структуры (mutable structs) считаются антипаттерном в .NET из-за следующих подводных камней:

1. Когда структура передается в метод или присваивается переменной, создается ее полная побитовая копия. Изменяя поле или вызывая мутирующий метод на этой копии, вы не затрагиваете оригинал:

```C#
public struct Counter
{
    public int Value { get; set; }
    public void Increment() => Value++;
}

Counter c = new Counter();
c.Increment(); // c.Value == 1

void Modify(Counter counter)
{
    counter.Increment(); // Изменяется локальная копия!
}

Modify(c);
Console.WriteLine(c.Value); // По-прежнему 1, а не 2!
```


2. Скрытые защитные копии (_Defensive Copies_)

Если структура помечена как `readonly` переменная (например, `private readonly Counter _counter;`) или передается через модификатор `in Counter counter`, компилятор ради гарантии неизменяемости создает временную скрытую копию перед вызовом любого не-readonly метода структуры.

- Изменения применяются к временной копии и мгновенно теряются.
    
- Возникают скрытые накладные расходы на копирование данных в памяти.

### `class` vs `struct`

![[Pasted image 20261105175230.png]]

ctor - тут имеется ввиду constructor 

В классе, если в конструкторе property явно не инициализировано - оно инициализируется implicitly

----
#### [[Structs - Csharp - Flashcards|Link to flashcards]]



---
### References:

