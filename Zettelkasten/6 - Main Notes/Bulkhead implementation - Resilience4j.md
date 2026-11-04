
31-10-2026 11:12

Status:

Tags: [[Resilience4j]] [[Java+]]

---
# Bulkhead implementation - Resilience4j




### Semaphore Bulkhead behavior

- Checks current concurrent calls before execution
- If limit not reached -> proceed
- If limit reached -> reject or fallback
- Fast and efficient, but runs on caller's thread
- Best for short, non-blocking operations


```java
@Service
public class BulkheadService {
	
	@Bulkhead(name = "backendSync", fallbackMethod = "fallbackSYnc")
	public String processSyncRequest() {
		try {
			// represents some slow or resource intensive operation
			// a DB query, external API call, computation that takes time
			TimeUnit.SECONDS.sleep(3); 
			// holds on to the caller's thread for 3 seconds 
			
		} catch (InterruptedException e) {
		throw new RUntimeException(e);
		}
		return "Processed by SYNC: " + Thread.currentThread().getName() + System.lineSeparator();
	}
	
	// Fallback must match the return type and take the exception as the last argument
	public String fallbackSync(Throwable t) {
		return "Sync fallback: too many cocurrent requests. " + System.lineSeparator();
	}
}
```

> [!note]
> Here we didn't specify the bulkhead type - bydefault it is Semaphore based.


#### Configuration

```yaml
resilience4j:
	bulkhead:
		instance:
			backendSync:
				max-concurrent-calls: 2
				max-wait-duration: 2s
			backendAsync:
				max-thread-pool-size: 3
				core-thread-pool-size: 2
				queue-capacity: 5
```

- `max-concurrent-calls` - amount of methods that can execute the protexted methods at the same time
- `max-wait-duration` - if 2 threads already execute the protexted method, the 3rd one will be held in a waiting state but only up to 2 seconds



> [!danger] **Java 21 changes**
> With the introduction of [[Project Loom (Virtual Threads) - Java|Virtual Threads]] - Thread Pool Bulkhead became almost unnecessary.
> The combination of VT + Semaphore Bulkhead is a recommended pattern.
> - With VT slow calls don't capture a part of limited amount of threads and hold it. Each VT is lightweight and can be unmounted for long IO waiting and the CPU can be used by another VT which is ready to be mounted and executed.
> - Virtual threads remove the thread-scarcity bottleneck on your end, but downstream dependencies (databases, third-party APIs) still have strict capacity limits. A **Semaphore Bulkhead** acts as the guardrail: it limits how many concurrent calls can hit that specific downstream target.
> - **No Double-Handoff or `CompletableFuture` Requirement:** Because calls run synchronously on the virtual thread, you don't need `CompletableFuture` signatures, asynchronous bridging, or context propagation hacks across thread pools
>	
>**However, ThreadPool Bulkhead may be appropriate with CPU-Bound Workloads:** 
>- Virtual threads are designed for blocking I/O (network, file, database). If the bulkhead protects an intensive CPU computation (e.g., cryptographic hashing, image processing), virtual threads provide no scheduling benefit over platform threads. In pure CPU-bound scenarios, a dedicated fixed thread pool is still appropriate.


---
### Thread Pool Bulckhead behavior

- Assign tasks to the new threads from a special thread pool dedicated to this specific task (not from the caller's thread ThreadPool)
- Isolates execution from the calling thread
- Regects calls is pool and queue are full
- Ideal for blocking or IO-heavy operations




```java
@Service
public class AsyncBulkheadService {
	
	@Bulkhead(name = "backendAsync", type = Bulkhead.Type.THREADPOOL,
		fallbackMethod = "fallbackAsync")
	public CompletableFuture<String> processAsyncRequest() {
		// This method body is ALREADY executed on a thread from the Resilience4j Bulkhead pool. 
		// Do NOT call CompletableFuture.supplyAsync() here.
			try {
			Thread.sleep(3000);
			} catch (InterruptedException e) {
				throw new RuntimeException(e);
			}
			String result = "Processed by ASYNC: " + Thread.currentThread().getName() + System.lineSeparator();
			
			return CompletableFuture.completedFuture(result);
		};
	}
	
	// Fallback must match the return type and take the exception as the last argument
	public CompletableFuture<String> fallbackAsync(Throwable t) {
		return CompletableFuture.completedFuture("Async fallback: bulkhead full." + System.lineSeparator());
	}
}
```


1. **Caller (Tomcat thread)** calls `processAsyncRequest()`.
    
2. **Resilience4j AOP Interceptor** checks the `backendAsync` pool and bounded queue.
    
    - If capacity is exceeded, it routes immediately to `fallbackAsync`.
        
    - If capacity is available, it submits a task wrapping `processAsyncRequest()` to the **Resilience4j thread pool** (`resilience4j-backendAsync-1`).
        
3. **Resilience4j Thread** runs the method body, executes `Thread.sleep(3000)`, captures the thread name (which will now correctly show the Resilience4j thread name rather than `ForkJoinPool.commonPool-worker-X`), and wraps the value in an already-completed future via `CompletableFuture.completedFuture(...)`.
    
4. The caller receives the completed `CompletableFuture` when the Resilience4j thread finishes.

#### Configuration options 

(Can be set via `application.yaml` or programmatically):

- Max cocnurrent calls or threads
- Queue capacity
- Fallback methods 

`application.yaml`:

```yaml
resilience4j:
	bulkhead:
		instance:
			backendSync:
				max-concurrent-calls: 2
				max-wait-duration: 2s
			backendAsync:
				max-thread-pool-size: 3
				core-thread-pool-size: 2
				queue-capacity: 5
```

- `max-thread-pool-size` - means that the system can run up to 3 concurrent tasks (three threads can execute the protexted method simultaniously)
- `core-thread-pool-size` - baseline number of threads that stay alive even when idle (so that we don't have to recreate all the threads when a sudden spike appears and we have several threads ready to be assigned right away)
- `queue-capacity` - if all the threads in the thread pool are busy - up to 5 caller threads may wait in line for the resilience4j method to be assigned to execute the protected method

----
#### [[Bulkhead implementation - Resilience4j - Flashcards|Link to flashcards]]



---
### References:

- [[Bulkhead - System Design Patterns]]