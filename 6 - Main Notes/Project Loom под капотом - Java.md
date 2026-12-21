
19-10-2026 12:06

Status:

Tags: [[Project Loom (Virtual Threads) - Java]] [[Java+]]

---
# Project Loom под капотом - Java



### 1. High-Level Architecture: The Three Layers

Virtual threads do not run directly on the CPU. Instead, they are managed by the JVM and executed on top of standard platform threads, which map to operating system (OS) threads.

  

```
+-------------------------------------------------------+  (Millions:
|                    Virtual Threads                    |  Lightweight, 
+-------------------------------------------------------+  JVM-managed)
                           |
                           v
+-------------------------------------------------------+
|                    Carrier Threads                    | (Platform threads 
+-------------------------------------------------------+ inside ForkJoinPool)
                           |
                           v
+-------------------------------------------------------+
|                       OS Threads                      | (Hardware/Kernel mapped)
+-------------------------------------------------------+
```

- **Virtual Threads:** Light stack wrappers (instances of `java.lang.Thread`). - Их создаётся дохуя (миллионами)
    
      
- **Carrier Threads:** Standard platform threads (backed by OS threads) that physically execute the code of virtual threads. Managed via an internal `ForkJoinPool`.

Чуть более понятно тут:

![[Pasted image 20261019120830.png|600]]





## 2. Mount and Unmount Cycle (How Blocking I/O Works)

A virtual thread is **not permanently bound** to a carrier thread. It goes through a dynamic **Mount / Unmount** lifecycle.

  

```
[ Virtual Thread ] 
       |
       |--- (1) Mounted onto ---> [ Carrier Thread ] ---> Executes Java Code
       |                                |
       |                          [ Blocking I/O ] 
       |                                |
       |                                V
       |--- (2) Unmounted <-------- (Carrier is freed for other VTs)
       |
    (Waiting for network/DB response...)
       |
       |--- (3) Resumed / Remounted on ANY available Carrier Thread
```

### Key Phases:

1. **Mounting:** When a virtual thread becomes runnable, the scheduler assigns it to a free carrier thread.
    
2. **Execution:** The carrier thread executes the virtual thread's bytecode. ~={orange}**No time slicing**=~ happens between virtual threads; they run continuously until a blocking call occurs.
    
3. **Unmounting (Blocking):** When a blocking operation occurs (e.g., socket read, JDBC query, `Thread.sleep`), the JVM **parks** the virtual thread, extracts its stack state (**Continuation**), and unmounts it from the carrier thread.
    
4. **Releasing the Carrier:** The carrier thread is instantly freed up to pick up and run _another_ mounted virtual thread.
    
5. **Resuming (Unparking):** Once the blocking I/O completes, the virtual thread is marked as runnable and can be mounted onto **any** available carrier thread (not necessarily the original one).

> [!note]
> Calling a blocking operation on e.g. a `BlockingQueue` will also unmount the virtual thread.


### ~={orange}No Time Slicing Between Virtual Threads=~

There is no time slicing happening between virtual threads. In other words, the platform thread does not switch between executing multiple virtual threads - except in the case of blocking network calls (blocking IO). As long as a virtual thread is running code and is not blocked waiting for a network response - the platform thread will keep executing the same virtual thread.

~={pink}Нет=~ [[Giant flashcards on all topics#Типы многозадачности в JVM|кооперирующей/вытесняющей модели многозадачности]] ~={pink}как в обычной многопоточке на ядрах процессора.=~ Carrier Thread выполняет payload Virtual Thread (VT) до тех пор пока:
	1. Поток остановится в ожидании blocking IO
	2. Весь payload VT выполнен
Только в этих случаях Carrier Thread может отложить VT в ~={orange}**очередь**=~ unmounted виртуальных потоков и взять на выполнение другой VT из очереди UNmounted Ready потоков.



## 3. Core Engine: Continuations and Scheduler

Behind the scenes, Virtual Threads rely on two core JDK components:

- **Continuations (`jdk.internal.vm.Continuation`):** Represents the sequential execution state of a program (Continuation consists of stack frames, local variables, instruction pointer - всё, что есть вокруг потока). 
	When a virtual thread blocks, its continuation is suspended to heap memory, freeing the call stack.
	
	
- **The Scheduler (`ForkJoinPool`):** The JVM manages carrier threads using a customized, hidden instance of `ForkJoinPool` operating on a **Work-Stealing** algorithm.


```bash
// Customizing the Virtual Thread Scheduler Parallelism via JVM arguments

java -Djdk.virtualThreadScheduler.parallelism=4 
-Djdk.virtualThreadScheduler.maxPoolSize=256 MyApp
```



## 4. Gotchas: Pinning (Когда магия не работает)

**~={pink}Что такое pinning?=~**
	*Если Virtual Thread находится в ~={orange}**synchronized block**=~ - то carrier thread не может отпустить его для сохранения гарантий блокировки: if the virtual thread makes a blocking network call from inside a synchronized block, the virtual thread may also remain pinned to the platform thread. Это значит, что carrier thread не может выполнять никакие другие virtual threads пока текущий VT заблокирован в ожидании выхода из synchronized block*
	Java Virtual thread system может компенсировать такое путем создания новых carrier threads для обслживания ожидающих VT.

Но с [[ReentrantLock - Multithreading Java|ReentrantLock]] все работает нормально (и pinning не происходит) даже в Java 21.


> [!tip] Note
> Ситуация с `synchronized` кардинально изменилась в более поздних версиях (начиная с Java 24 по JEP 491), где блокировку `synchronized` научили корректно работать без pinning. Но в **Java 21** `synchronized` остается главной ловушкой.


A virtual thread **cannot be unmounted** if it is **pinned** to its carrier thread. When pinning happens, the underlying carrier thread is blocked right along with the virtual thread, destroying scalability.

### Causes of Pinning:

1. Executing code inside a `synchronized` block or method.

2. Executing native methods (JNI) or Foreign Functions.
    

```java
// ⚠️ PINNING RISK: synchronized block prevents unmounting
public synchronized void lockedBusinessLogic() {
    // If a blocking I/O happens here, the Carrier Thread is BLOCKED!
    performBlockingIoOperation(); 
}

// ✅ CORRECT APPROACH: Use java.util.concurrent.locks.ReentrantLock
private final ReentrantLock lock = new ReentrantLock();

public void safeBusinessLogic() {
    lock.lock(); // ReentrantLock allows safe unmounting during I/O
    try {
        performBlockingIoOperation(); 
    } finally {
        lock.unlock();
    }
}
```



## 5. Quick Diagnostic & Debugging Commands

- **Thread Dump (HotSpot):** Inspecting mounted virtual threads and their carriers via CLI:
    
```bash
jcmd <pid> Thread.print
```
    
- **Tracing Pinned Threads (JVM Flag):**
    
```bash
java -Djdk.tracePinnedThreads=full -jar my-app.jar
```



----
#### [[Project Loom под капотом - Java - Flashcards|Link to flashcards]]



---
### References:

