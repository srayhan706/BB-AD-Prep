# 🔌 Microprocessor & Digital Logic: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 12):** 8085 and 8086 Architecture · Registers, Address Bus, Data Bus · Control Bus · Instruction Set, Addressing Modes · Interrupts, Memory-Mapped I/O · I/O-Mapped I/O · Multiplexer, Demultiplexer · Encoder, Decoder · Flip-Flops, Counters · Combinational vs Sequential Circuits
> (Reference texts: Ramesh Gaonkar *Microprocessor Architecture, Programming and Applications with the 8085*; Douglas Hall *Microprocessors and Interfacing*; Barry Brey *The Intel Microprocessors*; M. Morris Mano *Digital Design*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/02 - Digital Logic and Computer Architecture/DigitalLogic_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)
>
> 🔗 Number systems, Boolean algebra, logic gates and K-maps are in `09 - Computer Fundamentals and Architecture`.

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For architecture questions, **draw a block diagram** first, then describe each block. For assembly programs, give the address, mnemonic and a comment for each line, and state the result with sample data.

---

### Q1. ⭐⭐⭐ Draw and explain the architecture of the 8085 microprocessor.

```
           INTR INTA RST5.5 RST6.5 RST7.5 TRAP        SID  SOD
             │    │     │      │      │     │          │    │
        ┌────▼────▼─────▼──────▼──────▼─────▼──┐  ┌────▼────▼────┐
        │       Interrupt control              │  │ Serial I/O   │
        └──────────────────┬───────────────────┘  └──────┬───────┘
 ══════════════════════ 8-bit internal data bus ═══════════════════════
   │            │               │                 │
 ┌─▼──────┐ ┌───▼─────┐  ┌──────▼───────┐  ┌──────▼──────────────────┐
 │Accumul.│ │ Temp reg│  │ Instruction  │  │ Register array          │
 │  (A)   │ └───┬─────┘  │ register     │  │  B │ C                  │
 └─┬──────┘     │        └──────┬───────┘  │  D │ E                  │
   │   ┌────────▼───┐    ┌──────▼───────┐  │  H │ L                  │
   └──►│    ALU     │    │ Instruction  │  │  Stack pointer (16)     │
       └─────┬──────┘    │ decoder &    │  │  Program counter (16)   │
       ┌─────▼──────┐    │ machine-cycle│  │  Incrementer/decrementer│
       │ Flag reg   │    │ encoding     │  │  address latch          │
       │ S Z AC P CY│    └──────┬───────┘  └──────┬───────────────────┘
       └────────────┘           │                 │
            ┌───────────────────▼──────────┐   ┌──▼─────────┐ ┌───────────┐
            │ Timing & control unit        │   │ Address buf│ │Data/Addr  │
            │ CLK, ALE, RD, WR, IO/M, S0,S1│   │  A15–A8    │ │buf AD7–AD0│
            │ READY, HOLD, HLDA, RESET     │   └────────────┘ └───────────┘
            └──────────────────────────────┘
```

**Functional blocks:**
1. **ALU:** 8-bit arithmetic & logic; works with the accumulator and temporary register; sets flags.
2. **Registers:** A (accumulator), six 8-bit general registers B, C, D, E, H, L (pairs BC, DE, HL), 16-bit SP and PC, flag register (S, Z, AC, P, CY).
3. **Instruction register & decoder:** holds the opcode fetched from memory and decodes it.
4. **Timing & control unit:** generates control signals (ALE, RD̅, WR̅, IO/M̅, S0, S1) synchronized with the clock; handles READY, HOLD/HLDA, RESET.
5. **Interrupt control:** 5 hardware interrupts (TRAP, RST 7.5, 6.5, 5.5, INTR) and INTA̅.
6. **Serial I/O control:** SID and SOD pins (read with RIM, write with SIM).
7. **Address/data buffers:** A15–A8 (high address), AD7–AD0 (multiplexed low address/data, demultiplexed using ALE).

---

### Q2. ⭐⭐⭐ Draw and explain the architecture of the 8086. What is pipelining in 8086?

```
 ┌──────────────── BIU (Bus Interface Unit) ─────────────────┐
 │  Segment registers: CS  DS  SS  ES      IP               │
 │  Address adder (Σ): PA = Segment × 10H + Offset (20-bit)  │
 │  6-byte instruction queue  [ ][ ][ ][ ][ ][ ]             │
 │  Bus control logic  ◄───────► 20-bit address / 16-bit data │
 └──────────────────────────┬────────────────────────────────┘
                            │ internal bus (16-bit)
 ┌──────────────── EU (Execution Unit) ──────────────────────┐
 │  General registers: AX(AH,AL) BX(BH,BL) CX(CH,CL) DX(DH,DL)│
 │  Pointer/index: SP  BP  SI  DI                             │
 │  ALU (16-bit)      Flag register (9 flags)                 │
 │  Control unit / instruction decoder                        │
 └────────────────────────────────────────────────────────────┘
```

**BIU:** fetches instructions and data, computes 20-bit physical addresses, manages the 6-byte prefetch queue and bus cycles.\
**EU:** takes instructions from the queue, decodes, executes, updates flags; requests the BIU for memory/I/O operands.

**Pipelining:** while the EU executes the current instruction, the BIU prefetches the next bytes into the queue (fetch and execute overlap) → faster execution. On a jump/call, the queue is flushed.

**Registers:**

| Group | Registers | Purpose |
|---|---|---|
| General | AX, BX, CX, DX (each splits into H/L 8-bit) | Accumulator, base, count, data |
| Pointer | SP, BP | Stack top, base of stack frame |
| Index | SI, DI | Source and destination for string ops |
| Segment | CS, DS, SS, ES | Base of 64 KB segments |
| Others | IP, FLAGS | Next instruction offset, status/control |

---

### Q3. ⭐⭐⭐ Compare the 8085 and 8086 microprocessors.

| Feature | 8085 | 8086 |
|---|---|---|
| Data bus | 8-bit | 16-bit |
| Address bus | 16-bit (64 KB) | 20-bit (1 MB) |
| ALU / registers | 8-bit | 16-bit |
| Memory organization | Linear | Segmented (CS, DS, SS, ES) |
| Pipelining | No | Yes (6-byte queue, BIU/EU) |
| Flags | 5 | 9 |
| I/O ports | 256 (8-bit address) | 65,536 (16-bit address) |
| Interrupts | 5 hardware + RST software | 256 vectors (INTR, NMI, INT n) |
| Modes | Single | Minimum / Maximum |
| Multiply / Divide | No | Yes (MUL, IMUL, DIV, IDIV) |
| Transistors / pins | ~6,500 / 40 | ~29,000 / 40 |
| Clock | 3 MHz (up to 6) | 5, 8, 10 MHz |
| Introduced | 1976 | 1978 |

---

### Q4. ⭐⭐⭐ 🧮 Explain memory segmentation in 8086 with physical address calculation.

The 8086 has a 20-bit address bus but 16-bit registers. **Segmentation** combines a 16-bit segment base and a 16-bit offset:

**Physical address = Segment register × 16 (10H) + Offset**

```
   Segment:  2 3 4 5 0     (shifted left by 4 bits)
 + Offset:     1 2 3 4
 ─────────────────────
   PA:       2 4 6 8 4 H
```

| Segment | Default offset register | Example | PA |
|---|---|---|---|
| CS | IP | CS = 3000H, IP = 1234H | 31234H |
| DS | BX, SI, direct address | DS = 2000H, SI = 0500H | 20500H |
| SS | SP, BP | SS = 5000H, SP = FFFEH | 5FFFEH |
| ES | DI (string destination) | ES = 6000H, DI = 0010H | 60010H |

**Advantages:** 1 MB address space with 16-bit registers; separate code/data/stack; relocatable programs (change only the segment register); 64 KB per segment; segments can overlap.

---

### Q5. ⭐⭐⭐ 🧮 Write 8085 assembly programs.

**(a) Add two 8-bit numbers at 2050H and 2051H; store the sum at 2052H and the carry at 2053H.**
```asm
        LDA  2050H      ; A ← [2050]
        MOV  B, A       ; B ← A
        LDA  2051H      ; A ← [2051]
        MVI  C, 00H     ; carry counter = 0
        ADD  B          ; A ← A + B
        JNC  SKIP       ; no carry → skip
        INR  C          ; carry = 1
SKIP:   STA  2052H      ; store sum
        MOV  A, C
        STA  2053H      ; store carry
        HLT
```
Sample: [2050] = 9AH, [2051] = 89H → sum = 123H → [2052] = 23H, [2053] = 01H.

**(b) Find the largest number in an array of 10 bytes starting at 2000H; store it at 3000H.**
```asm
        LXI  H, 2000H   ; HL → first element
        MVI  C, 09H     ; 9 comparisons
        MOV  A, M       ; A ← first element (current max)
LOOP:   INX  H          ; next element
        CMP  M          ; compare A with M (CY = 1 if A < M)
        JNC  NEXT       ; A ≥ M → keep A
        MOV  A, M       ; new max
NEXT:   DCR  C
        JNZ  LOOP
        STA  3000H
        HLT
```

**(c) Count the number of 1s in the byte at 2050H.**
```asm
        LDA  2050H
        MVI  B, 00H     ; count
        MVI  C, 08H     ; 8 bits
AGAIN:  RAR             ; rotate right through carry → LSB into CY
        JNC  SKIP
        INR  B
SKIP:   DCR  C
        JNZ  AGAIN
        MOV  A, B
        STA  2051H
        HLT
```

---

### Q6. ⭐⭐ 🧮 Write an 8086 program to add an array of 5 words and store the 32-bit sum.

```asm
DATA SEGMENT
    ARR  DW 1234H, 0F000H, 2222H, 0AAAAH, 0011H
    SUM  DW 0, 0                 ; low word, high word
DATA ENDS

CODE SEGMENT
    ASSUME CS:CODE, DS:DATA
START:
    MOV AX, DATA
    MOV DS, AX
    LEA SI, ARR
    MOV CX, 5          ; counter
    XOR AX, AX         ; low sum = 0
    XOR DX, DX         ; high sum = 0
NEXT:
    ADD AX, [SI]
    ADC DX, 0          ; add carry to high word
    ADD SI, 2          ; next word
    LOOP NEXT          ; CX--, jump if CX ≠ 0
    MOV SUM, AX
    MOV SUM+2, DX
    MOV AH, 4CH        ; DOS terminate
    INT 21H
CODE ENDS
END START
```

---

### Q7. ⭐⭐⭐ Explain the 8085 interrupt system.

| Interrupt | Type | Trigger | Vector | Maskable? | Priority |
|---|---|---|---|---|---|
| TRAP (RST 4.5) | Vectored | Edge and level | 0024H | **No** | 1 (highest) |
| RST 7.5 | Vectored | Rising edge (latched) | 003CH | Yes (SIM) | 2 |
| RST 6.5 | Vectored | Level | 0034H | Yes (SIM) | 3 |
| RST 5.5 | Vectored | Level | 002CH | Yes (SIM) | 4 |
| INTR | Non-vectored | Level | Supplied by device | Yes (EI/DI) | 5 (lowest) |

**Software interrupts:** RST 0–RST 7 → vectors 0000H, 0008H, …, 0038H (n × 8).

**Response sequence:**
1. Device activates an interrupt line.
2. CPU completes the current instruction, checks interrupts.
3. If enabled: pushes PC onto the stack, disables further interrupts (for INTR/RST), jumps to the vector (or reads an instruction via INTA̅ for INTR).
4. ISR executes; ends with `EI` (if needed) and `RET`.

**SIM bit format:** SOD | SDE | X | R7.5 | MSE | M7.5 | M6.5 | M5.5 (MSE = mask set enable).

---

### Q8. ⭐⭐⭐ Differentiate memory-mapped I/O and I/O-mapped I/O.

| Point | Memory-mapped I/O | I/O-mapped (isolated) I/O |
|---|---|---|
| Address space | Shared with memory | Separate I/O address space |
| Address size (8085) | 16-bit (any of 64K) | 8-bit (256 ports) |
| Instructions | All memory instructions (MOV, LDA, STA, ADD M …) | Only IN and OUT |
| Control signals | MEMR̅, MEMW̅ (IO/M̅ = 0) | IOR̅, IOW̅ (IO/M̅ = 1) |
| Data transfer | Any register ↔ device | Only accumulator ↔ device |
| Memory available | Reduced | Full memory space |
| Decoding | More address lines to decode (complex) | Simpler |
| Speed | Slower instructions (3-byte addresses) | IN/OUT are 2-byte, faster decoding |
| Use | ARM, most RISC processors | Intel x86 (IN/OUT) |

**Data-transfer schemes:** programmed I/O (polling), interrupt-driven I/O, DMA.

---

### Q9. ⭐⭐⭐ 🧮 Design a 4-to-1 multiplexer and implement F(A, B, C) = Σm(1, 3, 5, 6) using it.

**4-to-1 MUX:** inputs I0–I3, select S1 S0, output\
Y = S1'S0'·I0 + S1'S0·I1 + S1S0'·I2 + S1S0·I3

```
 I0 ──┐
 I1 ──┤   ┌─────────┐
 I2 ──┼──►│ 4 : 1   │──► Y
 I3 ──┘   │  MUX    │
          └──┬───┬──┘
             S1  S0
```

**Implement F = Σm(1, 3, 5, 6)** with A, B as select lines and C as the data variable:

| A B | Minterms | F in terms of C | MUX input |
|---|---|---|---|
| 0 0 | m0 (C=0) = 0, m1 (C=1) = 1 | F = C | I0 = **C** |
| 0 1 | m2 = 0, m3 = 1 | F = C | I1 = **C** |
| 1 0 | m4 = 0, m5 = 1 | F = C | I2 = **C** |
| 1 1 | m6 = 1, m7 = 0 | F = C' | I3 = **C'** |

So connect S1 = A, S0 = B, I0 = I1 = I2 = C, I3 = C'.\
**Rule:** an n-variable function needs a 2ⁿ⁻¹-to-1 MUX.

**DEMUX (1-to-4):** single input D routed to Y0–Y3 by S1 S0: Y0 = S1'S0'D, Y1 = S1'S0D, Y2 = S1S0'D, Y3 = S1S0D. A decoder with an enable input acts as a DEMUX.

---

### Q10. ⭐⭐ Design a 3-to-8 decoder and an 8-to-3 encoder.

**3-to-8 decoder** (inputs A, B, C; outputs D0–D7):

| A | B | C | Active output |
|---|---|---|---|
| 0 | 0 | 0 | D0 = A'B'C' |
| 0 | 0 | 1 | D1 = A'B'C |
| 0 | 1 | 0 | D2 = A'BC' |
| 0 | 1 | 1 | D3 = A'BC |
| 1 | 0 | 0 | D4 = AB'C' |
| 1 | 0 | 1 | D5 = AB'C |
| 1 | 1 | 0 | D6 = ABC' |
| 1 | 1 | 1 | D7 = ABC |

Requires 8 three-input AND gates and 3 inverters. **Application:** a full adder from a 3-to-8 decoder: S = D1 + D2 + D4 + D7, Cout = D3 + D5 + D6 + D7. Address decoding in memory systems (selecting chips).

**8-to-3 encoder** (inputs D0–D7, exactly one active):
- A = D4 + D5 + D6 + D7
- B = D2 + D3 + D6 + D7
- C = D1 + D3 + D5 + D7

**Priority encoder** adds a "valid" output and resolves multiple active inputs by priority.

| Encoder | Decoder |
|---|---|
| 2ⁿ inputs → n outputs | n inputs → 2ⁿ outputs |
| Converts active line to binary code | Converts binary code to active line |
| Uses OR gates | Uses AND gates |
| Keyboard encoding | Memory address decoding, 7-segment drivers |

---

### Q11. ⭐⭐⭐ Explain SR, JK, D and T flip-flops with truth tables and characteristic equations.

| SR | | | JK | | | D | | T | |
|---|---|---|---|---|---|---|---|---|---|
| S R | Q⁺ | | J K | Q⁺ | | D | Q⁺ | T | Q⁺ |
| 0 0 | Q (hold) | | 0 0 | Q (hold) | | 0 | 0 | 0 | Q (hold) |
| 0 1 | 0 (reset) | | 0 1 | 0 (reset) | | 1 | 1 | 1 | Q' (toggle) |
| 1 0 | 1 (set) | | 1 0 | 1 (set) | | | | | |
| 1 1 | Invalid | | 1 1 | Q' (toggle) | | | | | |

| Flip-flop | Characteristic equation | Typical use |
|---|---|---|
| SR | Q⁺ = S + R'Q (SR = 0) | Basic latch, debouncing |
| JK | Q⁺ = JQ' + K'Q | General purpose, counters |
| D | Q⁺ = D | Registers, data storage, delay |
| T | Q⁺ = T ⊕ Q = TQ' + T'Q | Counters, frequency division |

**Excitation table (needed for counter design):**

| Q → Q⁺ | S R | J K | D | T |
|---|---|---|---|---|
| 0 → 0 | 0 X | 0 X | 0 | 0 |
| 0 → 1 | 1 0 | 1 X | 1 | 1 |
| 1 → 0 | 0 1 | X 1 | 0 | 1 |
| 1 → 1 | X 0 | X 0 | 1 | 0 |

**Latch vs flip-flop:** latch is level-sensitive (transparent while enabled); flip-flop is edge-triggered (changes only on the clock edge). **Race-around** in level-triggered JK with J = K = 1 → fixed by master-slave JK or edge triggering.

---

### Q12. ⭐⭐⭐ 🧮 Design a 3-bit synchronous up counter using JK flip-flops.

**State table** (Q2 Q1 Q0, counting 0 → 7 → 0):

| Present Q2Q1Q0 | Next | J2 K2 | J1 K1 | J0 K0 |
|---|---|---|---|---|
| 000 | 001 | 0X | 0X | 1X |
| 001 | 010 | 0X | 1X | X1 |
| 010 | 011 | 0X | X0 | 1X |
| 011 | 100 | 1X | X1 | X1 |
| 100 | 101 | X0 | 0X | 1X |
| 101 | 110 | X0 | 1X | X1 |
| 110 | 111 | X0 | X0 | 1X |
| 111 | 000 | X1 | X1 | X1 |

**Simplified (K-maps):**
- J0 = K0 = **1** (Q0 toggles every clock)
- J1 = K1 = **Q0**
- J2 = K2 = **Q1·Q0**

```
        ┌────┐         ┌────┐               ┌────┐
  1 ───►│J0  │Q0 ──┬──►│J1  │Q1 ──┐   ┌────►│J2  │Q2
  1 ───►│K0  │     ├──►│K1  │     ├─[AND]──►│K2  │
        └─▲──┘     │   └─▲──┘     │   ▲     └─▲──┘
 CLK ─────┴────────┼─────┴────────┼───┼───────┘
                   └──────────────────┘ (Q0 to AND)
```

**General rule for synchronous binary up counter:** Tₖ (or Jₖ = Kₖ) = Q0 · Q1 · … · Qₖ₋₁.

| Asynchronous (ripple) | Synchronous |
|---|---|
| Clock only to first FF; others clocked by previous Q | Common clock to all FFs |
| Delay = n × t_pd (accumulates) | Delay ≈ one t_pd + gate delay |
| Slower; decoding glitches | Faster, glitch-free |
| Simple, fewer gates | More logic gates |

🧮 **Mod-6 ripple counter:** 3 flip-flops; reset (clear) all when the count reaches 110 → feed Q2·Q1 to a NAND gate driving the active-low CLR inputs.

---

### Q13. ⭐⭐ Differentiate combinational and sequential circuits.

| Point | Combinational | Sequential |
|---|---|---|
| Output depends on | Present inputs only | Present inputs + past state |
| Memory | None | Has memory (flip-flops/latches) |
| Feedback | No feedback path | Feedback from output to input |
| Clock | Not needed | Usually clocked (synchronous) or not (asynchronous) |
| Design tools | Truth table, K-map | State table, state diagram, excitation table |
| Speed | Faster | Slower (clocking, setup/hold) |
| Examples | Adder, subtractor, MUX, DEMUX, encoder, decoder, comparator, code converter | Flip-flops, registers, counters, shift registers, FSMs, memory |

**Sequential machine models:** **Mealy** (output depends on state and input) vs **Moore** (output depends on state only).

---

# Part C: Last-Minute Cheat Sheet

- **8085:** 8-bit data, 16-bit address (64 KB), 40 pins, +5 V, 3 MHz, ~6,500 transistors (1976). AD0–AD7 multiplexed; ALE demultiplexes.
- **8085 registers:** A, B, C, D, E, H, L (pairs BC, DE, HL), SP, PC, flags (S Z AC P CY = 5). PSW = A + flags.
- **8085 control:** IO/M̅ (0 = memory, 1 = I/O), RD̅, WR̅, S0, S1, READY, HOLD/HLDA, RESET IN/OUT, SID/SOD.
- **Timing:** T-state < machine cycle < instruction cycle. Opcode fetch = 4 T (6 for some).
- **8085 instruction sizes:** 1-byte (MOV A,B), 2-byte (MVI A,05H; IN/OUT), 3-byte (LDA, STA, LXI, JMP, CALL).
- **8085 addressing:** immediate, register, direct, register indirect, implied.
- **8085 interrupts:** TRAP (0024H, NMI) > RST 7.5 (003CH, edge) > RST 6.5 (0034H) > RST 5.5 (002CH) > INTR (non-vectored). RST n → n × 8. SIM/RIM, EI/DI.
- **8086:** 16-bit data, 20-bit address (1 MB), ~29,000 transistors (1978), BIU + EU, 6-byte queue (8088: 4 bytes, 8-bit external bus).
- **8086 registers:** AX, BX, CX (count), DX (data/port); SP, BP, SI, DI; CS, DS, SS, ES; IP; 9 flags (CF PF AF ZF SF OF + TF IF DF).
- **Physical address** = Segment × 10H + Offset. Segment = 64 KB max.
- **8086 modes:** MN/MX̅ = 1 minimum, 0 maximum (8288 bus controller, 8087 coprocessor).
- **8086 IVT:** 00000H–003FFH, 256 × 4 bytes; vector address = type × 4. Type 0 divide error, 1 single-step, 2 NMI, 3 breakpoint, 4 overflow.
- **I/O:** memory-mapped (memory instructions, shares address space) vs I/O-mapped (IN/OUT; 8085: 256 ports, 8086: 64K).
- **Support chips:** 8255 PPI, 8251 USART, 8253/54 timer, 8259 PIC, 8237/8257 DMA, 8279 keyboard/display.
- **Combinational vs sequential:** no memory vs memory/feedback/clock.
- **MUX:** 2ⁿ inputs, n select lines. n-variable function → 2ⁿ⁻¹:1 MUX. 16:1 from 4:1 → 5 MUXes.
- **Decoder:** n → 2ⁿ (minterm generator); encoder 2ⁿ → n; priority encoder resolves multiple inputs.
- **Half adder:** S = A ⊕ B, C = AB. **Full adder:** S = A ⊕ B ⊕ Cin, Cout = AB + Cin(A ⊕ B) = 2 HAs + OR.
- **Flip-flops:** SR (S = R = 1 invalid), JK (11 toggle), D (Q⁺ = D), T (Q⁺ = T ⊕ Q). JK → T: J = K = T. JK → D: J = D, K = D'.
- **Race-around** → master-slave or edge-triggered JK.
- **Counters:** mod-N needs ⌈log₂ N⌉ FFs; ripple f_max = 1 / (n × t_pd); ring = n states; Johnson = 2n states.
- **Synchronous up counter:** Tₖ = Q0·Q1·…·Qₖ₋₁.
- **Shift registers:** SISO, SIPO, PISO, PIPO. Right shift = ÷2, left shift = ×2.
- **Mealy** (output = f(state, input)) vs **Moore** (output = f(state)).
