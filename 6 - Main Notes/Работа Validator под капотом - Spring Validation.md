
22-12-2026 11:39

Status:

Tags: [[Spring Validation]] [[Spring]]

---

# Работа Validator под капотом - Spring Validation

```java
@ValidValueOfEnum(groups = {OnCreate.class, OnUpdate.class}, 
	targetEnum = ReferenceStatus.class, 
	message = "Status value doesn't match any existing status")
@NotNull(groups = {OnCreate.class, OnUpdate.class}, 
	message = "Request body parameter 'status' must not be null")
private String status;
```


```java
@Documented
@Constraint(validatedBy = ValueOfEnumValidator.class)
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidValueOfEnum {

    String message() default "Invalid value of enum (default message)";

    Class<? extends Enum<?>> targetEnum();

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```


```java
public class ValueOfEnumValidator implements ConstraintValidator<ValidValueOfEnum, String> {
    private Set<String> allowedValues;

    @Override
    public void initialize(ValidValueOfEnum constraintAnnotation) {
        allowedValues = Arrays.stream(constraintAnnotation.targetEnum().getEnumConstants())
                .map(Enum::name)
                .collect(Collectors.toSet());
    }

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null)
            return false;

        return allowedValues.contains(value);
    }
}
```

  

## 1. Кто загружает и управляет валидаторами?

  

1. **`LocalValidatorFactoryBean`** — главный бин-адаптер в Spring. Он связывает `jakarta.validation.Validator` со спринговым интерфейсом `org.springframework.validation.Validator` (наследуется от `SpringValidatorAdapter`).

2. **`SpringConstraintValidatorFactory`** — фабрика, которую Spring подсовывает Hibernate Validator. Когда движок встречает аннотацию `@Constraint(validatedBy = MyValidator.class)`, он просит создать её именно здесь.

3. **`AutowireCapableBeanFactory`** — используется фабрикой выше. Она создаёт экземпляр валидатора и **автоматически делает DI** (можно смело инжектить репозитории и сервисы через конструктор или `@Autowired`).

  

> [!warning]
>  Почему НЕ нужно вешать `@Component` на `ConstraintValidator` По умолчанию `@Component` делает бин **синглтоном**. Если валидатор хранит состояние (например, список значений, собранный в методе `initialize()`), то при использовании аннотации на двух разных полях второе поле перезапишет состояние первого
>
> Без `@Component` Spring сам найдёт класс через `@Constraint`, сделает DI и создаст **отдельный потокобезопасный экземпляр** под каждую аннотацию.

  

---
## 2. На каком этапе вызывается `isValid()`?

  

Валидация срабатывает в зависимости от того, *где* стоят аннотации. Есть два основных пути:
  

#### А. Валидация тела запроса (`@RequestBody` + `@Valid` / `@Validated`)


Работает на уровне Spring MVC до вызова метода контроллера:

1. `DispatcherServlet` передаёт запрос в `RequestMappingHandlerAdapter`.

2. Вызывается `RequestResponseBodyMethodProcessor` (реализация `HandlerMethodArgumentResolver`).

3. **Jackson** десериализует JSON в объект DTO.

4. `WebDataBinder.validate()` дёргает `LocalValidatorFactoryBean` $\rightarrow$ **Hibernate Validator** $\rightarrow$ `isValid()`.

  

#### Б. Валидация сервисов и параметров (`@Validated` на классе)

  
Работает через **Spring AOP** (прокси-обёртка вокруг бина):

1. `MethodValidationPostProcessor` создаёт прокси для бина с `@Validated`.

2. При вызове метода перехватчик `MethodValidationInterceptor` (в Spring 6+ делегирует в `MethodValidationAdapter`) запускает проверку аргументов *до* входа в тело метода.

3. Вызывается `isValid()`.

  

```mermaid

flowchart TD

    A[HTTP Запрос / Вызов метода] --> B{Где валидация?}

    B -->|"1. @RequestBody (MVC)"| C[RequestResponseBodyMethodProcessor]

    C --> D[Jackson: JSON -> DTO]

    D --> E[WebDataBinder.validate]

    B -->|"2. @Validated на классе (AOP)"| F[MethodValidationInterceptor]

    E --> G[LocalValidatorFactoryBean]

    F --> G

    G --> H[Hibernate Validator]

    H --> I["isValid() -> false"]

    I --> J[Set of ConstraintViolation]

    J -->|MVC| K[BindingResult + FieldError]

    K -->|Нет BindingResult в параметрах| L[MethodArgumentNotValidException]

    J -->|AOP / Сервисы| M[ConstraintViolationException]

    L --> N["@RestControllerAdvice -> 400"]

    M --> N

```

  

---

  

## 3. Как `false` превращается в исключение?

  

1. Метод `isValid()` возвращает `false`.

2. **Hibernate Validator** не кидает исключение сразу — он проверяет *все* поля и собирает ошибки в коллекцию `Set<ConstraintViolation<?>>` (внутри: текст сообщения, имя поля, невалидное значение, сама аннотация).

3. Далее пути расходятся в зависимости от сценария:

  

* **Сценарий MVC (`@RequestBody`):**

  * `SpringValidatorAdapter` конвертирует каждый `ConstraintViolation` в спринговый `FieldError` (или `ObjectError`) и складывает в **`BindingResult`**.

  * `RequestResponseBodyMethodProcessor` проверяет: *«Есть ли в сигнатуре метода контроллера параметр `BindingResult`?»*

    * **Да** — управление передаётся в контроллер, ошибки обрабатываются вручную.

    * **Нет** — выбрасывается **`MethodArgumentNotValidException`**.

* **Сценарий AOP (сервисы):**

  * `MethodValidationInterceptor` видит непустой `Set<ConstraintViolation>` и сразу кидает **`ConstraintViolationException`**.

  

> [!info] 
> Нюанс Spring Boot 3.2+ (Spring Framework 6.1+) При валидации простых параметров контроллера (`@RequestParam`, `@PathVariable`) без `@Validated` на классе контроллера Spring теперь может выбрасывать **`HandlerMethodValidationException`** вместо `ConstraintViolationException`.

  

---

  

## Шпаргалка по исключениям

  

| Где ошибка | Что перехватывать в `@RestControllerAdvice` |

| :--- | :--- |

| `@RequestBody` (DTO) | `MethodArgumentNotValidException` |

| `@ModelAttribute` / query-объект | `BindException` *(в Spring 6+ `MethodArgumentNotValidException` от него наследуется)* |

| Методы `@Service` / `@Component` | `ConstraintViolationException` |

| `@RequestParam` / `@PathVariable` | `HandlerMethodValidationException` *(Spring 6.1+)* или `ConstraintViolationException` |



----
#### [[Spring Validation под капотом - Flashcards|Link to flashcards]]



---
### References:

