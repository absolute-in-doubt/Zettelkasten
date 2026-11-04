
31-10-2026 13:15

Status:

Tags: [[Multithreading]] [[Java+]]

---
# ForkJoinPool.commonPool() configuration - Multithreading Java

### [[ForkJoingPool - Multithreading Java]]


It's used by default in the `CompletableFuture` static execution methods if no `Executor` is passed. For example:
```java
CompletableFuture.supplyAsync(task);
```


- **Default Pool:** `ForkJoinPool.commonPool()` (unless the machine has only 1 CPU core, in which case it spins up a new thread per task).
    
- **Configuration:** Because `ForkJoinPool.commonPool()` is JVM-wide, it is not configured inside Spring Boot's `application.yml`. It is tuned at JVM startup via system properties:
    
    - `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N` (defaults to runtime available processors minus 1).
        
    - `-Djava.util.concurrent.ForkJoinPool.common.threadFactory=...`
        
    - `-Djava.util.concurrent.ForkJoinPool.common.exceptionHandler=...`


----
#### [[ForkJoinPool.commonPool() configuration - Multithreading Java - Flashcards|Link to flashcards]]



---
### References:

