
12-09-2025 20:39

Status: #baby

Tags: [[Java Core]] [[Interfaces Java]]

---
# Наследование интерфейсов Java


## Конфликты имён между суперинтерфейсами

#### 📌 Поля

- Все поля в интерфейсе — **неявно `public static final`** (см. JLS §9.3).
    
- Если два суперинтерфейса содержат поля с одинаковыми именами:
    
    - Это **не ошибка компиляции**, но имя становится **неоднозначным** при обращении без квалификатора.
        
    - Решение → использовать полное имя (`I1.X` или `I2.X`).
        

Пример:

```java
interface I1 { int X = 1; }
interface I2 { int X = 2; }
class C implements I1, I2 {
    void test() {
        // System.out.println(X); // ❌ ошибка: ambiguous
        System.out.println(I1.X); // ✅
        System.out.println(I2.X); // ✅
    }
}
```

---

#### 📌 Абстрактные методы

- Если суперинтерфейсы объявляют **методы с одинаковой сигнатурой**, то проблем нет:  
    → в наследующем интерфейсе/классе остаётся **один метод**.
    
- Если возвращаемые типы различаются и не совместимы по ковариантности → это **ошибка компиляции**.
    

Пример ошибки:

```java
interface I1 { Number m(); }
interface I2 { String m(); }  // несовместимый возврат
interface Bad extends I1, I2 {} // ❌ compile error

```

---

#### 📌 Default-методы (JLS §9.4.1.3)

- Если два интерфейса содержат одинаковые **`default` методы**, то при их совместном наследовании возникает **конфликт**.
    
- Наследующий класс обязан **переопределить** метод и разрешить конфликт.
    

Пример:

```java
interface I1 {
     default void hello() { System.out.println("I1"); } 
} 

interface I2 {
     default void hello() { System.out.println("I2"); } 
}

class C implements I1, I2 {
     @Override     
     public void hello() {
	    System.out.println("Resolved"); 
	} // ✅ }
```

---

#### 📌 Static-методы

- `static` методы интерфейсов **не наследуются** (JLS §9.4.1.3).
    
- Поэтому конфликтов имён для `static` методов **не бывает**.
    
- Доступ к ним всегда квалифицированный: `I1.utilMethod();`.



# Конфликты между суперклассом и суперинтерфейсами

## 📌 Поля

- Если суперкласс и интерфейс содержат поле с одинаковым именем:
    
    - обращение к нему через простое имя → берётся поле суперкласса (приоритет суперкласса).
        
    - к полю интерфейса можно обратиться только через `I1.X`.


Пример:

```java
class A { static int X = 1; }
interface I { int X = 2; }
class C extends A implements I {
    void test() {
        System.out.println(X);   // берётся A.X
        System.out.println(I.X); // обращение к интерфейсу
    }
}

```

---

## 📌 Методы

- Если метод реализован в суперклассе, а интерфейс содержит **абстрактное объявление** с той же сигнатурой → метод суперкласса **считается реализацией**.
    
- Если интерфейс содержит `default` метод, а суперкласс — реализацию с той же сигнатурой → берётся **метод суперкласса** (JLS §9.4.1.3, _~={yellow}"class wins rule"=~_).
    

Пример:

```java
class A {
    void hello() { System.out.println("A"); }
}
interface I {
    default void hello() { System.out.println("I"); }
}
class C extends A implements I {} // использует метод из A

```


#### Конфликт между *абстрактным* суперклассом и интерфейсом


```java
interface Processor {
    default void process() {
        System.out.println("Interface implementation");
    }
}

abstract class BaseProcessor {
    public void process() {
        System.out.println("Abstract class implementation");
    }
}
```

```java
class MyProcessor extends BaseProcessor implements Processor {
}
```

The abstract class implementation wins.

~={orange}**Class methods take precedence over interface default methods.**=~


---

## 📌 Конфликты: разные возвращаемые типы

- ~={red}!!!!=~ ~={yellow}Если суперкласс и интерфейс объявляют методы с одинаковой сигнатурой, но **несовместимыми возвращаемыми типами**, это **ошибка компиляции**.=~ ~={red}!!!!=~

----
#### [[Наследование интерфейсов Java - Flashcards|Link to flashcards]]



---
### References:

