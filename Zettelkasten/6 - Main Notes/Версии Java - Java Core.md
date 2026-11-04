
30-10-2026 10:01

Status:

Tags: [[Java Core]]

---
# Версии Java - Java Core




| Версия              | Год  | Ключевые нововведения                                                                                                                                         |
| ------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Java 1.0**        | 1996 | Базовый язык, JVM, AWT                                                                                                                                        |
| **Java 1.1**        | 1997 | JDBC, RMI, Inner classes                                                                                                                                      |
| **Java 1.2** (J2SE) | 1998 | Swing, Collections, JIT                                                                                                                                       |
| **Java 1.3**        | 2000 | HotSpot JVM                                                                                                                                                   |
| **Java 1.4**        | 2002 | Assert, Regex, XML                                                                                                                                            |
| **Java 5**          | 2004 | Generics, Enums, Autoboxing, Annotations, Varargs, For-each                                                                                                   |
| **Java 6**          | 2006 | Scripting, Compiler API                                                                                                                                       |
| **Java 7**          | 2011 | Try-with-resources, Switch String, Diamond operator                                                                                                           |
| **Java 8** (LTS)    | 2014 | Lambda, Stream API, Optional, ~={cyan}interface default & static methods=~, CompletableFuture, **java.time**: LocalDateTime, ZonedDateTime                    |
| **Java 11** (LTS)   | 2018 | Var keyword, **HTTP Client**, Launch single-file, модули (`module-info.java`), Epsilon GC                                                                     |
| **Java 17** (LTS)   | 2021 | Sealed classes, Pattern matching (preview), Records (final), **smart switch** (который `return switch (day) { case MONDAY -> 1; }` ), G1 GC стал дефолтным GC |
| **Java 21** (LTS)   | 2023 | Virtual Threads (Loom), Pattern matching switch, String templates (preview)                                                                                   |
| **Java 23**         | 2025 | Preview: Primitive types in patterns, Flexible records ​                                                                                                      |
	
**Pattern matching for instanceof** — расширение оператора `instanceof`, которое **автоматически создает и приводит переменную** при успешной проверке типа. **НЕ новый оператор**, а **улучшение синтаксиса instanceof**.
	
**До Java 16 (классика)**
	
```java
if (obj instanceof String) {
    String s = (String) obj;  // ❌ Ручной cast
    System.out.println(s.length());
}
```
	
**Java 16+ (Pattern Matching)**
	
```java
if (obj instanceof String s) {  // ✅ Авто-приведение
    System.out.println(s.length());
}
```

----
#### [[Interview fuck up questions#Расскажи об изменениях языка Java между главными LTS версиями.|Link to flashcard]]



---
### References:

