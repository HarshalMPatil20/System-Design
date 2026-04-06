

🧠 1. Synchronization — The Big Picture
=======================================

When multiple threads/processes run:

👉 Problems:

*   *Race condition* : Multiple threads modify shared data → unpredictable results
*   *Data inconsistency* : Different threads see different values
*   *Deadlocks* : Threads waiting forever due to circular dependency
*   *Starvation* : One thread never gets CPU time 

👉 Solution:

```
Synchronization Mechanisms:
 ├── Locks / Mutex
 ├── Semaphores
 ├── Monitors
 ├── Condition Variables
 ├── Atomic Operations
```

* * *

🔐 2. Locks / Mutex (Mutual Exclusion)
======================================

🔹 What
-------
Ensures **only one thread enters critical section**

🔹 Types
--------

### 1\. Binary Lock (Mutex)

*   Only 1 thread allowed

### 2\. Reentrant Lock

*   Same thread can acquire multiple times
*  Prevents deadlock when a thread needs same lock again
*   Example: Java `ReentrantLock`
*  Used in recursive functions

### 3\. Spinlock

*   Keeps checking (busy wait)
*  No context switch → faster if lock held briefly
* Not efficient if lock held long
*   Used in **low-latency systems**

* * *

💻 Java Example
---------------

``` java
import java.util.concurrent.locks.ReentrantLock;

ReentrantLock lock = new ReentrantLock();

lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}
```

* * *

🔢 3. Semaphores (Generalized Locks)
====================================

🔹 What
-------
Controls **how many threads can access resource**

🔹 Types
--------
### 1\. Binary Semaphore

→ Same as mutex

### 2\. Counting Semaphore

→ Allows N threads

* * *

💻 Java Example
---------------

```java
Semaphore sem = new Semaphore(3);

sem.acquire();
try {
    // use resource
} finally {
    sem.release();
}
```

* * *

🧩 4. Monitors (High-Level Locking)
===================================

🔹 What
-------
- High-level synchronization construct 
*   Combines:
    *   *Lock + Condition variables*
*   Built into languages like Java

💻 Example
----------

a synchronized block in Java is essentially a monitor:

```java
synchronized(obj) {
    // critical section
    // automatically releases lock when done
}
```

* * *

🔁 5. Condition Variables
=========================

🔹 What
-------
Allows threads to:
*   *Wait for a condition*
*  *Be notified when condition changes*

💻 Java Example
---------------

```java
synchronized(obj) {
    obj.wait();   // release lock and wait
    obj.notify(); // wake up thread
}
```

* * *

⚡ 6. Atomic Operations
======================

🔹 What
-------

Operations that are **indivisible**. 
No other thread can see intermediate state.

👉 No locking required

💻 Example
----------

```java
// Atomic Operations
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // atomically increments and returns new value
```

* * *

💥 7. Deadlocks (FULL DETAIL)
=============================

🔹 Definition
-------------
Threads waiting forever due to **circular dependency**

* * *

🔹 4 Necessary Conditions (MUST KNOW)
-------------------------------------

1.  **Mutual Exclusion**
2.  **Hold and Wait**
3.  **No Preemption**
4.  **Circular Wait**

* * *

🔹 Types of Deadlocks
---------------------

*   *Thread-level deadlock*
*   *Process-level deadlock*
*   *Distributed deadlock (microservices 💀)*

* * *

🔹 Prevention Techniques
------------------------

### 1\. Lock Ordering ✅ (Best)

Always acquire locks in same order

### 2\. Avoid Hold & Wait

Acquire all locks at once

### 3\. Timeout / TryLock

Avoid infinite waiting

### 4\. Resource Hierarchy

* * *

🔹 Detection & Recovery
-----------------------

*   OS detects cycle (Wait-for graph)
*   Kill process / rollback transaction

* * *

⚠️ 8. Other Concurrency Problems
================================

🔹 1. Race Condition
--------------------
Multiple threads modify shared data

* * *

🔹 2. Starvation
----------------
One thread never gets CPU

* * *

🔹 3. Livelock
--------------
Threads keep changing state but no progress

* * *

🔄 9. Producer-Consumer Problem (Classic)
=========================================

👉 Uses:

*   Semaphore + Condition Variables

* * *

💻 Example Logic
----------------

```java
Producer → adds item
Consumer → removes item

Semaphore:
- empty slots
- full slots
```

* * *

🏗️ 10. System Design Mapping
=============================

🔹 Locks
--------
*   DB row locking
*   Critical sections

* * *

🔹 Semaphores
-------------
*   Connection pools
*   Rate limiting

* * *

🔹 Deadlocks
------------
*   DB transactions
*   Microservice calls

* * *

🔹 Real Tech
------------
*   Java → `ReentrantLock`, `Semaphore`
*   Databases → Row locks, MVCC
*   Distributed → Apache Kafka (avoids blocking)

* * *

⚖️ 11. Lock vs Semaphore vs Monitor
===================================

| Feature         | Lock 🔐 | Semaphore 🔢   | Monitor 🧩      |
| --------------- | ------- | -------------- | --------------- |
| Threads allowed | *1*     | *N*            | *1*             |
| Complexity      | Medium  | Medium         | Easy            |
| Use case        | Safety  | Resource limit | High-level sync |

* * *

🔥 Final Mental Model
=====================

*   Lock → **1 entry**
*   Semaphore → **N entries**
*   Monitor → **smart lock**
*   Deadlock → **everyone stuck**
*   Atomic → **no lock needed**