# 🔢 Digital Logic and Computer Architecture: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **8 of 12** · 🟠 **P2** (number systems and Boolean algebra are 🔴 P1) · about **5–6 of 70** Preliminary MCQs.\
> **Practice:** `Preliminary/ICT/02 - Digital Logic and Computer Architecture/DigitalLogic_MCQ` · **Written:** `Written/ICT/09 - Computer Fundamentals and Architecture/CFA_Written`, `Written/ICT/12 - Microprocessor and Digital Logic/Microprocessor_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. Number systems

**Conversion example:** (156)₁₀ = (1001 1100)₂ = (234)₈ = (9C)₁₆\
Binary → octal: group 3 bits from the right (10 011 100 → 2 3 4). Binary → hex: group 4 bits (1001 1100 → 9 C).\
Fraction: 0.625 × 2 = 1.25 → 1; 0.25 × 2 = 0.5 → 0; 0.5 × 2 = 1.0 → 1 → (0.101)₂.

| Representation (n bits) | Range | Zeros |
|---|---|---|
| Unsigned | 0 to 2ⁿ − 1 | 1 |
| Sign-magnitude | −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) | 2 |
| 1's complement | −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) | 2 |
| **2's complement** | **−2ⁿ⁻¹ to 2ⁿ⁻¹ − 1** (8-bit: −128 to 127) | 1 |

- **2's complement** = invert bits + 1. −5 in 8 bits: 00000101 → 11111010 → **11111011**.
- **Overflow** (signed add): two positives give a negative, or two negatives give a positive.
- **Codes:** BCD (each decimal digit as 4 bits; 1001 max) · Excess-3 (BCD + 3, self-complementing) · **Gray** (one bit changes between successive values; Gray = b ⊕ (b >> 1)) · ASCII (7-bit; `A` = 65, `a` = 97, `0` = 48) · Unicode/UTF-8.
- **Sizes:** 1 nibble = 4 bits · 1 byte = 8 bits · 1 KB = 2¹⁰ bytes · 1 MB = 2²⁰ · 1 GB = 2³⁰.

## 🔴 2. Boolean algebra and gates

| Law | Form |
|---|---|
| Identity / null | A + 0 = A · A · 1 = A · A + 1 = 1 · A · 0 = 0 |
| Idempotent / complement | A + A = A · A + A' = 1 · A · A' = 0 |
| **De Morgan** | (A + B)' = A' · B' · (A · B)' = A' + B' |
| **Absorption** | A + AB = A · A(A + B) = A |
| Redundancy | A + A'B = A + B |
| Consensus | AB + A'C + BC = AB + A'C |

| Gate | Output is 1 when | Expression |
|---|---|---|
| AND / OR / NOT | all 1 / any 1 / input 0 | AB / A + B / A' |
| **NAND / NOR** | not all 1 / all 0 | (AB)' / (A + B)' (**universal gates**) |
| **XOR** | inputs differ (odd number of 1s) | A'B + AB' = A ⊕ B |
| XNOR | inputs equal | (A ⊕ B)' |

**Gates needed to build:** with NAND → NOT 1, AND 2, OR 3, XOR 4 · with NOR → NOT 1, OR 2, AND 3, XOR 5.\
**Number of Boolean functions of n variables** = 2^(2ⁿ) (n = 2 → 16).

**K-map:** group 1s in blocks of 1, 2, 4, 8 (wrap-around allowed, as large as possible); SOP from 1s, POS from 0s; don't-cares (X) can be used as 1 or 0.\
Example: F(A, B, C) = Σm(0, 2, 4, 6) → all have C = 0 → **F = C'**.

## 🟠 3. Combinational and sequential circuits

- **Half adder:** S = A ⊕ B, C = AB. **Full adder:** S = A ⊕ B ⊕ Cin, Cout = AB + Cin(A ⊕ B) (two half adders + OR).
- **MUX 2ⁿ : 1** needs **n select lines** (8:1 → 3). **Decoder** n : 2ⁿ (3:8). **Encoder** 2ⁿ : n; **priority encoder** gives the highest active input.
- Combinational = output depends only on present input; **sequential** = also on past (has memory/clock).

| Flip-flop | Characteristic equation | Note |
|---|---|---|
| SR | Q⁺ = S + R'Q | S = R = 1 is **invalid** |
| JK | Q⁺ = JQ' + K'Q | J = K = 1 → **toggle** |
| D | Q⁺ = D | Delay/data; used in registers |
| T | Q⁺ = T ⊕ Q | T = 1 → toggle |

- **Counters:** asynchronous/ripple (clock ripples through, slower) vs synchronous (common clock). Mod-N needs ⌈log₂ N⌉ flip-flops. **Ring** counter: n FFs → n states; **Johnson** counter: n FFs → **2n** states.
- **Shift registers:** SISO, SIPO, PISO, PIPO.

## 🟠 4. Memory

**Hierarchy (fast/costly → slow/cheap):** registers → cache (L1 → L2 → L3) → RAM → SSD → HDD → tape.

| | SRAM | DRAM |
|---|---|---|
| Cell | Flip-flop (6 transistors) | Capacitor (1 transistor) |
| Refresh | No | **Yes** |
| Speed / cost | Fast / costly | Slower / cheaper |
| Use | **Cache** | **Main memory** |

- **ROM types:** PROM (program once) · EPROM (erase with **UV light**) · EEPROM (erase **electrically**, byte level) · Flash (electrically, block level).
- **Cache mapping:** direct (one fixed line) · fully associative (any line) · set-associative (any line in one set). **Locality:** temporal (reuse soon) and spatial (nearby addresses).
- **AMAT** = hit time + miss rate × miss penalty.
- **Memory size:** n address lines → 2ⁿ locations. 64K × 8 memory → **16 address lines, 8 data lines**.

## 🟠 5. CPU and architecture

- **Von Neumann** (shared memory for program and data → bottleneck) vs **Harvard** (separate memories/buses).
- **Registers:** PC (next instruction address) · IR (current instruction) · MAR (address) · MDR/MBR (data) · ACC.
- **Instruction cycle:** fetch → decode → execute (→ store).
- **Buses:** address bus is **unidirectional**; data bus is **bidirectional**; control bus carries signals.

| RISC | CISC |
|---|---|
| Few, simple, fixed-length instructions | Many complex, variable-length |
| One cycle per instruction, easy pipelining | Multi-cycle |
| Load/store architecture, many registers | Memory operands allowed |
| ARM, MIPS, RISC-V | Intel x86 |

- **Pipelining:** k stages, n instructions → **(k + n − 1)** cycles; speedup = nk / (k + n − 1) → approaches k. **Hazards:** structural, data (forwarding fixes), control (branch prediction).
- **Endianness:** 0x12345678 → **big-endian** stores 12 first (network order); **little-endian** stores 78 first (x86).
- **Addressing modes:** immediate (operand in instruction) · direct · indirect · register · register-indirect · indexed · relative (PC + offset).
- **Flynn:** SISD (simple CPU) · **SIMD** (GPU, vector) · MISD (rare) · MIMD (multicore).
- **I/O:** programmed I/O · interrupt-driven · **DMA** (device ↔ memory without the CPU).

## 🟢 6. 8085 and 8086 microprocessors

| | 8085 | 8086 |
|---|---|---|
| Data bus | 8-bit | 16-bit |
| Address lines / memory | 16 → 64 KB | 20 → **1 MB** |
| Flags | 5 (S, Z, AC, P, CY) | 9 (6 status + 3 control: TF, IF, DF) |
| Notes | Multiplexed AD0–AD7; 40-pin | BIU + EU; 6-byte instruction queue; segmented memory |

- **8086 physical address** = segment × 10H + offset. CS = 1000H, IP = 0020H → **10020H**.
- **8085 interrupts (priority high → low):** **TRAP** (non-maskable) → RST 7.5 → RST 6.5 → RST 5.5 → INTR.

## ⚠️ Exam traps

- In 2's complement, 8 bits go from **−128** (not −127) to +127.
- NAND and NOR are universal; XOR is **not**.
- SR flip-flop: S = R = 1 is forbidden; JK fixes this by toggling.
- DRAM needs refresh; SRAM does not.
- Gray code is not a weighted code; BCD 1010–1111 are invalid.
