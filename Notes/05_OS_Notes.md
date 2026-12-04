# ⚙️ Operating System: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **5 of 12** · 🔴 **P1** · about **5–6 of 70** Preliminary MCQs; scheduling, page-replacement and Banker's numericals in the written paper.\
> **Practice:** `Preliminary/ICT/10 - Operating System/OS_MCQ` · **Written:** `Written/ICT/06 - Operating System/OS_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. Process and thread

| | Process | Thread |
|---|---|---|
| Definition | Program in execution | Lightweight unit inside a process |
| Memory | Own address space | Shares code, data, files with sibling threads |
| Own | PCB, address space | Stack, registers, program counter |
| Creation / switch | Slow, costly | Fast, cheap |
| Failure | Isolated | Can crash the whole process |

**States:** New → Ready → Running → (Waiting/Blocked → Ready) → Terminated. Running → Ready happens on preemption (time-out).\
**PCB holds:** PID, state, program counter, registers, scheduling info, memory info, open files.\
**fork():** n calls in sequence → **2ⁿ processes** (2ⁿ − 1 children). **Zombie** = finished but parent hasn't read exit status; **orphan** = parent died first (adopted by init).

## 🔴 2. CPU scheduling

**Formulas:** TAT = CT − AT · WT = TAT − BT · RT = first CPU time − AT (CT = completion, AT = arrival, BT = burst).

| Algorithm | Preemptive? | Notes |
|---|---|---|
| FCFS | No | Simple; **convoy effect** |
| SJF | No | **Minimum average WT** (optimal); starvation of long jobs |
| SRTF | Yes | Preemptive SJF |
| Round Robin | Yes | Time quantum; best response time; very large quantum → FCFS |
| Priority | Either | Starvation → fixed by **aging** |
| Multilevel (feedback) queue | Yes | Separate queues; feedback lets processes move between them |

**Worked example:** P1 (AT 0, BT 5), P2 (AT 1, BT 3), P3 (AT 2, BT 1)

```
FCFS: | P1 | P2 | P3 |        SJF (non-preemptive): | P1 | P3 | P2 |
      0    5    8    9                              0    5    6    9
```

| | FCFS TAT | FCFS WT | SJF TAT | SJF WT |
|---|---|---|---|---|
| P1 | 5 | 0 | 5 | 0 |
| P2 | 7 | 4 | 8 | 5 |
| P3 | 7 | 6 | 4 | 3 |
| **Average** | **6.33** | **3.33** | **5.67** | **2.67** |

## 🔴 3. Deadlock

**Four necessary (Coffman) conditions:** mutual exclusion · hold and wait · no preemption · circular wait. Break any one → no deadlock.

| Strategy | How |
|---|---|
| Prevention | Deny one condition (e.g. order resources to stop circular wait) |
| Avoidance | **Banker's algorithm**: grant only if the state stays safe |
| Detection + recovery | Wait-for graph; kill processes or preempt resources |
| Ignore (ostrich) | Used by most desktop OSs |

**Banker's:** Need = Max − Allocation. Repeatedly pick a process whose Need ≤ Available, let it finish, then Available += its Allocation. If all finish → **safe state** (that order is the safe sequence).\
**Minimum resources to guarantee no deadlock:** n processes each needing k → **n(k − 1) + 1**. Example: 3 processes needing 2 each → 4.

## 🔴 4. Memory management

| | Paging | Segmentation |
|---|---|---|
| Unit | Fixed-size pages/frames | Variable-size logical segments |
| Fragmentation | **Internal** | **External** |
| Visible to programmer | No | Yes |

- **Address split:** page size 2ᵈ → offset = d bits. 32-bit address, 4 KB pages → offset 12 bits, page number 20 bits → 2²⁰ page-table entries.
- **TLB effective access time:** EAT = h(t + m) + (1 − h)(t + 2m). With t = 20 ns, m = 100 ns, h = 0.8 → 0.8 × 120 + 0.2 × 220 = **140 ns**.
- **Virtual memory / demand paging:** load pages only when needed; a missing page causes a **page fault**. **Thrashing** = more time paging than executing.
- **Allocation:** first fit (fast), best fit (smallest leftover), worst fit (largest leftover). Compaction removes external fragmentation.

**Page replacement:** reference string 7 0 1 2 0 3 0 4 2 3 0 3 2, 3 frames → **FIFO 10 faults**, **LRU 9 faults**.

| Algorithm | Idea | Note |
|---|---|---|
| FIFO | Replace the oldest page | Suffers **Belady's anomaly** (more frames can give more faults) |
| LRU | Replace least recently used | Good; no Belady's anomaly |
| Optimal | Replace the page used farthest in future | Fewest faults; not implementable (benchmark) |

Belady's example: 1 2 3 4 1 2 5 1 2 3 4 5 with FIFO → 3 frames = 9 faults, 4 frames = **10 faults**.

## 🟠 5. Synchronisation

- **Critical-section requirements:** mutual exclusion · progress · bounded waiting.
- **Semaphore:** `wait()`/P decrements (blocks if < 0 in the counting version) and `signal()`/V increments. **Binary** (0/1) vs **counting**. A **mutex** has an owner: only the locker can unlock.
- Numeric: S = 10, then 6 P and 4 V operations → 10 − 6 + 4 = **8**.
- **Classic problems:** producer-consumer (bounded buffer), readers-writers, dining philosophers. **Peterson's** algorithm solves two-process mutual exclusion in software.
- **Race condition:** result depends on the order of execution of concurrent accesses.

## 🟠 6. Disk and files

**Disk scheduling:** FCFS · SSTF (shortest seek first, may starve) · SCAN (elevator) · C-SCAN (one direction, jump back) · LOOK / C-LOOK (turn at last request, not the disk end).\
**SSTF example:** head 50; requests 82, 170, 43, 140, 24, 16, 190\
50 → 43 → 24 → 16 → 82 → 140 → 170 → 190 = 7 + 19 + 8 + 66 + 58 + 30 + 20 = **208 cylinders**.

- **Access time** = seek time + rotational latency + transfer time. Average rotational latency = half a revolution: 7200 rpm → 8.33 ms per rev → **4.17 ms**.
- **File allocation:** contiguous (fast, external fragmentation) · linked (no fragmentation, slow random access; FAT) · indexed (index block; inode in Unix).

## 🟠 7. OS types and structure

- **Batch** · **multiprogramming** (keep CPU busy) · **time-sharing/multitasking** (quick switching for interactivity) · **multiprocessing** (many CPUs) · **distributed** · **real-time** (hard: deadline must be met, e.g. pacemaker; soft: occasional miss OK, e.g. streaming).
- **Kernel:** monolithic (Linux) · microkernel (Minix, QNX) · hybrid (Windows NT, macOS).
- **User mode → kernel mode** through a **system call** or interrupt. The bootloader loads the kernel (BIOS/UEFI → bootloader → kernel → init/systemd).

## 🟢 8. Linux quick facts

- `chmod 755` = `rwxr-xr-x` · `644` = `rw-r--r--` (r = 4, w = 2, x = 1). `umask 022` → new files 644, directories 755.
- `ps`/`top` (processes) · `kill -9 PID` (force kill) · `grep` (search text) · `df`/`du` (disk) · `chown` (owner).
- **cron fields:** minute, hour, day of month, month, day of week.

## ⚠️ Exam traps

- SJF gives the minimum **average waiting time**, not the minimum response time.
- Paging → **internal** fragmentation; segmentation → **external**.
- Only **FIFO** (not LRU or Optimal) shows Belady's anomaly.
- A safe state means no deadlock; an unsafe state **may** (not must) lead to deadlock.
- Threads share heap and global data but **not** stacks.
