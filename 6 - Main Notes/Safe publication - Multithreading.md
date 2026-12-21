
30-10-2026 11:59

Status:

Tags: [[Multithreading]] [[Java+]]

---
# Safe publication - Multithreading


*~={pink}Suppose one thread creates a configuration object and assigns it to a shared, non-volatile field. Another thread reads that reference and calls its getters. Is that safely published? Could the second thread see unexpected values?=~*

## 1. Configuration object assigned to a non-volatile shared field

Consider:

```java
class Configuration {
    private int timeout;
    private String endpoint;

    Configuration() {
        timeout = 30;
        endpoint = "https://example.com";
    }

    public int getTimeout() {
        return timeout;
    }

    public String getEndpoint() {
        return endpoint;
    }
}
```

We have a shared field:

```java
class Application {
    private Configuration config;

    void initialize() {
        config = new Configuration();
    }

    void execute() {
        Configuration c = config;

        if (c != null) {
            System.out.println(c.getTimeout());
            System.out.println(c.getEndpoint());
        }
    }
}
```

Suppose:

- Thread A calls `initialize()`.
    
- Thread B calls `execute()`.
    
- There is no synchronization between them.


**~={red}Not safely published=~**

Can Thread B see unexpected values?  - Yes.



There are two separate issues.

##### A. Reference visibility

Thread B is not guaranteed to see the reference assigned by Thread A.

It might still see:

```java
config == null
```

Even if Thread A has already executed:

```java
config = new Configuration();
```


##### B. Object initialization visibility

Even if Thread B sees a non-null reference, it is not guaranteed to see the constructor's writes to ordinary, non-final fields.

In principle, it could observe:

```java
timeout = 0
endpoint = null
```

This is because there is no happens-before relationship between the constructor's writes and Thread B's reads.

Important nuance: These are possibilities under the Java Memory Model, not guaranteed outcomes. Also, properly initialized `final` fields have special visibility guarantees, even without ordinary safe publication. This does not automatically make the reference itself visible.


---
### How would you fix it?

There are several ways.

Option 1: Make the reference volatile

```java
private volatile Configuration config;
```

Now:

```java
config = new Configuration();
```

is a volatile write, and a subsequent volatile read that observes that write establishes a happens-before relationship.

Thread B is guaranteed to see the constructor's preceding writes.



Option 2: Use `synchronized`

```java
private Configuration config;

synchronized void initialize() {
    config = new Configuration();
}

synchronized Configuration getConfig() {
    return config;
}
```

Both threads synchronize on the same monitor, establishing the necessary happens-before relationship.


Option 3: Use a `final` field

If the configuration is created once during construction and never replaced:

```java
class Application {
    private final Configuration config;

    Application() {
        config = new Configuration();
    }
}
```

A properly constructed object with a final field provides safe initialization guarantees, assuming the `Application` instance itself is safely published.

For an immutable configuration, this is often an excellent design.


----
#### [[Safe publication - Multithreading - Flashcards|Link to flashcards]]



---
### References:

