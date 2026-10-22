# 💻 Operating System: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 6):** Process vs Thread, Process States · CPU Scheduling (FCFS, SJF, RR, Priority) · Process Synchronization, Semaphore, Mutex · Deadlock · Paging, Segmentation, Virtual Memory · Page Replacement (FIFO, LRU, Optimal) · Fragmentation · Disk Scheduling, File Systems
> (Reference texts: Silberschatz, Galvin & Gagne *Operating System Concepts*; Tanenbaum *Modern Operating Systems*; Stallings *Operating Systems: Internals and Design Principles*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. OS Basics, Process, Thread](#a1-os-basics-process-thread)
  - [A2. CPU Scheduling](#a2-cpu-scheduling)
  - [A3. Synchronization, Semaphore, Mutex](#a3-synchronization-semaphore-mutex)
  - [A4. Deadlock](#a4-deadlock)
  - [A5. Memory Management: Paging, Segmentation, Virtual Memory](#a5-memory-management-paging-segmentation-virtual-memory)
  - [A6. Disk Scheduling and File Systems](#a6-disk-scheduling-and-file-systems)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. OS Basics, Process, Thread

**1.** ⭐ The core part of the OS that stays in memory and manages resources is the:
- (a) Shell
- (b) Kernel
- (c) Compiler
- (d) BIOS

<details><summary>Answer</summary>

**(b) Kernel.** The shell is the command interpreter (user interface to the kernel).
</details>

**2.** ⭐ A program in execution is called a:
- (a) Thread
- (b) Process
- (c) File
- (d) Job queue

<details><summary>Answer</summary>

**(b) Process:** an active entity (program = passive). It has code (text), data, heap, stack, and a **PCB**.
</details>

**3.** ⭐ Which is NOT stored in the Process Control Block (PCB)?
- (a) Program counter
- (b) Process state
- (c) CPU registers
- (d) Source code of the program

<details><summary>Answer</summary>

**(d) Source code.** PCB: PID, state, PC, registers, scheduling info (priority), memory-management info (page table), accounting info, I/O status (open files).
</details>

**4.** ⭐ A process moves from Running to Ready when:
- (a) It requests I/O
- (b) Its time quantum expires (interrupt)
- (c) It terminates
- (d) I/O completes

<details><summary>Answer</summary>

**(b) Interrupt / time-slice expiry** (preemption). Running → Waiting on I/O request; Waiting → Ready on I/O completion; Ready → Running on dispatch.
</details>

**5.** A process that has finished but whose parent has not yet called `wait()` is a:
- (a) Orphan process
- (b) Zombie process
- (c) Daemon
- (d) Blocked process

<details><summary>Answer</summary>

**(b) Zombie** (entry stays in the process table). **Orphan** = parent terminated first; adopted by `init`/`systemd`.
</details>

**6.** ⭐ Threads of the same process share:
- (a) Stack and registers
- (b) Code, data and open files
- (c) Program counter
- (d) Nothing

<details><summary>Answer</summary>

**(b) Code, data (globals), heap, open files.** Each thread has its own **stack, registers, PC, thread ID**.
</details>

**7.** The time taken to save the state of one process and load another is:
- (a) Turnaround time
- (b) Context switch time (pure overhead)
- (c) Burst time
- (d) Seek time

<details><summary>Answer</summary>

**(b) Context switch.** Thread switches are cheaper than process switches (no address-space change).
</details>

**8.** 🧮 How many processes exist after the following code runs (including the original)?
```c
fork(); fork(); fork();
```
- (a) 3
- (b) 6
- (c) 8
- (d) 7

<details><summary>Answer</summary>

**(c) 8 = 2³.** n `fork()` calls in sequence → 2ⁿ processes (2ⁿ − 1 children).
</details>

**9.** The long-term scheduler controls:
- (a) Which ready process gets the CPU
- (b) The degree of multiprogramming
- (c) Swapping only
- (d) Disk scheduling

<details><summary>Answer</summary>

**(b) Degree of multiprogramming** (admits jobs into memory). Short-term (CPU scheduler) picks the next ready process. Medium-term handles swapping.
</details>

**10.** Switching from user mode to kernel mode is triggered by a:
- (a) Function call
- (b) System call / interrupt / trap
- (c) Loop
- (d) Variable assignment

<details><summary>Answer</summary>

**(b) System call, interrupt or exception (trap).** Mode bit: 0 = kernel, 1 = user.
</details>

**11.** Which kind of OS must respond within a strict deadline (e.g. airbag controller)?
- (a) Batch OS
- (b) Time-sharing OS
- (c) Hard real-time OS
- (d) Distributed OS

<details><summary>Answer</summary>

**(c) Hard real-time OS:** missing a deadline is a failure. Soft real-time (e.g. multimedia) tolerates occasional misses.
</details>

## A2. CPU Scheduling

**12.** ⭐ Which scheduling algorithm gives the minimum average waiting time?
- (a) FCFS
- (b) SJF
- (c) Round Robin
- (d) Priority

<details><summary>Answer</summary>

**(b) SJF** (provably optimal for average waiting time; preemptive version = SRTF). Problem: burst lengths must be predicted (exponential averaging).
</details>

**13.** ⭐ The convoy effect is associated with:
- (a) Round Robin
- (b) FCFS
- (c) SRTF
- (d) Multilevel queue

<details><summary>Answer</summary>

**(b) FCFS:** short processes stuck behind one long CPU-bound process.
</details>

**14.** ⭐ Starvation in priority scheduling is solved by:
- (a) Aging
- (b) Paging
- (c) Swapping
- (d) Thrashing

<details><summary>Answer</summary>

**(a) Aging:** gradually increase the priority of waiting processes.
</details>

**15.** If the time quantum in Round Robin is very large, RR behaves like:
- (a) SJF
- (b) FCFS
- (c) Priority
- (d) LIFO

<details><summary>Answer</summary>

**(b) FCFS.** Very small quantum → too many context switches (processor sharing).
</details>

**16.** ⭐ Turnaround time equals:
- (a) Completion time − Arrival time
- (b) Burst time − Waiting time
- (c) Completion time − Burst time
- (d) Arrival time + Burst time

<details><summary>Answer</summary>

**(a) TAT = CT − AT.** Waiting time **WT = TAT − BT**. Response time = first time on CPU − AT.
</details>

**17.** Which of these is non-preemptive by nature?
- (a) Round Robin
- (b) SRTF
- (c) FCFS
- (d) Multilevel feedback queue

<details><summary>Answer</summary>

**(c) FCFS.** SJF and Priority can be either; RR and SRTF are preemptive.
</details>

**18.** 🧮 Processes P1, P2, P3 arrive at time 0 with bursts 24, 3, 3 (in that order). Average waiting time under FCFS is:
- (a) 3
- (b) 17
- (c) 13
- (d) 10

<details><summary>Answer</summary>

**(b) 17:** WT = 0, 24, 27 → 51/3 = 17. If order were P2, P3, P1: WT = 0, 3, 6 → **3** (shows convoy effect).
</details>

**19.** The module that gives CPU control to the process selected by the short-term scheduler is the:
- (a) Loader
- (b) Dispatcher
- (c) Linker
- (d) Swapper

<details><summary>Answer</summary>

**(b) Dispatcher** (context switch, switch to user mode, jump to PC). Its delay is **dispatch latency**.
</details>

## A3. Synchronization, Semaphore, Mutex

**20.** ⭐ A situation where the outcome depends on the order of execution of concurrent processes accessing shared data is a:
- (a) Deadlock
- (b) Race condition
- (c) Starvation
- (d) Thrashing

<details><summary>Answer</summary>

**(b) Race condition.** Prevented by protecting the **critical section**.
</details>

**21.** ⭐ The three requirements for a critical-section solution are:
- (a) Mutual exclusion, progress, bounded waiting
- (b) Mutual exclusion, hold and wait, no preemption
- (c) Atomicity, consistency, isolation
- (d) Paging, segmentation, swapping

<details><summary>Answer</summary>

**(a)** Mutual exclusion, Progress, Bounded waiting. (Option b is part of the deadlock conditions.)
</details>

**22.** ⭐ The semaphore operations `wait()` and `signal()` are also known as:
- (a) V and P
- (b) P and V
- (c) Lock and key
- (d) Up and fork

<details><summary>Answer</summary>

**(b) P (proberen, wait/down) and V (verhogen, signal/up)** by Dijkstra. Both must execute **atomically**.
</details>

**23.** 🧮 A counting semaphore S is initialized to 7. Then 20 P (wait) and 15 V (signal) operations are performed. The final value is:
- (a) 2
- (b) 12
- (c) 7
- (d) −2

<details><summary>Answer</summary>

**(a) 2:** 7 − 20 + 15 = 2.
</details>

**24.** ⭐ Mutex vs binary semaphore: the key difference is:
- (a) A mutex can be released only by the thread that acquired it (ownership)
- (b) A binary semaphore has three values
- (c) A mutex counts resources
- (d) No difference at all

<details><summary>Answer</summary>

**(a) Ownership.** A semaphore can be signalled by any process (used for signalling/ordering). Counting semaphore manages N identical resources.
</details>

**25.** Peterson's solution works for:
- (a) Any number of processes
- (b) Two processes
- (c) Only kernel threads
- (d) Multiprocessors without memory barriers

<details><summary>Answer</summary>

**(b) Two processes**, using `flag[2]` and `turn`. On modern CPUs it needs memory barriers because of instruction reordering.
</details>

**26.** A lock in which a waiting process loops continuously checking the lock is a:
- (a) Monitor
- (b) Spinlock (busy waiting)
- (c) Condition variable
- (d) Pipe

<details><summary>Answer</summary>

**(b) Spinlock.** Good for very short waits on multiprocessors; wastes CPU otherwise.
</details>

**27.** In the bounded-buffer producer-consumer problem with buffer size n, the semaphores are initialized as:
- (a) mutex = 0, empty = 0, full = n
- (b) mutex = 1, empty = n, full = 0
- (c) mutex = 1, empty = 0, full = n
- (d) mutex = n, empty = 1, full = 1

<details><summary>Answer</summary>

**(b) mutex = 1, empty = n, full = 0.**
</details>

**28.** A high-level synchronization construct where only one process can be active inside at a time is a:
- (a) Semaphore
- (b) Monitor
- (c) Pipe
- (d) Socket

<details><summary>Answer</summary>

**(b) Monitor** (e.g. Java `synchronized`). Condition variables (`wait`, `signal`) inside it handle waiting.
</details>

## A4. Deadlock

**29.** ⭐ Which is NOT a necessary condition for deadlock?
- (a) Mutual exclusion
- (b) Hold and wait
- (c) Preemption
- (d) Circular wait

<details><summary>Answer</summary>

**(c) Preemption.** The four Coffman conditions: Mutual exclusion, Hold and wait, **No** preemption, Circular wait. All four must hold simultaneously.
</details>

**30.** ⭐ The Banker's algorithm is used for deadlock:
- (a) Prevention
- (b) Avoidance
- (c) Detection
- (d) Recovery

<details><summary>Answer</summary>

**(b) Avoidance:** grant a request only if the system stays in a **safe state**.
</details>

**31.** A safe state means:
- (a) No process is waiting
- (b) There exists a sequence in which all processes can finish
- (c) Deadlock has occurred
- (d) All resources are free

<details><summary>Answer</summary>

**(b)** A safe sequence exists. Unsafe ≠ deadlocked (unsafe means deadlock is **possible**).
</details>

**32.** 🧮 A system has 3 processes, each needing at most 2 units of a resource type. What is the minimum number of units that guarantees no deadlock?
- (a) 3
- (b) 4
- (c) 5
- (d) 6

<details><summary>Answer</summary>

**(b) 4.** Formula: R ≥ Σ(maxᵢ − 1) + 1 = 3 × (2 − 1) + 1 = 4.
</details>

**33.** Ordering all resource types and requesting them only in increasing order prevents:
- (a) Mutual exclusion
- (b) Hold and wait
- (c) Circular wait
- (d) No preemption

<details><summary>Answer</summary>

**(c) Circular wait.**
</details>

**34.** In a resource-allocation graph with single-instance resources, a cycle means:
- (a) Deadlock may occur
- (b) Deadlock definitely exists
- (c) No deadlock
- (d) Starvation only

<details><summary>Answer</summary>

**(b) Definitely deadlock** (single instance). With multiple instances, a cycle means deadlock is **possible**, not certain.
</details>

**35.** Most general-purpose OSes (Windows, Linux) handle deadlock by:
- (a) Banker's algorithm
- (b) Ignoring it (Ostrich algorithm)
- (c) Wait-die
- (d) Killing all processes

<details><summary>Answer</summary>

**(b) Ostrich algorithm:** deadlocks are rare and prevention is costly.
</details>

## A5. Memory Management: Paging, Segmentation, Virtual Memory

**36.** ⭐ Paging eliminates:
- (a) Internal fragmentation
- (b) External fragmentation
- (c) Both
- (d) Thrashing

<details><summary>Answer</summary>

**(b) External fragmentation.** It can still have internal fragmentation in the last page. **Segmentation** has external but no internal fragmentation.
</details>

**37.** ⭐ The hardware that translates logical to physical addresses is the:
- (a) ALU
- (b) MMU
- (c) DMA
- (d) TLB only

<details><summary>Answer</summary>

**(b) MMU** (Memory Management Unit). The **TLB** is a cache inside it for page-table entries.
</details>

**38.** 🧮 Logical address space = 2³² bytes, page size = 4 KB. Number of pages and offset bits:
- (a) 2²⁰ pages, 12-bit offset
- (b) 2¹² pages, 20-bit offset
- (c) 2³² pages, 0 offset
- (d) 2¹⁶ pages, 16-bit offset

<details><summary>Answer</summary>

**(a)** 4 KB = 2¹² → offset 12 bits; pages = 2³² / 2¹² = 2²⁰.
</details>

**39.** 🧮 Memory access = 100 ns, TLB access = 20 ns, TLB hit ratio = 80%. Effective access time (single-level page table):
- (a) 120 ns
- (b) 140 ns
- (c) 160 ns
- (d) 220 ns

<details><summary>Answer</summary>

**(b) 140 ns:** hit: 20 + 100 = 120; miss: 20 + 100 + 100 = 220. EAT = 0.8 × 120 + 0.2 × 220 = 96 + 44 = 140.
</details>

**40.** ⭐ Thrashing occurs when:
- (a) The CPU is idle because of I/O
- (b) Processes spend more time paging than executing
- (c) The disk is full
- (d) The TLB is too large

<details><summary>Answer</summary>

**(b)** Too many processes, too few frames → high page-fault rate → CPU utilization drops. Fix: working-set model, page-fault-frequency control, reduce multiprogramming.
</details>

**41.** ⭐ Belady's anomaly (more frames → more page faults) can occur in:
- (a) LRU
- (b) Optimal
- (c) FIFO
- (d) All stack algorithms

<details><summary>Answer</summary>

**(c) FIFO.** LRU and Optimal are **stack algorithms** and never suffer from it.
</details>

**42.** Which page-replacement algorithm is optimal but impossible to implement exactly?
- (a) FIFO
- (b) LRU
- (c) OPT (replace the page not used for the longest time in the future)
- (d) Clock

<details><summary>Answer</summary>

**(c) OPT / MIN:** needs future knowledge; used as a benchmark.
</details>

**43.** Loading a page only when it is referenced is called:
- (a) Prepaging
- (b) Demand paging
- (c) Swapping
- (d) Segmentation

<details><summary>Answer</summary>

**(b) Demand paging** (lazy swapper). A reference to a page not in memory causes a **page fault** (trap to OS).
</details>

**44.** ⭐ Which allocation strategy leaves the largest leftover hole?
- (a) First fit
- (b) Best fit
- (c) Worst fit
- (d) Next fit

<details><summary>Answer</summary>

**(c) Worst fit** (allocates the largest hole). Best fit leaves the smallest hole. First fit is usually fastest. External fragmentation fix: **compaction**.
</details>

**45.** Internal fragmentation is:
- (a) Wasted space inside an allocated block
- (b) Free holes between allocated blocks
- (c) A disk error
- (d) Caused only by segmentation

<details><summary>Answer</summary>

**(a)** E.g. process needs 18 KB, gets two 16 KB pages = 32 KB → 14 KB wasted inside.
</details>

## A6. Disk Scheduling and File Systems

**46.** ⭐ Disk access time is the sum of:
- (a) Seek time + rotational latency + transfer time
- (b) Burst time + waiting time
- (c) CPU time + I/O time
- (d) Only seek time

<details><summary>Answer</summary>

**(a).** Seek time usually dominates, so disk scheduling minimizes head movement.
</details>

**47.** ⭐ The disk scheduling algorithm that may cause starvation of far requests is:
- (a) FCFS
- (b) SSTF
- (c) C-SCAN
- (d) SCAN

<details><summary>Answer</summary>

**(b) SSTF** (Shortest Seek Time First), like SJF for disks.
</details>

**48.** The "elevator algorithm" is:
- (a) FCFS
- (b) SCAN
- (c) SSTF
- (d) LOOK only in reverse

<details><summary>Answer</summary>

**(b) SCAN:** head moves to one end serving requests, then reverses. **C-SCAN** returns to the start without serving (more uniform wait). **LOOK/C-LOOK** go only as far as the last request.
</details>

**49.** 🧮 Rotational speed = 6000 RPM. Average rotational latency:
- (a) 10 ms
- (b) 5 ms
- (c) 1 ms
- (d) 6 ms

<details><summary>Answer</summary>

**(b) 5 ms:** one rotation = 60/6000 s = 10 ms; average latency = half a rotation = 5 ms.
</details>

**50.** ⭐ In Unix, file metadata (owner, permissions, block pointers) but NOT the file name is stored in the:
- (a) Directory entry
- (b) Inode
- (c) Superblock
- (d) Boot block

<details><summary>Answer</summary>

**(b) Inode.** The directory maps name → inode number. Superblock stores file-system metadata.
</details>

**51.** Which file allocation method supports direct access without external fragmentation, using an index block?
- (a) Contiguous
- (b) Linked
- (c) Indexed
- (d) FAT only

<details><summary>Answer</summary>

**(c) Indexed.** Contiguous = fast but external fragmentation. Linked = no fragmentation but sequential only (FAT is a linked variant with the table in memory).
</details>

**52.** 🧮 `chmod 754 file` gives the group:
- (a) rwx
- (b) r-x
- (c) r--
- (d) rw-

<details><summary>Answer</summary>

**(b) r-x** (5 = 4 + 1). Owner 7 = rwx, others 4 = r--.
</details>

**53.** Which device-management technique lets the CPU continue while a device transfers a block directly to memory?
- (a) Programmed I/O
- (b) Interrupt-driven I/O per byte
- (c) DMA
- (d) Polling

<details><summary>Answer</summary>

**(c) DMA** (Direct Memory Access); the CPU is interrupted once per block.
</details>

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For scheduling problems, **always draw the Gantt chart**, then make a table with AT, BT, CT, TAT = CT − AT, WT = TAT − BT, and give averages. For page replacement, show the frame contents after every reference and mark faults.

---

### Q1. ⭐⭐⭐ Draw and explain the process state diagram.

```
                admitted        dispatch          exit
   ┌─────┐  ───────────►  ┌───────┐ ────────►  ┌─────────┐ ────────► ┌────────────┐
   │ New │                │ Ready │            │ Running │           │ Terminated │
   └─────┘                └───────┘ ◄────────  └─────────┘           └────────────┘
                              ▲      interrupt /       │
                              │      time-out          │ I/O or event wait
                I/O or event  │                        ▼
                completion    │                  ┌─────────┐
                              └───────────────── │ Waiting │
                                                 └─────────┘
```

| State | Meaning |
|---|---|
| New | Being created (PCB allocated) |
| Ready | In memory, waiting for CPU |
| Running | Instructions executing (one per core) |
| Waiting / Blocked | Waiting for I/O or an event |
| Terminated | Finished; resources being reclaimed |

With swapping, two more states appear: **Ready-suspended** and **Blocked-suspended** (process image on disk).

---

### Q2. ⭐⭐⭐ Differentiate Process and Thread.

| Point | Process | Thread |
|---|---|---|
| Definition | Program in execution | Lightweight unit of execution within a process |
| Address space | Own, separate | Shared with other threads of the process |
| Creation / context switch | Heavy, slow | Light, fast |
| Communication | IPC (pipes, shared memory, messages) | Directly through shared memory |
| Isolation | One crash does not affect others | One thread crash can kill the whole process |
| Own resources | Code, data, heap, files, PCB | Stack, registers, PC, TCB |
| Example | Two browser windows as separate processes | Tabs/rendering/network threads inside one process |

**Multithreading models:** Many-to-One (user threads → one kernel thread; one block blocks all), One-to-One (Linux, Windows), Many-to-Many.

---

### Q3. ⭐⭐⭐ 🧮 CPU scheduling problem: FCFS, SJF (non-preemptive), SRTF, Round Robin (q = 2).

| Process | AT | BT |
|---|---|---|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |
| P4 | 3 | 2 |

**(a) FCFS**
```
| P1 | P2 | P3 | P4 |
0    5    8    9    11
```
| P | CT | TAT | WT |
|---|---|---|---|
| P1 | 5 | 5 | 0 |
| P2 | 8 | 7 | 4 |
| P3 | 9 | 7 | 6 |
| P4 | 11 | 8 | 6 |

Avg TAT = 27/4 = **6.75**, Avg WT = 16/4 = **4.0**

**(b) SJF (non-preemptive):** at t = 5 the ready queue has P2(3), P3(1), P4(2) → P3, P4, P2.
```
| P1 | P3 | P4 | P2 |
0    5    6    8    11
```
| P | CT | TAT | WT |
|---|---|---|---|
| P1 | 5 | 5 | 0 |
| P2 | 11 | 10 | 7 |
| P3 | 6 | 4 | 3 |
| P4 | 8 | 5 | 3 |

Avg TAT = 24/4 = **6.0**, Avg WT = 13/4 = **3.25**

**(c) SRTF (preemptive SJF):**
- t=0: P1 (rem 5). t=1: P2 arrives (3) < P1 rem 4 → P2 runs.
- t=2: P3 arrives (1) < P2 rem 2 → P3 runs, finishes at 3.
- t=3: P4 arrives (2); P2 rem 2, P4 rem 2, P1 rem 4 → tie, pick P2 (earlier arrival) → finishes at 5.
- t=5: P4 (2) → finishes at 7. Then P1 (4) → 11.
```
| P1 | P2 | P3 | P2 | P4 | P1 |
0    1    2    3    5    7    11
```
| P | CT | TAT | WT |
|---|---|---|---|
| P1 | 11 | 11 | 6 |
| P2 | 5 | 4 | 1 |
| P3 | 3 | 1 | 0 |
| P4 | 7 | 4 | 2 |

Avg TAT = 20/4 = **5.0**, Avg WT = 9/4 = **2.25** (best, as expected).

**(d) Round Robin, q = 2** (a newly arriving process joins the queue before the preempted one):
- t=0–2: P1 (rem 3). Arrived by now: P2 (1), P3 (2). Queue: P2, P3, P1
- t=2–4: P2 (rem 1). P4 arrived at 3. Queue: P3, P1, P4, P2
- t=4–5: P3 done (CT 5). Queue: P1, P4, P2
- t=5–7: P1 (rem 1). Queue: P4, P2, P1
- t=7–9: P4 done (CT 9). Queue: P2, P1
- t=9–10: P2 done (CT 10). t=10–11: P1 done (CT 11).
```
| P1 | P2 | P3 | P1 | P4 | P2 | P1 |
0    2    4    5    7    9    10   11
```
| P | CT | TAT | WT |
|---|---|---|---|
| P1 | 11 | 11 | 6 |
| P2 | 10 | 9 | 6 |
| P3 | 5 | 3 | 2 |
| P4 | 9 | 6 | 4 |

Avg TAT = 29/4 = **7.25**, Avg WT = 18/4 = **4.5** (worse averages, but better response time and fairness).

---

### Q4. ⭐⭐⭐ 🧮 Page replacement: reference string 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2 with 3 frames. Find page faults for FIFO, LRU and Optimal.

**FIFO** (replace the oldest loaded page):

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F1 | 7 | 7 | 7 | 2 | 2 | 2 | 2 | 4 | 4 | 4 | 0 | 0 | 0 |
| F2 | | 0 | 0 | 0 | 0 | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 2 |
| F3 | | | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 3 | 3 | 3 | 3 |
| Fault | F | F | F | F | | F | F | F | F | F | F | | |

**FIFO = 10 faults.**

**LRU** (replace the page unused for the longest time in the past):

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F1 | 7 | 7 | 7 | 2 | 2 | 2 | 2 | 4 | 4 | 4 | 0 | 0 | 0 |
| F2 | | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 3 | 3 |
| F3 | | | 1 | 1 | 1 | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 2 |
| Fault | F | F | F | F | | F | | F | F | F | F | | |

**LRU = 9 faults.**

**Optimal** (replace the page whose next use is farthest in the future):

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F1 | 7 | 7 | 7 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| F2 | | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 4 | 0 | 0 | 0 |
| F3 | | | 1 | 1 | 1 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| Fault | F | F | F | F | | F | | F | | | F | | |

**Optimal = 7 faults.**

Ranking: **OPT (7) ≤ LRU (9) ≤ FIFO (10).** Hit ratio for LRU = 4/13 ≈ 30.8%.

---

### Q5. ⭐⭐⭐ 🧮 Banker's algorithm: 5 processes, resources A = 10, B = 5, C = 7.

| Process | Allocation (A B C) | Max (A B C) |
|---|---|---|
| P0 | 0 1 0 | 7 5 3 |
| P1 | 2 0 0 | 3 2 2 |
| P2 | 3 0 2 | 9 0 2 |
| P3 | 2 1 1 | 2 2 2 |
| P4 | 0 0 2 | 4 3 3 |

**(a) Available** = Total − ΣAllocation = (10, 5, 7) − (7, 2, 5) = **(3, 3, 2)**.

**(b) Need = Max − Allocation:**

| Process | Need (A B C) |
|---|---|
| P0 | 7 4 3 |
| P1 | 1 2 2 |
| P2 | 6 0 0 |
| P3 | 0 1 1 |
| P4 | 4 3 1 |

**(c) Safety algorithm** (Work = Available):

| Step | Pick (Need ≤ Work) | Work after release |
|---|---|---|
| 1 | P1 (1 2 2 ≤ 3 3 2) | 3 3 2 + 2 0 0 = **5 3 2** |
| 2 | P3 (0 1 1 ≤ 5 3 2) | + 2 1 1 = **7 4 3** |
| 3 | P4 (4 3 1 ≤ 7 4 3) | + 0 0 2 = **7 4 5** |
| 4 | P0 (7 4 3 ≤ 7 4 5) | + 0 1 0 = **7 5 5** |
| 5 | P2 (6 0 0 ≤ 7 5 5) | + 3 0 2 = **10 5 7** |

**Safe sequence: ⟨P1, P3, P4, P0, P2⟩** → the system is in a **safe state**.

**(d) Can P1's request (1, 0, 2) be granted?** Request ≤ Need (1 2 2) ✔, Request ≤ Available (3 3 2) ✔. Pretend to allocate: Available = (2, 3, 0), P1 Allocation = (3, 0, 2), Need = (0, 2, 0). Running safety again: P1 (0 2 0 ≤ 2 3 0) → Work 5 3 2 → P3 → 7 4 3 → P4 → 7 4 5 → P0 → 7 5 5 → P2 → safe ✔. **Grant it.**

---

### Q6. ⭐⭐ Solve the producer-consumer (bounded buffer) problem with semaphores.

```c
semaphore mutex = 1;   // mutual exclusion on the buffer
semaphore empty = n;   // free slots
semaphore full  = 0;   // filled slots

Producer:                       Consumer:
while (true) {                  while (true) {
    item = produce();               wait(full);
    wait(empty);                    wait(mutex);
    wait(mutex);                    item = remove();
    insert(item);                   signal(mutex);
    signal(mutex);                  signal(empty);
    signal(full);                   consume(item);
}                               }
```

**Why the order matters:** if the producer did `wait(mutex)` before `wait(empty)` on a full buffer, it would hold the mutex while blocked, and the consumer could never enter to free a slot → **deadlock**.

**Definition of semaphore operations:**
```c
wait(S)   { while (S <= 0); S--; }   // busy-wait version
signal(S) { S++; }
```
Blocking implementation: if S < 0 after decrement, add the process to S's queue and block; `signal` wakes one waiting process. Negative value magnitude = number of waiting processes.

---

### Q7. ⭐⭐⭐ Explain the four necessary conditions for deadlock and the methods of handling it.

**Coffman conditions** (all four required):
1. **Mutual exclusion:** at least one resource is non-sharable.
2. **Hold and wait:** a process holds one resource while waiting for another.
3. **No preemption:** resources cannot be forcibly taken away.
4. **Circular wait:** P0 waits for P1, P1 for P2, …, Pn for P0.

**Handling methods:**

| Method | Idea | Example |
|---|---|---|
| **Prevention** | Break one condition | Request all resources at once (no hold-and-wait); allow preemption; global resource ordering (no circular wait) |
| **Avoidance** | Use advance info about max needs; never enter an unsafe state | Banker's algorithm, resource-allocation graph with claim edges |
| **Detection & recovery** | Let deadlock happen, detect it, recover | Wait-for graph cycle; kill processes or preempt resources (choose victim, rollback, avoid starvation) |
| **Ignore** | Ostrich algorithm | Windows, Linux |

**Deadlock vs Starvation:** deadlock = processes wait for each other forever (no progress for any); starvation = one process waits indefinitely while others progress (fixed by aging).

---

### Q8. ⭐⭐⭐ Differentiate Paging and Segmentation.

| Point | Paging | Segmentation |
|---|---|---|
| Division | Fixed-size pages / frames | Variable-size logical segments (code, stack, data) |
| View | Physical (invisible to programmer) | Logical (programmer's view) |
| Address | (page no., offset) | (segment no., offset) |
| Table | Page table (frame number) | Segment table (base, limit) |
| Fragmentation | Internal | External |
| Protection / sharing | Per page; harder | Per segment; natural |
| Size decided by | Hardware | Compiler / user |

**Segmented paging** (e.g. x86 historically) divides each segment into pages to get the benefits of both.

---

### Q9. ⭐⭐ 🧮 Address translation with paging.

**Given:** page size = 1 KB, logical address = 5000 (decimal), page table: page 0 → frame 3, page 1 → frame 7, page 2 → frame 1, page 3 → frame 5, page 4 → frame 2.

- Page number = ⌊5000 / 1024⌋ = **4**
- Offset = 5000 mod 1024 = 5000 − 4096 = **904**
- Frame for page 4 = **2**
- Physical address = 2 × 1024 + 904 = **2952**

**Page table size example:** 32-bit logical address, 4 KB pages, 4-byte entries → 2²⁰ entries × 4 B = **4 MB** per process. That is why **multi-level** (hierarchical), **hashed** and **inverted** page tables exist.

---

### Q10. ⭐⭐ What is virtual memory? Explain demand paging and page-fault handling.

**Virtual memory** separates logical memory from physical memory, allowing a process larger than RAM to run, more processes in memory, and less I/O to load programs. Implemented by **demand paging** (or demand segmentation).

**Page-fault handling steps:**
1. CPU references a page; the page-table entry's valid bit = 0 (invalid) → **trap** to OS.
2. OS checks whether the reference is legal (else terminate the process).
3. Find a free frame (or choose a victim using page replacement; write it back if **dirty**).
4. Schedule a disk read of the page into the frame.
5. Update the page table (valid bit = 1).
6. Restart the instruction that caused the fault.

🧮 **Effective access time with page faults:** EAT = (1 − p) × memory_access + p × page_fault_time.\
Example: memory access = 200 ns, fault service = 8 ms, p = 0.001 → EAT = 0.999 × 200 + 0.001 × 8,000,000 ≈ **8.2 µs** (40× slower). Keeping p tiny is crucial.

---

### Q11. ⭐⭐⭐ 🧮 Disk scheduling: queue = 98, 183, 37, 122, 14, 124, 65, 67; head at 53; cylinders 0–199. Find total head movement for FCFS, SSTF, SCAN (moving toward 0), C-SCAN (moving toward 199) and LOOK.

**FCFS:** 53→98→183→37→122→14→124→65→67\
= 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = **640 cylinders**

**SSTF:** 53→65→67→37→14→98→122→124→183\
= 12 + 2 + 30 + 23 + 84 + 24 + 2 + 59 = **236 cylinders**

**SCAN (toward 0):** 53→37→14→0→65→67→98→122→124→183\
= (53 − 0) + (183 − 0) = 53 + 183 = **236 cylinders**

**C-SCAN (toward 199):** 53→65→67→98→122→124→183→199→0→14→37\
= (199 − 53) + (199 − 0) + (37 − 0) = 146 + 199 + 37 = **382 cylinders** (counting the return jump; some textbooks exclude it → 183).

**LOOK (toward 199):** 53→65→67→98→122→124→183→37→14\
= (183 − 53) + (183 − 14) = 130 + 169 = **299 cylinders**

| Algorithm | Movement | Notes |
|---|---|---|
| FCFS | 640 | Fair, slow |
| SSTF | 236 | Starvation possible |
| SCAN | 236 | Elevator |
| C-SCAN | 382 | Uniform waiting time |
| LOOK | 299 | Doesn't go to the end |

---

### Q12. ⭐⭐ Explain the dining philosophers problem and a deadlock-free solution.

Five philosophers sit around a table with five chopsticks; each needs both neighbouring chopsticks to eat.

**Naive solution (deadlocks):**
```c
semaphore chopstick[5] = {1,1,1,1,1};
philosopher(i) {
    wait(chopstick[i]);
    wait(chopstick[(i+1) % 5]);
    eat();
    signal(chopstick[i]);
    signal(chopstick[(i+1) % 5]);
    think();
}
```
If all five pick up their left chopstick simultaneously → circular wait → **deadlock**.

**Deadlock-free remedies:**
- Allow at most **4** philosophers at the table (semaphore room = 4).
- Pick up both chopsticks only if both are available (inside a critical section / monitor).
- **Asymmetric:** odd philosophers pick left first, even ones pick right first (breaks circular wait).

---

### Q13. ⭐⭐ Explain file allocation methods.

| Method | How | Pros | Cons |
|---|---|---|---|
| **Contiguous** | File occupies consecutive blocks; directory stores (start, length) | Fast sequential & direct access | External fragmentation, file growth hard |
| **Linked** | Each block points to the next; directory stores first & last | No external fragmentation, easy growth | Only sequential access; pointer overhead; one broken pointer loses the rest |
| **FAT** | Linked list kept in a table at the start of the disk | Direct access faster (table cached) | Table size grows with disk |
| **Indexed** | Index block holds all block addresses | Direct access, no external fragmentation | Index-block overhead; large files need multi-level / combined |

**Unix inode (combined scheme):** 12 direct pointers + single indirect + double indirect + triple indirect.\
🧮 With 4 KB blocks and 4-byte pointers (1024 pointers per block): max file ≈ 12 × 4 KB + 1024 × 4 KB + 1024² × 4 KB + 1024³ × 4 KB ≈ **4 TB**.

**Free-space management:** bit vector (bitmap), linked list, grouping, counting.

---

### Q14. ⭐ Differentiate internal and external fragmentation.

| Point | Internal | External |
|---|---|---|
| Where wasted | Inside an allocated block | Between allocated blocks |
| Cause | Fixed-size allocation larger than request | Variable-size allocation leaving scattered holes |
| Occurs in | Paging, fixed partitioning | Segmentation, variable partitioning |
| Solution | Smaller / variable blocks, best-fit block sizes | Compaction, paging, segmentation with paging |

---

# Part C: Last-Minute Cheat Sheet

- **Kernel types:** monolithic (Linux), microkernel (Minix, QNX), hybrid (Windows NT, macOS XNU).
- **Process states:** New → Ready → Running → Waiting → Ready … → Terminated. Running → Ready = interrupt/timeout; Running → Waiting = I/O request.
- **PCB:** PID, state, PC, registers, priority, page table, open files.
- **Zombie** = finished, parent hasn't waited. **Orphan** = parent died. `fork()` n times → 2ⁿ processes.
- **Threads share** code, data, heap, files; **own** stack, registers, PC.
- **Schedulers:** long-term (degree of multiprogramming), short-term (CPU), medium-term (swapping).
- **Formulas:** TAT = CT − AT; WT = TAT − BT; Response = first run − AT; Throughput = jobs / time; CPU util = busy / total.
- **FCFS:** convoy effect. **SJF:** optimal avg WT; needs burst prediction. **SRTF:** preemptive SJF. **RR:** large quantum → FCFS; small → overhead. **Priority:** starvation → aging.
- **Critical section requirements:** Mutual exclusion, Progress, Bounded waiting.
- **Semaphore:** P/wait decrements, V/signal increments; atomic. Counting vs binary. **Mutex** has ownership.
- **Producer-consumer:** mutex = 1, empty = n, full = 0. wait(empty) before wait(mutex).
- **Classic problems:** producer-consumer, readers-writers, dining philosophers, sleeping barber.
- **Deadlock conditions:** Mutual exclusion, Hold & wait, No preemption, Circular wait.
- **Banker's:** Need = Max − Allocation; safe if a safe sequence exists. Unsafe ≠ deadlock.
- **No-deadlock minimum resources:** Σ(maxᵢ − 1) + 1.
- **RAG:** single instance cycle = deadlock; multiple instance cycle = maybe.
- **Paging:** no external fragmentation, has internal. **Segmentation:** opposite.
- **Address split:** offset bits = log₂(page size); page bits = logical bits − offset bits.
- **EAT with TLB:** h(t + m) + (1 − h)(t + 2m) for single-level table.
- **Page fault EAT:** (1 − p)m + p × fault time.
- **Page replacement:** OPT (best, needs future) ≤ LRU ≤ FIFO. Belady's anomaly only in FIFO.
- **Thrashing:** more paging than execution → working-set model, reduce multiprogramming.
- **Allocation:** first fit (fast), best fit (smallest hole), worst fit (largest hole).
- **Disk time** = seek + rotational latency + transfer. Avg latency = ½ × (60 / RPM).
- **Disk scheduling:** FCFS (fair), SSTF (starvation), SCAN (elevator), C-SCAN (uniform wait), LOOK / C-LOOK (no trip to the end).
- **File allocation:** contiguous, linked (FAT), indexed (inode: direct + single/double/triple indirect).
- **chmod:** r = 4, w = 2, x = 1; e.g. 755 = rwxr-xr-x.
- **I/O:** programmed (polling), interrupt-driven, DMA (block transfer, CPU free).
- **RAID** basics are in the Cloud Computing notes.
