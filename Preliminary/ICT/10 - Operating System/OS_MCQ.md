# 💻 Operating System: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Operating Systems* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: Process vs Thread · CPU Scheduling · Synchronization, Semaphore, Mutex · Deadlock · Paging, Segmentation, Virtual Memory · Page Replacement · Fragmentation · Disk Scheduling, File Systems
> (Reference texts: Silberschatz, Galvin & Gagne *Operating System Concepts*; Tanenbaum *Modern Operating Systems*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. OS Basics, Process, Thread](#a1-os-basics-process-thread)
  - [A2. CPU Scheduling](#a2-cpu-scheduling)
  - [A3. Synchronization, Semaphore, Mutex](#a3-synchronization-semaphore-mutex)
  - [A4. Deadlock](#a4-deadlock)
  - [A5. Memory Management: Paging, Segmentation, Virtual Memory](#a5-memory-management-paging-segmentation-virtual-memory)
  - [A6. Disk Scheduling and File Systems](#a6-disk-scheduling-and-file-systems)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. OS Concepts, Types and System Calls](#b1-os-concepts-types-and-system-calls)
  - [B2. Processes, Threads and IPC](#b2-processes-threads-and-ipc)
  - [B3. CPU Scheduling Numericals](#b3-cpu-scheduling-numericals)
  - [B4. Synchronization and Deadlock](#b4-synchronization-and-deadlock)
  - [B5. Memory Management and Virtual Memory](#b5-memory-management-and-virtual-memory)
  - [B6. File Systems, Disk and I/O](#b6-file-systems-disk-and-io)
  - [B7. Linux and Windows Practice](#b7-linux-and-windows-practice)
  - [B8. Previous-Exam Questions](#b8-previous-exam-questions)

---

# Part A: Core MCQs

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

# Part B: Practice Set

## B1. OS Concepts, Types and System Calls

**54.** Which is **not** a function of an operating system?
- (a) Process management
- (b) Memory management
- (c) Compiling source code into machine code
- (d) File and device management

<details><summary>Answer</summary>

**(c) Compiling source code into machine code:** Compilers are application programs that run on top of the OS.
</details>

**55.** ⭐ An OS that lets many users interact with the computer at the same time, giving each a short time slice, is a:
- (a) Batch OS
- (b) Time-sharing (multitasking) OS
- (c) Real-time OS
- (d) Single-user OS

<details><summary>Answer</summary>

**(b) Time-sharing (multitasking) OS:** Time-sharing extends multiprogramming with fast switching so that each user gets a quick response. Batch systems run jobs without interaction.
</details>

**56.** ⭐ **Multiprogramming** means:
- (a) Several CPUs in one system
- (b) Keeping several programs in memory so the CPU switches to another when one waits for I/O
- (c) Writing programs in many languages
- (d) Running one program on many computers

<details><summary>Answer</summary>

**(b) Keeping several programs in memory so the CPU switches to another when one waits for I/O:** It maximises CPU utilisation. Multiprocessing means multiple CPUs.
</details>

**57.** ⭐ Linux uses a ______ kernel, while QNX and Minix use a ______ kernel.
- (a) Microkernel; monolithic
- (b) Monolithic (with loadable modules); microkernel
- (c) Hybrid; monolithic
- (d) Exokernel; hybrid

<details><summary>Answer</summary>

**(b) Monolithic (with loadable modules); microkernel:** Windows NT and macOS XNU are hybrids. A microkernel runs drivers and services in user space, which is more reliable but has more message-passing overhead.
</details>

**58.** ⭐ Which of these is **not** a system call?
- (a) `fork()`
- (b) `read()`
- (c) `printf()`
- (d) `open()`

<details><summary>Answer</summary>

**(c) `printf()`:** `printf` is a C library function that eventually calls the `write()` system call.
</details>

**59.** **SPOOLING** stands for:
- (a) System Process Of Online Logging
- (b) Simultaneous Peripheral Operations On-Line
- (c) Sequential Printing Of Output Lines
- (d) Shared Pool Of Online Graphics

<details><summary>Answer</summary>

**(b) Simultaneous Peripheral Operations On-Line:** Print jobs are queued on disk so the CPU need not wait for the slow printer.
</details>

**60.** A **trap** differs from a hardware interrupt in that a trap is:
- (a) Generated by an I/O device
- (b) A software-generated interrupt caused by an error (e.g. divide by zero) or a system-call request
- (c) Always ignored
- (d) Generated by the clock

<details><summary>Answer</summary>

**(b) A software-generated interrupt caused by an error (e.g. divide by zero) or a system-call request:** Traps are synchronous with the running instruction; hardware interrupts are asynchronous.
</details>

**61.** A **soft** real-time system, unlike a hard real-time system:
- (a) Never misses deadlines
- (b) Tolerates occasional missed deadlines with degraded quality (e.g. video streaming)
- (c) Has no deadlines
- (d) Is used in pacemakers

<details><summary>Answer</summary>

**(b) Tolerates occasional missed deadlines with degraded quality (e.g. video streaming):** In hard real-time systems (airbags, avionics, pacemakers), a missed deadline is a failure.
</details>

**62.** UNIX was developed at Bell Labs in 1969 by:
- (a) Linus Torvalds
- (b) Ken Thompson and Dennis Ritchie
- (c) Bill Gates
- (d) Andrew Tanenbaum

<details><summary>Answer</summary>

**(b) Ken Thompson and Dennis Ritchie:** Linus Torvalds released the Linux kernel in 1991. Tanenbaum wrote Minix.
</details>

**63.** The Android operating system is built on the:
- (a) Windows NT kernel
- (b) Linux kernel
- (c) Darwin kernel
- (d) Minix kernel

<details><summary>Answer</summary>

**(b) Linux kernel:** iOS and macOS use Darwin (XNU kernel).
</details>

**64.** The program that interprets user commands (e.g. bash, PowerShell) is the:
- (a) Kernel
- (b) Shell
- (c) Compiler
- (d) Loader

<details><summary>Answer</summary>

**(b) Shell:** The shell sits between the user and the kernel.
</details>

**65.** The **mode bit** in the CPU indicates whether it is executing in:
- (a) Fast or slow mode
- (b) Kernel (0) or user (1) mode
- (c) 32- or 64-bit mode
- (d) Real or protected mode only

<details><summary>Answer</summary>

**(b) Kernel (0) or user (1) mode:** Privileged instructions, such as I/O and interrupt control, run only in kernel mode.
</details>

**66.** A **device driver** is:
- (a) A hardware component
- (b) Kernel-level software that lets the OS communicate with a specific hardware device
- (c) A user application
- (d) A file system

<details><summary>Answer</summary>

**(b) Kernel-level software that lets the OS communicate with a specific hardware device:** Faulty drivers are a common cause of system crashes.
</details>

## B2. Processes, Threads and IPC

**67.** ⭐ A running process issues an I/O request. Its state becomes:
- (a) Ready
- (b) Waiting (blocked)
- (c) Terminated
- (d) New

<details><summary>Answer</summary>

**(b) Waiting (blocked):** When the I/O completes, it moves to Ready, not straight back to Running.
</details>

**68.** A child process whose **parent has terminated** is a(n):
- (a) Zombie process
- (b) Orphan process, adopted by init/systemd (PID 1)
- (c) Daemon by default
- (d) Kernel thread

<details><summary>Answer</summary>

**(b) Orphan process, adopted by init/systemd (PID 1):** A zombie is a child that has finished but whose parent has not yet collected its exit status with `wait()`.
</details>

**69.** ⭐ 🧮 How many times is `X` printed?
```c
if (fork() && fork()) fork();
printf("X\n");
```
- (a) 3
- (b) 4
- (c) 6
- (d) 8

<details><summary>Answer</summary>

**(b) 4:** First fork: the child gets 0, so `&&` short-circuits. The parent runs the second fork: that child gets 0 and stops. The parent (both forks true) runs the third fork. Processes: parent + 3 children = 4.
</details>

**70.** The `exec()` family of system calls:
- (a) Creates a new process
- (b) Replaces the current process's memory image with a new program
- (c) Terminates the process
- (d) Waits for a child

<details><summary>Answer</summary>

**(b) Replaces the current process's memory image with a new program:** A shell runs a command with `fork()` + `exec()`; the PID stays the same after `exec`.
</details>

**71.** ⭐ In the **many-to-one** thread model (user-level threads), if one thread makes a blocking system call:
- (a) Only that thread blocks
- (b) The entire process blocks
- (c) The OS creates a new thread
- (d) Nothing happens

<details><summary>Answer</summary>

**(b) The entire process blocks:** The kernel sees only one schedulable entity. Linux and Windows use one-to-one (kernel threads).
</details>

**72.** A **named pipe (FIFO)** differs from an ordinary pipe in that it:
- (a) Is bidirectional only
- (b) Exists as a file-system object and can connect unrelated processes
- (c) Cannot carry data
- (d) Works only between parent and child

<details><summary>Answer</summary>

**(b) Exists as a file-system object and can connect unrelated processes:** Ordinary pipes are unidirectional and usually connect related processes.
</details>

**73.** Which Unix signal **cannot be caught or ignored** by a process?
- (a) SIGINT
- (b) SIGTERM
- (c) SIGKILL (9)
- (d) SIGHUP

<details><summary>Answer</summary>

**(c) SIGKILL (9):** `kill -9 PID` always terminates the process. SIGTERM (15, the default for `kill`) asks politely and can be handled.
</details>

**74.** The two basic models of **inter-process communication** are:
- (a) Paging and segmentation
- (b) Shared memory and message passing
- (c) Polling and interrupts
- (d) FIFO and LRU

<details><summary>Answer</summary>

**(b) Shared memory and message passing:** Shared memory is faster once set up but needs synchronisation. Message passing (pipes, sockets, queues) is simpler and works across machines.
</details>

**75.** A **daemon** in Unix/Linux is:
- (a) A virus
- (b) A background process that provides a service (e.g. `sshd`, `crond`)
- (c) A zombie
- (d) The kernel

<details><summary>Answer</summary>

**(b) A background process that provides a service (e.g. `sshd`, `crond`):** Windows calls these "services".
</details>

**76.** The **medium-term** scheduler:
- (a) Selects jobs to admit into the system
- (b) Swaps processes out of and into memory to control the degree of multiprogramming
- (c) Picks the next process for the CPU
- (d) Schedules disk requests

<details><summary>Answer</summary>

**(b) Swaps processes out of and into memory to control the degree of multiprogramming:** The long-term scheduler admits jobs; the short-term (CPU) scheduler runs most often.
</details>

## B3. CPU Scheduling Numericals

**77.** ⭐ 🧮 Bursts 6, 8, 7, 3 ms (P1–P4) all arrive at time 0. Using non-preemptive **SJF**, the average waiting time is:
- (a) 7 ms
- (b) 10.25 ms
- (c) 6 ms
- (d) 8 ms

<details><summary>Answer</summary>

**(a) 7 ms:** Order P4(3), P1(6), P3(7), P2(8). Waits: P4 = 0, P1 = 3, P3 = 9, P2 = 16. Total 28/4 = 7 ms.
</details>

**78.** ⭐ 🧮 Using **SRTF** (preemptive SJF): P1 (arrives 0, burst 8), P2 (1, 4), P3 (2, 9), P4 (3, 5). The average waiting time is:
- (a) 6.5 ms
- (b) 7.75 ms
- (c) 5 ms
- (d) 8.75 ms

<details><summary>Answer</summary>

**(a) 6.5 ms:** Gantt: P1 0–1, P2 1–5, P4 5–10, P1 10–17, P3 17–26. Waits: P1 = 9, P2 = 0, P3 = 15, P4 = 2. Total 26/4 = 6.5 ms.
</details>

**79.** ⭐ 🧮 **Round Robin** with quantum 4 ms: P1 = 24, P2 = 3, P3 = 3 ms, all arriving at 0 in that order. The average waiting time is:
- (a) 17 ms
- (b) 5.67 ms
- (c) 4 ms
- (d) 10 ms

<details><summary>Answer</summary>

**(b) 5.67 ms:** Gantt: P1 0–4, P2 4–7, P3 7–10, then P1 runs to 30. Waits: P1 = 6, P2 = 4, P3 = 7. Total 17/3 ≈ 5.67 ms (FCFS gives 17 ms).
</details>

**80.** 🧮 **Priority** scheduling (non-preemptive, lower number = higher priority), all arriving at 0: P1 (burst 10, priority 3), P2 (1, 1), P3 (2, 4), P4 (1, 5), P5 (5, 2). The average waiting time is:
- (a) 8.2 ms
- (b) 6.2 ms
- (c) 9.6 ms
- (d) 12 ms

<details><summary>Answer</summary>

**(a) 8.2 ms:** Order P2, P5, P1, P3, P4. Waits: 0, 1, 6, 16, 18. Total 41/5 = 8.2 ms.
</details>

**81.** 🧮 FCFS with bursts 5, 3 and 8 ms, all arriving at 0 in that order. The average **turnaround** time is:
- (a) 5.33 ms
- (b) 9.67 ms
- (c) 16 ms
- (d) 8 ms

<details><summary>Answer</summary>

**(b) 9.67 ms:** Completion times are 5, 8 and 16 (turnaround = completion − arrival = completion here). Total 29/3 ≈ 9.67 ms.
</details>

**82.** **Response time** is measured from a process's arrival until:
- (a) It completes
- (b) It first gets the CPU (first response)
- (c) It enters the waiting state
- (d) It is swapped out

<details><summary>Answer</summary>

**(b) It first gets the CPU (first response):** Interactive systems optimise response time; batch systems optimise throughput and turnaround.
</details>

**83.** A very **small** Round Robin time quantum causes:
- (a) FCFS behaviour
- (b) Excessive context-switch overhead
- (c) Starvation
- (d) Deadlock

<details><summary>Answer</summary>

**(b) Excessive context-switch overhead:** A rule of thumb is that about 80% of CPU bursts should finish within one quantum.
</details>

**84.** In a **multilevel feedback queue**:
- (a) A process stays in its queue forever
- (b) Processes can move between queues based on their CPU behaviour (CPU-bound ones sink, interactive ones stay high)
- (c) Only one queue exists
- (d) Priorities are fixed

<details><summary>Answer</summary>

**(b) Processes can move between queues based on their CPU behaviour (CPU-bound ones sink, interactive ones stay high):** It approximates SJF without knowing burst lengths in advance, and aging prevents starvation.
</details>

**85.** Linux's default **CFS** (Completely Fair Scheduler) keeps runnable tasks in a:
- (a) Linked list
- (b) Red-black tree ordered by virtual runtime
- (c) Hash table
- (d) Stack

<details><summary>Answer</summary>

**(b) Red-black tree ordered by virtual runtime:** The task with the smallest `vruntime` (the one that has had the least CPU) runs next.
</details>

## B4. Synchronization and Deadlock

**86.** ⭐ 🧮 A system has 12 tape drives. P0 (max 10, holds 5), P1 (max 4, holds 2), P2 (max 9, holds 2). The state is safe. A **safe sequence** is:
- (a) P0, P1, P2
- (b) P1, P0, P2
- (c) P2, P1, P0
- (d) P2, P0, P1

<details><summary>Answer</summary>

**(b) P1, P0, P2:** Available = 12 − 9 = 3. P1 needs 2 ≤ 3 → finishes, Available = 5. P0 needs 5 ≤ 5 → finishes, Available = 10. P2 needs 7 ≤ 10 → finishes.
</details>

**87.** **Livelock** differs from deadlock in that in a livelock:
- (a) Processes are blocked forever
- (b) Processes keep changing state in response to each other but make no progress
- (c) Only one process is involved
- (d) The CPU halts

<details><summary>Answer</summary>

**(b) Processes keep changing state in response to each other but make no progress:** Example: two people in a corridor stepping aside in the same direction again and again.
</details>

**88.** ⭐ **Priority inversion** (a high-priority task waits for a low-priority task that holds a lock, while a medium-priority task runs) is solved by:
- (a) Aging
- (b) Priority inheritance
- (c) Round Robin
- (d) Paging

<details><summary>Answer</summary>

**(b) Priority inheritance:** The lock holder temporarily inherits the waiter's high priority. This famously affected the Mars Pathfinder rover in 1997.
</details>

**89.** In the **dining philosophers** problem, deadlock occurs if:
- (a) One philosopher eats
- (b) All five pick up their left chopstick at the same time
- (c) Chopsticks are shared
- (d) Philosophers think too long

<details><summary>Answer</summary>

**(b) All five pick up their left chopstick at the same time:** Fixes include allowing at most 4 philosophers at the table, or having odd and even philosophers pick up their chopsticks in opposite order (breaking the circular wait).
</details>

**90.** The **test-and-set** instruction is useful for synchronization because it:
- (a) Is very fast
- (b) Reads and modifies a memory word **atomically**
- (c) Disables interrupts permanently
- (d) Uses no memory

<details><summary>Answer</summary>

**(b) Reads and modifies a memory word **atomically**:** Spinlocks are built on atomic instructions such as test-and-set or compare-and-swap.
</details>

**91.** Requiring a process to request **all** its resources before it starts prevents which deadlock condition?
- (a) Mutual exclusion
- (b) Hold and wait
- (c) No preemption
- (d) Circular wait

<details><summary>Answer</summary>

**(b) Hold and wait:** It is safe but wastes resources and can cause starvation.
</details>

**92.** Deadlock **avoidance** (e.g. the Banker's algorithm) requires that:
- (a) No resources are shared
- (b) Each process declares its maximum resource needs in advance
- (c) Deadlocks are detected after they occur
- (d) The OS ignores deadlocks

<details><summary>Answer</summary>

**(b) Each process declares its maximum resource needs in advance:** The OS grants a request only if the resulting state is safe.
</details>

**93.** The **readers-writers** problem requires that:
- (a) Only one reader may read at a time
- (b) Many readers can read together, but a writer needs exclusive access
- (c) Writers can write together
- (d) Readers and writers never conflict

<details><summary>Answer</summary>

**(b) Many readers can read together, but a writer needs exclusive access:** Naive solutions can starve writers (first variant) or readers (second variant).
</details>

**94.** Recovery from deadlock can be done by:
- (a) Rebooting only
- (b) Terminating one or more deadlocked processes, or preempting resources from victims (with rollback)
- (c) Adding more CPUs
- (d) Ignoring the processes

<details><summary>Answer</summary>

**(b) Terminating one or more deadlocked processes, or preempting resources from victims (with rollback):** The victim is chosen by cost: priority, work done and resources held.
</details>

## B5. Memory Management and Virtual Memory

**95.** ⭐ 🧮 Page size = 1 KB. Logical address 3085 falls in page 3, which maps to frame 7. The physical address is:
- (a) 3085
- (b) 7181
- (c) 7168
- (d) 3091

<details><summary>Answer</summary>

**(b) 7181:** Page = ⌊3085/1024⌋ = 3, offset = 3085 − 3072 = 13. Physical = 7 × 1024 + 13 = 7181.
</details>

**96.** 🧮 A process has 2²⁰ pages and each page-table entry is 4 bytes. The page table needs:
- (a) 1 MB
- (b) 4 MB
- (c) 4 KB
- (d) 16 MB

<details><summary>Answer</summary>

**(b) 4 MB:** 2²⁰ × 4 = 4 MB per process, which is why multi-level page tables and inverted page tables are used.
</details>

**97.** ⭐ 🧮 Reference string 7 0 1 2 0 3 0 4 2 3 0 3 2 with 3 frames (initially empty). Page faults under FIFO, LRU and Optimal are:
- (a) 10, 9, 7
- (b) 9, 10, 7
- (c) 10, 10, 8
- (d) 12, 9, 6

<details><summary>Answer</summary>

**(a) 10, 9, 7:** Optimal always gives the fewest faults. LRU usually beats FIFO but not by a fixed amount.
</details>

**98.** ⭐ 🧮 For reference string 1 2 3 4 1 2 5 1 2 3 4 5 under **FIFO**, the page faults with 3 and 4 frames are:
- (a) 9 and 8
- (b) 9 and 10
- (c) 10 and 9
- (d) 12 and 12

<details><summary>Answer</summary>

**(b) 9 and 10:** Adding a frame increased the faults: Belady's anomaly. Stack algorithms (LRU, OPT) never show it.
</details>

**99.** ⭐ 🧮 Segment 2 has base 4300 and limit 400. Logical address (2, 53) maps to:
- (a) 4353
- (b) 453
- (c) 4700
- (d) A trap (addressing error)

<details><summary>Answer</summary>

**(a) 4353:** 53 < 400, so physical = base + offset = 4353. The address (2, 500) would trap, because 500 ≥ limit.
</details>

**100.** ⭐ 🧮 Memory holes of 100, 500, 200, 300 and 600 KB (in order). A 212 KB request goes, under **first fit** and **best fit** respectively, into:
- (a) 500 KB and 300 KB
- (b) 300 KB and 300 KB
- (c) 600 KB and 500 KB
- (d) 500 KB and 200 KB

<details><summary>Answer</summary>

**(a) 500 KB and 300 KB:** First fit takes the first hole that is big enough (500); best fit takes the smallest hole that is big enough (300); worst fit would take 600.
</details>

**101.** ⭐ 🧮 Memory access = 200 ns, page-fault service = 8 ms, page-fault rate p = 0.001. The effective access time is about:
- (a) 200 ns
- (b) 8.2 μs
- (c) 8 ms
- (d) 1 μs

<details><summary>Answer</summary>

**(b) 8.2 μs:** EAT = (1 − p) × 200 + p × 8,000,000 ns ≈ 199.8 + 8000 ≈ 8200 ns. Even 1 fault per 1000 accesses slows memory 40 times.
</details>

**102.** 🧮 A **buddy system** allocator with 1 MB of memory receives a 70 KB request. The block allocated is:
- (a) 70 KB
- (b) 64 KB
- (c) 128 KB
- (d) 256 KB

<details><summary>Answer</summary>

**(c) 128 KB:** Blocks are powers of 2: the smallest that fits 70 KB is 128 KB, leaving 58 KB of internal fragmentation.
</details>

**103.** An **inverted page table** has:
- (a) One entry per virtual page of each process
- (b) One entry per physical frame, shared by all processes
- (c) No entries
- (d) One entry per segment

<details><summary>Answer</summary>

**(b) One entry per physical frame, shared by all processes:** It saves memory, but lookups need hashing. It was used on PowerPC and IA-64.
</details>

**104.** The **dirty (modify) bit** of a page tells the OS:
- (a) The page is invalid
- (b) The page was written to, so it must be written back to disk before replacement
- (c) The page is shared
- (d) The page belongs to the kernel

<details><summary>Answer</summary>

**(b) The page was written to, so it must be written back to disk before replacement:** A clean page can simply be discarded, which halves the I/O for that replacement.
</details>

**105.** **Copy-on-write** after `fork()` means:
- (a) The child gets a full copy of memory immediately
- (b) Parent and child share pages until one of them writes; only then is that page copied
- (c) Writes are disabled
- (d) Memory is copied to disk

<details><summary>Answer</summary>

**(b) Parent and child share pages until one of them writes; only then is that page copied:** It makes `fork()` + `exec()` cheap, because pages that are soon discarded are never copied.
</details>

**106.** **Compaction** solves:
- (a) Internal fragmentation
- (b) External fragmentation, by moving allocations together to create one large free block
- (c) Thrashing
- (d) Belady's anomaly

<details><summary>Answer</summary>

**(b) External fragmentation, by moving allocations together to create one large free block:** It needs dynamic relocation and is costly. Paging avoids the problem altogether.
</details>

**107.** The **clock (second-chance)** page-replacement algorithm approximates:
- (a) FIFO
- (b) LRU, using a reference bit
- (c) Optimal exactly
- (d) Random

<details><summary>Answer</summary>

**(b) LRU, using a reference bit:** Pages with the reference bit set get a second chance (the bit is cleared and the hand moves on).
</details>

**108.** The **working-set** model helps prevent:
- (a) Deadlock
- (b) Thrashing, by keeping each process's recently used pages in memory
- (c) Fragmentation
- (d) Starvation

<details><summary>Answer</summary>

**(b) Thrashing, by keeping each process's recently used pages in memory:** If the sum of working sets exceeds the available frames, the OS suspends a process.
</details>

**109.** The base and limit registers provide:
- (a) Faster caching
- (b) Memory protection: each user address is checked against the process's legal range
- (c) Virtual memory
- (d) Disk scheduling

<details><summary>Answer</summary>

**(b) Memory protection: each user address is checked against the process's legal range:** An access outside the range traps to the OS (a segmentation fault).
</details>

## B6. File Systems, Disk and I/O

**110.** ⭐ 🧮 Disk head at cylinder 53. Queue: 98, 183, 37, 122, 14, 124, 65, 67. Total head movement under **SSTF** is:
- (a) 640
- (b) 236
- (c) 208
- (d) 299

<details><summary>Answer</summary>

**(b) 236:** Order: 65, 67, 37, 14, 98, 122, 124, 183. Movements: 12 + 2 + 30 + 23 + 84 + 24 + 2 + 59 = 236.
</details>

**111.** 🧮 Same queue (head at 53) under **FCFS**. Total head movement is:
- (a) 640
- (b) 236
- (c) 382
- (d) 500

<details><summary>Answer</summary>

**(a) 640:** 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = 640.
</details>

**112.** **C-SCAN** improves on SCAN by:
- (a) Reversing direction at each end
- (b) Serving requests in one direction only, then jumping back to the start, which gives more uniform waiting times
- (c) Choosing the nearest request
- (d) Using FCFS order

<details><summary>Answer</summary>

**(b) Serving requests in one direction only, then jumping back to the start, which gives more uniform waiting times:** With SCAN, cylinders in the middle are served more often than those at the ends.
</details>

**113.** ⭐ **Contiguous** file allocation provides:
- (a) No external fragmentation
- (b) Fast sequential and direct access, but suffers external fragmentation and makes files hard to grow
- (c) Only sequential access
- (d) Unlimited file growth

<details><summary>Answer</summary>

**(b) Fast sequential and direct access, but suffers external fragmentation and makes files hard to grow:** Linked allocation has no fragmentation but no direct access. FAT is a linked scheme that keeps the links in a table.
</details>

**114.** The maximum size of a single file on **FAT32** is about:
- (a) 2 GB
- (b) 4 GB
- (c) 16 TB
- (d) Unlimited

<details><summary>Answer</summary>

**(b) 4 GB:** NTFS (Windows), ext4 (Linux) and APFS (macOS) support huge files. exFAT is common on USB drives for large files.
</details>

**115.** ⭐ A **hard link** differs from a **symbolic (soft) link** in that a hard link:
- (a) Stores the path of the target
- (b) Points to the same inode; the data survives until every hard link is deleted
- (c) Can cross file systems
- (d) Breaks when the original is deleted

<details><summary>Answer</summary>

**(b) Points to the same inode; the data survives until every hard link is deleted:** A symlink is a separate file containing a path. It can cross file systems but dangles if the target is deleted.
</details>

**116.** ⭐ 🧮 A disk has 4 surfaces, 1000 tracks per surface, 500 sectors per track and 512 bytes per sector. Its capacity is about:
- (a) 256 MB
- (b) 1 GB
- (c) 2 GB
- (d) 512 MB

<details><summary>Answer</summary>

**(b) 1 GB:** 4 × 1000 × 500 × 512 = 1,024,000,000 bytes ≈ 1 GB.
</details>

**117.** A **journaling** file system (ext4, NTFS) mainly provides:
- (a) Compression
- (b) Fast recovery of file-system consistency after a crash, by logging changes before applying them
- (c) Encryption
- (d) Deduplication

<details><summary>Answer</summary>

**(b) Fast recovery of file-system consistency after a crash, by logging changes before applying them:** Without a journal, a full `fsck` or `chkdsk` scan is needed after a crash.
</details>

**118.** Free disk blocks are commonly tracked with a:
- (a) Page table
- (b) Bitmap (bit vector), one bit per block
- (c) TLB
- (d) Semaphore

<details><summary>Answer</summary>

**(b) Bitmap (bit vector), one bit per block:** A linked list of free blocks or grouping/counting are alternatives.
</details>

**119.** SSDs differ from HDDs for scheduling purposes because SSDs have:
- (a) Higher seek times
- (b) No mechanical seek or rotational latency; wear-levelling and TRIM matter instead
- (c) Spinning platters
- (d) Unlimited write cycles

<details><summary>Answer</summary>

**(b) No mechanical seek or rotational latency; wear-levelling and TRIM matter instead:** Simple FCFS/NOOP scheduling suits SSDs; elevator algorithms help HDDs.
</details>

## B7. Linux and Windows Practice

**120.** ⭐ 🧮 The permission string `rwxr-x---` in octal is:
- (a) 755
- (b) 750
- (c) 640
- (d) 754

<details><summary>Answer</summary>

**(b) 750:** Owner rwx = 7, group r-x = 5, others --- = 0.
</details>

**121.** In Linux, the user with UID **0** is:
- (a) A guest
- (b) root (the superuser)
- (c) The first normal user
- (d) nobody

<details><summary>Answer</summary>

**(b) root (the superuser):** Normal users run privileged commands through `sudo`.
</details>

**122.** Password **hashes** on modern Linux systems are stored in:
- (a) /etc/passwd
- (b) /etc/shadow
- (c) /home/passwords
- (d) /var/log/auth

<details><summary>Answer</summary>

**(b) /etc/shadow:** /etc/passwd is world-readable and holds account details with an `x` in the password field; /etc/shadow is readable only by root.
</details>

**123.** The Linux command `ps aux | grep java` does what?
- (a) Kills Java processes
- (b) Lists all processes and filters the lines containing "java"
- (c) Installs Java
- (d) Shows disk usage

<details><summary>Answer</summary>

**(b) Lists all processes and filters the lines containing "java":** `|` pipes one command's output into the next. `>` redirects output to a file (overwriting); `>>` appends.
</details>

**124.** The crontab entry `0 2 * * *` runs a job:
- (a) Every 2 minutes
- (b) Daily at 02:00
- (c) On the 2nd of each month
- (d) Every 2 hours

<details><summary>Answer</summary>

**(b) Daily at 02:00:** The fields are minute, hour, day of month, month and day of week. Cron is used for nightly backups and EOD batch jobs.
</details>

**125.** Linux **nice** values range from:
- (a) 0 to 100 (higher = more CPU)
- (b) −20 (highest priority) to 19 (lowest priority)
- (c) 1 to 10
- (d) −1 to 1

<details><summary>Answer</summary>

**(b) −20 (highest priority) to 19 (lowest priority):** Only root can lower the nice value (raise priority) below 0.
</details>

**126.** Which Linux commands show **disk space** of file systems and the space used by a directory, respectively?
- (a) `ls` and `cd`
- (b) `df` and `du`
- (c) `top` and `ps`
- (d) `free` and `uptime`

<details><summary>Answer</summary>

**(b) `df` and `du`:** `free` shows memory; `top` shows live processes and CPU use.
</details>

**127.** The Windows **Registry** is:
- (a) A list of installed fonts
- (b) A hierarchical database storing OS and application configuration settings
- (c) A file system
- (d) A boot loader

<details><summary>Answer</summary>

**(b) A hierarchical database storing OS and application configuration settings:** Its main hives include HKEY_LOCAL_MACHINE and HKEY_CURRENT_USER. Edit it with care (`regedit`).
</details>

## B8. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025** and **49th BCS Computer Science (2025)** papers. Already in this bank: thrashing (Q40), TLB effective access time (Q39), critical-section requirements (Q21), a process that requests I/O goes to the waiting state (Q67).

**128.** ⭐ 📜 Which is **not** required of a solution to the critical-section problem? *(49th BCS CS 2025)*
- (a) Mutual exclusion
- (b) Bounded waiting
- (c) Circular waiting
- (d) Progress

<details><summary>Answer</summary>

**(c) Circular waiting:** The three requirements are mutual exclusion, progress and bounded waiting. Circular wait is a deadlock condition.
</details>

**129.** 📜 In virtual memory, the TLB is used to: *(49th BCS CS 2025)*
- (a) Store instructions
- (b) Control data transfers
- (c) Handle cache misses
- (d) Translate virtual addresses to physical addresses quickly

<details><summary>Answer</summary>

**(d) Translate virtual addresses to physical addresses quickly:** The TLB caches recent page-table entries, avoiding a slow page-table walk on most accesses.
</details>

**130.** 📜 ______ uses disk space as an extension of RAM. *(49th BCS CS 2025)*
- (a) Caching
- (b) Virtual memory
- (c) Spooling
- (d) Buffering

<details><summary>Answer</summary>

**(b) Virtual memory:** Virtual memory keeps inactive pages in swap space on disk, so processes can be larger than physical RAM.
</details>

**131.** ⭐ 🧮 📜 P1, P2, P3 arrive at time 0 with bursts 6, 8, 3 ms. Under **SJF**, which is true? *(49th BCS CS 2025)*
- (a) Waiting time of P1 is 3 ms
- (b) Turnaround time of P3 is 9 ms
- (c) Waiting time of P2 is 6 ms
- (d) Turnaround time of P1 is 8 ms

<details><summary>Answer</summary>

**(a) Waiting time of P1 is 3 ms:** Order P3 (0–3), P1 (3–9), P2 (9–17). Waiting: P3 0, P1 3, P2 9. Turnaround: P3 3, P1 9, P2 17.
</details>

**132.** 📜 Basic file operations provided by OS system calls include: *(49th BCS CS 2025)*
- (a) Read, write, delete
- (b) Write, print, reposition
- (c) Delete, truncate, sort
- (d) Modify, update, sort

<details><summary>Answer</summary>

**(a) Read, write, delete:** File system calls: create, open, close, read, write, reposition (seek), delete, truncate. Print and sort are not file system calls.
</details>

**133.** 📜 Which scheduling algorithm is **non-preemptive**? *(49th BCS CS 2025)*
- (a) FCFS
- (b) Round Robin
- (c) Shortest Remaining Time First
- (d) None of these

<details><summary>Answer</summary>

**(a) FCFS:** FCFS runs each process until it finishes or blocks. RR and SRTF preempt.
</details>

**134.** ⭐ 📜 A page fault occurs when: *(49th BCS CS 2025)*
- (a) Deadlock happens in memory
- (b) Segmentation starts
- (c) A page is found in memory
- (d) The referenced page is not in main memory

<details><summary>Answer</summary>

**(d) The referenced page is not in main memory:** The MMU finds the valid bit off, traps to the OS, which loads the page from disk and restarts the instruction.
</details>

**135.** 🧮 📜 P1 holds R1 and requests R2; P2 holds R2 and requests R1 (single instances, no preemption). The minimum extra resources needed to break the deadlock: *(49th BCS CS 2025)*
- (a) 0
- (b) 1 unit of R1 or 1 unit of R2
- (c) 2 units (one of each)
- (d) Not enough information

<details><summary>Answer</summary>

**(b) 1 unit of R1 or 1 unit of R2:** One extra R2 lets P1 finish and release R1, which then lets P2 finish (or one extra R1 lets P2 go first).
</details>

**136.** 📜 Which page-replacement algorithm replaces the page **not used for the longest time**? *(49th BCS CS 2025)*
- (a) MRU
- (b) LRU
- (c) FIFO
- (d) LIFO

<details><summary>Answer</summary>

**(b) LRU:** Least Recently Used evicts the page whose last use is furthest in the past.
</details>

**137.** ⭐ 🧮 📜 Non-preemptive **priority** scheduling (lower number = higher priority), all arriving at 0: P1 (burst 10, priority 3), P2 (1, 1), P3 (2, 4), P4 (1, 5), P5 (5, 2). Average **turnaround** time? *(BB AD ICT 2025)*
- (a) 10
- (b) 12
- (c) 9.2
- (d) 8.6

<details><summary>Answer</summary>

**(b) 12:** Order P2, P5, P1, P3, P4 → completion 1, 6, 16, 18, 19 → average TAT = 60/5 = 12. (Average waiting time is 8.2.)
</details>

**138.** 📜 Which data structure is normally used for an OS **ready queue** under FCFS/Round-Robin scheduling? *(BB AD ICT 2025)*
- (a) Stack
- (b) Queue
- (c) Tree
- (d) Hash table

<details><summary>Answer</summary>

**(b) Queue:** Processes wait in FIFO order. (Priority scheduling uses a priority queue, usually a heap.)
</details>
