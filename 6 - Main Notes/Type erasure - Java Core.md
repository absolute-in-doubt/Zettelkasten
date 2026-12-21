
05-11-2026 19:37

Status:

Tags: [[Java Core]]

---
# Type erasure - Java Core

В Java в generic collections происходит type erasure. Объект коллекции хранится в памяти как List и кастует хранимые объекты из `Object` (или типа, которым ограничен хранимый объект) к нужному типу когда это нужно.

Типы стираются до `Object` только в том случае, если тип параметра не ограничен (unbounded, например `<T>`). Если у дженерика есть верхняя граница, например `<T extends Number>`, компилятор сотрет тип не до `Object`, а до этой границы — то есть до `Number`.

**Примитивные типы:** Из-за стирания типов до ссылочных (`Object`) Java не поддерживает примитивы в дженериках напрямую — приходится использовать обёртки (`List<Integer>`), что влечёт оверхед на boxing/unboxing.

----
#### [[Type erasure - Java Core - Flashcards|Link to flashcards]]



---
### References:

- [[_.NET Collections- Csharp]]