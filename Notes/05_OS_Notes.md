# ⚙️ Operating System: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **5 of 12** · 🔴 **P1** · about **5–6 of 70** Preliminary MCQs, plus CPU-scheduling, page-replacement, Banker's-algorithm and disk-scheduling numericals in the 150-mark written paper.\
> **Syllabus sub-topics:** OS functions and types · System calls and kernel · Process and thread · CPU scheduling · Process synchronisation (semaphores, critical section) · Deadlock · Memory management: paging, segmentation · Virtual memory and page replacement · Disk scheduling · File systems · I/O · Linux basics.\
> **Practice after reading:** `Preliminary/ICT/10 - Operating System/OS_MCQ` · **Written model answers:** `Written/ICT/06 - Operating System/OS_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All numerical answers below were checked by running them.

---

## 📑 Contents

1. 🟠 OS basics: functions, types, kernel, system calls
2. 🔴 Processes
3. 🔴 Threads
4. 🔴 CPU scheduling
5. 🟠 Process synchronisation
6. 🔴 Deadlock
7. 🔴 Memory management: contiguous allocation and paging
8. 🔴 Virtual memory and page replacement
9. 🟠 Disk structure and disk scheduling
10. 🟠 File systems
11. 🟢 I/O systems
12. 🟢 Protection, security and Linux basics
13. ⚠️ Exam traps and quick revision

---

## 🟠 1. OS basics: functions, types, kernel, system calls

### 1.1 What an operating system is

An **operating system** is system software that acts as an **intermediary between the user and the hardware**. It manages hardware resources and provides services to application programs. It is called a **resource manager** (allocates CPU, memory, devices) and a **control program** (prevents errors and misuse).

```
   +--------------------------------------------+
   |   Users                                    |
   +--------------------------------------------+
   |   Application programs (browser, CBS app)  |
   +--------------------------------------------+
   |   System programs (shell, compilers)       |
   +--------------------------------------------+
   |   Operating system (kernel)                |
   +--------------------------------------------+
   |   Hardware (CPU, memory, I/O devices)      |
   +--------------------------------------------+
```

**Functions of an OS:**
- **Process management:** create, schedule, terminate processes; synchronisation; deadlock handling.
- **Memory management:** allocate and free memory; virtual memory; protection.
- **File management:** create, delete, organise files and directories; access control.
- **Device (I/O) management:** drivers, buffering, spooling.
- **Storage management:** disk scheduling, free-space management.
- **Security and protection:** authentication, permissions.
- **User interface:** command line (CLI) or graphical (GUI).
- **Networking**, error detection, accounting (resource usage).

### 1.2 Types of operating system

| Type | Idea | Example / use |
|---|---|---|
| **Batch** | Jobs with similar needs are grouped and run without user interaction | Early IBM mainframes; payroll, end-of-day bank processing |
| **Multiprogramming** | Several programs in memory; when one waits for I/O, the CPU runs another → **keeps the CPU busy** | Basis of all modern OSs |
| **Multitasking / time-sharing** | CPU switches rapidly among tasks with a **time slice**, so each user gets quick response | UNIX, Windows, Linux |
| **Multiprocessing** | Two or more CPUs share memory; **symmetric (SMP)** (all CPUs equal) or **asymmetric** (master–slave) | Servers, multicore PCs |
| **Distributed** | Many networked computers appear as one system; resources shared | Cluster systems, cloud |
| **Network OS** | Provides file/printer sharing and user management over a network | Windows Server, Novell NetWare |
| **Real-time (RTOS)** | Must respond **within strict time limits** | Pacemakers, ATMs' card readers, industrial control |
| **Embedded** | Built into devices with limited resources | Routers, smart cards, POS terminals |
| **Mobile** | Touch, power management, apps | Android (Linux kernel), iOS |

**Real-time OS:**
- **Hard real-time:** missing a deadline is a **system failure** (airbag, pacemaker, missile control). Examples: VxWorks, QNX.
- **Soft real-time:** occasional misses are tolerated with reduced quality (video streaming, online games).

📝 **Multiprogramming** aims to **maximise CPU utilisation**; **time-sharing** aims to **minimise response time**. Degree of multiprogramming = number of processes in memory.

### 1.3 Kernel and OS structure

The **kernel** is the core of the OS that always stays in memory and runs in **kernel (privileged) mode**: it handles process scheduling, memory, interrupts and devices. The **shell** is the command interpreter that lets users talk to the kernel (bash, PowerShell).

| Structure | Description | Example |
|---|---|---|
| Simple / monolithic-like | Little separation of functions | MS-DOS |
| **Monolithic kernel** | All OS services in one large kernel space; fast but a bug can crash everything | **Linux**, traditional UNIX |
| **Microkernel** | Only basic services (IPC, scheduling, low-level memory) in the kernel; others run as user-space servers; more reliable and secure, slower (message passing) | Minix, QNX, Mach |
| **Hybrid** | Mix of both | **Windows NT/10/11**, macOS (XNU) |
| Layered | OS built in layers; each uses only lower layers | THE OS |
| Modular | Core kernel + loadable modules | Linux modules, Solaris |
| Exokernel | Minimal kernel; applications manage resources directly | Research systems |

### 1.4 Dual mode, system calls and interrupts

- **Dual-mode operation:** a **mode bit** in the CPU: **kernel mode (0)** can execute privileged instructions (I/O, changing page tables, disabling interrupts); **user mode (1)** cannot. This protects the OS from user programs.
- **System call:** the programming interface through which a user program **requests a service from the kernel**. It causes a **trap** (software interrupt), switches to kernel mode, runs the service, then returns to user mode.

| Category | Examples (UNIX) | Windows equivalent |
|---|---|---|
| Process control | `fork()`, `exec()`, `exit()`, `wait()` | `CreateProcess()`, `ExitProcess()` |
| File management | `open()`, `read()`, `write()`, `close()` | `CreateFile()`, `ReadFile()` |
| Device management | `ioctl()`, `read()`, `write()` | `SetConsoleMode()` |
| Information maintenance | `getpid()`, `alarm()`, `sleep()` | `GetCurrentProcessID()` |
| Communication | `pipe()`, `shmget()`, `mmap()` | `CreatePipe()` |
| Protection | `chmod()`, `umask()`, `chown()` | `SetFileSecurity()` |

- **Interrupt:** a signal that makes the CPU stop the current work and run an **interrupt service routine (ISR)**. **Hardware interrupts** come from devices (keyboard, disk, timer); **software interrupts (traps/exceptions)** come from programs (system calls, division by zero, page faults). The **interrupt vector** table holds the ISR addresses.
- The **timer interrupt** lets the OS take the CPU back from a running process (needed for preemptive scheduling).

### 1.5 Booting

**Booting** is the process of starting the computer and loading the OS into memory.

```
 Power on --> BIOS/UEFI firmware (in ROM/flash) --> POST (Power-On Self-Test: checks RAM, devices)
          --> Bootloader (from MBR or the EFI system partition; e.g. GRUB, Windows Boot Manager)
          --> Kernel loaded into RAM and initialised --> init/systemd (PID 1) --> services --> login
```

- **Cold boot** = starting from power off; **warm boot** = restart without cutting power.
- **MBR** (Master Boot Record) is the first sector (512 bytes) of a disk; the modern alternative is **GPT** with UEFI.

---

## 🔴 2. Processes

### 2.1 Process vs program

- A **program** is a **passive** entity: an executable file on disk.
- A **process** is a **program in execution**: an **active** entity with a program counter, registers and allocated resources. One program can create many processes (several open browser windows).

**A process in memory:**

```
   max  +------------------+
        |      Stack       |  local variables, function parameters, return addresses (grows down)
        |        |         |
        |        v         |
        |                  |
        |        ^         |
        |        |         |
        |       Heap       |  dynamically allocated memory: malloc/new (grows up)
        +------------------+
        |       Data       |  global and static variables
        +------------------+
        |       Text       |  program code (read-only)
     0  +------------------+
```

### 2.2 Process states

```
                 admitted                 scheduler dispatch                  exit
    NEW -------------------> READY -------------------------> RUNNING ---------------> TERMINATED
                              ^  ^      interrupt / time-out      |
                              |  +--------------------------------+
                              |                                    | I/O or event wait
                              |      I/O or event completion       v
                              +---------------------------------- WAITING (BLOCKED)
```

| State | Meaning |
|---|---|
| **New** | Being created |
| **Ready** | In memory, waiting for the CPU |
| **Running** | Instructions are being executed (one process per CPU core at a time) |
| **Waiting / Blocked** | Waiting for an event (I/O completion, a signal) |
| **Terminated** | Finished; resources being released |
| Suspended ready / suspended blocked | Swapped out to disk by the medium-term scheduler (7-state model) |

📝 Running → Ready happens on **preemption** (time quantum expired or a higher-priority process arrived). Waiting → **Ready** (never directly Waiting → Running).

### 2.3 Process Control Block (PCB)

The OS keeps one **PCB** (task control block) for each process. It contains:
- **Process ID (PID)** and parent PID.
- **Process state.**
- **Program counter** (address of the next instruction).
- **CPU registers.**
- **CPU-scheduling information:** priority, pointers to scheduling queues.
- **Memory-management information:** base/limit registers, page tables.
- **Accounting information:** CPU time used, time limits.
- **I/O status information:** open files, allocated devices.

### 2.4 Context switch

A **context switch** saves the state (PCB) of the running process and loads the state of the next one. It is **pure overhead**: no useful work is done during it. Its time depends on hardware support (number of registers, memory speed). Too-small time quanta in Round Robin cause too many context switches.

### 2.5 Schedulers and queues

| Scheduler | Also called | Decides | Frequency |
|---|---|---|---|
| **Long-term** | Job scheduler | Which jobs are **admitted** into memory (controls the **degree of multiprogramming**; aims for a mix of CPU-bound and I/O-bound jobs) | Seldom (seconds/minutes) |
| **Short-term** | **CPU scheduler** | Which ready process gets the **CPU** next | Very often (milliseconds) → must be fast |
| **Medium-term** | Swapper | Which processes to **swap out/in** (suspend) to reduce memory load | Occasionally |

**Dispatcher:** the module that actually gives the CPU to the selected process (context switch, switch to user mode, jump to the PC). The time it takes is the **dispatch latency**.

- **CPU-bound process:** long CPU bursts, little I/O (scientific calculation). **I/O-bound:** many short CPU bursts with frequent I/O (interactive, database).
- Queues: **job queue** (all processes), **ready queue**, **device queues**.

### 2.6 Process creation and termination

- A parent process creates **child** processes, forming a **process tree** (`init`/`systemd` with PID 1 is the root on Linux).
- **`fork()`** creates a child that is a **copy** of the parent. It returns **0 in the child**, the **child's PID in the parent**, and **−1 on failure**. **`exec()`** replaces the process's memory with a new program. **`wait()`** makes the parent wait for a child to finish. **`exit()`** terminates.

**fork() count (📝):** n `fork()` calls executed in sequence produce **2ⁿ processes** in total (**2ⁿ − 1 children**).

```c
for (int i = 0; i < 3; i++) fork();     /* 2^3 = 8 processes, 7 new ones */
fork(); fork(); printf("hi\n");         /* "hi" printed 4 times */
```

- **Zombie process:** has **finished**, but its parent has **not yet called `wait()`** to read its exit status; its PCB entry remains.
- **Orphan process:** its **parent terminated first**; it is adopted by `init`/`systemd`.
- **Daemon:** background service process with no controlling terminal (sshd, cron).

### 2.7 Inter-Process Communication (IPC)

Processes are **independent** (cannot affect each other) or **cooperating** (share data). Cooperating processes need IPC:

| Model | How | Pros / cons |
|---|---|---|
| **Shared memory** | A memory region is mapped into both processes | **Fastest** (no kernel after setup), but processes must **synchronise** themselves |
| **Message passing** | `send()`/`receive()` through the kernel | Easier, works across computers; slower (system calls) |

IPC mechanisms: **pipes** (one-way; ordinary pipes need a parent–child relationship; **named pipes/FIFOs** do not), message queues, shared memory, **sockets** (network), signals, RPC (Remote Procedure Call).

---

## 🔴 3. Threads

### 3.1 What a thread is

A **thread** is the **smallest unit of CPU execution** inside a process ("lightweight process"). Threads of one process **share** the code, data (globals), heap and open files, but each has its **own** thread ID, **program counter, register set and stack**.

| Basis | Process | Thread |
|---|---|---|
| Definition | Program in execution | Unit of execution inside a process |
| Weight | Heavyweight | **Lightweight** |
| Memory | **Own address space** | **Shares** the process's address space |
| Communication | Needs IPC (slow) | Through shared memory (fast) |
| Creation and context switch | Slow, costly | **Fast, cheap** |
| Failure | Isolated from other processes | One faulty thread can crash the whole process |
| Owns | PCB, code, data, heap, files | TCB, stack, registers, program counter |

**Benefits of multithreading:** **responsiveness** (UI stays active while another thread works), **resource sharing**, **economy** (cheaper than processes), **scalability** on multicore CPUs. Example: a web server handles each client request in a separate thread.

### 3.2 User-level vs kernel-level threads

| Basis | User-level threads | Kernel-level threads |
|---|---|---|
| Managed by | A thread library in user space | The **OS kernel** |
| Kernel knows about them? | No (sees one process) | Yes |
| Switching | Very fast (no kernel call) | Slower (kernel involved) |
| Blocking system call | **Blocks the whole process** | Blocks only that thread |
| Multiprocessor use | Cannot run in parallel on several CPUs | Can run in parallel |
| Example | Old Java green threads, GNU Portable Threads | Windows threads, Linux (NPTL) threads |

### 3.3 Multithreading models

| Model | Mapping | Note |
|---|---|---|
| **Many-to-one** | Many user threads → one kernel thread | One blocking call blocks all; no parallelism |
| **One-to-one** | Each user thread → its own kernel thread | True parallelism; creating many threads is costly (Linux, Windows) |
| **Many-to-many** | Many user threads → a smaller or equal number of kernel threads | Flexible (older Solaris) |
| Two-level | Many-to-many plus some one-to-one bindings | |

📝 **Concurrency** = several tasks make progress over the same period (possibly by interleaving on one core). **Parallelism** = several tasks run **at the same instant** on multiple cores.

---

## 🔴 4. CPU scheduling

### 4.1 Criteria and formulas

| Criterion | Meaning | Goal |
|---|---|---|
| **CPU utilisation** | % of time the CPU is busy | Maximise |
| **Throughput** | Processes completed per unit time | Maximise |
| **Turnaround time (TAT)** | Submission to completion | Minimise |
| **Waiting time (WT)** | Total time spent in the ready queue | Minimise |
| **Response time (RT)** | Submission to **first** response (first CPU run) | Minimise (interactive systems) |

**Formulas (📝):**\
**TAT = Completion time (CT) − Arrival time (AT)**\
**WT = TAT − Burst time (BT)**\
**RT = Time of first CPU allocation − AT**\
Average = sum ÷ number of processes.

- **Preemptive scheduling:** the OS can take the CPU away from a running process (time-out, higher-priority arrival).
- **Non-preemptive:** a process keeps the CPU until it finishes or blocks.

### 4.2 Algorithms

| Algorithm | Preemptive? | Rule | Advantages | Disadvantages |
|---|---|---|---|---|
| **FCFS** (First Come First Served) | No | In order of arrival (FIFO queue) | Simple, fair in order | **Convoy effect**: short jobs wait behind a long one; high average WT |
| **SJF** (Shortest Job First) | No | Smallest burst first | **Minimum average waiting time** (provably optimal) | Burst length must be predicted; **starvation** of long jobs |
| **SRTF** (Shortest Remaining Time First) | Yes | Preemptive SJF: a new shorter job preempts | Even lower average WT | Starvation; more context switches |
| **Priority** | Either | Highest priority first (often smaller number = higher priority) | Important jobs first | **Starvation** → solved by **aging** (gradually raise the priority of waiting processes) |
| **Round Robin (RR)** | Yes | Each process gets a **time quantum** in turn (circular queue) | Fair; **good response time**; designed for time-sharing | Higher average TAT; performance depends on the quantum |
| **Multilevel queue** | Yes | Separate queues (system, interactive, batch) with fixed priority between them | Different policies per class | Processes cannot move; starvation of low queues |
| **Multilevel feedback queue (MLFQ)** | Yes | Processes **move between queues**: CPU-hungry ones sink, waiting ones rise | Most flexible and general; favours short/interactive jobs | Most complex to tune |
| HRRN (Highest Response Ratio Next) | No | Response ratio = (WT + BT) / BT, highest first | Favours short jobs but prevents starvation | Needs burst estimate |

📝 **Round Robin quantum:** if the quantum is **very large**, RR becomes **FCFS**; if it is **very small**, context-switch overhead dominates. Rule of thumb: about 80% of CPU bursts should be shorter than the quantum.

**Predicting the next CPU burst (exponential averaging):** τₙ₊₁ = α·tₙ + (1 − α)·τₙ, with 0 ≤ α ≤ 1 (α = 0.5 is common).

### 4.3 Worked example: FCFS, SJF, SRTF and RR

| Process | Arrival | Burst |
|---|---|---|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

**FCFS**
```
| P1       | P2   | P3        | P4    |
0          8      12          21      26
```

**SJF (non-preemptive):** at t = 8, ready = P2 (4), P3 (9), P4 (5) → P2, then P4, then P3.
```
| P1       | P2   | P4    | P3        |
0          8      12      17          26
```

**SRTF (preemptive SJF):** at t = 1, P2 (4) < P1's remaining 7 → P1 is preempted.
```
|P1| P2   | P4    | P1      | P3        |
0  1      5       10        17          26
```

**Round Robin, quantum = 4**
```
| P1 | P2 | P3 | P4 | P1 | P3 |P4| P3 |
0    4    8    12   16   20   24 25   26
```

| | FCFS CT / TAT / WT | SJF CT / TAT / WT | SRTF CT / TAT / WT | RR (q = 4) CT / TAT / WT |
|---|---|---|---|---|
| P1 | 8 / 8 / 0 | 8 / 8 / 0 | 17 / 17 / 9 | 20 / 20 / 12 |
| P2 | 12 / 11 / 7 | 12 / 11 / 7 | 5 / 4 / 0 | 8 / 7 / 3 |
| P3 | 21 / 19 / 10 | 26 / 24 / 15 | 26 / 24 / 15 | 26 / 24 / 15 |
| P4 | 26 / 23 / 18 | 17 / 14 / 9 | 10 / 7 / 2 | 25 / 22 / 17 |
| **Average TAT** | **15.25** | **14.25** | **13.0** | **18.25** |
| **Average WT** | **8.75** | **7.75** | **6.5** | **11.75** |

SRTF gives the lowest average waiting time. RR gives the worst TAT here, but no process ever waits more than (n − 1) × quantum for its next turn, which is why time-sharing systems use it.

### 4.4 Worked example: priority scheduling

All arrive at time 0; smaller number = higher priority.

| Process | Burst | Priority | Start (= WT) |
|---|---|---|---|
| P2 | 1 | 1 | 0 |
| P5 | 5 | 2 | 1 |
| P1 | 10 | 3 | 6 |
| P3 | 2 | 4 | 16 |
| P4 | 1 | 5 | 18 |

```
|P2| P5    | P1          | P3 |P4|
0  1       6             16   18 19
```
Average WT = (0 + 1 + 6 + 16 + 18) / 5 = **8.2**.

### 4.5 Multiprocessor and real-time scheduling

- **Processor affinity:** keep a process on the same CPU to reuse its cache. **Load balancing:** push/pull migration between CPU queues.
- **Rate Monotonic (RM):** static priorities; **shorter period = higher priority**.
- **Earliest Deadline First (EDF):** dynamic priorities; the nearest deadline runs first (optimal on one CPU).
- **Priority inversion:** a high-priority task waits for a lock held by a low-priority task, while a medium-priority task keeps running. Fix: **priority inheritance** (the low task temporarily inherits the high priority). Famous case: Mars Pathfinder (1997).

---

## 🟠 5. Process synchronisation

### 5.1 Race condition and critical section

- **Race condition:** the result depends on the **order** in which concurrent processes/threads access shared data. Example: two ATMs withdraw from the same account at the same time; both read balance 10,000, both write 10,000 − 5,000 = 5,000, so one withdrawal is lost.
- **Critical section (CS):** the part of code that accesses shared data.

```
do {
    entry section          /* ask permission to enter */
        critical section   /* use shared data */
    exit section           /* release */
        remainder section
} while (true);
```

**Three requirements of a correct solution (📝):**
1. **Mutual exclusion:** at most one process in its critical section at a time.
2. **Progress:** if no one is in the CS, only processes wanting to enter take part in deciding who enters, and the decision cannot be postponed forever.
3. **Bounded waiting:** there is a limit on how many times others can enter before a waiting process gets its turn (no starvation).

### 5.2 Software and hardware solutions

- **Peterson's solution** (two processes): uses `flag[2]` (I want to enter) and `turn` (whose turn). Satisfies all three requirements in software (may fail on modern CPUs that reorder instructions without memory barriers).
- **Disabling interrupts:** works on a single CPU but is dangerous and does not work on multiprocessors.
- **Hardware atomic instructions:** **Test-and-Set** and **Compare-and-Swap** execute atomically; used to build **spinlocks**.
- **Busy waiting (spinlock):** a process loops while waiting; wastes CPU but avoids a context switch for short waits on multiprocessors.

### 5.3 Semaphores

A **semaphore** (Dijkstra, 1965) is an integer variable S accessed only through two **atomic** operations:

```
wait(S)   { while (S <= 0) ; /* busy wait */  S--; }   /* also called P(), down() */
signal(S) { S++; }                                      /* also called V(), up()   */
```

In the blocking implementation, `wait` puts the process in the semaphore's queue instead of spinning, and the value may become **negative**: its magnitude = number of waiting processes.

| Type | Values | Use |
|---|---|---|
| **Binary semaphore** | 0 or 1 | Mutual exclusion (like a lock) |
| **Counting semaphore** | Any integer | Control access to a resource with **N instances** (initialise to N) |

**Mutex vs semaphore:**

| Mutex | Semaphore |
|---|---|
| Locking mechanism with **ownership**: only the thread that locked it can unlock it | Signalling mechanism; any process can signal |
| Binary (locked/unlocked) | Binary or counting |
| Protects one resource | Can count N resources; also used for ordering (signalling) |

**Semaphore numericals (📝):**
- S = 10; 6 P (wait) and 4 V (signal) operations → 10 − 6 + 4 = **8**.
- S = 7; 20 P and 15 V operations → 7 − 20 + 15 = **2**.
- Counting semaphore initialised to 5 with 8 processes calling wait → **3 processes block** (S = −3 in the blocking version).

**Problems with semaphores:** wrong order of wait/signal causes **deadlock**; forgetting signal causes starvation; they are error-prone, so higher-level **monitors** exist.

### 5.4 Monitors

A **monitor** is a high-level language construct (abstract data type) in which **only one process can be active at a time**; mutual exclusion is automatic. **Condition variables** (`x.wait()`, `x.signal()`) let processes wait inside the monitor. Java's `synchronized` methods with `wait()`/`notify()` work like monitors.

### 5.5 Classical synchronisation problems

**1. Producer-consumer (bounded buffer of n slots):**

```
semaphore mutex = 1, empty = n, full = 0;

Producer:                     Consumer:
  wait(empty);                  wait(full);
  wait(mutex);                  wait(mutex);
    add item to buffer;           remove item from buffer;
  signal(mutex);                signal(mutex);
  signal(full);                 signal(empty);
```
📝 Swapping `wait(empty)` and `wait(mutex)` in the producer can cause **deadlock** (the producer holds mutex while waiting for a free slot that the consumer can never create).

**2. Readers-writers:** many readers may read together, but a writer needs **exclusive** access. The first variant favours readers (writers may starve); the second favours writers. Uses `rw_mutex = 1`, `mutex = 1`, `read_count = 0`.

**3. Dining philosophers:** 5 philosophers, 5 chopsticks; each needs both neighbours' chopsticks to eat. If all pick up their left chopstick at once → **deadlock**. Fixes: allow at most **4** philosophers at the table, pick up both chopsticks only if both are free (inside a CS), or an **asymmetric** rule (odd philosophers pick left first, even ones right first).

**4. Sleeping barber:** a barber, a chair and n waiting chairs; customers leave if all chairs are full.

---

## 🔴 6. Deadlock

### 6.1 Definition and conditions

A **deadlock** is a situation where a set of processes are **all blocked**, each **holding a resource** and **waiting for a resource held by another** in the set, so none can proceed.

```
     holds            waits for
  P1 -------> R1  <-----------  P2
   ^                             |
   | waits for            holds  |
   +-------------  R2  <---------+
```

**Four necessary (Coffman) conditions (📝): all four must hold at the same time.**
1. **Mutual exclusion:** at least one resource is non-sharable.
2. **Hold and wait:** a process holds at least one resource while waiting for others.
3. **No preemption:** a resource cannot be forcibly taken away; it is released only voluntarily.
4. **Circular wait:** a circular chain P1 → P2 → … → Pn → P1, each waiting for the next.

### 6.2 Resource-Allocation Graph (RAG)

- Circles = processes; rectangles = resource types; dots inside = instances.
- **Request edge** P → R; **assignment edge** R → P.
- **No cycle → no deadlock.**
- **Cycle + every resource has a single instance → deadlock.**
- **Cycle + multiple instances → deadlock possible, but not certain.**
- Single-instance resources: a **wait-for graph** (processes only) is used for detection.

### 6.3 Methods of handling deadlocks

| Method | Idea |
|---|---|
| **Prevention** | Design the system so that **one of the four conditions can never hold** |
| **Avoidance** | Use advance information (maximum needs) and grant a request **only if the system stays in a safe state** (Banker's algorithm) |
| **Detection and recovery** | Allow deadlocks, detect them periodically, then recover |
| **Ignore (ostrich algorithm)** | Pretend deadlocks never happen; reboot if one does. Used by **most general-purpose OSs (Windows, Linux)** because deadlocks are rare and prevention is costly |

**Prevention: breaking each condition**

| Condition | How to break it | Drawback |
|---|---|---|
| Mutual exclusion | Make resources sharable (read-only files, spooling the printer) | Not possible for many resources |
| Hold and wait | Request **all resources at once** before starting, or release all before requesting new ones | Low utilisation, starvation |
| No preemption | If a request cannot be granted, **release held resources** (or preempt others') | Only for resources whose state can be saved (CPU, memory) |
| **Circular wait** | Number all resource types and **request them only in increasing order** | Most practical method |

### 6.4 Deadlock avoidance: Banker's algorithm

**Safe state:** there exists at least one order (**safe sequence**) in which every process can get its maximum need and finish. **Safe → no deadlock. Unsafe → deadlock possible (not certain).**

**Data structures:** Available, Max, Allocation, **Need = Max − Allocation**.\
**Safety algorithm:** Work = Available. Repeatedly find a process with Need ≤ Work, pretend it finishes (Work = Work + its Allocation), and mark it finished. If all finish → safe.\
**Resource-request algorithm:** grant a request only if Request ≤ Need, Request ≤ Available, and the resulting state is safe.

**Worked example (5 processes, resource types A = 10, B = 5, C = 7):**

| Process | Allocation (A B C) | Max (A B C) | **Need** (A B C) |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

**Available = (3, 3, 2).**

| Step | Process (Need ≤ Work) | Work after it finishes |
|---|---|---|
| 1 | P1: (1, 2, 2) ≤ (3, 3, 2) ✓ | (3, 3, 2) + (2, 0, 0) = **(5, 3, 2)** |
| 2 | P3: (0, 1, 1) ≤ (5, 3, 2) ✓ | + (2, 1, 1) = **(7, 4, 3)** |
| 3 | P4: (4, 3, 1) ≤ (7, 4, 3) ✓ | + (0, 0, 2) = **(7, 4, 5)** |
| 4 | P0: (7, 4, 3) ≤ (7, 4, 5) ✓ | + (0, 1, 0) = **(7, 5, 5)** |
| 5 | P2: (6, 0, 0) ≤ (7, 5, 5) ✓ | + (3, 0, 2) = **(10, 5, 7)** |

All processes can finish → the system is **safe**; safe sequence **⟨P1, P3, P4, P0, P2⟩** (other safe sequences also exist).\
Check: final Work (10, 5, 7) = total resources ✓.

**Banker's complexity:** O(m × n²) for n processes and m resource types.

### 6.5 Detection and recovery

- **Detection:** single instance → look for a **cycle in the wait-for graph** (O(n²)); multiple instances → a Banker-like detection algorithm using current requests instead of maximum needs.
- **Recovery by process termination:** abort **all** deadlocked processes, or abort **one at a time** until the cycle breaks (choose the victim by priority, work done, resources held).
- **Recovery by resource preemption:** take resources from a victim, **roll it back** to a safe checkpoint; avoid **starvation** by limiting how often the same process is chosen.

### 6.6 Deadlock numericals (📝)

**Minimum resources to guarantee no deadlock:** n processes, each needing at most k instances of one resource type → **n(k − 1) + 1**.
- 3 processes, each needs 2 → 3 × 1 + 1 = **4**.
- 4 processes, each needs 3 → 4 × 2 + 1 = **9**.

**Maximum processes for a given number of resources R** (each needs k): largest n with n(k − 1) + 1 ≤ R. Example: R = 6, k = 3 → n(2) + 1 ≤ 6 → **n = 2**.

**Deadlock vs starvation:**

| Deadlock | Starvation |
|---|---|
| Processes wait for **each other** forever | A process waits **indefinitely** while others proceed |
| Circular wait | Caused by unfair scheduling/priority |
| No progress at all for those processes | System progresses, one process does not |
| Fixed by prevention/avoidance/recovery | Fixed by **aging** |

**Livelock:** processes keep changing state in response to each other but make no progress (two people stepping aside in a corridor).

---

## 🔴 7. Memory management: contiguous allocation and paging

### 7.1 Basic concepts

- **Logical (virtual) address:** generated by the CPU. **Physical address:** the actual location in RAM.
- **MMU (Memory Management Unit):** hardware that translates logical → physical addresses at run time.
- **Address binding** can happen at **compile time** (absolute code), **load time** (relocatable code) or **execution time** (needs MMU support; used by modern OSs).
- **Base (relocation) and limit registers:** physical = base + logical, if logical < limit; otherwise a trap (protection).
- **Swapping:** moving a whole process between memory and disk (backing store).
- **Dynamic loading:** a routine is loaded only when called. **Dynamic linking:** library code is linked at run time (DLLs, `.so` shared libraries).

### 7.2 Contiguous allocation

| Scheme | Description | Fragmentation |
|---|---|---|
| **Fixed (static) partitioning** | Memory divided into fixed-size partitions at boot | **Internal** (unused space inside a partition) |
| **Variable (dynamic) partitioning** | A partition of the exact size is created for each process | **External** (free memory scattered in small holes) |

**Placement algorithms (variable partitions):**

| Algorithm | Choose | Notes |
|---|---|---|
| **First fit** | The **first** hole that is big enough | **Fastest**; generally good |
| **Best fit** | The **smallest** hole that is big enough | Leaves tiny useless holes; must search the whole list |
| **Worst fit** | The **largest** hole | Leaves large leftover holes; usually worst |
| Next fit | Like first fit, but starts from where the last search ended | |

**Worked example:** holes of 100, 500, 200, 300, 600 KB (in order); processes of 212, 417, 112, 426 KB arrive in order.

| Process | First fit | Best fit | Worst fit |
|---|---|---|---|
| 212 KB | 500 (leaves 288) | **300** (leaves 88) | **600** (leaves 388) |
| 417 KB | 600 (leaves 183) | 500 (leaves 83) | 500 (leaves 83) |
| 112 KB | 288 (leftover of 500) | 200 (leaves 88) | 388 (leftover of 600) |
| 426 KB | **Must wait** | **600** | **Must wait** |

Here **best fit** is the only one that places all four processes.

**Fragmentation:**
- **Internal fragmentation:** allocated memory is slightly larger than requested; the unused part is **inside** the allocated block (fixed partitions, **paging**: the last page of a process).
- **External fragmentation:** enough total free memory exists, but it is **not contiguous** (variable partitions, **segmentation**).
- **Fixes for external fragmentation:** **compaction** (move processes together; costly, needs dynamic relocation) or **non-contiguous allocation** (paging, segmentation).
- **50-percent rule:** with first fit, for every N allocated blocks about 0.5N blocks are lost to fragmentation (one-third of memory may be unusable).

### 7.3 Paging

**Paging** divides **logical memory** into fixed-size **pages** and **physical memory** into **frames** of the **same size**. Any page can go into any free frame, so a process need not be contiguous. **No external fragmentation**; small **internal fragmentation** (on average half a page per process).

```
  Logical address:  | page number p | offset d |
                          |                 |
                          v                 |
                     Page table             |
                     p -> frame f           |
                          |                 |
                          v                 v
  Physical address: |   frame f    | offset d |
```

**Address split:** page size = 2ᵈ bytes → offset = **d** bits; logical address of m bits → page number = **m − d** bits → number of pages = 2^(m − d).

**Worked example 1 (translation):** page size 1 KB (1,024 bytes); logical address 2,500; page table maps page 2 → frame 5.\
Page = ⌊2500 / 1024⌋ = **2**, offset = 2500 − 2048 = **452**.\
Physical address = 5 × 1024 + 452 = **5,572**.

**Worked example 2 (page-table size):** 32-bit logical address, page size 4 KB (2¹²), page-table entry 4 bytes.\
Offset = 12 bits, page number = 20 bits → 2²⁰ entries → page table = 2²⁰ × 4 B = **4 MB** per process.\
If physical memory is 1 GB (2³⁰) → frames = 2³⁰ / 2¹² = 2¹⁸ → frame number = **18 bits**.

**Page-table entry bits:** frame number, **valid/invalid** bit (page in memory?), protection bits (read/write/execute), **dirty (modified) bit** (must write back before replacing), **reference bit** (used recently?).

### 7.4 TLB (Translation Lookaside Buffer)

Every memory access with a page table in memory needs **two** accesses (page table + data). The **TLB** is a small, fast **associative cache** of recent page → frame translations.

**Effective access time (EAT):** h = TLB hit ratio, t = TLB lookup time, m = memory access time\
**EAT = h(t + m) + (1 − h)(t + 2m)**

**Example:** t = 20 ns, m = 100 ns, h = 0.8\
EAT = 0.8 × 120 + 0.2 × 220 = 96 + 44 = **140 ns** (40% slowdown compared with 100 ns).\
With h = 0.98: 0.98 × 120 + 0.02 × 220 = 117.6 + 4.4 = **122 ns**.

### 7.5 Large page tables

- **Hierarchical (multi-level) paging:** page the page table itself. 32-bit address with 4 KB pages → **10-bit outer index + 10-bit inner index + 12-bit offset**. Only the parts of the table in use need memory.
- **Hashed page table:** used for address spaces larger than 32 bits.
- **Inverted page table:** **one entry per physical frame** (not per page) holding (process ID, page number). Saves memory, but lookups are slower (search or hashing).

### 7.6 Segmentation

**Segmentation** divides a program into **variable-size logical units** called **segments** (code, data, stack, functions, arrays), matching the programmer's view. A logical address is **(segment number, offset)**; the **segment table** holds the **base** and **limit** of each segment.

**Example:** segment 2 has base 4300 and limit 400.\
(2, 53) → 53 < 400 → physical = 4300 + 53 = **4,353**.\
(2, 500) → 500 ≥ 400 → **trap: addressing error** (segmentation fault).

| Basis | Paging | Segmentation |
|---|---|---|
| Unit | Fixed-size **pages** | Variable-size **segments** |
| Size decided by | Hardware/OS | Programmer/compiler (logical units) |
| Visible to programmer | **No** | **Yes** |
| Fragmentation | **Internal** | **External** |
| Address | Page number + offset | Segment number + offset |
| Table | Page table (frame numbers) | Segment table (base + limit) |
| Sharing and protection | Harder (per page) | Natural (per logical unit) |

**Segmentation with paging** (segments are themselves paged) combines the benefits: used by Intel x86 (IA-32).

---

## 🔴 8. Virtual memory and page replacement

### 8.1 Virtual memory

**Virtual memory** separates logical memory from physical memory, so a program can be **larger than physical RAM**: only the needed parts are kept in memory; the rest stays on disk (swap space). Benefits: bigger programs, more processes in memory (higher multiprogramming), less I/O to load programs, easy sharing (shared libraries).

**Demand paging:** a page is loaded **only when it is first referenced** (a "lazy swapper"). **Pure demand paging** starts a process with no pages in memory.

### 8.2 Page fault

A **page fault** happens when a process references a page that is **not in memory** (valid-invalid bit = invalid).

**Handling steps:**
1. The MMU finds the invalid bit → **trap** to the OS.
2. The OS checks that the reference is legal (otherwise it terminates the process: segmentation fault).
3. Find a **free frame** (or choose a victim with a page-replacement algorithm; write it to disk if dirty).
4. Schedule a **disk read** of the needed page into the frame.
5. Update the page table (frame number, valid bit).
6. **Restart the instruction** that caused the fault.

**EAT with page faults:** p = page-fault rate, ma = memory access time\
**EAT = (1 − p) × ma + p × page-fault service time**

**Example:** ma = 200 ns, service time = 8 ms (8,000,000 ns), p = 0.001 (1 fault per 1,000 accesses)\
EAT = 0.999 × 200 + 0.001 × 8,000,000 = 199.8 + 8,000 = **8,199.8 ns ≈ 8.2 µs**, about **40 times slower** than memory. Page faults must be very rare.

### 8.3 Page-replacement algorithms

When no frame is free, the OS chooses a **victim page** to remove.

| Algorithm | Replaces | Notes |
|---|---|---|
| **FIFO** | The page that has been in memory **longest** | Simple; suffers **Belady's anomaly** |
| **Optimal (OPT / MIN)** | The page that will **not be used for the longest time in the future** | **Fewest faults possible**; not implementable (needs the future) → used as a **benchmark** |
| **LRU** (Least Recently Used) | The page **not used for the longest time in the past** | Good approximation of OPT; needs hardware (counters or a stack); **no Belady's anomaly** |
| LFU / MFU | Least / most frequently used | Rarely used |
| **Second chance (clock)** | FIFO, but a page with **reference bit = 1** gets a second chance (bit cleared, skipped) | Practical LRU approximation |
| Enhanced second chance | Uses (reference, dirty) bit pairs; prefers (0, 0) pages | |

**Worked example:** reference string **7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1**, **3 frames**

| Algorithm | Page faults |
|---|---|
| FIFO | **15** |
| LRU | **12** |
| Optimal | **9** |

**FIFO trace (first 10 references):**

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 |
|---|---|---|---|---|---|---|---|---|---|---|
| Frame 1 | 7 | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 |
| Frame 2 | | 0 | 0 | 0 | 0 | **3** | 3 | 3 | **2** | 2 |
| Frame 3 | | | 1 | 1 | 1 | 1 | **0** | 0 | 0 | **3** |
| Fault? | F | F | F | F | – | F | F | F | F | F |

**LRU trace (first 10 references):**

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 |
|---|---|---|---|---|---|---|---|---|---|---|
| Frame 1 | 7 | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 |
| Frame 2 | | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** |
| Frame 3 | | | 1 | 1 | 1 | **3** | 3 | 3 | **2** | 2 |
| Fault? | F | F | F | F | – | F | – | F | F | F |

For the shorter string 7 0 1 2 0 3 0 4 2 3 0 3 2 with 3 frames: FIFO **10**, LRU **9**, Optimal **7** faults.

**Hit ratio** = hits ÷ references. For FIFO above: (20 − 15) / 20 = **25%**.

### 8.4 Belady's anomaly

**Belady's anomaly:** with FIFO, **adding more frames can increase the number of page faults**.\
Reference string **1 2 3 4 1 2 5 1 2 3 4 5**: FIFO with 3 frames → **9** faults; with 4 frames → **10** faults.

📝 **Stack algorithms** (LRU, Optimal) never show Belady's anomaly: the set of pages in memory with n frames is always a subset of those with n + 1 frames. **Only FIFO** (and FIFO-based algorithms) can show it.

### 8.5 Frame allocation, thrashing and working set

- **Frame allocation:** equal (m frames / n processes) or **proportional** to process size. **Global replacement** (take a frame from any process) vs **local** (only from its own frames).
- **Thrashing:** a process spends **more time paging than executing** because it has too few frames for its active pages. CPU utilisation **drops**, the OS sees low utilisation and **adds more processes**, which makes it worse.

```
   CPU
   utilisation
     ^            ___
     |          /     \
     |        /         \    <- thrashing begins
     |      /             \
     |    /                 \
     +------------------------------> degree of multiprogramming
```

- **Causes:** too high a degree of multiprogramming, too little memory, global replacement.
- **Fixes:** reduce multiprogramming (suspend processes), **working-set model**, **page-fault frequency (PFF)** control (give frames when the fault rate is too high, take them when too low), add RAM.
- **Locality of reference:** programs use a small set of pages at a time (temporal and spatial locality); this is why virtual memory works.
- **Working set** WS(t, Δ) = set of pages referenced in the last Δ references. If the sum of all working sets > available frames → thrashing.
- **Copy-on-write (COW):** after `fork()`, parent and child share pages until one of them **writes**, and only then is that page copied. Makes `fork()` fast.

---

## 🟠 9. Disk structure and disk scheduling

### 9.1 Disk structure

A hard disk has **platters**; each surface has concentric **tracks**, divided into **sectors** (traditionally 512 bytes; 4 KB on modern disks). Tracks at the same position on all surfaces form a **cylinder**. A **read/write head** on an arm moves across the surfaces.

**Capacity** = surfaces × tracks per surface × sectors per track × bytes per sector\
**Example:** 16 surfaces × 512 tracks × 64 sectors × 512 bytes = 2⁴ × 2⁹ × 2⁶ × 2⁹ = 2²⁸ bytes = **256 MB**.

**Disk access time = seek time + rotational latency + transfer time**
- **Seek time:** move the head to the right track (the largest component).
- **Rotational latency:** wait for the sector to come under the head. **Average = half a rotation.**
- **Transfer time:** read/write the data.

**Example:** 7,200 rpm → one rotation = 60 / 7200 s = 8.33 ms → average rotational latency = **4.17 ms**. At 15,000 rpm → 4 ms per rotation → 2 ms average latency.

📝 **SSDs** have **no moving parts**, so there is no seek time or rotational latency; disk-scheduling algorithms matter little for them (they use FCFS/NOOP-style schedulers). SSD flash cells wear out after many writes (wear levelling spreads writes).

### 9.2 Disk-scheduling algorithms

**Worked example (classic):** cylinders 0–199; request queue **98, 183, 37, 122, 14, 124, 65, 67**; head at **53**.

| Algorithm | How it works | Order served | Total head movement |
|---|---|---|---|
| **FCFS** | Serve in arrival order | 98, 183, 37, 122, 14, 124, 65, 67 | **640** |
| **SSTF** (Shortest Seek Time First) | Nearest request next | 65, 67, 37, 14, 98, 122, 124, 183 | **236** |
| **SCAN** (elevator), moving toward 0 | Go to one **end of the disk**, then reverse | 37, 14, (0), 65, 67, 98, 122, 124, 183 | **236** |
| SCAN, moving toward 199 | | 65, 67, 98, 122, 124, 183, (199), 37, 14 | **331** |
| **C-SCAN**, moving toward 199 | Go to the end, **jump back to 0**, continue in the same direction | 65 … 183, (199), (0), 14, 37 | **382** (counting the return sweep) |
| **LOOK**, moving toward 199 | Like SCAN, but reverse at the **last request**, not the disk end | 65 … 183, 37, 14 | **299** |
| **C-LOOK**, moving toward 199 | Like C-SCAN, but jump from the last request to the **lowest request** | 65 … 183, 14, 37 | **322** |

**FCFS calculation:** |53−98| + |98−183| + |183−37| + |37−122| + |122−14| + |14−124| + |124−65| + |65−67|\
= 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = **640**

**SSTF calculation:** 53→65 (12) → 67 (2) → 37 (30) → 14 (23) → 98 (84) → 122 (24) → 124 (2) → 183 (59) = **236**

📝 Some books do not count the C-SCAN/C-LOOK return jump as head movement; always state your convention. If the question does not give a direction, assume the head moves toward the **larger** cylinder numbers (or follow the question).

| Algorithm | Advantage | Disadvantage |
|---|---|---|
| FCFS | Fair, simple | Lots of head movement |
| SSTF | Better throughput than FCFS | **Starvation** of far requests; not optimal |
| SCAN | No starvation; good for heavy load | Requests just behind the head wait long; ends visited unnecessarily |
| C-SCAN | **More uniform waiting time** | More movement than SCAN |
| LOOK / C-LOOK | Avoids going to the disk ends | Needs to know the last request |

### 9.3 Disk management

- **Low-level (physical) formatting** creates sectors; **partitioning** divides the disk; **logical formatting** creates a file system.
- **Boot block** holds the bootstrap loader; **bad blocks** are mapped to spare sectors.
- **Swap space** holds pages moved out of RAM.
- **RAID** (combining disks for speed/reliability) is covered in `12_Cloud_Notes` §2.

---

## 🟠 10. File systems

### 10.1 File concepts

A **file** is a named collection of related data on secondary storage. **Attributes:** name, identifier, type, location, size, protection, timestamps, owner. **Operations:** create, open, read, write, seek (reposition), delete, truncate, close.

**Access methods:**
- **Sequential access:** read records in order (tapes, log files).
- **Direct (random) access:** jump to any block by number (databases).
- **Indexed access:** an index points to blocks (indexed sequential, ISAM).

### 10.2 Directory structures

| Structure | Description | Problem / benefit |
|---|---|---|
| **Single-level** | One directory for all files | Name clashes, no grouping |
| **Two-level** | One directory per user (master + user directories) | Users isolated; no sub-grouping |
| **Tree-structured** | Directories and sub-directories (absolute and relative paths) | Most common |
| **Acyclic graph** | Files/directories can be shared through **links** | Sharing; deletion complicates (dangling links) |
| General graph | Cycles allowed | Needs garbage collection and cycle checks |

**Links in UNIX:** a **hard link** is another directory entry for the same inode (cannot cross file systems or link directories; the file survives until the last hard link is deleted). A **soft (symbolic) link** stores a path (can cross file systems; breaks if the target is deleted).

### 10.3 File allocation methods

| Method | How | Advantages | Disadvantages |
|---|---|---|---|
| **Contiguous** | Each file occupies consecutive blocks (start + length) | **Fast sequential and direct access**; simple | **External fragmentation**; files hard to grow |
| **Linked** | Each block points to the next (start, end) | No external fragmentation; files grow easily | **Slow direct access** (follow the chain); a broken pointer loses data; pointer space overhead |
| **FAT** (File Allocation Table) | Linked allocation with all pointers in one table at the start of the disk | Faster random access than plain linking (table can be cached) | Table size grows with the disk |
| **Indexed** | Each file has an **index block** listing all its blocks | **Direct access without external fragmentation** | Index-block overhead; very large files need multi-level/combined indexes |

**UNIX inode (combined scheme):** an inode holds file metadata and **12 direct** block pointers plus **single, double and triple indirect** pointers (it does **not** hold the file name; names are in directory entries).

**Maximum file size example:** block size 4 KB, pointer size 4 bytes → 4096 / 4 = **1,024 pointers per block**.\
Direct: 12 × 4 KB = 48 KB\
Single indirect: 1,024 × 4 KB = 4 MB\
Double indirect: 1,024² × 4 KB = 4 GB\
Triple indirect: 1,024³ × 4 KB = 4 TB\
Maximum ≈ **4 TB** (dominated by the triple indirect block).

### 10.4 Free-space management

| Method | Description |
|---|---|
| **Bit vector (bitmap)** | One bit per block (1 = free, or 0 = free, by convention); easy to find contiguous free blocks; needs space (1 TB disk with 4 KB blocks → 2²⁸ bits = 32 MB) |
| Linked list | Free blocks linked together; no wasted space but slow traversal |
| Grouping | First free block stores addresses of n free blocks |
| Counting | Store (first free block, number of contiguous free blocks) |

### 10.5 Common file systems

| File system | Used by | Notes |
|---|---|---|
| FAT32 | USB drives, older Windows | Max file size **4 GB**; no permissions or journaling |
| exFAT | Large flash drives | No 4 GB file limit |
| **NTFS** | Windows | Journaling, permissions (ACLs), encryption (EFS), compression |
| **ext4** | Linux | Journaling, extents, large files |
| APFS | macOS, iOS | Copy-on-write, snapshots, encryption |
| XFS, Btrfs, ZFS | Servers | Large volumes; Btrfs/ZFS have snapshots and checksums |

**Journaling file system:** writes intended changes to a **journal (log)** before applying them, so after a crash the file system can be repaired quickly and stays consistent (same idea as a database's write-ahead log).

**Mounting:** attaching a file system to a directory (**mount point**) of the existing tree (e.g. a USB drive at `/media/usb`).

---

## 🟢 11. I/O systems

### 11.1 Ways to perform I/O

| Method | How | CPU involvement |
|---|---|---|
| **Programmed I/O (polling)** | CPU repeatedly checks the device status (busy waiting) | High (CPU wastes time) |
| **Interrupt-driven I/O** | Device **interrupts** the CPU when ready; CPU does other work meanwhile | Medium (one interrupt per word/block) |
| **DMA (Direct Memory Access)** | A **DMA controller** transfers a whole block between the device and memory; the CPU is interrupted **once** at the end | **Low**: best for fast, bulk devices (disk, network) |

📝 **Cycle stealing:** the DMA controller takes the memory bus for a cycle, briefly delaying the CPU.

### 11.2 Kernel I/O services

- **Buffering:** a memory area holds data while it moves between devices (copes with speed mismatch; **double buffering** lets one buffer fill while the other is processed).
- **Caching:** keeps a copy of data in faster storage for reuse.
- **Spooling** (Simultaneous Peripheral Operations On-Line): output for a device that cannot interleave jobs (**printer**) is queued on disk and sent one job at a time.
- **Device drivers:** device-specific code that hides hardware details behind a standard interface.
- **Device types:** **block devices** (disk: read/write fixed blocks, random access) vs **character devices** (keyboard, serial: stream of bytes) vs network devices (sockets).
- **Blocking I/O** (process waits) vs **non-blocking** (returns at once) vs **asynchronous** (completion signalled later).

---

## 🟢 12. Protection, security and Linux basics

### 12.1 Protection

- **Protection** = internal mechanism controlling access of processes/users to resources. **Security** = defending against external and internal attacks (see `06_Security_Notes`).
- **Principle of least privilege:** give each program/user only the rights it needs.
- **Access matrix:** rows = domains (users/processes), columns = objects (files, devices), cells = rights. Stored by column as **Access Control Lists (ACLs)** or by row as **capability lists**.
- **Authentication** (passwords, biometrics) and logging/auditing.

### 12.2 Linux file permissions

Each file has permissions for **user (owner), group, others**, each with **read (r = 4), write (w = 2), execute (x = 1)**.

| Octal | Symbolic | Meaning |
|---|---|---|
| **755** | `rwxr-xr-x` | Owner full; group and others read + execute (programs, directories) |
| **644** | `rw-r--r--` | Owner read/write; others read only (normal files) |
| 700 | `rwx------` | Owner only (private scripts) |
| 600 | `rw-------` | Owner read/write only (SSH private keys) |
| 777 | `rwxrwxrwx` | Everyone everything (**insecure**) |

- `chmod 754 file` → `rwxr-xr--`. `chmod u+x file` adds execute for the owner.
- **umask** removes permissions from the defaults (666 for files, 777 for directories): `umask 022` → new files **644**, new directories **755**.
- `chown user:group file` changes the owner. **root** (UID 0) is the superuser; `sudo` runs one command as root.
- Special bits: **SUID** (run as the file's owner, e.g. `passwd`), SGID, **sticky bit** on `/tmp` (only the owner can delete their files).

### 12.3 Common Linux commands

| Command | Purpose |
|---|---|
| `ls -l`, `cd`, `pwd`, `mkdir`, `rmdir`, `rm -r`, `cp`, `mv` | Files and directories |
| `cat`, `less`, `head`, `tail -f` | View files (`tail -f` follows a growing log) |
| `grep "pattern" file` | Search text |
| `find / -name "*.log"` | Find files |
| `ps aux`, `top`, `htop` | Processes |
| `kill PID`, `kill -9 PID` | Send SIGTERM / force kill with SIGKILL |
| `nice`, `renice` | Change priority (−20 highest to 19 lowest) |
| `df -h`, `du -sh` | Disk free space / directory usage |
| `free -h` | Memory usage |
| `tar -czvf`, `gzip` | Archive and compress |
| `ssh`, `scp` | Remote login and copy |
| `crontab -e` | Schedule jobs |
| `man command` | Manual page |
| `\|` (pipe), `>` (redirect, overwrite), `>>` (append) | Combine commands, redirect output |

**cron fields:** minute · hour · day of month · month · day of week. `0 2 * * *` = every day at 02:00 (e.g. nightly backup); `*/15 * * * *` = every 15 minutes.

**Linux directory tree:** `/` root · `/bin` essential commands · `/etc` configuration · `/home` users' files · `/var` variable data and logs (`/var/log`) · `/tmp` temporary · `/dev` device files · `/proc` process information (virtual) · `/boot` kernel and bootloader · `/usr` user programs.

**Facts:** Linux kernel by **Linus Torvalds (1991)**; UNIX by Ken Thompson and Dennis Ritchie at Bell Labs (1969). Windows NT kernel is hybrid; Windows uses the **Registry** for configuration and NTFS.

---

## ⚠️ 13. Exam traps and quick revision

### Exam traps

1. **SJF** gives the minimum **average waiting time**; RR gives the best **response time**.
2. RR with a very large quantum behaves like **FCFS**; with a tiny quantum, context-switch overhead dominates.
3. Priority scheduling and SJF cause **starvation**; the fix is **aging**.
4. FCFS suffers the **convoy effect**.
5. **Paging → internal** fragmentation; **segmentation → external** fragmentation.
6. Only **FIFO** shows **Belady's anomaly**; LRU and Optimal (stack algorithms) never do.
7. Optimal page replacement gives the fewest faults but cannot be implemented.
8. A **safe** state means no deadlock; an **unsafe** state **may** lead to deadlock (not must).
9. All **four** Coffman conditions must hold for a deadlock; breaking any one prevents it.
10. A cycle in the RAG means deadlock **only if** each resource has a single instance.
11. Minimum resources for no deadlock = n(k − 1) + 1.
12. Threads share code, data, heap and files, but **not** stacks or registers.
13. n `fork()` calls → **2ⁿ** processes (2ⁿ − 1 children); `fork()` returns 0 to the child.
14. A **zombie** has finished but is not yet reaped by its parent; an **orphan**'s parent died.
15. Thrashing **lowers** CPU utilisation; adding more processes makes it worse.
16. EAT with TLB = h(t + m) + (1 − h)(t + 2m).
17. Average rotational latency = **half** a rotation.
18. SSTF can cause **starvation**; C-SCAN gives more **uniform** waiting times.
19. A **binary semaphore** is not exactly a mutex: a mutex has ownership.
20. Most desktop OSs use the **ostrich** approach to deadlocks.

### Quick revision table

| Topic | Remember |
|---|---|
| Process states | New → Ready → Running → Waiting → Ready … → Terminated |
| Schedulers | Long-term (admit) · Short-term (CPU) · Medium-term (swap) |
| Formulas | TAT = CT − AT · WT = TAT − BT · RT = first run − AT |
| Optimal scheduling | SJF/SRTF minimise average WT |
| CS requirements | Mutual exclusion · Progress · Bounded waiting |
| Semaphore | wait/P decrements · signal/V increments · binary vs counting |
| Coffman conditions | Mutual exclusion · Hold and wait · No preemption · Circular wait |
| Banker's | Need = Max − Allocation; safe if a safe sequence exists |
| Paging | Page = frame size; offset = log₂(page size) bits; no external fragmentation |
| EAT (page fault) | (1 − p) × ma + p × fault service time |
| Page replacement | OPT ≤ LRU ≤ FIFO (faults, usually); Belady only in FIFO |
| Disk access | Seek + rotational latency + transfer |
| Disk scheduling | FCFS · SSTF · SCAN (elevator) · C-SCAN · LOOK · C-LOOK |
| File allocation | Contiguous (fast, external frag) · Linked/FAT · Indexed (inode) |
| chmod | r = 4, w = 2, x = 1 · 755 = rwxr-xr-x · 644 = rw-r--r-- |
