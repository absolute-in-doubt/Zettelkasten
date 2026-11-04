
30-10-2026 12:27

Status:

Tags: [[System Design]] [[Patterns]] 

---
# 2PC - System Design Patterns




> [!abstract] Overview
> **Two-Phase Commit (2PC)** is an atomic commitment protocol for distributed systems. It ensures that a transaction spanning multiple nodes either commits on **all** nodes or aborts on **all** nodes, maintaining **ACID** properties across distributed databases.

---

## Core Components

* **Coordinator (Transaction Manager):** Orchestrates the transaction and makes the final commit/abort decision.
* **Participants (Resource Managers / Cohorts):** The individual nodes/databases executing the local sub-transactions.

---

## How It Works

### Phase 1: Prepare (Voting Phase)
1. **Prepare Request:** The Coordinator sends a `PREPARE` message to all Participants.
2. **Local Execution & Locking:** Each Participant executes the transaction locally up to the point of committing, writes undo/redo logs to disk (WAL), and **acquires locks** on the affected resources.
3. **Vote:** Participants respond with:
   * `YES` (Prepared): Local execution succeeded; participant promises it can commit.
   * `NO` (Abort): Local execution failed; participant cannot commit.

### Phase 2: Commit / Rollback (Completion Phase)
* **Success Path (All voted `YES`):**
  1. Coordinator writes `COMMIT` to its log and sends `COMMIT` to all Participants.
  2. Participants commit locally, **release locks**, and send `ACK`.
* **Failure Path (At least one voted `NO` or timed out):**
  1. Coordinator writes `ABORT` to its log and sends `ROLLBACK` to all Participants.
  2. Participants undo changes using the undo log, **release locks**, and send `ACK`.

```mermaid
sequenceDiagram
    autonumber
    participant C as Coordinator
    participant P1 as Participant 1
    participant P2 as Participant 2

    Note over C,P2: Phase 1: Prepare (Voting)
    C->>P1: PREPARE
    C->>P2: PREPARE
    Note right of P1: Acquire locks &<br/>write to WAL
    P1-->>C: VOTE YES
    P2-->>C: VOTE YES

    Note over C,P2: Phase 2: Commit (Execution)
    Note left of C: All votes YES -> Decision: COMMIT
    C->>P1: GLOBAL COMMIT
    C->>P2: GLOBAL COMMIT
    Note right of P1: Commit &<br/>release locks
    P1-->>C: ACK
    P2-->>C: ACK
````

## Critical Limitations

> [!warning] Key Bottlenecks
> 
>   
> 
> 1. **Blocking Protocol (SPOF):** If the Coordinator crashes _after_ Phase 1, Participants holding locks are stuck waiting indefinitely (in-doubt state) until the Coordinator recovers.
>     
>       
>     
> 2. **High Latency:** Requires multiple synchronous network round-trips and disk flushes (fsync) at each step.
>     
>       
>     
> 3. **Throughput Degradation:** Locks are held across network boundaries during both phases, causing severe contention under high load.
>     
>       
>     

## 2PC vs. SAGA Pattern

While **2PC** achieves strong consistency via synchronous locking, a **SAGA** manages distributed transactions asynchronously through a sequence of local transactions. If a step fails in a SAGA, it executes **compensating transactions** to undo prior steps.

  

| **Feature**               | **Two-Phase Commit (2PC)**                                 | **SAGA Pattern**                                                                     |
| ------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Consistency Model**     | **Strong Consistency** (ACID)                              | **Eventual Consistency** (BASE)                                                      |
| **Isolation**             | **Full Isolation** (locks held until global completion)    | ~={orange}**No Isolation** (dirty reads possible; intermediate states are visible)=~ |
| **Coordination**          | Synchronous / Blocking                                     | Asynchronous / Non-blocking (Choreography or Orchestration)                          |
| **Rollback Mechanism**    | Database rollback via undo logs                            | Semantic rollback via **Compensating Transactions**                                  |
| **Latency & Throughput**  | High latency, low throughput (due to lock contention)      | Low latency, high throughput (local locks released immediately)                      |
| **Failure Sensitivity**   | Vulnerable to Coordinator failure (SPOF)                   | Resilient; requires idempotent retries and dead-letter queues                        |
| **Implementation Effort** | Low at application level (handled by DB/drivers, e.g., XA) | High (must manually design compensating logic and handle anomalies)                  |

> [!danger] The "Missing I" in SAGA (ACD) 
> Because SAGA commits local database transactions immediately at each step, locks are released early. Before the entire SAGA finishes, intermediate changes are globally visible, leading to three classic concurrency anomalies: 
> 1. **Dirty Reads:** Another transaction reads data written by a SAGA that later fails and rolls back via compensation. 
> 2. **Lost Updates:** Transaction B overwrites data modified by SAGA A while A is still in progress (or A's compensation overwrites B's valid update). 
> 3. **Non-Repeatable / Fuzzy Reads:** Different steps of a transaction see inconsistent snapshots of data because another SAGA modified it mid-flight.


### When to Use Which?

- **Choose 2PC when:**
    
      
    - You need strict atomic guarantees and cannot tolerate temporary inconsistencies (e.g., core banking ledger updates within a monolithic database cluster or tightly coupled microservices).
        
          
        
    - Participating databases natively support the **XA standard** and throughput requirements are moderate.
        
		
	- In cases when we can't afford anomalies that happen due to lack of isolation (Dirty read, phantom read and etc.) [[Preventing isolation anomaliew with SAGA - System Design Patterns|When Anomalies Justify 2PC Over SAGA]] - почти то же самое
		
        
- **Choose SAGA when:**
    
      
    - Building loosely coupled microservices with independent databases (polyglot persistence).
        
          
    - Transactions are long-running, span third-party APIs, or require high availability and scalability (e.g., e-commerce checkout: Order $\rightarrow$ Payment $\rightarrow$ Inventory $\rightarrow$ Shipping).


----
#### [[2PC - System Design Patterns - Flashcards|Link to flashcards]]



---
### References:

