
Tags: [[Csharp core]]

---


Implicitly inherits `System.Enum`.

```C#
enum Direction {
	None, //0
	North, //1
	South, //2
	East, //3
	West //4
	}
	
Direction dir = Direction.East;

Console.WriteLine("{0}, {1}, {2}", dir, dir.ToString(), (int) dir);
// East East 3
```

Each value is stored as an integer value and the first one is represented with 0.

Therefor - it is a default value. So in our case enum fields of type `Direction` will have `None` value in case they haven't been initialized.




#### Choosing an underline int value of the Enum value

```C#
enum Move {None, Up = 5, Down, Left, Right }

foreach (String name in Enum.GetValues(typeof(Move))) {
	Console.Write("{0} ", name);
}
//Result:
//0 5 6 7 8
```



---

#### `System.Enum` static methods for working with enums



- `GetNames` - returns all names

```c#
public static string[] GetNames(
	Type enumType // !!! Type - we pass the typeof(OurEnum)
)
```

```C#
enum Move {None, Up, Down, Left, Right }

foreach (String name in Enum.GetNames(typeof(Move))) {
	Console.Write("{0} ", name);
}
//Result:
// None Up Doen Left Right 
```


- `GetValues` - returns all underlying values

```c#
public static int[] GetValues(
	Type enumType // !!! Type - we pass the typeof(OurEnum)
)
```


```C#
enum Move {None, Up, Down, Left, Right }

foreach (String name in Enum.GetValues(typeof(Move))) {
	Console.Write("{0} ", name);
}
//Result:
//0 1 2 3 4
```

