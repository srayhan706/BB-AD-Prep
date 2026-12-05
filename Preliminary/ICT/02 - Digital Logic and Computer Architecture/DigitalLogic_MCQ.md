# 🔌 Digital Logic & Computer Architecture: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Digital Logic & Algorithms* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: Number Systems, Complements · Boolean Algebra, Logic Gates, K-Map · CPU, Registers, Memory Hierarchy · Pipelining, RISC/CISC · 8085/8086 · MUX, DEMUX, Encoder, Decoder · Flip-Flops, Counters
> (Reference texts: M. Morris Mano *Digital Logic and Computer Design*; Ramesh Gaonkar *8085 Microprocessor*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Number Systems and Binary Arithmetic](#a1-number-systems-and-binary-arithmetic)
  - [A2. Complements and Signed Numbers](#a2-complements-and-signed-numbers)
  - [A3. Boolean Algebra, Logic Gates, K-Map](#a3-boolean-algebra-logic-gates-k-map)
  - [A4. CPU, Registers, Instruction Cycle, Interrupts](#a4-cpu-registers-instruction-cycle-interrupts)
  - [A5. Memory: RAM, ROM, Cache, Hierarchy](#a5-memory-ram-rom-cache-hierarchy)
  - [A6. Pipelining, RISC/CISC, Endianness, Addressing Modes](#a6-pipelining-risccisc-endianness-addressing-modes)
  - [A7. 8085 Architecture, Registers, Buses](#a7-8085-architecture-registers-buses)
  - [A8. 8086 Architecture and Memory Segmentation](#a8-8086-architecture-and-memory-segmentation)
  - [A9. Instruction Set and Addressing Modes](#a9-instruction-set-and-addressing-modes)
  - [A10. Interrupts and I/O Interfacing](#a10-interrupts-and-io-interfacing)
  - [A11. Combinational Circuits: MUX, DEMUX, Encoder, Decoder, Adders](#a11-combinational-circuits-mux-demux-encoder-decoder-adders)
  - [A12. Sequential Circuits: Flip-Flops, Registers, Counters](#a12-sequential-circuits-flip-flops-registers-counters)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Number Systems and Codes](#b1-number-systems-and-codes)
  - [B2. Complements, Signed Numbers, Floating Point](#b2-complements-signed-numbers-floating-point)
  - [B3. Boolean Algebra, Logic Gates, K-Map](#b3-boolean-algebra-logic-gates-k-map)
  - [B4. Combinational Circuits](#b4-combinational-circuits)
  - [B5. Sequential Circuits](#b5-sequential-circuits)
  - [B6. CPU, Memory, I/O and Performance](#b6-cpu-memory-io-and-performance)
  - [B7. 8085 and 8086 Microprocessors](#b7-8085-and-8086-microprocessors)
  - [B8. Basic Electronics](#b8-basic-electronics)
  - [B9. Previous-Exam Questions](#b9-previous-exam-questions)

---

# Part A: Core MCQs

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

## A7. 8085 Architecture, Registers, Buses

**53.** ⭐ The 8085 is a(n) ______-bit microprocessor with a ______-bit address bus.
- (a) 8; 16
- (b) 16; 20
- (c) 8; 8
- (d) 16; 16

<details><summary>Answer</summary>

**(a) 8-bit data, 16-bit address** → can address 2¹⁶ = **64 KB** memory. 40-pin DIP, +5 V single supply, 3 MHz typical (crystal 6 MHz ÷ 2).
</details>

**54.** ⭐ In the 8085, the lower-order address bus is multiplexed with the data bus on pins:
- (a) A8–A15
- (b) AD0–AD7
- (c) S0–S1
- (d) RST 5.5–7.5

<details><summary>Answer</summary>

**(b) AD0–AD7.** The **ALE** (Address Latch Enable) signal goes high in the first T-state so an external latch (74LS373) captures A0–A7.
</details>

**55.** ⭐ Which 8085 registers can be paired to form 16-bit registers?
- (a) A-B, C-D, E-H
- (b) B-C, D-E, H-L
- (c) A-F, B-D, H-L
- (d) Only H-L

<details><summary>Answer</summary>

**(b) BC, DE, HL.** HL is often used as a memory pointer (M). The 16-bit special registers are **SP** and **PC**. **PSW** = A + Flag register.
</details>

**56.** ⭐ How many flags does the 8085 flag register have?
- (a) 8
- (b) 5
- (c) 9
- (d) 4

<details><summary>Answer</summary>

**(b) 5:** Sign (S), Zero (Z), Auxiliary carry (AC), Parity (P), Carry (CY). Bit layout: S Z X AC X P X CY.
</details>

**57.** 🧮 After `MVI A, 80H` and `ADD A` in the 8085, the flags are:
- (a) CY = 1, Z = 1
- (b) CY = 0, Z = 0
- (c) CY = 1, Z = 0, S = 1
- (d) CY = 0, Z = 1

<details><summary>Answer</summary>

**(a) CY = 1, Z = 1:** 80H + 80H = 100H → A = 00H with carry out. S = 0, P = 1 (zero 1s = even parity).
</details>

**58.** The parity flag is set when the result has:
- (a) An odd number of 1s
- (b) An even number of 1s
- (c) A carry
- (d) A negative value

<details><summary>Answer</summary>

**(b) Even parity** (P = 1 for an even count of 1s).
</details>

**59.** The control signals IO/M̅, RD̅ and WR̅ belong to the:
- (a) Address bus
- (b) Data bus
- (c) Control bus
- (d) Power bus

<details><summary>Answer</summary>

**(c) Control bus.** IO/M̅ = 0 → memory operation; = 1 → I/O operation. With S1, S0 they identify the machine cycle (opcode fetch, memory read/write, I/O read/write).
</details>

**60.** The time taken to complete one operation of accessing memory or I/O is a:
- (a) T-state
- (b) Machine cycle
- (c) Instruction cycle
- (d) Clock pulse

<details><summary>Answer</summary>

**(b) Machine cycle** (3–6 T-states). Instruction cycle = one or more machine cycles. **Opcode fetch** takes 4 (or 6) T-states.
</details>

## A8. 8086 Architecture and Memory Segmentation

**61.** ⭐ The 8086 has a ______-bit data bus and ______-bit address bus.
- (a) 8; 16
- (b) 16; 20
- (c) 16; 16
- (d) 32; 32

<details><summary>Answer</summary>

**(b) 16-bit data, 20-bit address** → 2²⁰ = **1 MB** memory. 8088 is the same internally but has an 8-bit external data bus (used in the IBM PC).
</details>

**62.** ⭐ The 8086 is divided into two functional units:
- (a) ALU and CU
- (b) BIU (Bus Interface Unit) and EU (Execution Unit)
- (c) Cache and Memory
- (d) Fetch and Decode

<details><summary>Answer</summary>

**(b) BIU and EU.** BIU: fetches instructions, computes physical addresses, holds segment registers and IP, and a **6-byte instruction queue** (pipelining/prefetch). EU: decodes/executes, has ALU, general registers, flags. (8088 queue = 4 bytes.)
</details>

**63.** ⭐ 🧮 If CS = 2000H and IP = 0050H, the physical address of the next instruction is:
- (a) 2050H
- (b) 20050H
- (c) 02050H
- (d) 25000H

<details><summary>Answer</summary>

**(b) 20050H:** Physical address = Segment × 10H + Offset = 20000H + 0050H.
</details>

**64.** The four segment registers of 8086 are:
- (a) AX, BX, CX, DX
- (b) CS, DS, SS, ES
- (c) SI, DI, BP, SP
- (d) IP, FLAGS, CS, AX

<details><summary>Answer</summary>

**(b) Code, Data, Stack, Extra.** Each segment is up to **64 KB**. Default pairs: CS:IP, SS:SP/BP, DS:SI/BX, ES:DI (string destinations).
</details>

**65.** The 8086 flag register has how many active flags?
- (a) 5
- (b) 9
- (c) 16
- (d) 8

<details><summary>Answer</summary>

**(b) 9:** 6 status (CF, PF, AF, ZF, SF, OF) + 3 control (TF trap/single-step, IF interrupt enable, DF direction).
</details>

**66.** Which 8086 register is used as an implicit loop counter (LOOP, REP, shift counts)?
- (a) AX
- (b) BX
- (c) CX
- (d) DX

<details><summary>Answer</summary>

**(c) CX** (CL for shift/rotate count). AX = accumulator; BX = base; DX = data (I/O port address, high word in MUL/DIV).
</details>

**67.** The 8086 operates in minimum mode when the MN/MX̅ pin is:
- (a) Grounded (0)
- (b) Connected to +5 V (1)
- (c) Floating
- (d) Clocked

<details><summary>Answer</summary>

**(b) +5 V → minimum mode** (single processor, 8086 generates control signals). Ground → maximum mode (multiprocessor, uses 8288 bus controller, supports 8087 coprocessor).
</details>

## A9. Instruction Set and Addressing Modes

**68.** ⭐ In 8085, `MVI B, 32H` uses ______ addressing.
- (a) Direct
- (b) Register
- (c) Immediate
- (d) Indirect

<details><summary>Answer</summary>

**(c) Immediate.** 8085 addressing modes: Immediate (MVI, LXI), Register (MOV A,B), Direct (LDA 2050H, STA), Register indirect (MOV A,M; LDAX B), Implied/implicit (CMA, RAL).
</details>

**69.** ⭐ `LDA 2050H` in 8085:
- (a) Loads 2050H into A
- (b) Loads the contents of memory location 2050H into A
- (c) Stores A at 2050H
- (d) Jumps to 2050H

<details><summary>Answer</summary>

**(b)** Direct addressing, 3-byte instruction. `STA 2050H` stores A into 2050H. `LHLD`/`SHLD` load/store HL.
</details>

**70.** 🧮 How many bytes is the 8085 instruction `LXI H, 2500H`?
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(c) 3** (opcode + 16-bit data, stored low byte first: 00H, 25H). `MOV A, B` = 1 byte; `MVI A, 05H` = 2 bytes.
</details>

**71.** Which 8085 instruction complements the accumulator?
- (a) CMC
- (b) CMA
- (c) CMP
- (d) CPI

<details><summary>Answer</summary>

**(b) CMA** (1's complement of A, no flags affected). CMC = complement carry. CMP = compare register with A (sets flags). CPI = compare immediate.
</details>

**72.** 🧮 8085: `MVI A, 0F5H; ANI 0FH` leaves A =
- (a) F0H
- (b) 05H
- (c) 0FH
- (d) FFH

<details><summary>Answer</summary>

**(b) 05H:** F5 AND 0F masks the upper nibble. ANI also clears CY and sets AC in 8085.
</details>

**73.** `PUSH B` in the 8085:
- (a) Decrements SP by 2 and stores BC on the stack
- (b) Increments SP by 2
- (c) Pops BC
- (d) Pushes only B

<details><summary>Answer</summary>

**(a).** SP − 1 ← B, SP − 2 ← C, SP ← SP − 2. The stack grows **downward**. `POP` reverses this.
</details>

**74.** 🧮 8086: `MOV AX, [BX+SI+04H]` with DS = 1000H, BX = 0200H, SI = 0010H. Physical address of the operand:
- (a) 10214H
- (b) 10204H
- (c) 01214H
- (d) 10210H

<details><summary>Answer</summary>

**(a) 10214H:** EA = 0200 + 0010 + 04 = 0214H; PA = 10000H + 0214H. This is **based-indexed with displacement** addressing.
</details>

**75.** Which 8086 instruction multiplies unsigned AL by an 8-bit operand, putting the result in AX?
- (a) IMUL
- (b) MUL
- (c) DIV
- (d) AAM

<details><summary>Answer</summary>

**(b) MUL** (unsigned; IMUL = signed). 16-bit: DX:AX = AX × operand. DIV: AX ÷ 8-bit → AL = quotient, AH = remainder.
</details>

**76.** DAA in 8085/8086 is used for:
- (a) Double addition
- (b) Decimal (BCD) adjust after addition
- (c) Data address alignment
- (d) Direct access

<details><summary>Answer</summary>

**(b) Decimal Adjust Accumulator** after BCD addition (adds 06H/60H when needed).
</details>

## A10. Interrupts and I/O Interfacing

**77.** ⭐ The highest-priority interrupt in the 8085 is:
- (a) RST 7.5
- (b) INTR
- (c) TRAP
- (d) RST 5.5

<details><summary>Answer</summary>

**(c) TRAP:** non-maskable, vectored to **0024H**, edge + level triggered. Priority: TRAP > RST 7.5 > RST 6.5 > RST 5.5 > INTR.
</details>

**78.** ⭐ 🧮 The vector address of RST 7.5 in 8085 is:
- (a) 0038H
- (b) 003CH
- (c) 0034H
- (d) 002CH

<details><summary>Answer</summary>

**(b) 003CH** = 7.5 × 8 = 60 = 3CH. RST 6.5 → 0034H, RST 5.5 → 002CH, TRAP (RST 4.5) → 0024H. Software RST n → n × 8 (RST 7 → 0038H).
</details>

**79.** Which 8085 interrupt is non-vectored (the device supplies the instruction)?
- (a) TRAP
- (b) RST 7.5
- (c) INTR
- (d) RST 6.5

<details><summary>Answer</summary>

**(c) INTR:** CPU responds with INTA̅, and the device places an RST or CALL instruction on the data bus.
</details>

**80.** The 8085 instruction used to mask/unmask RST 7.5, 6.5, 5.5 is:
- (a) RIM
- (b) SIM
- (c) EI
- (d) HLT

<details><summary>Answer</summary>

**(b) SIM (Set Interrupt Mask).** RIM reads the mask and pending interrupts. EI/DI enable/disable all maskable interrupts.
</details>

**81.** ⭐ The 8086 interrupt vector table occupies:
- (a) 00000H–003FFH (1 KB, 256 vectors × 4 bytes)
- (b) FFFF0H–FFFFFH
- (c) 64 KB
- (d) 256 bytes

<details><summary>Answer</summary>

**(a).** Each vector = CS:IP (4 bytes). Vector address = type × 4. Type 0 = divide error, 1 = single step, 2 = NMI, 3 = breakpoint, 4 = overflow.
</details>

**82.** ⭐ In memory-mapped I/O:
- (a) I/O devices use separate IN/OUT instructions
- (b) I/O devices are assigned addresses in the memory address space and accessed with memory instructions
- (c) Only 256 devices can be connected
- (d) I/O is not possible

<details><summary>Answer</summary>

**(b).** All memory instructions (MOV, LDA, ADD M) work on ports, but memory space is reduced. **I/O-mapped (isolated) I/O** uses IN/OUT with separate 8-bit (8085: 256 ports) or 16-bit (8086: 64K ports) addresses.
</details>

**83.** The Intel chip used as a programmable peripheral interface with three 8-bit ports is:
- (a) 8251
- (b) 8253/8254
- (c) 8255
- (d) 8259

<details><summary>Answer</summary>

**(c) 8255 PPI** (ports A, B, C). 8251 = USART (serial). 8253/8254 = programmable timer/counter. 8259 = programmable interrupt controller (8 levels, cascadable to 64). 8237 = DMA controller. 8279 = keyboard/display.
</details>

**84.** In DMA, the CPU relinquishes the bus upon a request on which 8085 pin?
- (a) HOLD (acknowledged by HLDA)
- (b) READY
- (c) RESET IN
- (d) SID

<details><summary>Answer</summary>

**(a) HOLD / HLDA.** In 8086: HOLD/HLDA (min mode) or RQ̅/GT̅ (max mode). SID/SOD = serial input/output data pins of the 8085.
</details>

## A11. Combinational Circuits: MUX, DEMUX, Encoder, Decoder, Adders

**85.** ⭐ The output of a combinational circuit depends on:
- (a) Present inputs only
- (b) Present inputs and past states
- (c) Clock only
- (d) Previous outputs only

<details><summary>Answer</summary>

**(a) Present inputs only** (no memory). Sequential circuits depend on present inputs **and** stored state (memory elements, usually clocked).
</details>

**86.** ⭐ 🧮 A multiplexer with 16 inputs needs how many select lines?
- (a) 2
- (b) 4
- (c) 8
- (d) 16

<details><summary>Answer</summary>

**(b) 4** = log₂ 16. MUX = data selector (many → one). DEMUX = data distributor (one → many).
</details>

**87.** ⭐ 🧮 A 3-to-8 decoder has:
- (a) 3 outputs
- (b) 8 outputs, each corresponding to a minterm
- (c) 8 inputs
- (d) 2 outputs

<details><summary>Answer</summary>

**(b).** An n-to-2ⁿ decoder generates all minterms; with an OR gate it implements any function of n variables. Used for memory chip selection and address decoding (74138).
</details>

**88.** An encoder that outputs the code of the highest-priority active input when several are active is a:
- (a) Decoder
- (b) Priority encoder
- (c) MUX
- (d) Comparator

<details><summary>Answer</summary>

**(b) Priority encoder** (e.g. 74148, 8-to-3). Simple encoder: 2ⁿ inputs → n outputs, assumes only one active input.
</details>

**89.** ⭐ The sum and carry of a half adder are:
- (a) S = A + B, C = AB
- (b) S = A ⊕ B, C = AB
- (c) S = AB, C = A ⊕ B
- (d) S = A ⊕ B, C = A + B

<details><summary>Answer</summary>

**(b).** Full adder: S = A ⊕ B ⊕ Cin, Cout = AB + Cin(A ⊕ B). A full adder = 2 half adders + 1 OR gate.
</details>

**90.** 🧮 How many 4-to-1 MUXes are needed to build a 16-to-1 MUX?
- (a) 4
- (b) 5
- (c) 8
- (d) 3

<details><summary>Answer</summary>

**(b) 5:** 4 in the first level + 1 in the second level.
</details>

**91.** The ripple-carry adder's main drawback is:
- (a) Too many outputs
- (b) Carry propagation delay grows linearly with the number of bits
- (c) Cannot add negative numbers
- (d) Needs a clock

<details><summary>Answer</summary>

**(b).** Solved by the **carry look-ahead adder** (generate Gᵢ = AᵢBᵢ, propagate Pᵢ = Aᵢ ⊕ Bᵢ).
</details>

**92.** A circuit that compares two binary numbers and indicates A > B, A = B or A < B is a:
- (a) Comparator
- (b) Encoder
- (c) Parity checker
- (d) Counter

<details><summary>Answer</summary>

**(a) Magnitude comparator** (e.g. 7485, 4-bit). Equality uses XNOR gates.
</details>

## A12. Sequential Circuits: Flip-Flops, Registers, Counters

**93.** ⭐ In an SR flip-flop (NOR-based), the invalid input condition is:
- (a) S = 0, R = 0
- (b) S = 1, R = 0
- (c) S = 0, R = 1
- (d) S = 1, R = 1

<details><summary>Answer</summary>

**(d) S = R = 1** (both outputs forced to 0, then race on release). For a NAND-based S̅R̅ latch, the invalid condition is S̅ = R̅ = 0.
</details>

**94.** ⭐ In a JK flip-flop, J = K = 1 causes the output to:
- (a) Reset
- (b) Set
- (c) Toggle
- (d) Hold

<details><summary>Answer</summary>

**(c) Toggle.** J = K = 0 → hold; J = 1, K = 0 → set; J = 0, K = 1 → reset. JK fixes the SR invalid state. **Race-around** (level-triggered JK, J = K = 1) is fixed by master-slave or edge triggering.
</details>

**95.** ⭐ The characteristic equation of a D flip-flop is:
- (a) Q⁺ = D
- (b) Q⁺ = D'
- (c) Q⁺ = JQ' + K'Q
- (d) Q⁺ = T ⊕ Q

<details><summary>Answer</summary>

**(a) Q⁺ = D.** JK: Q⁺ = JQ' + K'Q. T: Q⁺ = T ⊕ Q. SR: Q⁺ = S + R'Q (with SR = 0).
</details>

**96.** A T flip-flop can be made from a JK flip-flop by:
- (a) Connecting J and K together as T
- (b) Connecting J to Q
- (c) Grounding K
- (d) Inverting J to get K

<details><summary>Answer</summary>

**(a) J = K = T.** D flip-flop from JK: J = D, K = D'.
</details>

**97.** ⭐ 🧮 A mod-10 (decade) counter requires at least how many flip-flops?
- (a) 3
- (b) 4
- (c) 10
- (d) 5

<details><summary>Answer</summary>

**(b) 4:** smallest n with 2ⁿ ≥ 10. An n-bit counter counts 0 to 2ⁿ − 1.
</details>

**98.** ⭐ In an asynchronous (ripple) counter:
- (a) All flip-flops are clocked simultaneously
- (b) Each flip-flop is clocked by the output of the previous one
- (c) No flip-flops are used
- (d) It is faster than a synchronous counter

<details><summary>Answer</summary>

**(b).** Simpler, but propagation delays accumulate (slower, glitches). Synchronous counters clock all flip-flops together.
</details>

**99.** 🧮 A 4-bit ripple counter's flip-flops each have 10 ns delay. The maximum clock frequency is:
- (a) 100 MHz
- (b) 25 MHz
- (c) 40 MHz
- (d) 10 MHz

<details><summary>Answer</summary>

**(b) 25 MHz:** total delay = 4 × 10 = 40 ns → f_max = 1 / 40 ns = 25 MHz.
</details>

**100.** 🧮 A 4-bit ring counter has how many states? A 4-bit Johnson (twisted-ring) counter?
- (a) 4 and 8
- (b) 8 and 4
- (c) 16 and 16
- (d) 4 and 16

<details><summary>Answer</summary>

**(a) Ring = n = 4; Johnson = 2n = 8.**
</details>

**101.** A register that accepts data serially and outputs it in parallel is:
- (a) SISO
- (b) SIPO
- (c) PISO
- (d) PIPO

<details><summary>Answer</summary>

**(b) SIPO** (serial-to-parallel conversion). PISO = parallel-to-serial (e.g. UART transmitter).
</details>

**102.** 🧮 A 4-bit shift register initially holds 1011. After two right shifts with serial input 0, it holds:
- (a) 0010
- (b) 1100
- (c) 0101
- (d) 1110

<details><summary>Answer</summary>

**(a) 0010:** 1011 → 0101 → 0010. Each right shift = divide by 2 (unsigned).
</details>

---

# Part B: Practice Set

## B1. Number Systems and Codes

**103.** ⭐ 🧮 (11011.101)₂ in decimal is:
- (a) 27.625
- (b) 27.5
- (c) 26.625
- (d) 54.625

<details><summary>Answer</summary>

**(a) 27.625:** Integer part 16 + 8 + 2 + 1 = 27; fraction 0.5 + 0.125 = 0.625.
</details>

**104.** ⭐ 🧮 (3A7)₁₆ in decimal is:
- (a) 935
- (b) 937
- (c) 925
- (d) 3107

<details><summary>Answer</summary>

**(a) 935:** 3 × 256 + 10 × 16 + 7 = 768 + 160 + 7 = 935.
</details>

**105.** 🧮 (11011110)₂ in hexadecimal is:
- (a) ED
- (b) DE
- (c) 6E
- (d) D6

<details><summary>Answer</summary>

**(b) DE:** Group from the right in fours: 1101 = D, 1110 = E.
</details>

**106.** 🧮 (1010110)₂ in octal is:
- (a) 126
- (b) 526
- (c) 256
- (d) 132

<details><summary>Answer</summary>

**(a) 126:** Group from the right in threes: 001 | 010 | 110 = 1 2 6.
</details>

**107.** 🧮 (247)₈ in decimal is:
- (a) 167
- (b) 247
- (c) 163
- (d) 175

<details><summary>Answer</summary>

**(a) 167:** 2 × 64 + 4 × 8 + 7 = 128 + 32 + 7 = 167.
</details>

**108.** 🧮 (100)₁₀ in octal is:
- (a) 144
- (b) 124
- (c) 64
- (d) 140

<details><summary>Answer</summary>

**(a) 144:** 100 ÷ 8 = 12 r 4; 12 ÷ 8 = 1 r 4; 1 ÷ 8 = 0 r 1. Read upward: 144. (64 is the hex value, the trap.)
</details>

**109.** ⭐ 🧮 If (121)ₓ = (49)₁₀, the base x is:
- (a) 5
- (b) 6
- (c) 7
- (d) 8

<details><summary>Answer</summary>

**(b) 6:** x² + 2x + 1 = (x + 1)² = 49, so x + 1 = 7 and x = 6.
</details>

**110.** 🧮 (1F.8)₁₆ in decimal is:
- (a) 31.5
- (b) 31.8
- (c) 15.5
- (d) 31.125

<details><summary>Answer</summary>

**(a) 31.5:** 1F = 31; the hex fraction .8 = 8/16 = 0.5.
</details>

**111.** 🧮 Binary subtraction 1010₂ − 0111₂ =
- (a) 0011
- (b) 0101
- (c) 0001
- (d) 1101

<details><summary>Answer</summary>

**(a) 0011:** 10 − 7 = 3 = 0011.
</details>

**112.** 🧮 The minimum number of bits needed to represent the unsigned decimal 1000 is:
- (a) 9
- (b) 10
- (c) 11
- (d) 12

<details><summary>Answer</summary>

**(b) 10:** 2⁹ = 512 < 1000 ≤ 1023 = 2¹⁰ − 1, so 10 bits.
</details>

**113.** 🧮 The largest number expressible with three hexadecimal digits is:
- (a) 999
- (b) 4095
- (c) 4096
- (d) 255

<details><summary>Answer</summary>

**(b) 4095:** FFF₁₆ = 16³ − 1 = 4095.
</details>

**114.** ⭐ The **Excess-3** code of decimal digit 5 is:
- (a) 0101
- (b) 1000
- (c) 0011
- (d) 1100

<details><summary>Answer</summary>

**(b) 1000:** Excess-3 = BCD + 3: 5 + 3 = 8 = 1000.
</details>

**115.** Which code is **self-complementing** (the 9's complement is obtained by inverting the bits)?
- (a) BCD (8421)
- (b) Gray code
- (c) Excess-3
- (d) ASCII

<details><summary>Answer</summary>

**(c) Excess-3:** 2421 is also self-complementing. Gray code is instead a unit-distance code: successive values differ in one bit.
</details>

**116.** 🧮 Gray code `1101` converted to binary is:
- (a) 1001
- (b) 1011
- (c) 1110
- (d) 1101

<details><summary>Answer</summary>

**(a) 1001:** b₃ = g₃ = 1; each next binary bit = previous binary bit ⊕ next Gray bit: 1⊕1 = 0, 0⊕0 = 0, 0⊕1 = 1 → 1001.
</details>

**117.** 🧮 With **even parity**, the parity bit for data 1011001 is:
- (a) 0
- (b) 1
- (c) 2
- (d) Undefined

<details><summary>Answer</summary>

**(a) 0:** The data already has four 1s (even), so the parity bit is 0. With odd parity it would be 1.
</details>

**118.** (0.1)₁₀ in binary is:
- (a) 0.1
- (b) 0.0001100110011… (non-terminating)
- (c) 0.01
- (d) 0.001

<details><summary>Answer</summary>

**(b) 0.0001100110011… (non-terminating):** Only fractions with a power-of-2 denominator terminate in binary. This is why `0.1 + 0.2 != 0.3` in floating point.
</details>

## B2. Complements, Signed Numbers, Floating Point

**119.** ⭐ 🧮 The 1's complement of 10110 is:
- (a) 01001
- (b) 01010
- (c) 10111
- (d) 01011

<details><summary>Answer</summary>

**(a) 01001:** Invert every bit. Adding 1 to that gives the 2's complement (01010).
</details>

**120.** ⭐ Which representations have **two representations of zero** (+0 and −0)?
- (a) 2's complement only
- (b) Sign-magnitude and 1's complement
- (c) 2's complement and excess code
- (d) None of them

<details><summary>Answer</summary>

**(b) Sign-magnitude and 1's complement:** In 8 bits, 1's complement has 00000000 and 11111111; sign-magnitude has 00000000 and 10000000. 2's complement has a single zero.
</details>

**121.** 🧮 The 8-bit 2's-complement number 11111111 represents:
- (a) −127
- (b) −1
- (c) 255
- (d) −0

<details><summary>Answer</summary>

**(b) −1:** Its 2's complement is 00000001, so the value is −1.
</details>

**122.** 🧮 The 8-bit 2's-complement number 10000000 represents:
- (a) −0
- (b) −127
- (c) −128
- (d) +128

<details><summary>Answer</summary>

**(c) −128:** It is the most negative value. Negating it overflows back to itself, because +128 does not fit.
</details>

**123.** ⭐ 🧮 8-bit 2's complement: 01110000 + 01010000. The result is:
- (a) 11000000, and it is correct
- (b) 11000000, with overflow
- (c) 00100000, with overflow
- (d) 11000000, with carry and no overflow

<details><summary>Answer</summary>

**(b) 11000000, with overflow:** 112 + 80 = 192 > 127. Two positives gave a negative-looking result (sign bit 1), so overflow occurred.
</details>

**124.** 🧮 The 10's complement of 4325 is:
- (a) 5674
- (b) 5675
- (c) 5685
- (d) 4326

<details><summary>Answer</summary>

**(b) 5675:** 9's complement = 9999 − 4325 = 5674; add 1 to get 5675 (= 10⁴ − 4325).
</details>

**125.** 🧮 Sign-extending the 4-bit 2's-complement value 1010 to 8 bits gives:
- (a) 00001010
- (b) 11111010
- (c) 10001010
- (d) 10100000

<details><summary>Answer</summary>

**(b) 11111010:** Copy the sign bit (1) into the new high bits. The value stays −6.
</details>

**126.** ⭐ In IEEE 754, the exponent **bias** for single and double precision is:
- (a) 127 and 1023
- (b) 128 and 1024
- (c) 255 and 2047
- (d) 126 and 1022

<details><summary>Answer</summary>

**(a) 127 and 1023:** Single: 8-bit exponent, bias 127, 23-bit fraction. Double: 11-bit exponent, bias 1023, 52-bit fraction.
</details>

**127.** 🧮 1.0 in IEEE 754 single precision (hex) is:
- (a) 0x00000001
- (b) 0x3F800000
- (c) 0x40000000
- (d) 0x7F800000

<details><summary>Answer</summary>

**(b) 0x3F800000:** Sign 0, exponent 0 + 127 = 01111111, fraction 0: `0 01111111 000…` = 3F800000. 0x7F800000 is +infinity.
</details>

**128.** **Booth's algorithm** is used for:
- (a) Division of unsigned numbers
- (b) Multiplication of signed (2's-complement) numbers
- (c) Floating-point normalisation
- (d) BCD addition

<details><summary>Answer</summary>

**(b) Multiplication of signed (2's-complement) numbers:** It skips over runs of 1s in the multiplier, reducing the number of additions.
</details>

## B3. Boolean Algebra, Logic Gates, K-Map

**129.** ⭐ 🧮 A + A′B simplifies to:
- (a) A
- (b) A + B
- (c) AB
- (d) B

<details><summary>Answer</summary>

**(b) A + B:** A + A′B = (A + A′)(A + B) = A + B. Compare absorption: A + AB = A.
</details>

**130.** 🧮 (A + B)(A + C) simplifies to:
- (a) A + BC
- (b) AB + C
- (c) A + B + C
- (d) ABC

<details><summary>Answer</summary>

**(a) A + BC:** The second distributive law of Boolean algebra (it has no equivalent in ordinary algebra).
</details>

**131.** 🧮 A(A + B) simplifies to:
- (a) A
- (b) B
- (c) AB
- (d) A + B

<details><summary>Answer</summary>

**(a) A:** Absorption: AA + AB = A + AB = A.
</details>

**132.** The **dual** of A + BC is:
- (a) A′ + B′C′
- (b) A(B + C)
- (c) A′(B′ + C′)
- (d) (A + B)C

<details><summary>Answer</summary>

**(b) A(B + C):** Swap + ↔ · and 0 ↔ 1, but do not complement the variables. Complementing them as well gives the complement of the function.
</details>

**133.** ⭐ 🧮 The complement of AB + C′ is:
- (a) (A′ + B′)C
- (b) A′B′ + C
- (c) (A + B)C′
- (d) A′ + B′ + C

<details><summary>Answer</summary>

**(a) (A′ + B′)C:** De Morgan: (AB + C′)′ = (AB)′ · C = (A′ + B′)C.
</details>

**134.** 🧮 A ⊕ 1 and A ⊕ A equal, respectively:
- (a) A and 1
- (b) A′ and 0
- (c) 1 and 0
- (d) A′ and A

<details><summary>Answer</summary>

**(b) A′ and 0:** XOR with 1 inverts; XOR with itself gives 0. Also A ⊕ 0 = A.
</details>

**135.** ⭐ An **XNOR** gate outputs 1 when:
- (a) Both inputs are 1 only
- (b) The inputs are equal
- (c) The inputs are different
- (d) At least one input is 1

<details><summary>Answer</summary>

**(b) The inputs are equal:** XNOR is the equality (coincidence) gate, the complement of XOR.
</details>

**136.** A 2-input NAND gate with both inputs tied together acts as a:
- (a) Buffer
- (b) NOT gate
- (c) AND gate
- (d) OR gate

<details><summary>Answer</summary>

**(b) NOT gate:** (A · A)′ = A′. Tying the inputs of a NOR gate also gives NOT.
</details>

**137.** ⭐ 🧮 Minimum number of 2-input NAND gates needed to build a 2-input **OR** gate:
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(c) 3:** Invert each input with a NAND (2 gates), then NAND them: (A′B′)′ = A + B. AND needs 2 NANDs; XOR needs 4.
</details>

**138.** 🧮 F(A, B, C) = Σm(0, 2, 4, 6) simplifies to:
- (a) A′
- (b) C′
- (c) B′
- (d) A′C′

<details><summary>Answer</summary>

**(b) C′:** All four minterms (000, 010, 100, 110) have C = 0, while A and B take every value.
</details>

**139.** 🧮 F(A, B, C, D) = Σm(0, 2, 8, 10) simplifies to:
- (a) A′D′
- (b) B′D′
- (c) B′C′
- (d) A′B′

<details><summary>Answer</summary>

**(b) B′D′:** The four corner cells of the K-map (0000, 0010, 1000, 1010) share B = 0 and D = 0. Corners wrap around.
</details>

**140.** 🧮 If F(A, B, C) = Σm(1, 2, 4), then F in maxterm form is:
- (a) ΠM(1, 2, 4)
- (b) ΠM(0, 3, 5, 6, 7)
- (c) ΠM(0, 3, 5, 7)
- (d) ΠM(3, 5, 6, 7)

<details><summary>Answer</summary>

**(b) ΠM(0, 3, 5, 6, 7):** The maxterm list is every index not in the minterm list (0–7 minus {1, 2, 4}).
</details>

**141.** An **essential prime implicant** is one that:
- (a) Contains the most literals
- (b) Covers at least one minterm that no other prime implicant covers
- (c) Covers only don't-care cells
- (d) Is always a single minterm

<details><summary>Answer</summary>

**(b) Covers at least one minterm that no other prime implicant covers:** Essential prime implicants must appear in every minimal sum-of-products.
</details>

**142.** The **Quine–McCluskey** method is preferred over K-maps when:
- (a) There are only 2 variables
- (b) There are many variables (above about 5) or the method must be automated
- (c) Don't-care terms exist
- (d) The function is in POS form

<details><summary>Answer</summary>

**(b) There are many variables (above about 5) or the method must be automated:** It is a tabular method that a computer can run; K-maps become impractical beyond 5–6 variables.
</details>

**143.** A parity generator/checker is built from:
- (a) AND gates
- (b) XOR gates
- (c) NOR gates
- (d) Flip-flops

<details><summary>Answer</summary>

**(b) XOR gates:** XOR of all bits is 1 exactly when the number of 1s is odd.
</details>

**144.** ⭐ Which logic family consumes the **least static power**?
- (a) TTL
- (b) ECL
- (c) CMOS
- (d) RTL

<details><summary>Answer</summary>

**(c) CMOS:** CMOS draws power mainly when switching. ECL is the fastest but most power-hungry.
</details>

**145.** **Fan-out** of a logic gate is:
- (a) The number of inputs it has
- (b) The number of gate inputs its output can drive reliably
- (c) Its propagation delay
- (d) Its power dissipation

<details><summary>Answer</summary>

**(b) The number of gate inputs its output can drive reliably:** Fan-in is the number of inputs; fan-out is the load an output can drive.
</details>

**146.** In **positive logic**, an AND gate behaves in negative logic as a(n):
- (a) AND gate
- (b) OR gate
- (c) NAND gate
- (d) XOR gate

<details><summary>Answer</summary>

**(b) OR gate:** Swapping the meaning of HIGH and LOW turns AND into OR (De Morgan duality).
</details>

## B4. Combinational Circuits

**147.** ⭐ For a **full adder**, Sum and Carry-out are:
- (a) A ⊕ B ⊕ Cin and AB + Cin(A ⊕ B)
- (b) A ⊕ B and AB
- (c) AB ⊕ Cin and A + B
- (d) A + B + Cin and ABCin

<details><summary>Answer</summary>

**(a) A ⊕ B ⊕ Cin and AB + Cin(A ⊕ B):** The carry can also be written AB + BCin + ACin (the majority function).
</details>

**148.** A full adder can be built from:
- (a) Two half adders and one OR gate
- (b) Two half adders and one AND gate
- (c) Three half adders
- (d) One half adder and one XOR gate

<details><summary>Answer</summary>

**(a) Two half adders and one OR gate:** HA1 adds A and B; HA2 adds the partial sum and Cin; the OR gate combines the two carries.
</details>

**149.** The **half subtractor** outputs are:
- (a) Difference = A ⊕ B, Borrow = A′B
- (b) Difference = A ⊕ B, Borrow = AB′
- (c) Difference = AB, Borrow = A ⊕ B
- (d) Difference = A + B, Borrow = AB

<details><summary>Answer</summary>

**(a) Difference = A ⊕ B, Borrow = A′B:** A borrow is needed only when A = 0 and B = 1.
</details>

**150.** 🧮 A 4-to-1 multiplexer can implement any Boolean function of how many variables (feeding one variable or constants to the data inputs)?
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(b) 3:** Two variables drive the select lines; each data input receives 0, 1, the third variable or its complement.
</details>

**151.** 🧮 A 1-to-16 demultiplexer needs how many select lines?
- (a) 2
- (b) 4
- (c) 8
- (d) 16

<details><summary>Answer</summary>

**(b) 4:** 2⁴ = 16 outputs. A DEMUX is a decoder with the data line used as enable.
</details>

**152.** 🧮 How many 2-to-4 decoders (with enable) are needed to build a 4-to-16 decoder?
- (a) 4
- (b) 5
- (c) 8
- (d) 3

<details><summary>Answer</summary>

**(b) 5:** Four decoders produce the 16 outputs, and one more decoder drives their enables from the two high-order bits.
</details>

**153.** ⭐ A full adder can be implemented with one 3-to-8 decoder plus:
- (a) One AND gate
- (b) Two OR gates
- (c) Two NAND gates
- (d) One XOR gate

<details><summary>Answer</summary>

**(b) Two OR gates:** Sum = Σm(1, 2, 4, 7) and Carry = Σm(3, 5, 6, 7): each output ORs the matching decoder lines.
</details>

**154.** An **octal-to-binary encoder** has:
- (a) 3 inputs and 8 outputs
- (b) 8 inputs and 3 outputs
- (c) 8 inputs and 8 outputs
- (d) 4 inputs and 3 outputs

<details><summary>Answer</summary>

**(b) 8 inputs and 3 outputs:** An encoder is the reverse of a decoder: 2ⁿ inputs to n outputs.
</details>

**155.** A BCD-to-7-segment decoder has:
- (a) 7 inputs and 4 outputs
- (b) 4 inputs and 7 outputs
- (c) 4 inputs and 10 outputs
- (d) 10 inputs and 7 outputs

<details><summary>Answer</summary>

**(b) 4 inputs and 7 outputs:** The 4-bit BCD digit drives segments a–g.
</details>

**156.** ⭐ In a **carry look-ahead** adder, the generate and propagate terms are:
- (a) G = A + B, P = AB
- (b) G = AB, P = A ⊕ B
- (c) G = A ⊕ B, P = AB
- (d) G = A′B′, P = A + B

<details><summary>Answer</summary>

**(b) G = AB, P = A ⊕ B:** Cᵢ₊₁ = Gᵢ + PᵢCᵢ. Expanding this lets every carry be computed at once, so the delay does not grow with the width as in ripple carry.
</details>

**157.** Which circuit is **not** combinational?
- (a) Multiplexer
- (b) Code converter
- (c) Binary counter
- (d) Magnitude comparator

<details><summary>Answer</summary>

**(c) Binary counter:** Counters need memory (flip-flops) to know the present count, so they are sequential.
</details>

**158.** 🧮 For a 1-bit magnitude comparator, the output for A > B is:
- (a) AB
- (b) AB′
- (c) A′B
- (d) A ⊕ B

<details><summary>Answer</summary>

**(b) AB′:** A > B only when A = 1 and B = 0. Equality is (A ⊕ B)′.
</details>

## B5. Sequential Circuits

**159.** ⭐ The key difference between a **latch** and a **flip-flop** is:
- (a) A latch has two outputs, a flip-flop has one
- (b) A latch is level-triggered, a flip-flop is edge-triggered
- (c) A latch stores two bits
- (d) A flip-flop has no clock

<details><summary>Answer</summary>

**(b) A latch is level-triggered, a flip-flop is edge-triggered:** A latch is transparent while its enable is active; a flip-flop samples its input only at the clock edge.
</details>

**160.** ⭐ The **race-around** condition in a JK flip-flop occurs when:
- (a) J = K = 0 with a long clock pulse
- (b) J = K = 1 and the clock pulse lasts longer than the propagation delay
- (c) J = 1, K = 0
- (d) The clock is edge-triggered

<details><summary>Answer</summary>

**(b) J = K = 1 and the clock pulse lasts longer than the propagation delay:** The output toggles repeatedly during one pulse. Master-slave or edge-triggered designs fix it.
</details>

**161.** The characteristic equation of a **JK** flip-flop is:
- (a) Q⁺ = J + K′Q
- (b) Q⁺ = JQ′ + K′Q
- (c) Q⁺ = J ⊕ K
- (d) Q⁺ = JK + Q

<details><summary>Answer</summary>

**(b) Q⁺ = JQ′ + K′Q:** Check: J = K = 1 gives Q⁺ = Q′ (toggle). For a T flip-flop, Q⁺ = T ⊕ Q.
</details>

**162.** A **D** flip-flop is obtained from a JK flip-flop by connecting:
- (a) J = K = 1
- (b) J = D and K = D′
- (c) J = D′ and K = D
- (d) J = K = D

<details><summary>Answer</summary>

**(b) J = D and K = D′:** J = K = D gives a T flip-flop with T = D. A D flip-flop simply copies D at the clock edge.
</details>

**163.** In a JK flip-flop **excitation table**, the transition Q: 0 → 1 requires:
- (a) J = 1, K = X
- (b) J = X, K = 1
- (c) J = 0, K = X
- (d) J = 1, K = 1

<details><summary>Answer</summary>

**(a) J = 1, K = X:** Either set (J = 1, K = 0) or toggle (J = 1, K = 1) works, so K is a don't-care.
</details>

**164.** 🧮 Minimum number of flip-flops for a **mod-50** counter:
- (a) 5
- (b) 6
- (c) 7
- (d) 50

<details><summary>Answer</summary>

**(b) 6:** 2⁵ = 32 < 50 ≤ 64 = 2⁶.
</details>

**165.** 🧮 A 3-bit binary up counter starts at 000. After **10** clock pulses it reads:
- (a) 010
- (b) 101
- (c) 000
- (d) 110

<details><summary>Answer</summary>

**(a) 010:** It counts modulo 8: 10 mod 8 = 2 = 010.
</details>

**166.** 🧮 A 16 kHz clock drives a 4-bit ripple counter. The frequency at the MSB output is:
- (a) 4 kHz
- (b) 2 kHz
- (c) 1 kHz
- (d) 64 kHz

<details><summary>Answer</summary>

**(c) 1 kHz:** Each flip-flop divides by 2: 16 kHz ÷ 2⁴ = 1 kHz.
</details>

**167.** ⭐ Compared with a ripple counter, a **synchronous** counter:
- (a) Is slower because all flip-flops wait for each other
- (b) Clocks all flip-flops together, so it is faster and has no ripple glitches
- (c) Needs no flip-flops
- (d) Can count only down

<details><summary>Answer</summary>

**(b) Clocks all flip-flops together, so it is faster and has no ripple glitches:** In a ripple counter each flip-flop is clocked by the previous one, so delays add up: n × t_pd.
</details>

**168.** 🧮 How many clock pulses are needed to load 4 bits serially into an empty 4-bit SISO shift register?
- (a) 1
- (b) 2
- (c) 4
- (d) 8

<details><summary>Answer</summary>

**(c) 4:** One bit enters per pulse. Reading the data out serially then takes 4 more pulses (3 to bring the last bit to the output).
</details>

**169.** ⭐ In a **Moore** machine, the output depends on:
- (a) The present state and the present input
- (b) The present state only
- (c) The present input only
- (d) The previous output

<details><summary>Answer</summary>

**(b) The present state only:** In a Mealy machine the output depends on state and input, so it usually needs fewer states.
</details>

**170.** 🧮 A sequential circuit has 5 states. The minimum number of flip-flops required is:
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(b) 3:** ⌈log₂ 5⌉ = 3. With one-hot encoding it would need 5.
</details>

**171.** **Setup time** of a flip-flop is the minimum time the input must be:
- (a) Stable after the clock edge
- (b) Stable before the clock edge
- (c) High during the whole clock period
- (d) Low before reset

<details><summary>Answer</summary>

**(b) Stable before the clock edge:** Hold time is the minimum time the input must stay stable after the edge. Violating either causes metastability.
</details>

**172.** PRESET and CLEAR inputs of a flip-flop are:
- (a) Synchronous inputs
- (b) Asynchronous inputs that act regardless of the clock
- (c) Clock inputs
- (d) Data inputs

<details><summary>Answer</summary>

**(b) Asynchronous inputs that act regardless of the clock:** They force Q = 1 or Q = 0 immediately and are used for power-on initialisation.
</details>

**173.** A flip-flop is an example of which type of multivibrator?
- (a) Astable
- (b) Monostable
- (c) Bistable
- (d) Tristable

<details><summary>Answer</summary>

**(c) Bistable:** It has two stable states. Monostable has one (a one-shot pulse), astable has none (an oscillator).
</details>

**174.** A **universal shift register** can:
- (a) Shift left only
- (b) Shift right only
- (c) Shift left, shift right and load in parallel
- (d) Only count

<details><summary>Answer</summary>

**(c) Shift left, shift right and load in parallel:** Example: the 74194, whose mode-select inputs choose hold, shift left, shift right or parallel load.
</details>

## B6. CPU, Memory, I/O and Performance

**175.** ⭐ Which register holds the **address** of the memory location being read or written?
- (a) MDR (MBR)
- (b) MAR
- (c) IR
- (d) Accumulator

<details><summary>Answer</summary>

**(b) MAR:** MAR holds the address; MDR/MBR holds the data moving to or from memory; IR holds the current instruction.
</details>

**176.** The register that holds the instruction **currently being decoded and executed** is the:
- (a) Program counter
- (b) Instruction register
- (c) Stack pointer
- (d) MAR

<details><summary>Answer</summary>

**(b) Instruction register:** The PC already points to the next instruction.
</details>

**177.** ⭐ **Harvard architecture** differs from von Neumann in that it has:
- (a) A single shared memory for code and data
- (b) Separate memories and buses for instructions and data
- (c) No ALU
- (d) No registers

<details><summary>Answer</summary>

**(b) Separate memories and buses for instructions and data:** Fetching an instruction and data at the same time removes the von Neumann bottleneck. It is common in DSPs, microcontrollers and split L1 caches.
</details>

**178.** In a **fully associative** cache, a memory block can be placed:
- (a) Only in one fixed line
- (b) In any line
- (c) Only in an even-numbered set
- (d) Only in the first line

<details><summary>Answer</summary>

**(b) In any line:** Direct-mapped allows exactly one line; k-way set-associative allows any of the k lines in one set.
</details>

**179.** ⭐ 🧮 Direct-mapped cache of 64 KB with 16-byte blocks and a 32-bit byte address. Tag, index and offset bits are:
- (a) 16, 12, 4
- (b) 18, 10, 4
- (c) 20, 8, 4
- (d) 12, 16, 4

<details><summary>Answer</summary>

**(a) 16, 12, 4:** Lines = 64 KB ÷ 16 B = 4096, so index = 12 bits; offset = log₂ 16 = 4 bits; tag = 32 − 12 − 4 = 16 bits.
</details>

**180.** ⭐ 🧮 A 64K × 8 memory needs how many address lines and data lines?
- (a) 16 address, 8 data
- (b) 64 address, 8 data
- (c) 8 address, 16 data
- (d) 20 address, 8 data

<details><summary>Answer</summary>

**(a) 16 address, 8 data:** 64K = 2¹⁶ locations, each 8 bits wide.
</details>

**181.** 🧮 How many 1K × 4 RAM chips are needed to build an 8K × 8 memory?
- (a) 8
- (b) 16
- (c) 32
- (d) 4

<details><summary>Answer</summary>

**(b) 16:** (8K ÷ 1K) × (8 ÷ 4) = 8 × 2 = 16: eight rows deep, two chips wide.
</details>

**182.** DRAM must be **refreshed** periodically because:
- (a) Its flip-flops lose state
- (b) The charge stored in its capacitors leaks away
- (c) It is non-volatile
- (d) It uses magnetic storage

<details><summary>Answer</summary>

**(b) The charge stored in its capacitors leaks away:** SRAM uses latches (6 transistors per cell) and needs no refresh, but it is less dense.
</details>

**183.** **Flash memory** is a type of:
- (a) SRAM
- (b) EEPROM that is erased in blocks
- (c) PROM programmed once
- (d) Magnetic memory

<details><summary>Answer</summary>

**(b) EEPROM that is erased in blocks:** It is used in SSDs, USB drives and BIOS chips; erasing works on blocks rather than single bytes.
</details>

**184.** The data-transfer method in which a controller moves a block between I/O and memory **without the CPU** handling each byte is:
- (a) Programmed I/O
- (b) Interrupt-driven I/O
- (c) DMA
- (d) Polling

<details><summary>Answer</summary>

**(c) DMA:** The CPU only sets up the transfer and receives an interrupt at the end.
</details>

**185.** **Daisy chaining** is a method for:
- (a) Cache replacement
- (b) Bus arbitration or interrupt priority by physical position
- (c) Memory interleaving
- (d) Instruction pipelining

<details><summary>Answer</summary>

**(b) Bus arbitration or interrupt priority by physical position:** The grant signal passes from device to device; the device nearest the CPU has the highest priority.
</details>

**186.** ⭐ 🧮 A program executes 10⁹ instructions at an average CPI of 2 on a 2 GHz CPU. Its execution time is:
- (a) 0.5 s
- (b) 1 s
- (c) 2 s
- (d) 4 s

<details><summary>Answer</summary>

**(b) 1 s:** CPU time = IC × CPI ÷ f = 10⁹ × 2 ÷ (2 × 10⁹) = 1 s.
</details>

**187.** 🧮 A 500 MHz processor with an average CPI of 2.5 delivers:
- (a) 125 MIPS
- (b) 200 MIPS
- (c) 250 MIPS
- (d) 1250 MIPS

<details><summary>Answer</summary>

**(b) 200 MIPS:** MIPS = f ÷ (CPI × 10⁶) = 500 ÷ 2.5 = 200.
</details>

**188.** ⭐ The ideal (maximum) speedup of a k-stage pipeline over a non-pipelined design is:
- (a) 2
- (b) k
- (c) k²
- (d) log k

<details><summary>Answer</summary>

**(b) k:** For n instructions the speedup is nk ÷ (k + n − 1), which approaches k as n grows. Hazards keep real speedup lower.
</details>

**189.** **Branch prediction** mainly reduces:
- (a) Structural hazards
- (b) Data hazards
- (c) Control hazards
- (d) Cache misses

<details><summary>Answer</summary>

**(c) Control hazards:** Control hazards come from not knowing the next PC after a branch. Data hazards are reduced by forwarding.
</details>

**190.** A **superscalar** processor:
- (a) Has a single, very long pipeline
- (b) Issues more than one instruction per clock cycle using multiple execution units
- (c) Uses only one ALU
- (d) Executes microcode only

<details><summary>Answer</summary>

**(b) Issues more than one instruction per clock cycle using multiple execution units:** Its IPC can exceed 1. VLIW instead relies on the compiler to bundle parallel operations.
</details>

**191.** Zero-address (e.g. `ADD` with no operands) instructions are used in:
- (a) Accumulator machines
- (b) Stack-organised computers
- (c) Register-register (load/store) machines
- (d) Harvard machines

<details><summary>Answer</summary>

**(b) Stack-organised computers:** `ADD` pops the top two stack items and pushes their sum. The JVM is a stack machine.
</details>

**192.** ⭐ Which processor family is **RISC**?
- (a) Intel x86
- (b) ARM
- (c) Intel 8086
- (d) VAX

<details><summary>Answer</summary>

**(b) ARM:** ARM, MIPS and RISC-V are RISC. x86 and VAX are CISC (x86 decodes its instructions into RISC-like micro-ops internally).
</details>

**193.** In a microprogrammed control unit, microinstructions are stored in the:
- (a) Main memory
- (b) Control memory (control store)
- (c) Cache
- (d) Register file

<details><summary>Answer</summary>

**(b) Control memory (control store):** Each machine instruction is carried out by a microroutine read from the control store.
</details>

**194.** The BIOS/UEFI firmware runs **POST** at boot. POST stands for:
- (a) Power-On Self-Test
- (b) Primary Operating System Transfer
- (c) Peripheral Output Storage Test
- (d) Program Operation Start Time

<details><summary>Answer</summary>

**(a) Power-On Self-Test:** It checks RAM, keyboard and other devices before loading the boot loader.
</details>

## B7. 8085 and 8086 Microprocessors

**195.** ⭐ The 8085 uses the **ALE** signal to:
- (a) Enable interrupts
- (b) Demultiplex AD0–AD7 into address A0–A7 and data D0–D7
- (c) Select I/O or memory
- (d) Reset the CPU

<details><summary>Answer</summary>

**(b) Demultiplex AD0–AD7 into address A0–A7 and data D0–D7:** ALE is high in the first T-state, when AD0–AD7 carry the low address byte. An external latch (e.g. 74LS373) captures it.
</details>

**196.** The 8085 operates from a single supply of:
- (a) +12 V
- (b) +5 V
- (c) ±15 V
- (d) +3.3 V

<details><summary>Answer</summary>

**(b) +5 V:** It is a 40-pin chip with an internal clock generator; a 6 MHz crystal gives a 3 MHz operating clock.
</details>

**197.** 🧮 8085: `MVI A, 25H` → `MVI B, 35H` → `ADD B`. The accumulator now holds:
- (a) 60H
- (b) 5AH
- (c) 50H
- (d) 10H

<details><summary>Answer</summary>

**(b) 5AH:** 25H + 35H: 5 + 5 = A (no carry), 2 + 3 = 5, giving 5AH. Adding in decimal (60) is the trap.
</details>

**198.** 8085: after `XRA A`, the accumulator and flags are:
- (a) A unchanged, Z = 0
- (b) A = 00H, Z = 1, CY = 0
- (c) A = FFH, S = 1
- (d) A = 00H, CY = 1

<details><summary>Answer</summary>

**(b) A = 00H, Z = 1, CY = 0:** A ⊕ A = 0, which sets the zero flag; logical operations reset the carry. It is a 1-byte way to clear A.
</details>

**199.** On a `PUSH` instruction, the 8085 stack pointer:
- (a) Increments by 1
- (b) Decrements by 2
- (c) Increments by 2
- (d) Is unchanged

<details><summary>Answer</summary>

**(b) Decrements by 2:** The stack grows downward; each PUSH stores a 16-bit register pair. POP increments SP by 2.
</details>

**200.** ⭐ The 8085 instruction set has how many instructions (opcodes)?
- (a) 74 instructions, 246 opcodes
- (b) 256 instructions
- (c) 64 instructions, 128 opcodes
- (d) 133 instructions

<details><summary>Answer</summary>

**(a) 74 instructions, 246 opcodes:** 74 mnemonics expand to 246 opcodes once register and addressing variants are counted.
</details>

**201.** ⭐ 🧮 The vector address of RST 6.5 in the 8085 is:
- (a) 0034H
- (b) 0030H
- (c) 002CH
- (d) 003CH

<details><summary>Answer</summary>

**(a) 0034H:** Vector = n × 8 in hex: 6.5 × 8 = 52 = 34H. RST 5.5 → 2CH, RST 7.5 → 3CH, TRAP → 24H.
</details>

**202.** TRAP in the 8085 is:
- (a) Maskable and edge-triggered only
- (b) Non-maskable, and both edge- and level-triggered
- (c) Level-triggered only and maskable
- (d) A software interrupt

<details><summary>Answer</summary>

**(b) Non-maskable, and both edge- and level-triggered:** Requiring both the edge and the level makes it resistant to noise, which suits power-fail handling.
</details>

**203.** ⭐ The maximum size of one segment in the 8086 is:
- (a) 16 KB
- (b) 64 KB
- (c) 1 MB
- (d) 256 KB

<details><summary>Answer</summary>

**(b) 64 KB:** The offset is 16 bits (2¹⁶ = 64 KB). The 20-bit physical address space is 1 MB.
</details>

**204.** The 8086 instruction **prefetch queue** is:
- (a) 4 bytes
- (b) 6 bytes
- (c) 8 bytes
- (d) 2 bytes

<details><summary>Answer</summary>

**(b) 6 bytes:** The BIU fills it while the EU executes, an early form of pipelining. The 8088 (8-bit external bus) has a 4-byte queue.
</details>

**205.** In 8086 string instructions such as `MOVSB`, the source and destination are addressed by:
- (a) DS:SI and ES:DI
- (b) CS:IP and SS:SP
- (c) DS:DI and ES:SI
- (d) SS:BP and DS:BX

<details><summary>Answer</summary>

**(a) DS:SI and ES:DI:** The direction flag (DF) chooses whether SI and DI increment or decrement; the `REP` prefix repeats CX times.
</details>

**206.** ⭐ Which Intel peripheral chip is the **Programmable Interrupt Controller**?
- (a) 8255
- (b) 8259
- (c) 8253/8254
- (d) 8251

<details><summary>Answer</summary>

**(b) 8259:** 8255 = PPI (parallel ports), 8253/8254 = programmable interval timer, 8251 = USART, 8237 = DMA controller.
</details>

**207.** 8086 interrupt **type 0** is:
- (a) Single-step
- (b) NMI
- (c) Divide error
- (d) Breakpoint

<details><summary>Answer</summary>

**(c) Divide error:** Type 1 = single-step (trap flag), type 2 = NMI, type 3 = breakpoint (`INT 3`), type 4 = overflow (`INTO`).
</details>

## B8. Basic Electronics

The **BB AD (ICT) 2025** paper had four basic-electronics MCQs (rectifier, Zener diode, inductance, resistors in parallel), which this bank did not cover before. These questions cover the basics that question setters draw on: Ohm's law, series/parallel circuits, diodes, transistors and passive components.

**208.** ⭐ 📜 What does a **rectifier** do? *(BB AD ICT 2025)*
- (a) Converts DC to AC
- (b) Converts AC to DC
- (c) Stores electrical energy
- (d) Increases voltage

<details><summary>Answer</summary>

**(b) Converts AC to DC:** A rectifier (diodes) converts alternating current to direct current. An inverter does the reverse; a transformer changes AC voltage levels.
</details>

**209.** ⭐ 🧮 📜 Resistors of 10 Ω, 20 Ω and 30 Ω are connected in **parallel** across 60 V. The total current drawn is: *(BB AD ICT 2025)*
- (a) 8 A
- (b) 9 A
- (c) 11 A
- (d) 12 A

<details><summary>Answer</summary>

**(c) 11 A:** Each branch has the full 60 V: I = 60/10 + 60/20 + 60/30 = 6 + 3 + 2 = 11 A. (Equivalently R_eq = 60/11 Ω.)
</details>

**210.** 🧮 Resistors of 10 Ω, 20 Ω and 30 Ω in **series** across 60 V. The current is: *(modelled on BB AD ICT 2025)*
- (a) 1 A
- (b) 2 A
- (c) 3 A
- (d) 11 A

<details><summary>Answer</summary>

**(a) 1 A:** Series: R = 10 + 20 + 30 = 60 Ω, so I = V/R = 60/60 = 1 A. The same current flows through every series resistor.
</details>

**211.** 📜 The inductance of a coil depends on: *(BB AD ICT 2025)*
- (a) Number of turns
- (b) Permeability of the core material
- (c) Cross-sectional area of the coil
- (d) All of the above

<details><summary>Answer</summary>

**(d) All of the above:** L = μN²A/l: it grows with turns squared, core permeability and area, and falls with coil length.
</details>

**212.** ⭐ 📜 A **Zener diode** is mainly used as a: *(BB AD ICT 2025)*
- (a) Rectifier
- (b) Voltage regulator
- (c) Amplifier
- (d) Oscillator

<details><summary>Answer</summary>

**(b) Voltage regulator:** Operated in reverse breakdown, it keeps a nearly constant voltage across a load (voltage reference/regulator).
</details>

**213.** 📜 A Zener diode normally works in the: *(BB AD ICT 2025)*
- (a) Forward-bias region only
- (b) Reverse-breakdown region
- (c) Cut-off region only
- (d) Saturation region of a transistor

<details><summary>Answer</summary>

**(b) Reverse-breakdown region:** It is designed to break down safely at a set reverse voltage (the Zener voltage). Because it conducts both forward and in reverse breakdown, the 2025 paper also called it a **bidirectional** conducting device.
</details>

**214.** An ordinary p-n junction diode conducts when it is: *(modelled on BB AD ICT 2025)*
- (a) Forward biased
- (b) Reverse biased
- (c) Unbiased
- (d) Either way equally

<details><summary>Answer</summary>

**(a) Forward biased:** Forward bias (p to +, n to −) lowers the barrier, so current flows. Reverse bias blocks current until breakdown.
</details>

**215.** A **capacitor** stores energy in a(n): *(modelled on BB AD ICT 2025)*
- (a) Magnetic field
- (b) Electric field
- (c) Chemical form
- (d) Mechanical form

<details><summary>Answer</summary>

**(b) Electric field:** A capacitor stores energy E = ½CV² in the electric field between its plates. An inductor stores energy in a magnetic field (½LI²).
</details>

**216.** Ohm's law states that, at constant temperature: *(modelled on BB AD ICT 2025)*
- (a) V = I/R
- (b) V = IR
- (c) V = I²R
- (d) P = V/I

<details><summary>Answer</summary>

**(b) V = IR:** Voltage is current times resistance. Power P = VI = I²R = V²/R.
</details>

**217.** 🧮 A 100 Ω resistor carries 2 A. The power it dissipates is: *(modelled on BB AD ICT 2025)*
- (a) 50 W
- (b) 200 W
- (c) 400 W
- (d) 20 W

<details><summary>Answer</summary>

**(c) 400 W:** P = I²R = 2² × 100 = 400 W.
</details>

**218.** A **transformer** works on: *(modelled on BB AD ICT 2025)*
- (a) DC only
- (b) AC only, by mutual induction
- (c) Both AC and DC equally
- (d) Electrostatic induction

<details><summary>Answer</summary>

**(b) AC only, by mutual induction:** A changing current in the primary coil induces a voltage in the secondary (mutual induction); steady DC produces no change, so no output.
</details>

**219.** A **transistor** (BJT) has three terminals named: *(modelled on BB AD ICT 2025)*
- (a) Anode, cathode, gate
- (b) Emitter, base, collector
- (c) Source, gate, drain
- (d) Input, output, ground

<details><summary>Answer</summary>

**(b) Emitter, base, collector:** A BJT has emitter, base and collector; source, gate and drain belong to a FET (MOSFET). Transistors act as switches (digital logic) or amplifiers.
</details>

**220.** A device that converts **DC to AC** (as in a UPS) is a(n): *(modelled on BB AD ICT 2025)*
- (a) Rectifier
- (b) Inverter
- (c) Transformer
- (d) Regulator

<details><summary>Answer</summary>

**(b) Inverter:** An inverter turns battery DC into AC for the load. A UPS uses a rectifier to charge batteries and an inverter to supply AC.
</details>

**221.** Semiconductor materials commonly used in electronics are: *(modelled on BB AD ICT 2025)*
- (a) Copper and aluminium
- (b) Silicon and germanium
- (c) Glass and mica
- (d) Iron and nickel

<details><summary>Answer</summary>

**(b) Silicon and germanium:** Silicon (most common) and germanium are semiconductors; doping them with impurities makes n-type and p-type material.
</details>

## B9. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025** papers and the **49th BCS Computer Science (2025)** paper. Already covered in this bank: universal gates (Q18), PC holds the next instruction address (Q27), 8086 data/address bus (Q61), 8085 bit width (Q53), latch vs flip-flop (Q159), combinational-circuit output (Q85), half-adder outputs (Q89), NAND gates for an OR gate (Q137).

**222.** ⭐ 🧮 📜 Cache hit rate 80%, cache access 5 ns, main-memory access 50 ns. With hierarchical access (a miss checks the cache first), the effective access time is: *(49th BCS CS 2025)*
- (a) 15 ns
- (b) 45 ns
- (c) 50 ns
- (d) 55 ns

<details><summary>Answer</summary>

**(a) 15 ns:** EAT = 0.8 × 5 + 0.2 × (5 + 50) = 4 + 11 = 15 ns.
</details>

**223.** 📜 **Hyper-threading** (simultaneous multithreading): *(49th BCS CS 2025)*
- (a) Creates multiple physical cores
- (b) Lets a single physical core run multiple threads at once
- (c) Reduces cache size
- (d) Applies only to GPUs

<details><summary>Answer</summary>

**(b) Lets a single physical core run multiple threads at once:** The core duplicates its architectural state, so the OS sees two logical processors that share the execution units.
</details>

**224.** ⭐ 📜 **Direct Memory Access (DMA)** allows: *(49th BCS CS 2025)*
- (a) The CPU to keep executing while an I/O device transfers data directly to memory
- (b) Only CPU-controlled data transfer
- (c) Memory to execute instructions independently
- (d) Fewer cache hits

<details><summary>Answer</summary>

**(a) The CPU to keep executing while an I/O device transfers data directly to memory:** A DMA controller moves whole blocks between the device and memory and interrupts the CPU once at the end.
</details>

**225.** 📜 Which is **not** an addressing mode? *(49th BCS CS 2025)*
- (a) Immediate
- (b) Direct
- (c) Indirect
- (d) Sequential

<details><summary>Answer</summary>

**(d) Sequential:** Common modes are immediate, direct, indirect, register, register-indirect, indexed and relative. "Sequential" is not one.
</details>

**226.** 📜 The 8086 microprocessor has a ______-bit address bus. *(49th BCS CS 2025)*
- (a) 8
- (b) 16
- (c) 20
- (d) 32

<details><summary>Answer</summary>

**(c) 20:** 20 address lines → 2²⁰ = 1 MB of memory; its data bus is 16 bits.
</details>

**227.** 📜 Interrupt-driven I/O is preferred over polling because it: *(49th BCS CS 2025)*
- (a) Reduces wasted CPU time
- (b) Is slower
- (c) Uses more memory
- (d) Needs fewer devices

<details><summary>Answer</summary>

**(a) Reduces wasted CPU time:** With polling the CPU keeps checking the device status; with interrupts it does useful work until the device signals that it is ready.
</details>

**228.** 🧮 📜 A 16-bit address bus can address at most: *(49th BCS CS 2025)*
- (a) 16 KB
- (b) 32 KB
- (c) 64 KB
- (d) 128 KB

<details><summary>Answer</summary>

**(c) 64 KB:** 2¹⁶ = 65,536 byte locations = 64 KB (as in the 8085).
</details>

**229.** 📜 The **stack pointer (SP)** register: *(49th BCS CS 2025)*
- (a) Points to the first instruction
- (b) Points to the top of the stack
- (c) Holds the base address of memory
- (d) Holds an I/O port address

<details><summary>Answer</summary>

**(b) Points to the top of the stack:** SP changes on PUSH, POP, CALL and RET; it always points to the current top of the stack.
</details>

**230.** ⭐ 🧮 📜 (1111011011)₂ in hexadecimal is: *(49th BCS CS 2025)*
- (a) 3BD
- (b) 3DB
- (c) 3CB
- (d) 3DA

<details><summary>Answer</summary>

**(b) 3DB:** Group 4 bits from the right: 11 | 1101 | 1011 = 3 | D | B.
</details>

**231.** 📜 The **principle of locality** mainly helps to: *(49th BCS CS 2025)*
- (a) Reduce CPU clock cycles
- (b) Improve cache performance
- (c) Increase instruction length
- (d) Reduce I/O latency

<details><summary>Answer</summary>

**(b) Improve cache performance:** Programs reuse recent data (temporal locality) and nearby addresses (spatial locality), so small caches achieve high hit rates.
</details>

**232.** 🧮 📜 Simplify F = Y′(X + X′Y). *(49th BCS CS 2025)*
- (a) X′Y
- (b) XY′
- (c) XY
- (d) X′Y′

<details><summary>Answer</summary>

**(b) XY′:** F = XY′ + X′YY′ = XY′ + 0 = XY′ (since Y·Y′ = 0).
</details>

**233.** ⭐ 🧮 📜 The 2's complement (8-bit) of (67)₁₀ is: *(BB AD ICT 2025)*
- (a) 10111101
- (b) 1000011
- (c) 10111100
- (d) 11000011

<details><summary>Answer</summary>

**(a) 10111101:** 67 = 01000011; invert → 10111100; add 1 → 10111101 (which represents −67).
</details>

**234.** 🧮 📜 The 8-bit 2's complement of (65)₁₆ is: *(BB AD ICT 2025)*
- (a) 10011011
- (b) 10011010
- (c) 01100101
- (d) 10111111

<details><summary>Answer</summary>

**(a) 10011011:** (65)₁₆ = 0110 0101; invert → 1001 1010; add 1 → **1001 1011** (9B₁₆). Note (65)₁₆ = 101₁₀, not 65₁₀.
</details>

**235.** 🧮 📜 The Boolean function F = AB·(A + B)·C simplifies to: *(BB AD ICT 2025 written)*
- (a) ABC
- (b) A + B + C
- (c) AB + C
- (d) C

<details><summary>Answer</summary>

**(a) ABC:** AB(A + B) = AAB + ABB = AB + AB = AB (absorption), so F = ABC: 1 only when A = B = C = 1. The 2025 written paper asked for its truth table.
</details>
