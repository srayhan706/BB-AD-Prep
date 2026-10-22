# 🔌 Microprocessor & Digital Logic: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 12):** 8085 and 8086 Architecture · Registers, Address Bus, Data Bus · Control Bus · Instruction Set, Addressing Modes · Interrupts, Memory-Mapped I/O · I/O-Mapped I/O · Multiplexer, Demultiplexer · Encoder, Decoder · Flip-Flops, Counters · Combinational vs Sequential Circuits
> (Reference texts: Ramesh Gaonkar *Microprocessor Architecture, Programming and Applications with the 8085*; Douglas Hall *Microprocessors and Interfacing*; Barry Brey *The Intel Microprocessors*; M. Morris Mano *Digital Design*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)
>
> 🔗 Number systems, Boolean algebra, logic gates and K-maps are in `09 - Computer Fundamentals and Architecture`.

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. 8085 Architecture, Registers, Buses](#a1-8085-architecture-registers-buses)
  - [A2. 8086 Architecture and Memory Segmentation](#a2-8086-architecture-and-memory-segmentation)
  - [A3. Instruction Set and Addressing Modes](#a3-instruction-set-and-addressing-modes)
  - [A4. Interrupts and I/O Interfacing](#a4-interrupts-and-io-interfacing)
  - [A5. Combinational Circuits: MUX, DEMUX, Encoder, Decoder, Adders](#a5-combinational-circuits-mux-demux-encoder-decoder-adders)
  - [A6. Sequential Circuits: Flip-Flops, Registers, Counters](#a6-sequential-circuits-flip-flops-registers-counters)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. 8085 Architecture, Registers, Buses

**1.** ⭐ The 8085 is a(n) ______-bit microprocessor with a ______-bit address bus.
- (a) 8; 16
- (b) 16; 20
- (c) 8; 8
- (d) 16; 16

<details><summary>Answer</summary>

**(a) 8-bit data, 16-bit address** → can address 2¹⁶ = **64 KB** memory. 40-pin DIP, +5 V single supply, 3 MHz typical (crystal 6 MHz ÷ 2).
</details>

**2.** ⭐ In the 8085, the lower-order address bus is multiplexed with the data bus on pins:
- (a) A8–A15
- (b) AD0–AD7
- (c) S0–S1
- (d) RST 5.5–7.5

<details><summary>Answer</summary>

**(b) AD0–AD7.** The **ALE** (Address Latch Enable) signal goes high in the first T-state so an external latch (74LS373) captures A0–A7.
</details>

**3.** ⭐ Which 8085 registers can be paired to form 16-bit registers?
- (a) A-B, C-D, E-H
- (b) B-C, D-E, H-L
- (c) A-F, B-D, H-L
- (d) Only H-L

<details><summary>Answer</summary>

**(b) BC, DE, HL.** HL is often used as a memory pointer (M). The 16-bit special registers are **SP** and **PC**. **PSW** = A + Flag register.
</details>

**4.** ⭐ How many flags does the 8085 flag register have?
- (a) 8
- (b) 5
- (c) 9
- (d) 4

<details><summary>Answer</summary>

**(b) 5:** Sign (S), Zero (Z), Auxiliary carry (AC), Parity (P), Carry (CY). Bit layout: S Z X AC X P X CY.
</details>

**5.** 🧮 After `MVI A, 80H` and `ADD A` in the 8085, the flags are:
- (a) CY = 1, Z = 1
- (b) CY = 0, Z = 0
- (c) CY = 1, Z = 0, S = 1
- (d) CY = 0, Z = 1

<details><summary>Answer</summary>

**(a) CY = 1, Z = 1:** 80H + 80H = 100H → A = 00H with carry out. S = 0, P = 1 (zero 1s = even parity).
</details>

**6.** The parity flag is set when the result has:
- (a) An odd number of 1s
- (b) An even number of 1s
- (c) A carry
- (d) A negative value

<details><summary>Answer</summary>

**(b) Even parity** (P = 1 for an even count of 1s).
</details>

**7.** The control signals IO/M̅, RD̅ and WR̅ belong to the:
- (a) Address bus
- (b) Data bus
- (c) Control bus
- (d) Power bus

<details><summary>Answer</summary>

**(c) Control bus.** IO/M̅ = 0 → memory operation; = 1 → I/O operation. With S1, S0 they identify the machine cycle (opcode fetch, memory read/write, I/O read/write).
</details>

**8.** The time taken to complete one operation of accessing memory or I/O is a:
- (a) T-state
- (b) Machine cycle
- (c) Instruction cycle
- (d) Clock pulse

<details><summary>Answer</summary>

**(b) Machine cycle** (3–6 T-states). Instruction cycle = one or more machine cycles. **Opcode fetch** takes 4 (or 6) T-states.
</details>

## A2. 8086 Architecture and Memory Segmentation

**9.** ⭐ The 8086 has a ______-bit data bus and ______-bit address bus.
- (a) 8; 16
- (b) 16; 20
- (c) 16; 16
- (d) 32; 32

<details><summary>Answer</summary>

**(b) 16-bit data, 20-bit address** → 2²⁰ = **1 MB** memory. 8088 is the same internally but has an 8-bit external data bus (used in the IBM PC).
</details>

**10.** ⭐ The 8086 is divided into two functional units:
- (a) ALU and CU
- (b) BIU (Bus Interface Unit) and EU (Execution Unit)
- (c) Cache and Memory
- (d) Fetch and Decode

<details><summary>Answer</summary>

**(b) BIU and EU.** BIU: fetches instructions, computes physical addresses, holds segment registers and IP, and a **6-byte instruction queue** (pipelining/prefetch). EU: decodes/executes, has ALU, general registers, flags. (8088 queue = 4 bytes.)
</details>

**11.** ⭐ 🧮 If CS = 2000H and IP = 0050H, the physical address of the next instruction is:
- (a) 2050H
- (b) 20050H
- (c) 02050H
- (d) 25000H

<details><summary>Answer</summary>

**(b) 20050H:** Physical address = Segment × 10H + Offset = 20000H + 0050H.
</details>

**12.** The four segment registers of 8086 are:
- (a) AX, BX, CX, DX
- (b) CS, DS, SS, ES
- (c) SI, DI, BP, SP
- (d) IP, FLAGS, CS, AX

<details><summary>Answer</summary>

**(b) Code, Data, Stack, Extra.** Each segment is up to **64 KB**. Default pairs: CS:IP, SS:SP/BP, DS:SI/BX, ES:DI (string destinations).
</details>

**13.** The 8086 flag register has how many active flags?
- (a) 5
- (b) 9
- (c) 16
- (d) 8

<details><summary>Answer</summary>

**(b) 9:** 6 status (CF, PF, AF, ZF, SF, OF) + 3 control (TF trap/single-step, IF interrupt enable, DF direction).
</details>

**14.** Which 8086 register is used as an implicit loop counter (LOOP, REP, shift counts)?
- (a) AX
- (b) BX
- (c) CX
- (d) DX

<details><summary>Answer</summary>

**(c) CX** (CL for shift/rotate count). AX = accumulator; BX = base; DX = data (I/O port address, high word in MUL/DIV).
</details>

**15.** The 8086 operates in minimum mode when the MN/MX̅ pin is:
- (a) Grounded (0)
- (b) Connected to +5 V (1)
- (c) Floating
- (d) Clocked

<details><summary>Answer</summary>

**(b) +5 V → minimum mode** (single processor, 8086 generates control signals). Ground → maximum mode (multiprocessor, uses 8288 bus controller, supports 8087 coprocessor).
</details>

## A3. Instruction Set and Addressing Modes

**16.** ⭐ In 8085, `MVI B, 32H` uses ______ addressing.
- (a) Direct
- (b) Register
- (c) Immediate
- (d) Indirect

<details><summary>Answer</summary>

**(c) Immediate.** 8085 addressing modes: Immediate (MVI, LXI), Register (MOV A,B), Direct (LDA 2050H, STA), Register indirect (MOV A,M; LDAX B), Implied/implicit (CMA, RAL).
</details>

**17.** ⭐ `LDA 2050H` in 8085:
- (a) Loads 2050H into A
- (b) Loads the contents of memory location 2050H into A
- (c) Stores A at 2050H
- (d) Jumps to 2050H

<details><summary>Answer</summary>

**(b)** Direct addressing, 3-byte instruction. `STA 2050H` stores A into 2050H. `LHLD`/`SHLD` load/store HL.
</details>

**18.** 🧮 How many bytes is the 8085 instruction `LXI H, 2500H`?
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(c) 3** (opcode + 16-bit data, stored low byte first: 00H, 25H). `MOV A, B` = 1 byte; `MVI A, 05H` = 2 bytes.
</details>

**19.** Which 8085 instruction complements the accumulator?
- (a) CMC
- (b) CMA
- (c) CMP
- (d) CPI

<details><summary>Answer</summary>

**(b) CMA** (1's complement of A, no flags affected). CMC = complement carry. CMP = compare register with A (sets flags). CPI = compare immediate.
</details>

**20.** 🧮 8085: `MVI A, 0F5H; ANI 0FH` leaves A =
- (a) F0H
- (b) 05H
- (c) 0FH
- (d) FFH

<details><summary>Answer</summary>

**(b) 05H:** F5 AND 0F masks the upper nibble. ANI also clears CY and sets AC in 8085.
</details>

**21.** `PUSH B` in the 8085:
- (a) Decrements SP by 2 and stores BC on the stack
- (b) Increments SP by 2
- (c) Pops BC
- (d) Pushes only B

<details><summary>Answer</summary>

**(a).** SP − 1 ← B, SP − 2 ← C, SP ← SP − 2. The stack grows **downward**. `POP` reverses this.
</details>

**22.** 🧮 8086: `MOV AX, [BX+SI+04H]` with DS = 1000H, BX = 0200H, SI = 0010H. Physical address of the operand:
- (a) 10214H
- (b) 10204H
- (c) 01214H
- (d) 10210H

<details><summary>Answer</summary>

**(a) 10214H:** EA = 0200 + 0010 + 04 = 0214H; PA = 10000H + 0214H. This is **based-indexed with displacement** addressing.
</details>

**23.** Which 8086 instruction multiplies unsigned AL by an 8-bit operand, putting the result in AX?
- (a) IMUL
- (b) MUL
- (c) DIV
- (d) AAM

<details><summary>Answer</summary>

**(b) MUL** (unsigned; IMUL = signed). 16-bit: DX:AX = AX × operand. DIV: AX ÷ 8-bit → AL = quotient, AH = remainder.
</details>

**24.** DAA in 8085/8086 is used for:
- (a) Double addition
- (b) Decimal (BCD) adjust after addition
- (c) Data address alignment
- (d) Direct access

<details><summary>Answer</summary>

**(b) Decimal Adjust Accumulator** after BCD addition (adds 06H/60H when needed).
</details>

## A4. Interrupts and I/O Interfacing

**25.** ⭐ The highest-priority interrupt in the 8085 is:
- (a) RST 7.5
- (b) INTR
- (c) TRAP
- (d) RST 5.5

<details><summary>Answer</summary>

**(c) TRAP:** non-maskable, vectored to **0024H**, edge + level triggered. Priority: TRAP > RST 7.5 > RST 6.5 > RST 5.5 > INTR.
</details>

**26.** ⭐ 🧮 The vector address of RST 7.5 in 8085 is:
- (a) 0038H
- (b) 003CH
- (c) 0034H
- (d) 002CH

<details><summary>Answer</summary>

**(b) 003CH** = 7.5 × 8 = 60 = 3CH. RST 6.5 → 0034H, RST 5.5 → 002CH, TRAP (RST 4.5) → 0024H. Software RST n → n × 8 (RST 7 → 0038H).
</details>

**27.** Which 8085 interrupt is non-vectored (the device supplies the instruction)?
- (a) TRAP
- (b) RST 7.5
- (c) INTR
- (d) RST 6.5

<details><summary>Answer</summary>

**(c) INTR:** CPU responds with INTA̅, and the device places an RST or CALL instruction on the data bus.
</details>

**28.** The 8085 instruction used to mask/unmask RST 7.5, 6.5, 5.5 is:
- (a) RIM
- (b) SIM
- (c) EI
- (d) HLT

<details><summary>Answer</summary>

**(b) SIM (Set Interrupt Mask).** RIM reads the mask and pending interrupts. EI/DI enable/disable all maskable interrupts.
</details>

**29.** ⭐ The 8086 interrupt vector table occupies:
- (a) 00000H–003FFH (1 KB, 256 vectors × 4 bytes)
- (b) FFFF0H–FFFFFH
- (c) 64 KB
- (d) 256 bytes

<details><summary>Answer</summary>

**(a).** Each vector = CS:IP (4 bytes). Vector address = type × 4. Type 0 = divide error, 1 = single step, 2 = NMI, 3 = breakpoint, 4 = overflow.
</details>

**30.** ⭐ In memory-mapped I/O:
- (a) I/O devices use separate IN/OUT instructions
- (b) I/O devices are assigned addresses in the memory address space and accessed with memory instructions
- (c) Only 256 devices can be connected
- (d) I/O is not possible

<details><summary>Answer</summary>

**(b).** All memory instructions (MOV, LDA, ADD M) work on ports, but memory space is reduced. **I/O-mapped (isolated) I/O** uses IN/OUT with separate 8-bit (8085: 256 ports) or 16-bit (8086: 64K ports) addresses.
</details>

**31.** The Intel chip used as a programmable peripheral interface with three 8-bit ports is:
- (a) 8251
- (b) 8253/8254
- (c) 8255
- (d) 8259

<details><summary>Answer</summary>

**(c) 8255 PPI** (ports A, B, C). 8251 = USART (serial). 8253/8254 = programmable timer/counter. 8259 = programmable interrupt controller (8 levels, cascadable to 64). 8237 = DMA controller. 8279 = keyboard/display.
</details>

**32.** In DMA, the CPU relinquishes the bus upon a request on which 8085 pin?
- (a) HOLD (acknowledged by HLDA)
- (b) READY
- (c) RESET IN
- (d) SID

<details><summary>Answer</summary>

**(a) HOLD / HLDA.** In 8086: HOLD/HLDA (min mode) or RQ̅/GT̅ (max mode). SID/SOD = serial input/output data pins of the 8085.
</details>

## A5. Combinational Circuits: MUX, DEMUX, Encoder, Decoder, Adders

**33.** ⭐ The output of a combinational circuit depends on:
- (a) Present inputs only
- (b) Present inputs and past states
- (c) Clock only
- (d) Previous outputs only

<details><summary>Answer</summary>

**(a) Present inputs only** (no memory). Sequential circuits depend on present inputs **and** stored state (memory elements, usually clocked).
</details>

**34.** ⭐ 🧮 A multiplexer with 16 inputs needs how many select lines?
- (a) 2
- (b) 4
- (c) 8
- (d) 16

<details><summary>Answer</summary>

**(b) 4** = log₂ 16. MUX = data selector (many → one). DEMUX = data distributor (one → many).
</details>

**35.** ⭐ 🧮 A 3-to-8 decoder has:
- (a) 3 outputs
- (b) 8 outputs, each corresponding to a minterm
- (c) 8 inputs
- (d) 2 outputs

<details><summary>Answer</summary>

**(b).** An n-to-2ⁿ decoder generates all minterms; with an OR gate it implements any function of n variables. Used for memory chip selection and address decoding (74138).
</details>

**36.** An encoder that outputs the code of the highest-priority active input when several are active is a:
- (a) Decoder
- (b) Priority encoder
- (c) MUX
- (d) Comparator

<details><summary>Answer</summary>

**(b) Priority encoder** (e.g. 74148, 8-to-3). Simple encoder: 2ⁿ inputs → n outputs, assumes only one active input.
</details>

**37.** ⭐ The sum and carry of a half adder are:
- (a) S = A + B, C = AB
- (b) S = A ⊕ B, C = AB
- (c) S = AB, C = A ⊕ B
- (d) S = A ⊕ B, C = A + B

<details><summary>Answer</summary>

**(b).** Full adder: S = A ⊕ B ⊕ Cin, Cout = AB + Cin(A ⊕ B). A full adder = 2 half adders + 1 OR gate.
</details>

**38.** 🧮 How many 4-to-1 MUXes are needed to build a 16-to-1 MUX?
- (a) 4
- (b) 5
- (c) 8
- (d) 3

<details><summary>Answer</summary>

**(b) 5:** 4 in the first level + 1 in the second level.
</details>

**39.** The ripple-carry adder's main drawback is:
- (a) Too many outputs
- (b) Carry propagation delay grows linearly with the number of bits
- (c) Cannot add negative numbers
- (d) Needs a clock

<details><summary>Answer</summary>

**(b).** Solved by the **carry look-ahead adder** (generate Gᵢ = AᵢBᵢ, propagate Pᵢ = Aᵢ ⊕ Bᵢ).
</details>

**40.** A circuit that compares two binary numbers and indicates A > B, A = B or A < B is a:
- (a) Comparator
- (b) Encoder
- (c) Parity checker
- (d) Counter

<details><summary>Answer</summary>

**(a) Magnitude comparator** (e.g. 7485, 4-bit). Equality uses XNOR gates.
</details>

## A6. Sequential Circuits: Flip-Flops, Registers, Counters

**41.** ⭐ In an SR flip-flop (NOR-based), the invalid input condition is:
- (a) S = 0, R = 0
- (b) S = 1, R = 0
- (c) S = 0, R = 1
- (d) S = 1, R = 1

<details><summary>Answer</summary>

**(d) S = R = 1** (both outputs forced to 0, then race on release). For a NAND-based S̅R̅ latch, the invalid condition is S̅ = R̅ = 0.
</details>

**42.** ⭐ In a JK flip-flop, J = K = 1 causes the output to:
- (a) Reset
- (b) Set
- (c) Toggle
- (d) Hold

<details><summary>Answer</summary>

**(c) Toggle.** J = K = 0 → hold; J = 1, K = 0 → set; J = 0, K = 1 → reset. JK fixes the SR invalid state. **Race-around** (level-triggered JK, J = K = 1) is fixed by master-slave or edge triggering.
</details>

**43.** ⭐ The characteristic equation of a D flip-flop is:
- (a) Q⁺ = D
- (b) Q⁺ = D'
- (c) Q⁺ = JQ' + K'Q
- (d) Q⁺ = T ⊕ Q

<details><summary>Answer</summary>

**(a) Q⁺ = D.** JK: Q⁺ = JQ' + K'Q. T: Q⁺ = T ⊕ Q. SR: Q⁺ = S + R'Q (with SR = 0).
</details>

**44.** A T flip-flop can be made from a JK flip-flop by:
- (a) Connecting J and K together as T
- (b) Connecting J to Q
- (c) Grounding K
- (d) Inverting J to get K

<details><summary>Answer</summary>

**(a) J = K = T.** D flip-flop from JK: J = D, K = D'.
</details>

**45.** ⭐ 🧮 A mod-10 (decade) counter requires at least how many flip-flops?
- (a) 3
- (b) 4
- (c) 10
- (d) 5

<details><summary>Answer</summary>

**(b) 4:** smallest n with 2ⁿ ≥ 10. An n-bit counter counts 0 to 2ⁿ − 1.
</details>

**46.** ⭐ In an asynchronous (ripple) counter:
- (a) All flip-flops are clocked simultaneously
- (b) Each flip-flop is clocked by the output of the previous one
- (c) No flip-flops are used
- (d) It is faster than a synchronous counter

<details><summary>Answer</summary>

**(b).** Simpler, but propagation delays accumulate (slower, glitches). Synchronous counters clock all flip-flops together.
</details>

**47.** 🧮 A 4-bit ripple counter's flip-flops each have 10 ns delay. The maximum clock frequency is:
- (a) 100 MHz
- (b) 25 MHz
- (c) 40 MHz
- (d) 10 MHz

<details><summary>Answer</summary>

**(b) 25 MHz:** total delay = 4 × 10 = 40 ns → f_max = 1 / 40 ns = 25 MHz.
</details>

**48.** 🧮 A 4-bit ring counter has how many states? A 4-bit Johnson (twisted-ring) counter?
- (a) 4 and 8
- (b) 8 and 4
- (c) 16 and 16
- (d) 4 and 16

<details><summary>Answer</summary>

**(a) Ring = n = 4; Johnson = 2n = 8.**
</details>

**49.** A register that accepts data serially and outputs it in parallel is:
- (a) SISO
- (b) SIPO
- (c) PISO
- (d) PIPO

<details><summary>Answer</summary>

**(b) SIPO** (serial-to-parallel conversion). PISO = parallel-to-serial (e.g. UART transmitter).
</details>

**50.** 🧮 A 4-bit shift register initially holds 1011. After two right shifts with serial input 0, it holds:
- (a) 0010
- (b) 1100
- (c) 0101
- (d) 1110

<details><summary>Answer</summary>

**(a) 0010:** 1011 → 0101 → 0010. Each right shift = divide by 2 (unsigned).
</details>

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
