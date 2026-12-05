# 🖥️ Computer Fundamentals & Architecture: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 9):** Number Systems, Binary Arithmetic · 1's and 2's Complement · Boolean Algebra, Logic Gates, K-Map · CPU, ALU, CU, Registers · RAM, ROM, SRAM, DRAM, Cache Memory · Memory Hierarchy · Instruction Cycle, Interrupt · Pipelining, RISC vs CISC · Big Endian vs Little Endian, Addressing Modes
> (Reference texts: M. Morris Mano *Computer System Architecture* and *Digital Logic and Computer Design*; Stallings *Computer Organization and Architecture*; Hamacher *Computer Organization*; Patterson & Hennessy *Computer Organization and Design*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/02 - Digital Logic and Computer Architecture/DigitalLogic_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)
>
> 🔗 Logic-circuit topics (MUX, decoder, flip-flops, counters) are in `12 - Microprocessor and Digital Logic`.

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For conversions and arithmetic, show the **division / multiplication steps** clearly. For K-maps, draw the map with Gray-code ordering, circle the groups, and write the term for each group.

---

### Q1. ⭐⭐⭐ 🧮 Number-system conversions.

**(a) (245.75)₁₀ → binary, octal, hexadecimal**

Integer part by repeated division by 2:
```
245 ÷ 2 = 122 r 1
122 ÷ 2 =  61 r 0
 61 ÷ 2 =  30 r 1
 30 ÷ 2 =  15 r 0
 15 ÷ 2 =   7 r 1
  7 ÷ 2 =   3 r 1
  3 ÷ 2 =   1 r 1
  1 ÷ 2 =   0 r 1   → read upward: 11110101
```
Fraction: 0.75 × 2 = 1.5 → 1; 0.5 × 2 = 1.0 → 1 → .11

**(245.75)₁₀ = (11110101.11)₂**
- Octal: group 3 from the point: 011 110 101 . 110 → **(365.6)₈**
- Hex: group 4: 1111 0101 . 1100 → **(F5.C)₁₆**

**(b) (3A7)₁₆ → decimal:** 3 × 256 + 10 × 16 + 7 = 768 + 160 + 7 = **935**

**(c) (1462)₈ → decimal:** 1 × 512 + 4 × 64 + 6 × 8 + 2 = 512 + 256 + 48 + 2 = **818**

**(d) (2210)₃ → base 5:** decimal = 2 × 27 + 2 × 9 + 1 × 3 + 0 = 75; 75 ÷ 5 = 15 r 0, 15 ÷ 5 = 3 r 0, 3 ÷ 5 = 0 r 3 → **(300)₅**

---

### Q2. ⭐⭐⭐ 🧮 Perform subtraction using 1's and 2's complement.

**(a) 2's complement: 25 − 42 (8-bit)**
- +25 = 00011001
- +42 = 00101010 → 2's complement = 11010110
- Add: 00011001 + 11010110 = **11101111**
- No carry out; MSB = 1 → negative. Magnitude = 2's complement of 11101111 = 00010001 = 17 → **−17** ✔

**(b) 2's complement: 42 − 25**
- 00101010 + 11100111 (−25) = **1** 00010001 → discard carry → 00010001 = **+17** ✔

**(c) 1's complement: 42 − 25**
- 1's complement of 25 = 11100110
- 00101010 + 11100110 = **1** 00010000 → end-around carry: 00010000 + 1 = 00010001 = **+17** ✔

**(d) Overflow check: 100 + 50 in 8-bit 2's complement**
- 01100100 + 00110010 = 10010110 → sign changed from + to − → **overflow** (150 > 127).

---

### Q3. ⭐⭐⭐ 🧮 Simplify F(A, B, C, D) = Σm(0, 1, 2, 5, 8, 9, 10) using a K-map.

```
          CD
  AB      00   01   11   10
  00   │  1 │  1 │  0 │  1 │     m0  m1  m3  m2
  01   │  0 │  1 │  0 │  0 │     m4  m5  m7  m6
  11   │  0 │  0 │  0 │  0 │     m12 m13 m15 m14
  10   │  1 │  1 │  0 │  1 │     m8  m9  m11 m10
```

**Groups:**
1. Corners m0, m2, m8, m10 (quad) → **B'D'**
2. m0, m1, m8, m9 (quad: rows 00 & 10, columns 00 & 01) → **B'C'**
3. m1, m5 (pair) → **A'C'D**

**F = B'D' + B'C' + A'C'D**

Check: every 1 covered (m0, m1, m2, m5, m8, m9, m10 ✔), no 0 included.

---

### Q4. ⭐⭐ 🧮 Prove/simplify using Boolean algebra.

**(a)** Simplify F = AB + A(B + C) + B(B + C)\
= AB + AB + AC + B + BC (since B·B = B)\
= AB + AC + B + BC\
= B(A + 1 + C) + AC = **B + AC**

**(b)** Prove A + A'B = A + B\
A + A'B = (A + A')(A + B) (distributive law) = 1 · (A + B) = **A + B** ✔

**(c)** Consensus theorem: AB + A'C + BC = AB + A'C\
BC = BC(A + A') = ABC + A'BC; then AB + ABC = AB and A'C + A'BC = A'C ✔

**(d)** Implement F = A'B + AB' using only NAND gates:\
F = A ⊕ B = ((A·(AB)')' · (B·(AB)')')' → 4 NAND gates:
```
G1 = NAND(A, B)
G2 = NAND(A, G1)
G3 = NAND(B, G1)
F  = NAND(G2, G3)
```

---

### Q5. ⭐⭐⭐ Describe the basic structure of a CPU and the function of its registers.

```
           ┌────────────────────── CPU ──────────────────────┐
           │  ┌──────────────┐        ┌──────────────────┐   │
           │  │ Control Unit │──ctrl─►│       ALU        │   │
           │  │  (decodes IR)│        │ + − × ÷ AND OR … │   │
           │  └──────┬───────┘        └────────┬─────────┘   │
           │         │                         │ flags       │
           │  ┌──────▼───────────────────────────▼────────┐  │
           │  │ Registers: PC, IR, MAR, MDR, AC, SP, GPRs, │  │
           │  │            Status/Flag register             │  │
           │  └───────────────────┬────────────────────────┘  │
           └──────────────────────┼───────────────────────────┘
                 Address bus ◄────┤────► Data bus ◄──► Control bus
                                  ▼
                        Main memory  &  I/O
```

| Register | Function |
|---|---|
| **PC** (Program Counter) | Address of next instruction |
| **IR** (Instruction Register) | Holds the instruction being decoded/executed |
| **MAR** (Memory Address Register) | Address sent to memory |
| **MDR / MBR** (Memory Data/Buffer Register) | Data read from or written to memory |
| **AC** (Accumulator) | Holds ALU operands/results |
| **SP** (Stack Pointer) | Top of stack |
| **General purpose registers** | Temporary operands (R0–Rn) |
| **Flag / Status register (PSW)** | Zero, Carry, Sign, Overflow, Parity, Interrupt-enable |

**ALU:** arithmetic (add, subtract, increment), logic (AND, OR, XOR, NOT), shifts; sets flags.\
**CU:** fetches & decodes instructions, generates timing and control signals; hardwired (fast, RISC) or microprogrammed (flexible, CISC).

---

### Q6. ⭐⭐⭐ Explain the instruction cycle with interrupt handling.

**Register Transfer Language (RTL):**
```
Fetch:     T0: MAR ← PC
           T1: MDR ← M[MAR],  PC ← PC + 1
           T2: IR  ← MDR
Decode:    T3: decode opcode; compute effective address (if indirect: MAR ← IR(addr), MDR ← M[MAR])
Execute:   T4…: perform the operation (e.g. AC ← AC + MDR)
Interrupt: if (IEN = 1 and interrupt pending):
              M[SP] ← PC (save), PC ← ISR address, IEN ← 0
```

```
 ┌───────┐   ┌────────┐   ┌─────────┐   ┌──────────────────┐
 │ Fetch │──►│ Decode │──►│ Execute │──►│ Interrupt check? │──No──┐
 └───────┘   └────────┘   └─────────┘   └────────┬─────────┘      │
     ▲                                          Yes                │
     │                                   save PC & status,         │
     │                                   jump to ISR               │
     └──────────────────────────────────────────┴──────────────────┘
```

**Types of interrupts:** hardware (I/O devices), software (INT instruction, system calls), exceptions/traps (divide by zero, page fault); maskable vs non-maskable; vectored vs non-vectored. **Priority** resolved by daisy chaining or a priority interrupt controller (8259).

---

### Q7. ⭐⭐⭐ Explain the memory hierarchy.

```
            ▲ faster, costlier, smaller
           ╱ ╲        Registers        (< 1 ns, bytes)
          ╱   ╲       L1 cache (SRAM)  (~1 ns, 32–64 KB)
         ╱     ╲      L2 / L3 cache     (3–20 ns, MBs)
        ╱       ╲     Main memory (DRAM)(~60–100 ns, GBs)
       ╱         ╲    SSD / Flash       (~100 µs, TBs)
      ╱           ╲   Magnetic disk HDD (~5–10 ms, TBs)
     ╱_____________╲  Tape / optical / cloud archive (s, PBs)
            ▼ slower, cheaper per bit, larger
```

**Why:** no single technology is fast, large and cheap; the hierarchy with **locality of reference** gives speed close to the top level and capacity/cost close to the bottom.

| Primary memory | Secondary memory |
|---|---|
| Directly accessed by CPU | Accessed via I/O |
| Volatile (RAM) | Non-volatile |
| Fast, costly, small | Slow, cheap, large |
| RAM, ROM, cache | HDD, SSD, optical, tape |

---

### Q8. ⭐⭐ Differentiate RAM and ROM; SRAM and DRAM.

| RAM | ROM |
|---|---|
| Read/write | Read-only (or rarely written) |
| Volatile | Non-volatile |
| Holds running programs and data | Holds firmware/BIOS/bootstrap |
| Types: SRAM, DRAM (SDRAM, DDR4, DDR5) | Types: Mask ROM, PROM, EPROM, EEPROM, Flash |

| SRAM | DRAM |
|---|---|
| Flip-flop (≈ 6 transistors) per bit | 1 transistor + 1 capacitor per bit |
| No refresh needed | Needs periodic refresh (every few ms) |
| Faster | Slower |
| Expensive, less dense | Cheaper, high density |
| Used in cache | Used in main memory |
| More power per bit (static) | Less power per bit, but refresh power |

---

### Q9. ⭐⭐ 🧮 Cache mapping problem.

**Given:** main memory 64 KB (16-bit address), cache 1 KB, block size 16 bytes. Find the address fields for direct-mapped, 4-way set-associative and fully associative caches.

- Offset bits = log₂ 16 = **4**
- Number of cache lines = 1 KB / 16 B = 64 = 2⁶

| Mapping | Tag | Index (line/set) | Offset |
|---|---|---|---|
| Direct mapped | 16 − 6 − 4 = **6** | **6** (64 lines) | 4 |
| 4-way set associative (64/4 = 16 sets) | 16 − 4 − 4 = **8** | **4** (16 sets) | 4 |
| Fully associative | 16 − 4 = **12** | 0 | 4 |

**Example (direct mapped):** address 0x1A2B = 0001 1010 0010 1011 → tag = 000110, line = 100010 (34), offset = 1011 (11).

---

### Q10. ⭐⭐⭐ Differentiate RISC and CISC.

| Point | RISC | CISC |
|---|---|---|
| Instruction set | Small, simple | Large, complex |
| Instruction length | Fixed (e.g. 32-bit) | Variable (1–15 bytes in x86) |
| Execution | Mostly 1 cycle per instruction | Multiple cycles |
| Memory access | Only LOAD/STORE | Many instructions operate on memory |
| Addressing modes | Few | Many |
| Registers | Many general-purpose | Fewer |
| Control unit | Hardwired | Microprogrammed |
| Pipelining | Easy and efficient | Harder |
| Code size | Larger | Smaller |
| Compiler role | Complex (optimization) | Simpler |
| Examples | ARM, MIPS, RISC-V, SPARC, PowerPC | Intel x86, AMD64, VAX, Motorola 68K |

Modern x86 CPUs translate CISC instructions into RISC-like **micro-ops** internally.

---

### Q11. ⭐⭐⭐ 🧮 Explain pipelining and its hazards. Compute speed-up.

**Pipelining:** overlapping execution of instructions by dividing the cycle into stages, like an assembly line. Classic 5-stage RISC: **IF → ID → EX → MEM → WB**.

```
Clock:   1    2    3    4    5    6    7
I1:      IF   ID   EX   MEM  WB
I2:           IF   ID   EX   MEM  WB
I3:                IF   ID   EX   MEM  WB
```

**Formulas** (k stages, n instructions, stage time t):
- Non-pipelined time = n × k × t
- Pipelined time = (k + n − 1) × t
- Speed-up S = nk / (k + n − 1) → approaches k as n → ∞
- Efficiency = S / k; Throughput = n / ((k + n − 1)t)

🧮 **Example:** k = 4 stages, t = 10 ns, n = 200
- Non-pipelined = 200 × 4 × 10 = 8000 ns
- Pipelined = (4 + 199) × 10 = 2030 ns
- Speed-up = 8000 / 2030 ≈ **3.94**; Efficiency ≈ 98.5%

**Hazards:**

| Hazard | Cause | Solution |
|---|---|---|
| Structural | Two instructions need the same hardware (e.g. single memory port) | Duplicate resources, separate I/D caches |
| Data (RAW, WAR, WAW) | Instruction needs a result not yet written (`ADD R1,R2,R3` then `SUB R4,R1,R5`) | Forwarding/bypassing, stalls (bubbles), compiler scheduling |
| Control | Branch outcome unknown | Branch prediction, delayed branch, flushing, branch target buffer |

---

### Q12. ⭐⭐ Explain addressing modes with examples.

| Mode | Effective address / operand | Example (8086-style) | Use |
|---|---|---|---|
| Implied | Operand implicit in opcode | `CMC`, `STC` | Flag ops |
| Immediate | Operand in instruction | `MOV AX, 25H` | Constants |
| Register | Operand in register | `MOV AX, BX` | Fastest |
| Direct (absolute) | EA = address in instruction | `MOV AX, [5000H]` | Global variables |
| Indirect | EA = M[address in instruction] | `LDA @X` (memory indirect) | Pointers |
| Register indirect | EA = register contents | `MOV AX, [BX]` | Pointers |
| Indexed | EA = index reg + displacement | `MOV AX, [SI+10H]` | Arrays |
| Base + index | EA = base + index (+ disp) | `MOV AX, [BX+SI+4]` | 2-D arrays, records |
| Relative | EA = PC + displacement | `JMP SHORT label` | Branches, relocatable code |
| Auto-increment/decrement | Use register then ±1 | `(R1)+`, `-(R1)` | Stacks, sequential access |
| Stack | Operand at top of stack | `PUSH`, `POP` | Subroutine calls |

🧮 **Example:** instruction at address 200 is `LOAD` with address field 500, R1 = 400, and M[500] = 800. Then:
- Direct: EA = **500**
- Immediate: operand = **500**
- Indirect: EA = M[500] = **800**
- Relative: EA = PC + 500 = 202 + 500 = **702** (if instruction is 2 words, PC = 202)
- Indexed with R1: EA = 500 + 400 = **900**

---

### Q13. ⭐ Explain Big-endian and Little-endian with an example.

Store the 32-bit value **0x0A0B0C0D** at address 100:

| Address | Big-endian | Little-endian |
|---|---|---|
| 100 | 0A (MSB) | 0D (LSB) |
| 101 | 0B | 0C |
| 102 | 0C | 0B |
| 103 | 0D | 0A |

- **Big-endian:** most significant byte at the lowest address. Network byte order (TCP/IP), IBM mainframes, older SPARC/Motorola.
- **Little-endian:** least significant byte at the lowest address. Intel/AMD x86, most ARM configurations.
- **Bi-endian:** ARM, PowerPC, RISC-V can be configured.
- Matters for networking (`htonl`/`ntohl`), binary file formats and data exchange.

---

### Q14. ⭐⭐ 🧮 📜 (a) Draw the truth table of F = AB·(A + B)·C and simplify it. (b) Find the 8-bit 2's complement of (65)₁₆ and of (67)₁₀. *(BB AD ICT 2025 written and MCQ)*

**(a) Truth table**

| A | B | C | A + B | AB | F = AB·(A + B)·C |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | **1** |

**Simplification:** AB·(A + B) = AAB + ABB = AB + AB = **AB** (idempotent law; equivalently absorption X·(X + Y) = X with X = AB).\
So **F = ABC** = Σm(7): a single 3-input AND gate. (The truth table was generated by a program.)

**(b) 2's complement**

(65)₁₆ = 6 × 16 + 5 = 101₁₀ = **0110 0101**\
1's complement = 1001 1010\
2's complement = 1001 1010 + 1 = **1001 1011** = (9B)₁₆, which represents −101.

(67)₁₀ = **0100 0011**\
1's complement = 1011 1100\
2's complement = **1011 1101** (represents −67).

**Shortcut:** copy bits from the right up to and including the first 1, then invert the rest: 0100 001**1** → 1011 110**1**.

---

### Q15. ⭐⭐ 🧮 📜 Short notes on basic electronic components: resistor networks, diode and rectifier, Zener diode, capacitor and inductor. *(basic electronics appeared in BB AD ICT 2025)*

**1. Ohm's law and resistor networks**\
V = IR · P = VI = I²R = V²/R\
Series: R = R₁ + R₂ + …, same current everywhere, voltages add.\
Parallel: 1/R = 1/R₁ + 1/R₂ + …, same voltage across each branch, currents add.

**Worked example:** 10 Ω, 20 Ω and 30 Ω across 60 V.\
Parallel: I = 60/10 + 60/20 + 60/30 = 6 + 3 + 2 = **11 A** (R = 60/11 ≈ 5.45 Ω).\
Series: R = 60 Ω → I = 60/60 = **1 A**; voltage drops 10 V, 20 V, 30 V.

**2. Diode and rectifier**\
A p-n junction **diode** conducts in **forward bias** and blocks in reverse bias (until breakdown). A **rectifier** converts **AC to DC**:
- **Half-wave:** one diode, passes one half-cycle.
- **Full-wave (centre-tap or bridge of 4 diodes):** both half-cycles; smoother output.
- A **filter capacitor** smooths the pulsating DC; a **regulator** fixes the voltage.

```
   AC mains -> [Transformer] -> [Rectifier] -> [Filter] -> [Regulator] -> steady DC
               steps voltage    diodes: AC ->   capacitor   Zener or IC:
               down             pulsating DC    smooths     constant voltage
```

**3. Zener diode**\
Designed to work in **reverse breakdown**: once the reverse voltage reaches the **Zener voltage (Vz)**, it keeps the voltage nearly constant, so it is used as a **voltage regulator/reference**. It conducts in forward bias too, so it can be called bidirectional.

**4. Capacitor and inductor**

| Basis | Capacitor | Inductor |
|---|---|---|
| Stores energy in | **Electric field**: E = ½CV² | **Magnetic field**: E = ½LI² |
| Unit | Farad (F) | Henry (H) |
| Opposes change in | Voltage | Current |
| To DC (steady state) | Open circuit | Short circuit |
| Depends on | Plate area, gap, dielectric | **Turns (N²), core permeability, area, coil length**: L = μN²A/l |
| Uses | Filters, timing, memory cells (DRAM) | Transformers, chokes, filters |

**5. Related devices:** **transformer** (changes AC voltage by mutual induction; does not work on DC) · **inverter** (DC → AC, inside a UPS) · **transistor** (BJT: emitter, base, collector; MOSFET: source, gate, drain) used as a switch in logic gates and as an amplifier.

---

# Part C: Last-Minute Cheat Sheet

- **Conversions:** decimal → base b: divide repeatedly (read remainders bottom-up); fraction: multiply repeatedly (read integer parts top-down). Octal ↔ binary: 3 bits; hex ↔ binary: 4 bits.
- **Powers:** 2¹⁰ = 1024 (K), 2²⁰ = M, 2³⁰ = G, 2⁴⁰ = T.
- **Codes:** BCD (4 bits per digit, 1010–1111 invalid), Excess-3 (BCD + 3, self-complementing), Gray (one-bit change; G = B ⊕ (B >> 1)), ASCII 7-bit ('A' = 65, 'a' = 97, '0' = 48), UTF-8 1–4 bytes.
- **Complements:** r's and (r − 1)'s. 1's = invert; 2's = invert + 1.
- **Ranges (n bits):** unsigned 0 to 2ⁿ − 1; 2's complement −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1; sign-magnitude / 1's complement ±(2ⁿ⁻¹ − 1) with two zeros.
- **Overflow:** same-sign operands → opposite-sign result; V = Cin(MSB) ⊕ Cout(MSB).
- **IEEE 754:** single 1/8/23 bias 127; double 1/11/52 bias 1023.
- **Boolean laws:** A + 1 = 1, A·0 = 0, A + A' = 1, A·A' = 0, A + AB = A, A + A'B = A + B, De Morgan (AB)' = A' + B', (A + B)' = A'B'.
- **Universal gates:** NAND, NOR. NAND count: NOT 1, AND 2, OR 3, XOR 4, XNOR 5.
- **K-map:** Gray-code order, groups of 1/2/4/8, wrap-around edges & corners, don't cares help.
- **Functions of n variables:** 2^(2ⁿ).
- **Registers:** PC (next instruction), IR (current), MAR (address), MDR (data), AC, SP, Flags.
- **Fetch:** MAR ← PC; MDR ← M[MAR]; PC ← PC + 1; IR ← MDR.
- **Buses:** address (unidirectional, 2ⁿ locations), data (bidirectional), control.
- **Von Neumann:** shared memory for code & data (bottleneck). **Harvard:** separate.
- **Control unit:** hardwired (fast, RISC) vs microprogrammed (flexible, CISC).
- **Interrupts:** hardware/software, maskable/non-maskable (NMI), vectored/non-vectored; ISR; return via IRET.
- **Memory:** SRAM (flip-flop, fast, cache) vs DRAM (capacitor, refresh, main). ROM → PROM → EPROM (UV) → EEPROM (electrical) → Flash (block).
- **Hierarchy:** registers > cache > RAM > SSD > HDD > tape.
- **Locality:** temporal & spatial. Misses: compulsory, capacity, conflict.
- **Avg access time:** h·Tc + (1 − h)(Tc + Tm) (hierarchical) or h·Tc + (1 − h)Tm (simultaneous).
- **Cache mapping:** direct (1 line), set-associative (k-way), fully associative. Address = Tag | Index | Offset.
- **Write policies:** write-through vs write-back (dirty bit).
- **Pipeline:** cycles = k + n − 1; speed-up = nk / (k + n − 1) → k. Hazards: structural, data (forwarding), control (branch prediction).
- **RISC** (fixed length, load/store, many registers, hardwired) vs **CISC** (variable length, memory operands, microcoded).
- **Endianness:** big = MSB at lowest address (network order); little = LSB at lowest (x86).
- **Addressing modes:** immediate (operand in instruction), direct (address), indirect (address of address), register, register indirect, indexed, relative (PC + offset), stack.
- **Flynn:** SISD, SIMD (GPU, vector), MISD, MIMD (multicore).
- **Amdahl's law:** S = 1 / ((1 − f) + f/p).
- **CPU time** = Instruction count × CPI × clock period. MIPS = clock rate / (CPI × 10⁶).
