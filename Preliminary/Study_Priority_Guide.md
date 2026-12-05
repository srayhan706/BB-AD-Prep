# 🎯 Topic-wise Study Priority: BB AD (ICT) Preliminary

> **Basis:** Bangladesh Bank circular 95/2026 sets the marks (ICT 70, GK 10, IQ & Math 20; −0.25 per wrong answer) but gives **no split inside ICT**. The question counts and priorities below are a study-planning estimate, based on what Bangladesh bank-job IT papers usually test, which topics the circular newly added, and how much each topic overlaps the 150-mark ICT written paper. They are not an official weighting.
>
> **Priority key:** 🔴 **P1** = master first (frequent, quick to score, also needed for the written exam) · 🟠 **P2** = cover well · 🟢 **P3** = cover if time allows, do a quick pass only
>
> **Section codes** such as "A5, B3" refer to the sections of each topic's `*_MCQ.pdf`.

---

## 1. Where the 100 marks come from

| Paper section | Marks | Target score | Why |
|---|---|---|---|
| ICT | 70 | **55+** | Your core strength and the deciding factor; the cut-off is usually set here |
| IQ and Mathematics | 20 | **15+** | Predictable question types that improve fast with daily practice |
| General Knowledge | 10 | 5–6 | Wide and unpredictable; limit study time and focus on banking and Bangladesh |
| **Total** | **100** | **75+** | Allows for some negative marking |

**Negative marking:** a blind guess is still worth +0.06 marks on average, and ruling out one option raises it to +0.17. So attempt every question where you can eliminate at least one option, and skip only true blanks.

---

## 2. ICT topic priority at a glance

| Rank | Topic | Priority | Est. Qs (of 70) | PDF | Why this rank |
|---|---|---|---|---|---|
| 1 | Computer Networking | 🔴 P1 | 8–10 | `09 Networking_MCQ` | Largest share; ports, OSI and subnetting appear in almost every paper |
| 2 | Database Management System | 🔴 P1 | 6–8 | `05 DBMS_MCQ` | SQL, keys and normalisation are guaranteed; heavy written overlap |
| 3 | Structured & OOP Programming | 🔴 P1 | 6–8 | `04 Programming_MCQ` | C output-prediction questions; Java/OOP concepts |
| 4 | Data Structures & Algorithms | 🔴 P1 | 5–7 | `01 DSA_MCQ` | Complexity, traversal and sorting traps; written numericals |
| 5 | Operating System | 🔴 P1 | 5–6 | `10 OS_MCQ` | Scheduling, paging and deadlock numericals |
| 6 | Cybersecurity & Data Security | 🔴 P1 | 5–6 | `07 Security_MCQ` | Central-bank focus (2016 heist, SWIFT); crypto basics |
| 7 | Fintech, Payment Systems & CBDC | 🔴 P1 | 3–5 | `12 Fintech_MCQ` | **New in the circular** and Bangladesh Bank's own domain: expect questions |
| 8 | Digital Logic & Architecture | 🟠 P2 (number systems and Boolean = P1) | 5–6 | `02 DigitalLogic_MCQ` | Number conversion and gates are quick marks; 8085/8086 detail is low-yield |
| 9 | Software Engineering | 🟠 P2 | 4–5 | `03 SE_MCQ` | SDLC models, testing, cohesion/coupling: easy marks |
| 10 | Client-Server, Web & Internet | 🟠 P2 | 4–5 | `06 Web_MCQ` | HTTP status codes and HTML/CSS/JS basics |
| 11 | Emerging Technologies & Big Data | 🟠 P2 | 2–4 | `11 EmergingTech_MCQ` | **New in the circular**; AI/ML, blockchain and Hadoop terms |
| 12 | Data Centre, Cloud & Virtualization | 🟠 P2 | 2–4 | `13 Cloud_MCQ` | IaaS/PaaS/SaaS, RAID, RPO/RTO, Tier levels |
| 13 | Data Communication | 🟢 P3 | 2–3 | `08 DataComm_MCQ` | Largely overlaps Networking A2–A3; do the numericals only |
| 14 | Automata Theory | 🟢 P3 | 0–1 | `14 Automata_MCQ` | Not in the circular; skip unless everything else is done |

> **80/20 rule:** ranks 1–7 cover roughly **40–50 of the 70 ICT marks**. Master them before going deep anywhere else.
>
> 📜 **Previous papers:** section 7 analyses the BB AD (ICT) 2025 papers, the BB Assistant Programmer 2023 papers and the 49th BCS Computer Science 2025 MCQs. Each MCQ PDF now ends with a "Previous-Exam Questions" section.

---

## 3. ICT: what to study inside each topic

### 🔴 1. Computer Networking (`09 Networking_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | OSI/TCP-IP layers, PDUs, devices per layer | A1, B1 |
| 🔴 | **Port numbers** (HTTP 80, HTTPS 443, SSH 22, DNS 53, SMTP 25, DHCP 67/68, RDP 3389…) | A8, B6 |
| 🔴 | **IPv4 classes, private ranges, subnetting, hosts per prefix** | A5, A10–A12, B3 |
| 🔴 | TCP vs UDP, 3-way handshake, flags, windows | A7, B5 |
| 🔴 | DNS records, DHCP DORA, ARP, ICMP, NAT | A5, A8, B4, B6 |
| 🟠 | Routing: RIP/OSPF/BGP, AD values, longest-prefix match | A6, B4 |
| 🟠 | Ethernet, VLAN, STP, Wi-Fi standards | A4, B2 |
| 🟠 | IPv6 basics, summarisation | A13, B3 |
| 🟢 | SD-WAN, NFV, MQTT, troubleshooting commands | A9, B7 |

### 🔴 2. Database Management System (`05 DBMS_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **Keys** (super, candidate, primary, foreign) and integrity rules | A2, B2 |
| 🔴 | **Normalisation 1NF→BCNF**, FD closure, candidate-key finding | A3, B3 |
| 🔴 | **SQL**: JOINs, GROUP BY/HAVING, NULL traps, aggregates, 2nd-highest salary | A4, B4 |
| 🔴 | ACID, isolation levels, dirty/phantom reads | A6, B6 |
| 🟠 | Serializability (precedence graph), 2PL, deadlock schemes | A6, B6 |
| 🟠 | Indexing, B/B+ tree, relational algebra | A5, B5 |
| 🟢 | Recovery (ARIES, shadow paging), CAP theorem | B6 |

### 🔴 3. Structured & OOP Programming (`04 Programming_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **C output prediction**: operators, precedence, `++`, integer division, short-circuit | A1, B1 |
| 🔴 | Pointers, arrays, strings (`sizeof` vs `strlen`) | A3, B3 |
| 🔴 | **Four pillars of OOP**; overloading vs overriding | A7–A9, B5 |
| 🔴 | Java: JDK/JRE/JVM, String `==` vs `equals`, exceptions (checked/unchecked) | A6, A10, B6 |
| 🟠 | Loops, `switch` fall-through, recursion traces | A2, A4, B2 |
| 🟠 | Storage classes, `malloc`/`calloc`, macros | A5, B4 |
| 🟢 | C++ specifics (virtual destructor, slicing), file handling | A5, B5–B6 |

### 🔴 4. Data Structures & Algorithms (`01 DSA_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **Time complexity** of sorts and searches; Big-O ordering | A5, A6, B5, B6 |
| 🔴 | Stack/queue applications, infix→postfix/prefix | A1, B1 |
| 🔴 | Tree traversals, BST, heap, node/leaf formulas | A2, B2 |
| 🔴 | BFS (queue) vs DFS (stack); Dijkstra/Kruskal/Prim | A3, B3 |
| 🟠 | Hashing and collision handling | A4, B4 |
| 🟠 | Recurrences / Master theorem, DP vs greedy | A6, B6 |
| 🟢 | AVL rotations, red-black properties, NP-completeness | B2, B6 |

### 🔴 5. Operating System (`10 OS_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **CPU scheduling numericals** (FCFS, SJF, SRTF, RR, priority) | A2, B3 |
| 🔴 | **Deadlock**: 4 conditions, Banker's algorithm | A4, B4 |
| 🔴 | **Paging**, page-replacement faults (FIFO/LRU/OPT), Belady's anomaly | A5, B5 |
| 🔴 | Process vs thread, process states, PCB | A1, B2 |
| 🟠 | Semaphores, mutex, critical section | A3, B4 |
| 🟠 | Disk scheduling (SSTF/SCAN), file allocation | A6, B6 |
| 🟢 | Linux commands, chmod, cron | B7 |

### 🔴 6. Cybersecurity & Data Security (`07 Security_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | CIA triad, AuthN vs AuthZ, access-control models | A1, B1 |
| 🔴 | **Symmetric vs asymmetric**, AES/DES/RSA key facts | A2, B2 |
| 🔴 | Hashing, digital signature, PKI, TLS | A3, B3 |
| 🔴 | **Malware types and attacks** (phishing family, DoS, MITM, ransomware) | A5, B5 |
| 🔴 | **SQLi, XSS, CSRF** and their fixes; OWASP Top 10 | A6, B6 |
| 🔴 | Bangladesh context: 2016 BB heist, Cyber Security law, BGD e-GOV CIRT | B1 |
| 🟠 | Firewall/IDS/IPS/VPN, IPsec | A4, B4 |
| 🟢 | Data-security terms (tokenisation, DLP, HSM), RSA/DH numericals | B2, B7 |

### 🔴 7. Fintech, Payment Systems & CBDC (`12 Fintech_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **Bangladesh payment systems**: BACH (BACPS + BEFTN), BD-RTGS, NPSB, Binimoy, Bangla QR, TakaPay | A2 |
| 🔴 | **CBDC**: retail vs wholesale, two-tier model, risks; crypto is not legal tender in Bangladesh | A5, A7 |
| 🔴 | MFS (bank-led model), agent banking, e-KYC, BFIU | A1, A2 |
| 🟠 | SWIFT, BIC, ISO 20022, nostro/vostro, RTGS vs DNS | A4 |
| 🟠 | Cards: EMV, PCI DSS, issuer/acquirer, tokenisation | A3 |
| 🟠 | Core banking, ISO 8583, fraud types | A6 |
| ⚠️ | Recheck launch years and limits on **bb.org.bd** just before the exam; they change by circular | |

### 🟠 8. Digital Logic & Computer Architecture (`02 DigitalLogic_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **Number-system conversion**, 1's/2's complement, signed ranges | A1, A2, B1, B2 |
| 🔴 | **Boolean algebra, universal gates, De Morgan, K-map** | A3, B3 |
| 🟠 | **Basic electronics** (rectifier, Zener diode, Ohm's law, series/parallel resistors): 6 of 39 technical MCQs in BB AD 2025 | B8 |
| 🟠 | Memory hierarchy, cache, RAM/ROM types | A5, B6 |
| 🟠 | MUX/decoder/adders; flip-flops, counters | A11, A12, B4, B5 |
| 🟠 | Pipelining, RISC vs CISC, endianness, addressing modes | A6, B6 |
| 🟢 | 8085/8086 pins, instructions, interrupts | A7–A10, B7 |

### 🟠 9. Software Engineering (`03 SE_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | SDLC models (Waterfall, Spiral, V, Agile); Scrum roles and events | A1, A2, B1, B2 |
| 🔴 | Testing: black/white box, levels, verification vs validation | A4, B5 |
| 🟠 | Cohesion/coupling order, UML diagram types | A3, B4 |
| 🟠 | Cyclomatic complexity, COCOMO, FP, PERT | A4, A5, B6 |
| 🟢 | Design patterns, SOLID, maintenance types | A5, B4, B6 |

### 🟠 10. Client-Server, Web & Internet (`06 Web_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | **HTTP methods and status codes** (200/201/301/302/401/403/404/500/503) | A5, B5 |
| 🔴 | Client-server / 3-tier, URL parts, cookies vs sessions | A1, A6, B1, B6 |
| 🟠 | HTML5 tags, CSS selectors/box model, JS basics and traps | A2–A4, B2–B4 |
| 🟠 | REST vs SOAP, JSON vs XML, JWT/OAuth | A5, A6, B5, B6 |
| 🟢 | Internet history and Bangladesh internet milestones, CDN, PWA | B1, B6 |

### 🟠 11. Emerging Technologies & Big Data (`11 EmergingTech_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | AI/ML basics: supervised/unsupervised/RL, overfitting, precision/recall | A1 |
| 🔴 | Big Data 5 Vs, Hadoop (HDFS/MapReduce/YARN), Spark, NoSQL types | A3 |
| 🟠 | Blockchain: hash chaining, PoW/PoS, smart contracts | A5 |
| 🟠 | OLTP vs OLAP, ETL, star schema, data lake vs warehouse | A4 |
| 🟢 | GenAI/LLM terms, IoT, 5G, edge, RPA, quantum | A2, A6 |

### 🟠 12. Data Centre, Cloud & Virtualization (`13 Cloud_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🔴 | IaaS/PaaS/SaaS examples, deployment models, NIST characteristics | A1, B1 |
| 🔴 | **RAID levels** (0/1/5/6/10) and usable capacity | A3, B3 |
| 🔴 | **RPO vs RTO**, hot/warm/cold sites, backup types | A5, B3, B5 |
| 🟠 | Hypervisor types, containers vs VMs, Docker/Kubernetes | A2, B2 |
| 🟠 | Availability "nines", Tier I–IV, PUE | A4, B4, B6 |
| 🟢 | Cloud security, shared-responsibility details | B7 |

### 🟢 13. Data Communication (`08 DataComm_MCQ`)
| Priority | Sub-topic | Sections |
|---|---|---|
| 🟠 | Nyquist/Shannon, bit rate vs baud, dB numericals | A3, B2 |
| 🟠 | Transmission modes, multiplexing (FDM/TDM/WDM), media | A2, A5, B5, B6 |
| 🟠 | Error detection: parity, CRC, checksum, Hamming distance | A6, B7 |
| 🟢 | Line coding, modulation details, satellite and mobile generations | A4, B3, B4, B6 |

---

## 4. IQ and Mathematics (20 marks): highest return per hour

| Priority | Mathematics (`Math_MCQ`) | Priority | IQ (`IQ_MCQ`) |
|---|---|---|---|
| 🔴 | Percentage, profit and loss (A2) | 🔴 | Number series (A1) |
| 🔴 | Simple and compound interest (A4), which is banking-flavoured | 🔴 | Coding-decoding (A4) |
| 🔴 | Ratio, partnership, mixture (A3) | 🔴 | Blood relations (A5) |
| 🔴 | Time and work, speed and trains (A5, A6) | 🔴 | Clock and calendar (A8) |
| 🟠 | Average and ages (A7) | 🟠 | Direction sense (A6) |
| 🟠 | Algebra, indices, logs, AP/GP (A8) | 🟠 | Ranking and arrangement (A7) |
| 🟠 | Sets, permutation/combination, probability (A9) | 🟠 | Syllogism and logic (A9) |
| 🟢 | Geometry and mensuration (A10), HCF/LCM (A1) | 🟢 | Letter series, analogy, odd one out (A2, A3) |
| 🟢 | Basic statistics (A11); also needed for the written Statistics paper | | |

**Method:** do **10 questions every day** with a timer (about 1 minute each), and write down the formula for each question you get wrong.

---

## 5. General Knowledge (10 marks): limit the time

No GK bank exists yet. Spend at most **30 minutes a day** on:
🔴 Bangladesh Bank (history, governors, functions, monetary policy terms, recent circulars) and banking terms ·
🟠 Bangladesh economy and budget figures, current affairs from the last 6 months ·
🟢 International organisations (IMF, World Bank, BIS, ADB) and recent global events.

---

## 6. Suggested 6-week plan (compress it if the exam is sooner)

| Week | ICT focus (about 3 h/day) | Daily extras |
|---|---|---|
| 1 | Networking (all 🔴) + DBMS (keys, normalisation, SQL) | 10 Math + 10 IQ; 30 min GK |
| 2 | Programming (C output + OOP/Java) + DSA | same |
| 3 | OS + Security | same |
| 4 | Fintech/CBDC + Digital Logic (number systems, Boolean) + SE | same |
| 5 | Web + Emerging Tech + Cloud + Data Comm numericals; all 🟠 rows | same |
| 6 | **Revision**: reattempt every question you marked wrong; take two full 100-question timed mocks (60 min) mixed from all PDFs | GK current affairs |

**Revision rules**
1. First pass: attempt each section **before** reading the green answers; tick the ones you got wrong.
2. Second pass: redo only the ticked questions. Third pass: redo the ones you still get wrong.
3. Questions marked ⭐ in the PDFs are the most frequently asked; do all of them even when short of time.
4. The 🔴 topics in the ICT table also carry the most written marks, so time spent on them counts twice.

---

## 7. What previous papers show

> **Sources:** `00 - Syllabus/49th_BCS_CS_MCQ_Solutions.pdf` (49th BCS Computer Science 2025, MCQ 101–200), and question reconstructions of the **Bangladesh Bank AD (ICT) exam of 7 February 2025** (MCQ and written) and the **Bangladesh Bank Assistant Programmer 2023** papers published on it.jobqns.com. The bank papers are **unofficial reconstructions** from candidates, so their wording and answer keys were checked and corrected where needed. The 2025 AD paper was set before circular 95/2026, which added Fintech, CBDC, Big Data and Data Centre topics.

### 7.1 BB AD (ICT) 2025 MCQ: technical questions by topic (39 questions)

| Topic | Questions | Share | Examples |
|---|---|---|---|
| Data Structures & Algorithms | 8 | 21% | Heap for priority queue (asked twice), queue/stack applications, merge sort worst case, sorted linked-list insertion Θ(n²), linear vs binary search |
| DBMS | 6 | 15% | ACID (atomicity, durability), SQL clause order (FROM first), DDL vs DML, indexing |
| **Basic electronics** | 6 | 15% | Rectifier (asked twice), Zener diode (twice), inductance, parallel resistors |
| Programming / OOP | 4 | 10% | C/C++ output with pointers and if-else, encapsulation, operator overloading |
| Security | 4 | 10% | Digital signature uses RSA (twice), email security (TLS, AES/RSA/SHA) |
| Digital logic | 2 | 5% | Universal gate, 2's complement of 67 |
| Networking | 2 | 5% | SFTP, /24 for 254 hosts |
| Operating System | 2 | 5% | I/O → waiting state, priority-scheduling average TAT |
| Software Engineering | 2 | 5% | Waterfall drawback, integration testing |
| Web | 2 | 5% | PHP is not a web server, HTTP 500 |
| Cloud / containers | 1 | 3% | Docker and Docker Hub |

The non-ICT part had GK (Suez Canal, Nobel Peace Prize 2024, Strasbourg, first ODI World Cup captain, highest peak) and math/IQ (pipes, salary percentages, ages, direction distance, 8-ball weighing).

### 7.2 BB AD (ICT) 2025 written paper

| Area | Question (summarised) | Now covered in |
|---|---|---|
| Data structures | Build a min-heap from 56, 33, 48, 29, 99, 12, 344 | `DSA_Written` Q22 |
| Programming | Program to print the common elements of two arrays and their count | `PF_Written` Q13 |
| Digital logic | Truth table of AB·(A + B)·C | `CFA_Written` Q14 |
| Operating system | Banker's algorithm with 4 resource types (need matrix, safe sequence) | `OS_Written` Q15 |
| Networking | Email scenario: application/transport protocols + diagram | `Networking_Written` Q35 |
| DBMS | Decompose a branch/account schema, find PK/FK and the normal form | `DBMS_Written` Q16 |
| Networking | Dhaka–Rangpur latency (propagation + transmission + device delay) | `Networking_Written` Q36 |
| Data centre | Firewall/DMZ diagram for BB's mail, DNS and web servers | `Cloud_Written` Q12 |
| Short note | AI and ML to mitigate cyber-attacks on banking | `Security_Written` Q16 |
| Non-ICT | Definite integral, a probability problem, Bangla→English translation | `Math_MCQ` (previous-exam section) |

The BB **Assistant Programmer 2023** written paper had the same flavour: hashing with linear probing, Diffie-Hellman MITM, CIA vs threats, an LCM program, overloading/overriding/hiding, adjacency matrix, an SQL count query, the OSI layer for end-to-end encryption, a UML class diagram, and a short note on technology in financial services. All are now answered in the written banks.

### 7.3 49th BCS Computer Science 2025 (MCQ 101–200)

| Topic | Questions | Topic | Questions |
|---|---|---|---|
| Computer architecture & digital logic | 17 | Programming (C, OOP) | 9 |
| Data Structures & Algorithms | 16 | AI/ML | 5 |
| DBMS | 11 | Software Engineering | 4 |
| Networking (incl. web/TLS) | 11 | Discrete maths | 4 |
| Operating System | 10 | Numerical methods | 4 |
| Data communication | 3 | Compiler design | 3 |
| Automata | 2 | Storage (SSD) | 1 |

Discrete maths and numerical methods are outside the BB circular; they sit in the Automata (extra) bank only.

### 7.4 What this means for your preparation

1. **DSA and DBMS are the safest marks:** about a third of the 2025 technical MCQs, and two written questions. Keep them at the top with Networking.
2. **Do the new Basic Electronics section** (`DigitalLogic_MCQ` B8, `CFA_Written` Q15). It was 15% of the 2025 technical MCQs and the repo had nothing on it before.
3. **The written paper is problem-solving plus diagrams:** heap/tree building, Banker's, normalisation with keys, delay numericals, protocol diagrams, firewall/DMZ diagrams and one short program. Practise drawing quickly and showing every step.
4. **Expect one banking short note** (AI/ML for cyber security, technology in financial services, CBDC). Fintech, CBDC and Big Data are new in circular 95/2026, so `Fintech_Written` and `EmergingTech_Written` now give model answers for them.
5. **Recurring MCQ ideas across papers:** heap for priority queue, ACID, DDL/DML, digital signature with RSA, subnetting (/20 = 4096; 254 hosts = /24), C macro and pointer outputs, SJF/priority scheduling numericals, universal gates, 2's complement.
6. **Numbers in the "Previous-Exam Questions" sections** were recomputed; where a source's key was wrong (e.g. the `if (x == 2)` output and an inconsistent adjacency matrix), the corrected answer is used.
