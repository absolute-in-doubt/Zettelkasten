
05-11-2026 17:28

Status:

Tags: [[Csharp Core]]

---
# Properties - Csharp



In Java, you often rely on Lombok (`@Value`, `@Data`, `@RequiredArgsConstructor`) to avoid boilerplate. In C#, this is first-class:

```csharp
// Java-style boilerplate is 100% eliminated:
// C# 12+ Primary Constructor on a Service class:
public class OrderService(IOrderRepository repository, ILogger<OrderService> logger)
{
    public async Task<Order?> GetOrderAsync(long id)
    {
        logger.LogInformation("Fetching order {Id}", id);
        return await repository.FindByIdAsync(id);
    }
}

// Data Transfer Object (DTO) with init-only properties:
public record CreateOrderRequest(
    string CustomerId,
    decimal Amount,
    List<string> ItemIds
);

// Immutability with non-destructive mutation:
var order1 = new CreateOrderRequest("CUST_1", 99.99m, ["item1"]);
var order2 = order1 with { Amount = 149.99m }; // order1 remains unchanged
```


#### Under the hood of **Auto implemented properties**

```C#
public class SomeClass {
	
	//private double radius; - backing field (created implicitly)
	public double Radius {
		get // {
			//code of the getter implementation
			//return radius
		//}
		;
		
		set // {
			//code of the setter implementation
			//radius = value    //value - special keyword that represents a value passed as a setter's argument
		//}
		;
		
	}
}
```

Everything that is commented out - is done implicitly. So that's how we write it:

```C#
public calss SomeClass {

	public double Radius {get; set; }
	
	public double Square { get; private set; }
	
	public int x {get; } //no set 
	
}
```




----
#### [[Properties - Csharp - Flashcards|Link to flashcards]]



---
### References:

