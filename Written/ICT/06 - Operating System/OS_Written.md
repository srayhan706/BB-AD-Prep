# 💻 Operating System: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 6):** Process vs Thread, Process States · CPU Scheduling (FCFS, SJF, RR, Priority) · Process Synchronization, Semaphore, Mutex · Deadlock · Paging, Segmentation, Virtual Memory · Page Replacement (FIFO, LRU, Optimal) · Fragmentation · Disk Scheduling, File Systems
> (Reference texts: Silberschatz, Galvin & Gagne *Operating System Concepts*; Tanenbaum *Modern Operating Systems*; Stallings *Operating Systems: Internals and Design Principles*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/10 - Operating System/OS_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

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

### Q15. ⭐⭐⭐ 🧮 📜 Banker's algorithm with four resource types. Total instances: A = 3, B = 14, C = 12, D = 12. (a) Find the Need matrix. (b) Is the system safe? Give the safe sequence. (c) Can P1's request (0, 4, 2, 0) be granted? *(BB AD ICT 2025 written)*

| Process | Allocation A B C D | Max A B C D |
|---|---|---|
| P0 | 0 0 1 2 | 0 0 1 2 |
| P1 | 1 0 0 0 | 1 7 5 0 |
| P2 | 1 3 5 4 | 2 3 5 6 |
| P3 | 0 6 3 2 | 0 6 5 2 |
| P4 | 0 0 1 4 | 0 6 5 6 |

**Available = Total − ΣAllocation** = (3, 14, 12, 12) − (2, 9, 10, 12) = **(1, 5, 2, 0)**

**(a) Need = Max − Allocation**

| Process | Need A B C D |
|---|---|
| P0 | 0 0 0 0 |
| P1 | 0 7 5 0 |
| P2 | 1 0 0 2 |
| P3 | 0 0 2 0 |
| P4 | 0 6 4 2 |

**(b) Safety algorithm.** Work = Available; repeatedly pick an unfinished process with Need ≤ Work, then Work = Work + its Allocation.

| Pass | Process | Need ≤ Work? | Work after it finishes |
|---|---|---|---|
| | | | Start: (1, 5, 2, 0) |
| 1 | P0 | (0,0,0,0) ≤ (1,5,2,0) ✓ | (1, 5, 3, 2) |
| 1 | P1 | (0,7,5,0) ≤ (1,5,3,2)? ✗ (B: 7 > 5), skip for now | – |
| 1 | P2 | (1,0,0,2) ≤ (1,5,3,2) ✓ | (2, 8, 8, 6) |
| 1 | P3 | (0,0,2,0) ≤ (2,8,8,6) ✓ | (2, 14, 11, 8) |
| 1 | P4 | (0,6,4,2) ≤ (2,14,11,8) ✓ | (2, 14, 12, 12) |
| 2 | P1 | (0,7,5,0) ≤ (2,14,12,12) ✓ | (3, 14, 12, 12) = total ✓ |

**The system is in a safe state.** Safe sequence: **⟨P0, P2, P3, P4, P1⟩** (others exist, e.g. ⟨P0, P2, P1, P3, P4⟩). Final Work equals the total, which confirms the arithmetic.

**(c) Request of P1 = (0, 4, 2, 0).**\
Check 1: Request ≤ Need(P1) = (0, 7, 5, 0) ✓\
Check 2: Request ≤ Available = (1, 5, 2, 0) ✓\
Pretend to grant: Available = (1, 1, 0, 0); Allocation(P1) = (1, 4, 2, 0); Need(P1) = (0, 3, 3, 0).\
Safety check: P0 → (1, 1, 1, 2) · P2 → (2, 4, 6, 6) · P3 → (2, 10, 9, 8) · P4 → (2, 10, 10, 12) · P1 → (3, 14, 12, 12) ✓\
The new state is safe, so **the request can be granted immediately**.

(Computed and checked with a program.)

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
