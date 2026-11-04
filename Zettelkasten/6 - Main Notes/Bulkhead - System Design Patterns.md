
31-10-2026 10:34

Status:

Tags: [[System Design]] [[Patterns]]

---
# Bulkhead - System Design Patterns


GOAL:
Prevent the cascading failures: it ensures that one failing or slow component doesn't consume shared resources.

По сути зачастую в сервисах есть различные части функциональности, которые делают запросы к различным компонентам: некоторые запросы могут быть к быстрым надежным компонентам, а другие могут обращаться к медленным или ненадежным внешним сервисам (могут быть недоступен).
if one part of the system starts to consume all the available threads due to latency or high load -> every other part that depends on those threads begins to fail. (Thread pool starvation - failing to assign threads to that task as they all are taken by that slow operation)

Bulkhead limits how many concurrent calls or threads each part of the system can use.



### Examples

1. **User requests & background jobs:** prevents slow or resouce-heavy background tasks from blocking fast user-facing operations.

2. **Public & Internal API traffic:** shields external users from internal batch jobs that might spike system usage (internal batch job suddenly floods the system with traffic unintentionally consuming all the available capacity).


---
### Types of Bulkheads


##### Thrread Pool Isolation

- **Each component uses a dedicated thread pool**
- Calls run on spearate threads; if pool is full the tasks are queued or rejected (depending on the configuration) 
- Ideal for slow or blocking operations (like IO, external service calls)
- Higher isolation, but more overhead (overhead - накладные расходы)

**Context Switching & CPU Scheduling Overhead:**

- In a standard Spring Web MVC setup without thread pool isolation, an incoming Tomcat thread executes the controller, service, and synchronous client call directly end-to-end.
    
- With ThreadPool isolation, the Tomcat thread submits a task to a queue and waits (or hands off via `CompletableFuture`). An OS thread from the dedicated pool picks up the task, executes it, and signals completion. This triggers thread-to-thread context switches, CPU cache invalidations, and OS scheduling latency.



##### Semaphore Isolation

- Limits concurrent executions in the caller's thread using permits/semaphores.
- No thread switching - lightweight and low-overhead (avoids context-switching overhead)
- Best for CPU-bound or short-lived tasks.
- Simpler, but with less fault isolation

A Semaphore Bulkhead does not spawn or switch threads. When the calling thread arrives at the remote client invocation:

1. It tries to acquire a permit from a `Semaphore` (or an atomic counter).
    
2. If permits are available, it acquires one, executes the remote call synchronously on the **same thread**, and releases the permit in a `finally` block.
    
3. If no permits are available within `maxWaitDuration`, it throws a `BulkheadFullException` or jumps directly to a fallback method.

Essentially Semaphore isolation is a semaphore wrapped around a RemoteAPiClient.call method.


----
### Whent to choose what?

**Use Thread Pool when:**
- You neec true concurrency separation
- Operations may block or take unpredictable time

**Use Semaphore when:**
- Performance is critical and tasks are quick
- You want minimal complexity and overhead



### [[Bulkhead implementation - Resilience4j]]

----
#### [[Bulkhead - System Design Patterns - Flashcards|Link to flashcards]]



---
### References:

