
07-05-2026 19:56

Status:

Tags: [[Multithreading]] [[Java+]]

---
# Future vs CompletableFuture - Multithreading Java





| Аспект                     | Future                                                        | CompletableFuture                                                                                   |
| -------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **API**                    | Базовые методы: `get()` (блокирующий), `isDone()`, `cancel()` | Расширяет `Future` + `CompletionStage`: `thenApply()`, `thenCompose()`, `thenCombine()` для цепочек |
| **Композиция**             | Нет поддержки цепочек или комбинаций задач                    | Поддержка: `thenApplyAsync()`, `allOf()`, `anyOf()` для параллельного выполнения                    |
| **Обработка ошибок**       | Только через `get()` (ExecutionException)                     | `exceptionally()`, `handle()` для неблокирующей обработки                                           |
| **Завершение**             | Только ExecutorService завершает                              | Можно завершить вручную: `complete()`, `completeExceptionally()`                                    |
| **Неблокирующие операции** | Нет, `get()` блокирует                                        | `thenAccept()`, `thenRun()` — колбэки без блокировки                                                |

## Где используется `CompletableFuture`

Хотя `ExecutorService.submit()` возвращает `Future`, CompletableFuture применяют для **реактивного стиля** и **композиции асинхронных операций**.

- **Создание**: `CompletableFuture.supplyAsync(() -> heavyTask())` — напрямую, без ExecutorService.
    
- **В микросервисах**: цепочки вызовов API (fetchUser → fetchOrders → calculateTotal) без блокировки основного потока.
    
- **Параллельные задачи**: `allOf(f1, f2).thenRun(combineResults)` вместо нескольких `future.get()`.
    
- **Веб-сервисы**: неблокирующие HTTP-клиенты (WebClient в Spring возвращает Mono, аналог CF).
    
- **Пример миграции**: Замените `Future<String> f = executor.submit(task); String res = f.get();` на `CompletableFuture.supplyAsync(task).thenApply(String::toUpperCase).join();`.
    

CompletableFuture идеален для высоконагруженных систем, где Future слишком примитивен.


---
### `CompletableFuture` static methods

```
CompletableFuture.supplyAsync(Supplier<U> supplier)


CompletableFuture.supplyAsync(Supplier<U> supplier, 
	ExecutorService customExecutorService);
```

When you call `CompletableFuture.supplyAsync(Supplier<U> supplier)` **~={orange}without passing an explicit `Executor`, the task executes on Java's common thread pool:=~**

- **Default Pool:** `ForkJoinPool.commonPool()` (unless the machine has only 1 CPU core, in which case it spins up a new thread per task).
    
- **Configuration:** Because `ForkJoinPool.commonPool()` is JVM-wide, it is not configured inside Spring Boot's `application.yml`. It is tuned at JVM startup via system properties:
    
    - `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N` (defaults to runtime available processors minus 1).
        
    - `-Djava.util.concurrent.ForkJoinPool.common.threadFactory=...`
        
    - `-Djava.util.concurrent.ForkJoinPool.common.exceptionHandler=...`
        
- **Custom Pool:** You can override the default by passing a custom executor explicitly:




----
#### [[Future vs CompletableFuture - Multithreading Java - Flashcards|Link to flashcards]]



---
### References:

