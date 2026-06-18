# 🖥️ Operating Systems — Interview Prep

> Theory prep for Om Patel. Tied to your Java/Spring Boot work where useful (threads, concurrency).

---

## 1. What does an OS do?

The **Operating System** is the software layer between **your programs** and the **hardware**. It's the manager that hands out CPU, memory, disk, and devices so apps don't fight over them.

```
   ┌─────────────────────────────────────┐
   │   Applications (Spring Boot, browser)│
   ├─────────────────────────────────────┤
   │            Operating System          │  ← manages everything below
   │  CPU sched | memory | files | I/O    │
   ├─────────────────────────────────────┤
   │   Hardware (CPU, RAM, Disk, Devices) │
   └─────────────────────────────────────┘
```

Main jobs:
- **Process management** — create, schedule, terminate processes.
- **Memory management** — allocate/free RAM, virtual memory.
- **File system** — store & organize files.
- **I/O & device management** — talk to disk, network, keyboard via drivers.
- **Security & access control** — users, permissions.

---

## 2. Process vs Thread ⭐

A **process** is a running program with its **own memory space**. A **thread** is a lightweight unit of execution **inside** a process that **shares** that memory.

> Analogy: A process is a **house** (its own land, address, utilities). Threads are **people living in the house** — they share the kitchen and rooms (memory), but each does its own tasks.

| | **Process** | **Thread** |
|---|---|---|
| Memory | Own separate address space | Shares process memory |
| Creation cost | Heavy (slow) | Light (fast) |
| Communication | IPC (pipes, sockets) — slower | Shared variables — fast |
| Crash impact | One crash doesn't kill others | A bad thread can crash the whole process |
| Context switch | Expensive | Cheaper |
| Example | Each Chrome tab (separate process) | Worker threads in a Spring Boot request pool |

```
PROCESS
┌───────────────────────────────────┐
│  Code | Globals | Heap (shared)    │
│  ┌─────────┐  ┌─────────┐          │
│  │Thread 1 │  │Thread 2 │  each has│
│  │ stack   │  │ stack   │  its own │
│  │ regs/PC │  │ regs/PC │  stack & │
│  └─────────┘  └─────────┘  registers│
└───────────────────────────────────┘
```

> 💼 In Java: a `Thread` (or tasks in a thread pool / `@Async`) all run inside one JVM **process**, sharing heap objects. That's why you need synchronization when threads touch shared state.

🎤 **Q: Why are threads faster to create than processes?** They share the parent's memory, so no new address space, page tables, or resource copies are needed.

---

## 3. Process States & Lifecycle

```
        ┌─────┐  admitted   ┌───────┐  scheduler dispatch  ┌─────────┐
        │ NEW │────────────►│ READY │────────────────────►│ RUNNING │
        └─────┘             └───────┘◄────────────────┐    └────┬────┘
                                 ▲   interrupt          │        │ exit
                                 │   (time slice over)  │        ▼
                                 │                       │   ┌────────────┐
                       I/O done  │                       │   │ TERMINATED │
                                 │                       │   └────────────┘
                            ┌──────────┐  needs I/O / wait│
                            │ WAITING  │◄─────────────────┘
                            │ (BLOCKED)│
                            └──────────┘
```

- **New:** being created.
- **Ready:** waiting for the CPU.
- **Running:** executing on the CPU.
- **Waiting/Blocked:** waiting for I/O or an event.
- **Terminated:** finished.

The **Process Control Block (PCB)** stores each process's state, program counter, registers, memory info — the OS uses it to resume a process later.

---

## 4. Context Switching

A **context switch** = the CPU saving the state of one process/thread and loading another's, so it can switch who runs.

```
   Running P1 ──► [save P1's registers/PC to PCB] ──► [load P2's state] ──► Running P2
                         (overhead — pure cost, no useful work)
```

Why it matters: switches let many tasks share one CPU (multitasking), but each switch costs time. Too many switches = **overhead**. This is why thread pools reuse threads instead of constantly creating/destroying them.

🎤 **Q: Is context switching free?** No — it's pure overhead (saving/restoring state, cache misses). Excessive switching hurts performance.

---

## 5. CPU Scheduling Algorithms

The **scheduler** decides which ready process runs next. Key terms: **burst time** (CPU time needed), **waiting time**, **turnaround time** (finish − arrival), **response time**.

> **Preemptive** = OS can interrupt a running process (Round Robin, Priority-preemptive, SRTF).
> **Non-preemptive** = process runs until it finishes or blocks (FCFS, basic SJF).

### Example processes (arrival = 0)
| Process | Burst |
|---------|-------|
| P1      | 5     |
| P2      | 3     |
| P3      | 8     |

### FCFS (First-Come, First-Served) — non-preemptive
Runs in arrival order. Simple but suffers **convoy effect** (a long job delays everyone).
```
| P1      | P2   | P3           |
0         5      8              16
Wait: P1=0, P2=5, P3=8  → avg = 4.33
```

### SJF (Shortest Job First) — pick smallest burst
Minimizes average waiting time, but can **starve** long jobs. (SRTF = preemptive version.)
```
| P2   | P1      | P3           |
0      3         8              16
Wait: P2=0, P1=3, P3=8  → avg = 3.67  (better than FCFS)
```

### Round Robin (RR) — time quantum (e.g. q=2) — preemptive
Each process gets a fixed slice, then goes to the back of the queue. Great for **responsiveness/fairness** (interactive systems).
```
|P1|P2|P3|P1|P2|P3|P1|P3|P3|  (q=2)
0  2  4  6  8 10 11 13 15 16
```
Small quantum = more responsive but more context-switch overhead.

### Priority Scheduling — highest priority first
Each process has a priority; can be preemptive. Risk: **starvation** of low-priority jobs → fixed with **aging** (boost priority over time).

| Algorithm   | Preemptive? | Pros | Cons |
|-------------|-------------|------|------|
| FCFS        | No  | Simple, fair order | Convoy effect |
| SJF / SRTF  | SRTF yes | Min avg wait | Starvation; need to know burst |
| Round Robin | Yes | Fair, responsive | Overhead if quantum too small |
| Priority    | Either | Important jobs first | Starvation (use aging) |

🎤 **Q: Which scheduler avoids starvation best?** Round Robin (everyone gets a turn); aging fixes starvation in priority/SJF.

---

## 6. Concurrency: Race Conditions & Critical Section

**Race condition:** two threads access shared data at the same time and the **result depends on timing** → bugs.

```
counter = 0; two threads each do counter++ (read, add, write)
  T1 reads 0 ─┐
  T2 reads 0 ─┘   both write 1  ──►  final = 1  (should be 2!)  ← LOST UPDATE
```

**Critical section:** the code that touches shared data. Only **one** thread should be inside at a time. Requirements for a correct solution:
1. **Mutual exclusion** — only one in the critical section.
2. **Progress** — if no one's inside, a waiting thread can enter.
3. **Bounded waiting** — no thread waits forever.

> 💼 In Java this is `synchronized`, `ReentrantLock`, or `AtomicInteger` — they protect the critical section so `counter++` is safe.

### Mutex vs Semaphore
| | **Mutex** | **Semaphore** |
|---|---|---|
| Meaning | A lock — 1 owner at a time | A counter allowing N concurrent accesses |
| Value | Locked / unlocked (binary) | Integer (0..N) |
| Ownership | Only the locker can unlock | Any thread can signal |
| Use | Protect one critical section | Limit access to N resources / signaling |

```
Mutex:  lock() ... critical section ... unlock()      (1 at a time)
Semaphore(3):  3 threads may proceed; 4th waits until one releases
```

🎤 **Q: Mutex vs binary semaphore?** A mutex has ownership (only the locking thread unlocks); a binary semaphore is just a 0/1 signal anyone can change.

---

## 7. Deadlock — 4 Coffman Conditions

A **deadlock** is when processes wait on each other forever. All **four** conditions must hold simultaneously:

```
1. Mutual Exclusion   — resource held in non-shareable mode
2. Hold and Wait      — holds one resource, waits for another
3. No Preemption      — can't forcibly take a resource away
4. Circular Wait      — P1→P2→P3→P1 chain of waiting
```
```
   P1 ── holds R1, wants R2 ──► P2 ── holds R2, wants R1 ──► back to P1
   = circular wait = DEADLOCK
```

### Handling strategies
| Strategy | Idea |
|----------|------|
| **Prevention** | Break one Coffman condition (e.g. force a global lock order to kill circular wait; request all resources upfront to kill hold-and-wait). |
| **Avoidance** | Grant a request only if the system stays in a **safe state** → **Banker's Algorithm**. |
| **Detection & Recovery** | Let deadlocks happen, detect via wait-for graph, then kill/rollback a process. |
| **Ignore (Ostrich)** | Pretend it won't happen — common in general-purpose OSes (rare event). |

**Banker's Algorithm (idea):** like a banker lending money — before granting resources, it checks that even in the worst case every process can still finish (a "safe sequence" exists). If granting would risk no safe sequence, it makes the process wait.

🎤 **Q: How do you prevent deadlock simply?** Acquire locks in a consistent global order — this removes circular wait. (You'd apply this if multiple DB locks were involved.)

---

## 8. Inter-Process Communication (IPC)

Processes have separate memory, so they need explicit channels to talk:

| Mechanism | How |
|-----------|-----|
| **Pipes** | One-way byte stream between related processes |
| **Named pipes (FIFO)** | Like pipes but between unrelated processes |
| **Message queues** | Send/receive discrete messages |
| **Shared memory** | A common memory region — fastest, needs synchronization |
| **Sockets** | Network/local communication (also across machines) |
| **Signals** | Async notifications (e.g. kill, interrupt) |

```
Shared memory:  P1 ─writes─► [ common RAM region ] ◄─reads─ P2   (fast, but must sync)
Message passing: P1 ─send─► [ queue ] ─receive─► P2              (safer, OS-mediated)
```

🎤 **Q: Fastest IPC?** Shared memory (no copying through the kernel) — but you must synchronize access.

---

## 9. Memory Management

The OS gives each process the **illusion** of its own large, continuous memory, while really managing limited physical RAM.

### Paging
Split memory into fixed-size **pages** (logical) and **frames** (physical). A **page table** maps page → frame. No need for contiguous physical memory.
```
Logical address → [ page number | offset ] → page table → frame number → physical address
```
- ✅ Solves external fragmentation.
- ❌ Causes some **internal fragmentation** (last page may be partly empty).

### Segmentation
Split memory by **logical units** (code, stack, heap) of **variable size**. Address = (segment, offset). Matches the program's structure but causes **external fragmentation**.

### Virtual Memory
Lets a program use **more memory than physically available** by keeping only the active parts in RAM and the rest on disk (swap). Backed by **demand paging**.

```
   Virtual address space (big)
        │  mapped via page table
        ▼
   RAM (frames) + Disk (swap) ← inactive pages live here
```

### Demand Paging & Page Faults
Pages are loaded **only when accessed**. When a process touches a page not in RAM → **page fault** → OS fetches it from disk into a frame.
```
Access page → in RAM? ──yes──► use it
                       └─no──► PAGE FAULT ─► load from disk ─► retry
```

### Thrashing
If RAM is too small for the active working set, the system spends **more time swapping pages than running** → CPU usage drops, everything crawls. Fix: reduce multiprogramming, add RAM, use **working-set model**.

```
CPU
util ▲       ___
     │      /   \  ← peak
     │     /     \____
     │    /            thrashing (falls off a cliff)
     └──────────────────────► degree of multiprogramming
```

🎤 **Q: What is a page fault?** A trap when a process accesses a page not currently in RAM; the OS loads it from disk.

---

## 10. Page Replacement Algorithms

When RAM is full and a new page is needed, the OS must **evict** one. Goal: minimize future page faults.

> Reference string: `7 0 1 2 0 3 0 4`, with **3 frames**.

### FIFO — evict the oldest loaded page
Simple but can suffer **Belady's anomaly** (more frames → more faults, counter-intuitively).

### LRU (Least Recently Used) — evict the page unused for the longest time
Approximates Optimal well; common in practice. Needs tracking of usage.

### Optimal (OPT) — evict the page not needed for the longest in the future
Best possible (fewest faults) but **impossible to implement** (needs the future) — used as a benchmark.

```
Reference: 7 0 1 2 0 3 0 4   (3 frames)

LRU walk:
7 → [7]            fault
0 → [7 0]          fault
1 → [7 0 1]        fault
2 → [0 1 2]        fault (evict 7, least recently used)
0 → [0 1 2]        hit
3 → [0 2 3]        fault (evict 1)
0 → [0 2 3]        hit
4 → [0 3 4]        fault (evict 2)
```

| Algorithm | Idea | Note |
|-----------|------|------|
| FIFO | Oldest out | Simple; Belady's anomaly |
| LRU  | Least recently used out | Good, needs usage tracking |
| Optimal | Farthest future use out | Theoretical best |

🎤 **Q: Why isn't Optimal used in practice?** It requires knowing future references, which is impossible; LRU approximates it.

---

## 11. Fragmentation — Internal vs External

| | **Internal** | **External** |
|---|---|---|
| What | Wasted space **inside** an allocated block | Free space **scattered** in small gaps between blocks |
| Cause | Fixed-size allocation bigger than needed | Variable-size allocation/free over time |
| Example | 4KB page holds 3KB of data → 1KB wasted | Enough total free RAM, but not contiguous |
| Fix | Smaller blocks | Compaction; **paging** avoids it |

```
Internal:  [■■■□] ← □ wasted inside block
External:  [■■]   [■■]   ← free gaps too small to reuse, scattered
```

🎤 **Q: How does paging help fragmentation?** It eliminates external fragmentation since any free frame can hold any page (no need for contiguous memory).

---

## 12. User Mode vs Kernel Mode

The CPU runs in two privilege levels to protect the system:

| | **User Mode** | **Kernel Mode** |
|---|---|---|
| Privilege | Restricted | Full hardware access |
| Runs | Application code | OS core code |
| On illegal op | Trap to OS | Can do anything |

When an app needs a privileged operation (read a file, network I/O), it makes a **system call**, which switches to kernel mode, does the work, then returns.

```
   App (user mode) ── system call ──► [ switch to kernel mode ] ──► OS does I/O
                  ◄── result ────────  [ switch back to user mode ]
```

🎤 **Q: Why two modes?** Isolation & safety — buggy/malicious apps can't directly touch hardware or other processes' memory.

---

## 13. Multithreading Benefits & Java Threads

**Benefits of multithreading:**
- **Responsiveness** — UI/server stays responsive while one thread waits on I/O.
- **Resource sharing** — threads share memory (cheap communication).
- **Parallelism** — multiple cores run threads truly simultaneously.
- **Throughput** — handle many requests concurrently (web servers).

```
Single thread:  [req1 ............][req2 ............]  (serial, slow)
Multithread:    [req1 .....]
                [req2 .....]   handled concurrently → higher throughput
```

> 💼 **Java mapping:**
> - A Java app runs in **one JVM process**; you spawn threads via `Thread`, `Runnable`, `ExecutorService`/thread pools, or `@Async` in Spring.
> - Spring Boot's server (Tomcat) uses a **thread pool** — each incoming HTTP request is handled by a worker thread. That's concurrency in action.
> - Shared objects (the heap) need synchronization (`synchronized`, `ReentrantLock`, `volatile`, `Atomic*`, concurrent collections) to avoid race conditions.
> - The JVM also runs background threads (e.g. **Garbage Collector**) you don't manage directly.

🎤 **Q: Concurrency vs parallelism?** Concurrency = dealing with many tasks (interleaved, maybe one core). Parallelism = literally running tasks at the same time (multiple cores).

---

## ⚡ Rapid-Fire Q&A

1. **What is an OS?** Software managing hardware resources and providing services to programs.
2. **Process vs thread?** Process has its own memory; threads share the process's memory.
3. **Why are threads lightweight?** They share memory, so no new address space is created.
4. **Process states?** New, Ready, Running, Waiting/Blocked, Terminated.
5. **What is a PCB?** Process Control Block — stores a process's state, registers, memory info.
6. **What is a context switch?** Saving one process's state and loading another's to share the CPU.
7. **Is context switching free?** No — it's overhead with no useful work.
8. **Preemptive vs non-preemptive scheduling?** Preemptive can interrupt running processes; non-preemptive can't.
9. **FCFS drawback?** Convoy effect — a long job delays everyone.
10. **SJF drawback?** Starvation of long jobs; needs burst time known in advance.
11. **Round Robin good for?** Fairness and responsiveness in interactive systems.
12. **What is starvation?** A process never getting CPU; fixed by aging.
13. **What is a race condition?** Outcome depends on thread timing over shared data.
14. **Critical section?** Code accessing shared data; only one thread allowed at a time.
15. **Mutex vs semaphore?** Mutex = owned lock (1 at a time); semaphore = counter allowing N.
16. **Four Coffman conditions?** Mutual exclusion, hold-and-wait, no preemption, circular wait.
17. **Simplest deadlock prevention?** Consistent global lock ordering (breaks circular wait).
18. **Banker's algorithm?** Deadlock avoidance — grants only if a safe state remains.
19. **Fastest IPC?** Shared memory (needs synchronization).
20. **What is paging?** Mapping fixed-size logical pages to physical frames via a page table.
21. **Paging vs segmentation?** Paging = fixed-size pages; segmentation = variable logical segments.
22. **What is virtual memory?** Using disk to extend RAM so programs use more memory than physically available.
23. **What is a page fault?** Accessing a page not in RAM; OS loads it from disk.
24. **What is thrashing?** Excessive paging where the system swaps more than it computes.
25. **FIFO vs LRU vs Optimal?** Oldest out / least-recently-used out / farthest-future out (best, theoretical).
26. **Belady's anomaly?** More frames causing more page faults under FIFO.
27. **Internal vs external fragmentation?** Wasted space inside a block vs scattered free gaps between blocks.
28. **How does paging reduce fragmentation?** Removes external fragmentation (any frame fits any page).
29. **User vs kernel mode?** Restricted app mode vs full-privilege OS mode; switched via system calls.
30. **What is a system call?** A request from a user program for an OS/kernel service.
31. **Concurrency vs parallelism?** Interleaving many tasks vs running them literally at once.
32. **How does Java do multithreading?** Threads/ExecutorService inside one JVM process sharing the heap; needs synchronization.
