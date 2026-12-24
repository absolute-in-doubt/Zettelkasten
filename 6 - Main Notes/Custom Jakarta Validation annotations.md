
22-12-2026 12:04

Status:

Tags: [[Jakarta Validation]] [[Spring Validation]] [[Spring]]

---
# Custom Jakarta Validation annotations


Любая кастомная аннотация Jakarta Bean Validation **обязана** объявлять ровно три атрибута: `message`, `groups` и `payload`.

  

> [!warning] 
> Важно Если забыть любой из этих атрибутов, указать неверный тип или задать непустое значение по умолчанию (для `groups`/`payload`), **Hibernate Validator** выбросит `ConstraintDefinitionException` в рантайме при первой попытке проверить аннотацию.

  

---

  

## Минимальный шаблон

  

```java

@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = MyValidator.class)
public @interface MyConstraint {

    String message() default "Некорректное значение";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

}

```

  

---

  

## 1. `message`


```java

String message() default "Invalid value";

// или ключ для i18n (ValidationMessages.properties):

String message() default "{com.example.MyConstraint.message}";

```

  

* **Назначение:** Текст ошибки по умолчанию, который попадёт в `ConstraintViolation`, если `isValid()` вернёт `false`.

* **Интерполяция:** Поддерживает подстановку параметров самой аннотации в фигурных скобках (например, `{value}`, `{min}`, `{enumClass}`).

  

---

  

## 2. `groups`

  

```java

Class<?>[] groups() default {};

```

  

* **Назначение:** Позволяет разбивать проверки на группы (например, `OnCreate` и `OnUpdate`), чтобы валидировать не весь объект сразу, а только нужные поля. Работает с `@Validated(OnCreate.class)` в Spring.

* **Требование:** Значение по умолчанию **обязательно** должно быть пустым массивом `{}`.

* **Поведение по умолчанию:** Если группа не указана, движок автоматически относит аннотацию к `jakarta.validation.groups.Default`.

* **Порядок проверок:** Через `@GroupSequence` можно задавать очередность (например, сначала проверить простые `NotNull`, и только потом — тяжёлый запрос в БД).

  

---

  

## 3. `payload`

  

```java

Class<? extends Payload>[] payload() default {};

```

  

* **Назначение:** Контейнер для **метаданных**. Сам движок валидации *никак не меняет* свою работу из-за `payload` — он просто прокидывает указанные классы внутрь `ConstraintViolation`, чтобы их мог прочитать ваш код (например, в `@RestControllerAdvice`).

* **Требование:** Значение по умолчанию **обязательно** `{}`.

* **Где применяется:**

  * Уровни критичности ошибок (`Severity.Error` vs `Severity.Info` / предупреждения).

  * Привязка внутренних бизнес-кодов ошибок.

  * Встроенный механизм разворачивания обёрток: `Unwrapping.Unwrap` / `Unwrapping.Skip` (например, для `Optional<String>`).

  

> \[!tip\] На практике В большинстве обычных REST API атрибут `payload` никогда не заполняется и просто «висит» с `default {}` ради соблюдения контракта спецификации.

  

---

  

## Шпаргалка

  

| Атрибут | Сигнатура | Обязательный `default` | Зачем нужен |
| :--- | :--- | :--- | :--- |
| **`message`** | `String` | Любая строка / ключ | Текст ошибки при `isValid() == false` |
| **`groups`** | `Class<?>[]` | `{}` | Выборочная валидация (маркерные интерфейсы) |
| **`payload`** | `Class<? extends Payload>[]` | `{}` | Произвольные метаданные для обработчика ошибок |

  

---

  

**Связанные заметки:** \[\[spring_validation_internals\]\]


----
#### [[Custom Jakarta Validation annotations - Flashcards|Link to flashcards]]



---
### References:

