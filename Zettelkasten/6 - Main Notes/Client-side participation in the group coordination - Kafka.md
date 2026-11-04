
30-10-2026 20:41

Status:

Tags: [[Kafka]] [[Java+]]

---
# Client-side participation in the group coordination - Kafka

![[Pasted image 20261030204119.png]]


Это астрактный класс для участия в координации работы Consumer Group и он Group Coordinator is completely independent from it and doesn't inherit it. 

Consumer Coordinator - broker side.

Abstract Coordinator implementation - client side.




----

`protocolType` - уникальный новый тип of [[Kafka Group Membership Protocol#How the Assignment Protocol (the second-level one) is chosen in case two consumers what a different one?|assignment protocol]].


- `onJoinPrepare` - тут обычно очищаем state
- `performAssignment` - тут логика назначения 
- `onJoinComplete` - start workking

> [!note]
> You don't have to implement `Heartbeat`, `FindCoordinator`, `LeaveGroup` - they are the same for everyone.


----
#### [[Client-side partiicipation in the group coordination - Kafka - Flashcards|Link to flashcards]]



---
### References:

