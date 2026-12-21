
30-10-2026 12:52

Status:

Tags: [[Patterns]] [[System Design]]

---
# Preventing isolation anomaliew with SAGA - System Design Patterns



> [!danger] The "Missing I" in SAGA (ACD)
> Because SAGA commits local database transactions immediately at each step, locks are released early. Before the entire SAGA finishes, intermediate changes are globally visible, leading to three classic concurrency anomalies:
> 1. **Dirty Reads:** Another transaction reads data written by a SAGA that later fails and rolls back via compensation.
> 2. **Lost Updates:** Transaction B overwrites data modified by SAGA A while A is still in progress (or A's compensation overwrites B's valid update).
> 3. **Non-Repeatable / Fuzzy Reads:** Different steps of a transaction see inconsistent snapshots of data because another SAGA modified it mid-flight.

---

## Countermeasure Patterns for SAGA Isolation

To prevent dirty reads and lost updates without resorting to 2PC's database-level locks, you implement **application-level isolation** (often adapted from Chris Richardson's *Microservices Patterns*).

### 1. Semantic Lock (Application-Level Locking)

The most direct way to prevent dirty reads and lost updates on a record.
* **How it works:** Any compensatable transaction sets a state flag on the record it modifies (e.g., `status = PENDING_APPROVAL` or `locked_by_saga_id = 123`) before committing locally.
* **Effect on concurrent reads/writes:** Other transactions checking this record see the flag and either **fail fast**, **ignore the dirty state**, or **wait/retry** until the lock is cleared by the SAGA's final pivot/completion step (which sets `status = ACTIVE`) or compensation step (`status = CANCELLED`).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> APPROVAL_PENDING : 1. Create Order (Semantic Lock)
    APPROVAL_PENDING --> APPROVED : 2a. Payment Success (Unlock)
    APPROVAL_PENDING --> REJECTED : 2b. Payment Failed (Compensate)
    
    note right of APPROVAL_PENDING
        Concurrent transactions see 
        PENDING flag and block/ignore
        to avoid Dirty Reads.
    end note
````

### 2. Reservation / "Pending" Balance Pattern (Quota Isolation)

A specialized form of Semantic Lock used heavily in financial ledgers and inventory systems to avoid reading/spending unconfirmed funds.

  

- **How it works:** Instead of updating `balance = balance - 100` directly (which exposes a dirty balance if the SAGA rolls back), split the state into `total_balance` and `reserved_balance` (or `available_balance`).
    
      
    
- **Execution:**
    
      
    1. **Step 1 (Reserve):** Move `$100` from `available` to `reserved`.
        
    2. **Step 2 (Confirm):** Deduct `$100` from `reserved` and `total`.
        
    3. **Compensate:** Move `$100` from `reserved` back to `available`.
        



### 3. Commutative Updates

Design operations so they can be executed in any order without causing lost updates.

  

- **How it works:** Instead of setting absolute values (`SET balance = 50`), use relative delta operations (`UPDATE account SET balance = balance + 10`).
    
- **Why it helps:** If SAGA A fails and needs to compensate (`balance - 10`) _after_ SAGA B added `+ 50`, the compensation simply subtracts `10` from the current value rather than rolling the entire row back to a stale snapshot and wiping out B's update.
    


### 4. Pessimistic View (Reordering Steps)

Reorder the steps of the SAGA so that the risk of a dirty read happens _after_ the riskiest operations have already succeeded.


- **Concept:** Structure the SAGA into three transaction types:
    
      
    1. **Compensatable Transactions:** Steps that can be rolled back.
        
    2. **Pivot Transaction:** The "point of no return" (if this succeeds, the SAGA is guaranteed to finish).
        
    3. **Retriable Transactions:** Steps after the pivot that are guaranteed to succeed (just retried until they do).
          
        
- **How it works:** If Step A grants credit (exposing a dirty read where a user might spend it) and Step B validates risk, swap them so credit is only granted in the **Retriable** phase after the Pivot succeeds.
    
 


### 5. Reread Value (Optimistic Locking / CAS)

Prevents **Lost Updates** when a SAGA modifies or compensates a record.


- **How it works:** Before applying an update or a compensating transaction, the SAGA rereads the record and verifies its `version` column (Compare-And-Swap).
    
- **Outcome:** If another transaction modified the record while the SAGA was running, the version mismatch triggers an abort/retry or escalates to manual resolution rather than silently overwriting the concurrent change.
    
Example:
When `A3` fails and Saga A tries to undo `A2`, Saga A checks if the record is still at `version = 2` (the version `A2` left it at).

- **What happens:** It sees `version = 3` (modified by `B2`).
    
- **Result:** It prevents `Compensate A2` from blindly resetting the value to `100` (which would erase `B2`'s update).
    
- **The Catch:** It **detects** the collision after the fact, forcing `Compensate A2` to abort or escalate to manual intervention/custom merge logic. **It does not prevent `B2` from executing.**
  


### 6. Version File (Operation Log / Command Buffering)

Used when out-of-order asynchronous events might collide.

- **How it works:** Record all incoming operations on an aggregate in a log so they can be reordered cleanly.
    
- **Example:** If a `CancelOrder` request arrives _before_ the `AuthorizeCard` request finishes processing at the payment gateway, the Payment Service records the cancellation intent. When the card authorization completes, the service immediately notices the recorded cancellation and triggers the refund without exposing an active charge.
    

## Summary: When Dirty Reads Justify 2PC Over SAGA

|**Scenario**|**Preferred Pattern**|**Why?**|
|---|---|---|
|**External consumers cannot be modified to respect Semantic Locks**|**2PC**|Legacy or 3rd-party readers querying the DB directly will read dirty states unless blocked at the DB engine level.|
|**High-contention multi-row financial invariants**|**2PC** (or Single DB)|Maintaining complex cross-table invariants via Semantic Locks requires leaking orchestration state into domain entities.|
|**Microservices with full domain encapsulation**|**SAGA + Semantic Lock / Reservation**|Because external services only read data via APIs, your service can easily filter out `PENDING` records or expose only `available_balance`.|


----
#### [[Preventing isolation anomaliew with SAGA - System Design Patterns - Flashcards|Link to flashcards]]



---
### References:

