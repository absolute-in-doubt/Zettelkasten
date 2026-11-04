
19-10-2026 11:58

Status:

Tags: [[Project Loom (Virtual Threads) - Java]] [[Java+]]

---
# Project Loom - кратко самое главное - Java




Легковесные **потоки, управляемые JVM (а не ОС)**. Предназначены для радикального упрощения написания масштабируемых блокирующих (blocking I/O) приложений.

  

## 1. Зачем нужны?

- **Платформенные потоки (OS Threads):** Тяжелые ($\approx 1$ МБ памяти под стек), их количество ограничено (тысячи). Дорого блокировать на I/O-операциях.
    
      
- **Виртуальные потоки (Virtual Threads):** Очень легкие (весят байты), создаются миллионами. JVM автоматически «отвязывает» виртуальный поток от ОС-потока на время блокировки (например, ожидания БД или сети).    


## 2. Способы создания

### Через `Thread.ofVirtual()` (Фабрика)

```java
Thread vThread = Thread.ofVirtual().start(() -> {
    System.out.println("Привет из виртуального потока: " + Thread.currentThread());
});
vThread.join(); // Ожидание завершения
```

### Через `ExecutorService` (Рекомендуемый подход)

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> {
        // Задача выполнится в отдельном виртуальном потоке
        Thread.sleep(1000); 
        return "Результат";
    });
} // try-with-resources автоматически ждет завершения всех задач
```


## 3. Главные правила и ограничения

1. **Не используйте пулы потоков (Thread Pools):** Виртуальные потоки дешевые. Создавайте новый поток под каждую задачу.
    
2. ~={orange}**Осторожно с `synchronized` (Pinning):**=~ Если виртуальный поток попадает внутрь `synchronized` блока или нативного метода во время блокировки I/O, он «привязывается» (pinned) к физическому потоку ОС.
    
    - _Решение:_ Заменяйте `synchronized` на `java.util.concurrent.locks.ReentrantLock`.
        
          
3. ~={orange}**Осторожно с `ThreadLocal`:**=~ Из-за миллионов потоков большие или не очищаемые `ThreadLocal` могут привести к утечке памяти (`OutOfMemoryError`). Всегда очищайте их в блоке `finally`.



## 4. Интеграция со Spring Boot (Web MVC)

Начиная со Spring Boot 3.2, включается одной строчкой в `application.properties`:


```properties
spring.threads.virtual.enabled=true
```

После этого Tomcat начинает обрабатывать каждый HTTP-запрос в отдельном виртуальном потоке.



----
#### [[Project Loom - кратко самое главное - Java - Flashcards|Link to flashcards]]



---
### References:

