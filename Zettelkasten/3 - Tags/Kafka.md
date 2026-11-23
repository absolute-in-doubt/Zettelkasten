
Index: [[Java+]]

[[Kafka common - Flashcards]]


### [[Kafka production tools - Kafka]] - infrastructure



[[Kafka vs RabbitMQ]]

[[Zookeepeer vs KRaft - Kafka]]
	- [[Zookeeper architecture - Kafka]]
	- [[KRaft architecture - Kafka]]


Internals:

- [[Глоссарий - Kafka]]
- [[Структура сообщения - Kafka]]
- [[Как хранятся сообщения - Kafka]]
- [[Ребалансировка - Kafka]]
	- [[Client-side participation in the group coordination - Kafka]]
	- [[Kafka Group Membership Protocol]]
- [[События самой Kafka]]

- [[Отправка сообщения + Batching and Compression - Kafka]]

[[Partitioning & Consumer Groups - Kafka]] - как хранятся offsets
- [[Partition replication - Kafka]]
[[Transactions - Kafka]]



Behavioural principles:

- [[Модели обмена сообщениями - Kafka]] - 1 Producer & 3 Consumers и т.д.


[[Гарантии доставки сообщений - Kafka]]
	- [[Идемпотентные Producer & Consumer - Kafka]]
	- [[ACKs - Kafka]]




[[Конфигурация - Kafka]] - скорее про env для развертывания в K8S
	- [[Ретраи Producer - Конфигурация - Kafka]]

- [[Конфигурация Broker - Kafka]]
- [[Конфигурация Topic - Kafka]]
- [[Кoнфигурация Producer - Kafka]]
- [[Конфигурация Consumer - Kafka]]

[[Ньюансы конфигурации - Kafka]]

#### Schema Registry

[[Schema Registry (стандартизация DTO) - Kafka]]
- [[Деплой Schema registry вручную - Kafka]]

[[Деплой Kafka Bitnami на K8s - Kafka + Helm]]
[[Деплой Kafka в Docker compose - Kafka]]



[[InBox, OutBox patterns - Patterns]]


### [[Kafka Streams]]

### [[Spring Kafka]]



---
[datatalks.ru/pro-kafka](https://datatalks.ru/apache-kafka-tutorial-101-consumer-producer-topic/#2_%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8_%D0%BE%D0%B1%D0%BC%D0%B5%D0%BD%D0%B0_%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F%D0%BC%D0%B8_%D0%BE%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C_%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B9_%D0%B8_%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C_%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D0%B8-%D0%BF%D0%BE%D0%B4%D0%BF%D0%B8%D1%81%D0%BA%D0%B8)
https://babok-school.ru/blog/kafka-as-integration-tool-overview-for-analyst/