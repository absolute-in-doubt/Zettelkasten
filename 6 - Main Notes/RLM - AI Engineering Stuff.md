
21-12-2026 19:40

Status:

Tags: [[AI Engineering Stuff]]

---
# RLM - AI Engineering Stuff


RLM  - Recursive Language model.

Агент разбивает задачу на подзадачи и передаёт **КОПИЯМ САМОГО СЕБЯ** - не просто субагентам.

![[Pasted image 20261221195315.png]]

Похоже на `map.reduce`, но в RLM сам root агент решает как распределить задачу между субагентами.




In a **recursive language model**, or RLM, the full prompt is not necessarily text placed inside a model’s context window. It can be a variable, a file, or a collection of files in an executable environment. The model interacts with that environment through a read-evaluate-print loop, or **REPL**

> [!note]
> В Claude Code уже такая штука есть




---
#### Use cases for it

- **Repository migrations:** Split a large refactor across parallel workers, then merge the work into a combined result.

- **Recursive directory analysis:** Start from a directory and investigate, analyze, or process its contents recursively.

- **Audits and bug sweeps:** Delegate searches for defects across the system.

- **Adversarial review:** Use skeptical or red-team agents to challenge proposed work and improve it through independent scrutiny.





---
##### Похожие архитектурные решения

![[Pasted image 20261221194926.png]]

Together, these describe a system in which the model can decide how to investigate a problem and use execution to carry out that decision.


----
#### Implementations

![[Pasted image 20261221195203.png]]

- **DSPy:** `dspy.RLM` is Weitekamp’s preferred implementation for benchmarking and the harness behind the results he discusses.
- **Ax:** Originally a TypeScript variation on DSPy, Ax lets an agent write a TypeScript interface to another Ax agent, extending the pattern recursively.
- **Unix RLM:** Dan at OpenProse built an implementation using pure Bash, with the Linux filesystem as its environment.

The Unix example makes the generalization concrete: a REPL need not mean Python variables. Files and shell operations can provide the external state and executable access.



----
#### [[RLM - AI Engineering Stuff - Flashcards|Link to flashcards]]



---
### References:



- [Recursive Coding Agents | AI Engineer](https://ai.engineer/talks/3hXJI2q0Jz8-recursive-coding-agents) - AI Engineer World's Fair Доклад