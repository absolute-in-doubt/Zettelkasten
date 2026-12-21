
30-10-2026 19:51

Status:

Tags: [[Kafka]] [[Java+]]

---
# Kafka Group Membership Protocol


Any broker can be a coordinator. 
Every broker is a coordinator for a subset of consumer groups.
But any group only talks to a single coordinator at any given time.


![[Pasted image 20261030194942.png]]


### Group memebership events

- `FindCoordinator`
- `JoinGroup`
- `SyncGroup`
- `HeartBeat`
- `LeaveGroup`


---
#### `FindCoordinator` request

![[Pasted image 20261030195457.png]]

Everyone who asks gets the same answer (As soon as the leader doesn't leave)


---
#### `JoinGroup` request

![[Pasted image 20261030195834.png]]

Вместе с `JoinGroup` запросом шлем:
- `groupId` - id группы, к которой добавляется consumer
- `memberId` - При первом подключении отправляется пустой memberId. Coordinator assigns a certain memberId and returns it to the consumer with the response.
`+` параметры для присваивания consumer-у определенных партиций:
- `Protocol` - second layer protocol. Determines what resources actually get assigned. В данном случае consumers get assigned to partitions
- `Algorithm` - алгоритм присваивания консумеров партициям (`RangeAssignment`, `LoadBalanceAssignment`, `StickyAssignment`, `RoundRobin`)
- `Matadata` - имена топиков, который Consumer хочет читать


If you are the first consumer to join the group - you are now the leader of that group. Coordinator keeps the members of the group in a linked list, so if the first one goes away, we know who is the next leader.

Leader gets the list of all the other group members and the metadata (Metadata is what topics are interested in).

Leader (the first `JoinGroup` request sender) receives the following response:
- `members + metadata`
- `memberid`
- `protocol` - the same second layer protocol that the sender sent to the Coordinator
- `leader` - url of a new group leader

Not a leader (any subsequent `JoinGroup` request sender) receives the following response:
- `memberId`
- `protocol`
- `leader`


#### How the Assignment Protocol (the second-level one) is chosen in case two consumers what a different one?

Positive case (everyone choses the same one and only one):

![[Pasted image 20261030201444.png]]


One doesn't support Sticky:

![[Pasted image 20261030201752.png]]


Everyone supports the same set of protocols:

![[Pasted image 20261030201856.png]]

As everyone specified the `Sticky` protocol first - it means that the `Sticky` is the preferred ons - so it gets chosen.


---
#### `SyncGroup` request

![[Pasted image 20261030202112.png]]


`JoinGroup` and `SyncGroup` - are performed subsequntly as someone joins the group.

In between those two calls the Group Leader had to decide which consumer is reading which partitions.

For example, if the `RangeAssigment` protocol have been chosen - the leader whould ditribute the partitions the following waw:
- consumer_1 - partitions 0-2
- consumer_2 - partitions 3-5
- consumer_3 - partitions 6-8

So the Group Leader assigns contiguous partitions.

Coordinator stores that assignment in Kafka (it's replicated).

The `SyncGroup` request returns a certain assignment for each consumer. For example consumer_2 would get the assignment which says that it should read partitions 3-5.


It finishes the consumer-to-partitions assignment process and consumers are ready to consume messages after that.


---
#### `Heartbeat` request

![[Pasted image 20261030203212.png]]

If we didn't get in a certain period we assume that a consumer is gone -> Rebalance.

Настраивается это через heartbeat timeout и session timeout

----
#### `LeaveGroup` request


![[Pasted image 20261030203549.png]]

Used when a certain consumer wants to leave a group immediately. -> Rebalancing



----
#### [[Kafka Group Membership Protocol - Flashcards|Link to flashcards]]



---
### References:


