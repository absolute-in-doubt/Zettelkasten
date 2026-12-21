
30-10-2026 10:29

Status:

Tags: [[Multithreading]] [[Java Core]] [[Java+]]

---
# Anomalies while using HashMap concurrently - Multithreading


Let's assume the following scenario:

- Thread A is the only writer.
- Thread B is the only reader.
- Both access the same ordinary `HashMap`.
- There is no `synchronized`, `volatile`, or other synchronization mechanism.
- The writer inserts new objects, potentially while the reader is accessing the map.


There are several categories of problems.

## 1. Visibility anomalies

The reader is not guaranteed to see changes made by the writer.

For example:

```java
// Thread A
map.put("key", object);

// Thread B
Object value = map.get("key");
```

Possible observations:

- `null`, even though the writer has inserted the entry.
    
- An older value, if the key previously existed.
    
- The newly inserted value.
    

The reason is that there is no happens-before relationship between the two threads.

The Java Memory Model does not guarantee visibility of one thread's ordinary writes to another thread without appropriate synchronization.

## 2. Unsafe publication of objects

Even if the reader sees the newly inserted object reference, it is not necessarily guaranteed to see the object's initialized state.

For example:

```java
class User {
    int age;
    String name;

    User() {
        age = 30;
        name = "John";
    }
}
```

Writer:

```java
map.put("user", new User());
```

Reader:

```java
User user = map.get("user");

if (user != null) {
    System.out.println(user.age);
    System.out.println(user.name);
}
```

The reader might observe:

```java
age = 0
name = null
```

This is possible because publishing the reference through an ordinary `HashMap` does not establish a happens-before relationship.

There is an important exception: `final` fields have special initialization guarantees under the JMM, provided the object is properly constructed and doesn't leak `this` during construction.

Also, even if all fields are `final`, that doesn't make the `HashMap` itself thread-safe.


## 3. Inconsistent reads during structural modifications

A `HashMap` maintains internal data structures:

- An array of buckets.
    
- Linked lists or tree structures inside buckets.
    
- A size counter.
    
- A capacity and threshold.


When the writer inserts a new entry, it may modify these structures. When the map grows beyond its threshold, it may resize the internal array and redistribute entries.

The reader might access these structures while they are being modified.

Possible consequences include:

- Failing to find an entry that has already been inserted.
    
- Observing an inconsistent map state.
    
- Getting unexpected results from lookups.
    
- Observing inconsistent results during iteration.
    

This is why the JDK documentation explicitly says that concurrent access involving structural modifications must be externally synchronized.


## 4. Problems during resizing

This deserves special attention in interviews.

Suppose the writer inserts enough entries to trigger a resize.

The writer needs to:

1. Allocate a larger bucket array.
    
2. Redistribute existing entries into the new array.
    
3. Make the new array available to subsequent operations.
    

Meanwhile, the reader might be accessing the old or new internal structures without synchronization.

It may therefore fail to find entries or observe inconsistent results.

A famous historical problem: Older JDK implementations could develop cyclic linked lists during concurrent resizing, causing an infinite loop during lookup.

However, an important distinction: this particular cyclic-list problem is primarily associated with multiple threads concurrently modifying/resizing a `HashMap`, not simply one writer and one reader. Don't claim that one writer and one reader necessarily produce an infinite loop.

## 5. ConcurrentModificationException

What if the reader iterates over the map while the writer inserts entries?

```java
// Thread B
for (Map.Entry<String, User> entry : map.entrySet()) {
    System.out.println(entry.getValue());
}
```

The reader might get:

```java
java.util.ConcurrentModificationException
```

`HashMap` iterators are fail-fast: they try to detect structural modifications made after iterator creation.

However, this is a best-effort mechanism.

Important: You are not guaranteed to get `ConcurrentModificationException`. Its absence does not mean the concurrent access is safe.


## 6. What if the object itself is modified?

There is another independent problem.

Suppose the writer inserts an object and subsequently modifies it:

```java
User user = new User();
map.put("user", user);

// Later
user.age = 40;
```

The reader might see:

- The old age (`30`).
    
- The new age (`40`).
    

The same visibility problem applies to fields inside the object, not just the map itself.

If multiple threads modify the object, you can also have race conditions and lost updates.

## 7. How do we fix these problems?

There are three common approaches.

Option 1: `ConcurrentHashMap` (usually the best choice)

```java
Map<String, User> map = new ConcurrentHashMap<>();
```

It supports concurrent reads and writes and provides the necessary memory visibility guarantees.

For example, actions performed before placing an object into the map happen-before subsequent access to that object through the map that observes the insertion.

However, it doesn't automatically make subsequent modifications to the object's mutable fields thread-safe.



Option 2: `Collections.synchronizedMap()`

```java
Map<String, User> map =
    Collections.synchronizedMap(new HashMap<>());
```

Individual map operations are synchronized.

When iterating, you must synchronize explicitly:

```java
synchronized (map) {
    for (Map.Entry<String, User> entry : map.entrySet()) {
        System.out.println(entry.getValue());
    }
}
```


Option 3: Explicit synchronization

```java
Map<String, User> map = new HashMap<>();

// Writer
synchronized (map) {
    map.put("user", new User());
}

// Reader
synchronized (map) {
    User user = map.get("user");
}
```

Both threads must use the same lock.


## Interview revision: All the anomalies at a glance

|Anomaly|Possible consequence|
|---|---|
|Visibility|Reader sees stale data or `null`|
|Unsafe publication|Reader sees default values of non-final fields|
|Structural modification|Inconsistent map state or missing entries|
|Resizing|Inconsistent lookup results|
|Iteration|Possible `ConcurrentModificationException`|
|Object mutation|Reader sees stale or inconsistent object fields|
|Multiple concurrent writers|Potential internal corruption, lost updates, or other unpredictable behavior|

Most important interview takeaway

There are two separate problems:

1. Thread safety of the HashMap: Its internal data structures are not designed for concurrent modification and access without synchronization.
    
2. Memory visibility under the JMM: Without a happens-before relationship, the reader is not guaranteed to see the writer's changes or the object's initialized state.


----
#### [[Anomalies while using HashMap concurrently - Multithreading - Flashcards|Link to flashcards]]



---
### References:

