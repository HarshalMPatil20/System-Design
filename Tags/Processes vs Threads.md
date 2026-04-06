### 🔹 Process

A **process** is an independent program in execution.

- Has its **own memory space** (separate address space)
- More **heavyweight**
- Communication between processes (IPC) is **slower**
- If one process crashes, others are usually **not affected**
- Example: Running Chrome and VS Code at the same time → two processes

### 🔹 Thread

A **thread** is a smaller unit of execution inside a process.

- Shares the **same memory space** with other threads in the same process
- More **lightweight**
- Communication is **faster** (shared memory)
- If one thread crashes, it can affect the whole process
- Example: Multiple tabs in a browser can be handled by threads

| Feature           | Process      | Thread                   |
| ----------------- | ------------ | ------------------------ |
| **Memory**        | *Separate*   | Shared within process    |
| **Overhead**      | *High*       | Low                      |
| **Communication** | Slower (IPC) | *Faster (shared memory)* |
| **Isolation**     | *Strong*     | Weak                     |
| **Creation Time** | Slower       | *Faster*                 |
![[Pasted image 20260406004124.png|586]]

## 🔹 Java Example (Process vs Thread)

### ✅ Thread Example

```java
class MyThread extends Thread {  
    public void run() {  
        System.out.println("Thread is running: " + Thread.currentThread().getId());  
    }  
}  
  
public class Main {  
    public static void main(String[] args) {  
        MyThread t1 = new MyThread();  
        MyThread t2 = new MyThread();  
  
        t1.start();  
        t2.start();  
    }  
}
```



👉 Output: Multiple threads running **inside same process**

---

### ✅ Process Example (Java)

```java
import java.io.IOException;  
  
public class Main {  
    public static void main(String[] args) throws IOException {  
        Runtime.getRuntime().exec("notepad.exe"); // launches a new process  
    }  
}
```

👉 This starts a **completely new process** (Notepad)



