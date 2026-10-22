# 🖥️ Computer Fundamentals & Architecture: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 9):** Number Systems, Binary Arithmetic · 1's and 2's Complement · Boolean Algebra, Logic Gates, K-Map · CPU, ALU, CU, Registers · RAM, ROM, SRAM, DRAM, Cache Memory · Memory Hierarchy · Instruction Cycle, Interrupt · Pipelining, RISC vs CISC · Big Endian vs Little Endian, Addressing Modes
> (Reference texts: M. Morris Mano *Computer System Architecture* and *Digital Logic and Computer Design*; Stallings *Computer Organization and Architecture*; Hamacher *Computer Organization*; Patterson & Hennessy *Computer Organization and Design*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)
>
> 🔗 Logic-circuit topics (MUX, decoder, flip-flops, counters) are in `12 - Microprocessor and Digital Logic`.

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Number Systems and Binary Arithmetic](#a1-number-systems-and-binary-arithmetic)
  - [A2. Complements and Signed Numbers](#a2-complements-and-signed-numbers)
  - [A3. Boolean Algebra, Logic Gates, K-Map](#a3-boolean-algebra-logic-gates-k-map)
  - [A4. CPU, Registers, Instruction Cycle, Interrupts](#a4-cpu-registers-instruction-cycle-interrupts)
  - [A5. Memory: RAM, ROM, Cache, Hierarchy](#a5-memory-ram-rom-cache-hierarchy)
  - [A6. Pipelining, RISC/CISC, Endianness, Addressing Modes](#a6-pipelining-risccisc-endianness-addressing-modes)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. Number Systems and Binary Arithmetic

**1.** ⭐ 🧮 (101101)₂ in decimal is:
- (a) 45
- (b) 43
- (c) 53
- (d) 41

<details><summary>Answer</summary>

**(a) 45** = 32 + 8 + 4 + 1.
</details>

**2.** ⭐ 🧮 (157)₁₀ in hexadecimal is:
- (a) 9D
- (b) 9B
- (c) A7
- (d) 8D

<details><summary>Answer</summary>

**(a) 9D:** 157 ÷ 16 = 9 remainder 13 (D).
</details>

**3.** 🧮 (725)₈ in binary is:
- (a) 111010101
- (b) 111011101
- (c) 110010101
- (d) 101010111

<details><summary>Answer</summary>

**(a) 111 010 101:** each octal digit → 3 bits (7 = 111, 2 = 010, 5 = 101). Each hex digit → 4 bits.
</details>

**4.** 🧮 (0.625)₁₀ in binary is:
- (a) 0.101
- (b) 0.110
- (c) 0.011
- (d) 0.111

<details><summary>Answer</summary>

**(a) 0.101:** 0.625 × 2 = 1.25 → 1; 0.25 × 2 = 0.5 → 0; 0.5 × 2 = 1.0 → 1.
</details>

**5.** 🧮 1011₂ + 0111₂ =
- (a) 10010
- (b) 10110
- (c) 11010
- (d) 01110

<details><summary>Answer</summary>

**(a) 10010** (11 + 7 = 18).
</details>

**6.** 🧮 1101₂ × 101₂ =
- (a) 1000001
- (b) 1100101
- (c) 1000011
- (d) 1111001

<details><summary>Answer</summary>

**(a) 1000001** (13 × 5 = 65 = 64 + 1).
</details>

**7.** ⭐ The BCD representation of (59)₁₀ is:
- (a) 111011
- (b) 0101 1001
- (c) 0011 1011
- (d) 1001 0101

<details><summary>Answer</summary>

**(b) 0101 1001:** each decimal digit in 4 bits. Pure binary would be 111011. Codes 1010–1111 are invalid in BCD.
</details>

**8.** 🧮 The Gray code of binary 1011 is:
- (a) 1110
- (b) 1101
- (c) 1001
- (d) 1111

<details><summary>Answer</summary>

**(a) 1110:** keep MSB (1); then XOR adjacent bits: 1⊕0 = 1, 0⊕1 = 1, 1⊕1 = 0. Gray code: successive values differ in one bit (used in K-maps, encoders).
</details>

**9.** ASCII is a ______-bit code; Unicode UTF-8 uses ______ bytes per character.
- (a) 7; 1 to 4
- (b) 8; 2 fixed
- (c) 16; 4 fixed
- (d) 6; 1

<details><summary>Answer</summary>

**(a) 7-bit (128 chars); UTF-8 = 1–4 bytes** (backward-compatible with ASCII). 'A' = 65, 'a' = 97, '0' = 48. EBCDIC = 8-bit IBM code.
</details>

**10.** 🧮 1 KB × 1 KB × 1 KB (binary units) equals:
- (a) 1 MB
- (b) 1 GB
- (c) 1 TB
- (d) 1 PB

<details><summary>Answer</summary>

**(b) 1 GB** = 2³⁰ bytes. Order: KB (2¹⁰), MB (2²⁰), GB (2³⁰), TB (2⁴⁰), PB (2⁵⁰), EB, ZB, YB.
</details>

## A2. Complements and Signed Numbers

**11.** ⭐ 🧮 The 2's complement of 01011000 is:
- (a) 10100111
- (b) 10101000
- (c) 10100100
- (d) 01011001

<details><summary>Answer</summary>

**(b) 10101000:** 1's complement = 10100111, add 1 = 10101000. Shortcut: copy bits from the right up to and including the first 1, then invert the rest.
</details>

**12.** ⭐ The range of an 8-bit signed number in 2's complement is:
- (a) −127 to +127
- (b) −128 to +127
- (c) 0 to 255
- (d) −255 to +255

<details><summary>Answer</summary>

**(b) −128 to +127:** −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1. Sign-magnitude and 1's complement: −127 to +127 (two zeros: +0 and −0).
</details>

**13.** ⭐ Why is 2's complement preferred in computers?
- (a) It has two representations of zero
- (b) A single representation of zero and addition/subtraction use the same adder
- (c) It needs more bits
- (d) It cannot represent negative numbers

<details><summary>Answer</summary>

**(b).** Subtraction A − B = A + (2's complement of B); no end-around carry (needed in 1's complement).
</details>

**14.** 🧮 −25 in 8-bit 2's complement is:
- (a) 11100111
- (b) 10011001
- (c) 11100110
- (d) 00011001

<details><summary>Answer</summary>

**(a) 11100111:** +25 = 00011001 → invert 11100110 → +1 = 11100111.
</details>

**15.** Overflow in 2's-complement addition occurs when:
- (a) There is a carry out of the MSB
- (b) Two numbers with the same sign produce a result of the opposite sign
- (c) Adding a positive and a negative number
- (d) The result is zero

<details><summary>Answer</summary>

**(b).** Equivalently: carry into MSB ≠ carry out of MSB (V = Cₙ ⊕ Cₙ₋₁). Adding numbers of opposite sign can never overflow.
</details>

**16.** 🧮 The 9's complement of 3527 is:
- (a) 6472
- (b) 6473
- (c) 7253
- (d) 3528

<details><summary>Answer</summary>

**(a) 6472** (9999 − 3527). The 10's complement = 6473.
</details>

**17.** In IEEE 754 single precision, the bit allocation (sign, exponent, mantissa) is:
- (a) 1, 8, 23
- (b) 1, 11, 52
- (c) 1, 7, 24
- (d) 2, 8, 22

<details><summary>Answer</summary>

**(a) 1, 8, 23** with bias **127**. Double precision: 1, 11, 52, bias 1023.
</details>

## A3. Boolean Algebra, Logic Gates, K-Map

**18.** ⭐ Which gates are universal gates?
- (a) AND and OR
- (b) NAND and NOR
- (c) XOR and XNOR
- (d) NOT and AND

<details><summary>Answer</summary>

**(b) NAND and NOR:** any Boolean function can be built from either alone.
</details>

**19.** ⭐ De Morgan's theorem states:
- (a) (A + B)' = A' + B'
- (b) (A · B)' = A' + B' and (A + B)' = A' · B'
- (c) A + A' = 0
- (d) A · A = A'

<details><summary>Answer</summary>

**(b).**
</details>

**20.** 🧮 Simplify A + AB:
- (a) B
- (b) A
- (c) AB
- (d) A + B

<details><summary>Answer</summary>

**(b) A** (absorption law). Also A(A + B) = A, and A + A'B = A + B.
</details>

**21.** The output of an XOR gate is 1 when:
- (a) Both inputs are 1
- (b) Inputs are different
- (c) Inputs are equal
- (d) Both inputs are 0

<details><summary>Answer</summary>

**(b) Inputs differ:** A ⊕ B = A'B + AB'. XNOR = equality detector. XOR is used in half adders and parity generators.
</details>

**22.** 🧮 How many NAND gates are required to implement an XOR gate?
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(c) 4.** NOT = 1 NAND, AND = 2, OR = 3, NOR = 4, XOR = 4, XNOR = 5.
</details>

**23.** ⭐ 🧮 A K-map for 4 variables has how many cells?
- (a) 4
- (b) 8
- (c) 16
- (d) 32

<details><summary>Answer</summary>

**(c) 16 = 2⁴.** Groups must be powers of 2 (1, 2, 4, 8, 16); larger groups → simpler terms. A group of 2ᵏ cells eliminates k variables.
</details>

**24.** 🧮 Number of distinct Boolean functions of n variables:
- (a) 2ⁿ
- (b) 2^(2ⁿ)
- (c) n²
- (d) 2n

<details><summary>Answer</summary>

**(b) 2^(2ⁿ):** for n = 2 → 16 functions.
</details>

**25.** A sum of minterms is called the ______ form.
- (a) Canonical SOP
- (b) Canonical POS
- (c) Minimal POS
- (d) Dual

<details><summary>Answer</summary>

**(a) Canonical SOP** (Σm). Product of maxterms = canonical POS (ΠM). Minterm = 1 in the truth table; maxterm = 0.
</details>

**26.** "Don't care" conditions in a K-map can be:
- (a) Ignored completely
- (b) Treated as 0 or 1, whichever gives a simpler expression
- (c) Only treated as 0
- (d) Only treated as 1

<details><summary>Answer</summary>

**(b).** Marked X or d; common in BCD circuits (inputs 10–15 never occur).
</details>

## A4. CPU, Registers, Instruction Cycle, Interrupts

**27.** ⭐ Which register holds the address of the next instruction to be executed?
- (a) MAR
- (b) IR
- (c) PC
- (d) MDR

<details><summary>Answer</summary>

**(c) Program Counter.** IR = current instruction; MAR = address to read/write memory; MDR/MBR = data read from/to be written to memory; AC = accumulator.
</details>

**28.** ⭐ The CPU component that performs arithmetic and logical operations is the:
- (a) CU
- (b) ALU
- (c) Register file
- (d) Cache

<details><summary>Answer</summary>

**(b) ALU.** The **Control Unit** directs operations by generating control signals (hardwired or microprogrammed).
</details>

**29.** ⭐ The correct order of the instruction cycle is:
- (a) Decode → Fetch → Execute
- (b) Fetch → Decode → Execute (→ Store/Write-back)
- (c) Execute → Fetch → Decode
- (d) Fetch → Execute → Decode

<details><summary>Answer</summary>

**(b).** Fetch: MAR ← PC, MDR ← M[MAR], IR ← MDR, PC ← PC + 1. Interrupts are checked at the end of each cycle.
</details>

**30.** A microprogrammed control unit, compared with a hardwired one, is:
- (a) Faster and harder to modify
- (b) Slower but easier to modify (control memory holds microinstructions)
- (c) Used only in RISC
- (d) Without control signals

<details><summary>Answer</summary>

**(b).** CISC typically microprogrammed; RISC typically hardwired.
</details>

**31.** ⭐ An interrupt that cannot be disabled by the CPU is a:
- (a) Maskable interrupt
- (b) Non-maskable interrupt (NMI)
- (c) Software interrupt
- (d) Vectored interrupt

<details><summary>Answer</summary>

**(b) NMI** (e.g. power failure, memory parity error). In 8085, TRAP is the NMI.
</details>

**32.** The routine executed in response to an interrupt is the:
- (a) Bootstrap loader
- (b) Interrupt Service Routine (ISR)
- (c) Compiler
- (d) Linker

<details><summary>Answer</summary>

**(b) ISR / interrupt handler.** The CPU saves PC and status (on the stack), jumps to the ISR (via the interrupt vector table), then returns (RETI/IRET).
</details>

**33.** The system bus consists of:
- (a) Data bus, address bus, control bus
- (b) USB, PCI, SATA
- (c) Only the data bus
- (d) Input bus and output bus

<details><summary>Answer</summary>

**(a).** Address bus is **unidirectional**; data bus is **bidirectional**. 🧮 An n-bit address bus addresses 2ⁿ locations.
</details>

**34.** 🧮 A CPU has a 32-bit address bus. Maximum addressable memory (byte-addressable):
- (a) 4 MB
- (b) 4 GB
- (c) 32 GB
- (d) 2 GB

<details><summary>Answer</summary>

**(b) 4 GB** = 2³² bytes.
</details>

**35.** Von Neumann architecture is characterized by:
- (a) Separate memories for data and instructions
- (b) A single memory for both data and instructions (stored-program concept)
- (c) No memory
- (d) Only cache

<details><summary>Answer</summary>

**(b).** Leads to the **von Neumann bottleneck**. **Harvard** architecture has separate instruction and data memories/buses (DSPs, microcontrollers; modern CPUs use split L1 caches = modified Harvard).
</details>

## A5. Memory: RAM, ROM, Cache, Hierarchy

**36.** ⭐ SRAM vs DRAM:
- (a) SRAM uses capacitors and needs refresh
- (b) SRAM uses flip-flops (faster, costlier, used for cache); DRAM uses capacitors (needs refresh, used for main memory)
- (c) DRAM is faster than SRAM
- (d) Both are non-volatile

<details><summary>Answer</summary>

**(b).** SRAM ≈ 6 transistors/bit; DRAM = 1 transistor + 1 capacitor/bit (denser, cheaper).
</details>

**37.** ⭐ Which memory is non-volatile and electrically erasable byte by byte?
- (a) PROM
- (b) EPROM
- (c) EEPROM
- (d) DRAM

<details><summary>Answer</summary>

**(c) EEPROM.** PROM = one-time programmable. EPROM = erased by UV light (whole chip). **Flash** = EEPROM variant erased in blocks (SSD, USB).
</details>

**38.** ⭐ Arrange in increasing order of access speed: Cache, Register, Main memory, Magnetic disk.
- (a) Disk < Main memory < Cache < Register
- (b) Register < Cache < Main memory < Disk
- (c) Cache < Register < Disk < Main memory
- (d) Main memory < Disk < Register < Cache

<details><summary>Answer</summary>

**(a).** Going up the hierarchy: faster, smaller, costlier per bit.
</details>

**39.** ⭐ The principle that makes cache effective is:
- (a) Locality of reference (temporal and spatial)
- (b) Virtual memory
- (c) Pipelining
- (d) DMA

<details><summary>Answer</summary>

**(a).** Temporal: recently used items reused soon (loops). Spatial: nearby addresses used soon (arrays).
</details>

**40.** 🧮 Cache access = 10 ns, main memory = 100 ns, hit ratio = 0.9. Average access time (hierarchical: miss accesses cache then memory):
- (a) 19 ns
- (b) 20 ns
- (c) 100 ns
- (d) 10 ns

<details><summary>Answer</summary>

**(b) 20 ns:** 0.9 × 10 + 0.1 × (10 + 100) = 9 + 11 = 20. Simultaneous access model: 0.9 × 10 + 0.1 × 100 = 19 ns. (State the model you use.)
</details>

**41.** In direct-mapped cache, each memory block maps to:
- (a) Any cache line
- (b) Exactly one cache line (block number mod number of lines)
- (c) Any line in a set
- (d) Two lines

<details><summary>Answer</summary>

**(b).** Fully associative = any line (no conflict misses, costly comparators). Set-associative = any line in one set (k-way).
</details>

**42.** The write policy that updates main memory only when a modified cache block is replaced is:
- (a) Write-through
- (b) Write-back
- (c) Write-around
- (d) Write-once

<details><summary>Answer</summary>

**(b) Write-back** (uses a dirty bit). Write-through updates memory on every write (simpler, more traffic).
</details>

**43.** The "three C's" of cache misses are:
- (a) Compulsory, Capacity, Conflict
- (b) Cold, Clean, Copy
- (c) Cache, Core, Clock
- (d) Control, Capacity, Code

<details><summary>Answer</summary>

**(a).** Compulsory (cold-start), Capacity (cache too small), Conflict (mapping collisions; absent in fully associative).
</details>

## A6. Pipelining, RISC/CISC, Endianness, Addressing Modes

**44.** ⭐ 🧮 A 5-stage pipeline executes 100 instructions (each stage 1 clock, no stalls). Number of clock cycles:
- (a) 500
- (b) 104
- (c) 105
- (d) 100

<details><summary>Answer</summary>

**(b) 104** = k + n − 1 = 5 + 100 − 1. Non-pipelined = n × k = 500. Speed-up = 500/104 ≈ 4.8 (max → k = 5).
</details>

**45.** ⭐ A pipeline hazard caused by an instruction depending on the result of a previous instruction is a:
- (a) Structural hazard
- (b) Data hazard
- (c) Control hazard
- (d) Memory hazard

<details><summary>Answer</summary>

**(b) Data hazard** (RAW, WAR, WAW). Fix: **forwarding/bypassing**, stalls, reordering. Structural = resource conflict. Control = branches (fix: branch prediction, delayed branch).
</details>

**46.** ⭐ Which is a characteristic of RISC?
- (a) Many complex, variable-length instructions
- (b) Few simple fixed-length instructions, load/store architecture, many registers
- (c) Microprogrammed control mostly
- (d) Many addressing modes

<details><summary>Answer</summary>

**(b).** RISC: ARM, MIPS, RISC-V. CISC: x86 (variable length, memory operands, many addressing modes).
</details>

**47.** ⭐ 🧮 The 32-bit value 0x12345678 is stored at address 1000 in little-endian. The byte at address 1000 is:
- (a) 0x12
- (b) 0x78
- (c) 0x34
- (d) 0x56

<details><summary>Answer</summary>

**(b) 0x78:** little endian stores the **least significant byte at the lowest address** (Intel x86). Big endian stores 0x12 first (network byte order, older Motorola/SPARC).
</details>

**48.** ⭐ In `MOV AX, 05H`, the operand 05H is accessed using ______ addressing.
- (a) Direct
- (b) Immediate
- (c) Register indirect
- (d) Indexed

<details><summary>Answer</summary>

**(b) Immediate:** the operand is part of the instruction.
</details>

**49.** In ______ addressing, the instruction contains the memory address of the operand.
- (a) Immediate
- (b) Direct (absolute)
- (c) Register
- (d) Implied

<details><summary>Answer</summary>

**(b) Direct.** Indirect = the instruction contains the address of the address. Register indirect = a register holds the address.
</details>

**50.** Effective address = contents of a base/index register + displacement in the instruction. This is:
- (a) Indexed / based (displacement) addressing
- (b) Immediate
- (c) Implied
- (d) Stack

<details><summary>Answer</summary>

**(a).** Relative addressing = PC + displacement (used in branches). Used for arrays and position-independent code.
</details>

**51.** Flynn's classification: a GPU executing the same instruction on many data elements is:
- (a) SISD
- (b) SIMD
- (c) MISD
- (d) MIMD

<details><summary>Answer</summary>

**(b) SIMD.** Multicore CPUs = MIMD. Classic uniprocessor = SISD. MISD is rare (fault-tolerant systems).
</details>

**52.** 🧮 A program has 30% of its time parallelizable. With infinite processors, Amdahl's law gives max speed-up of:
- (a) 1.43
- (b) 3.33
- (c) 30
- (d) ∞

<details><summary>Answer</summary>

**(a) ≈ 1.43** = 1 / (1 − 0.3) = 1/0.7. Formula: S = 1 / ((1 − f) + f/p).
</details>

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
