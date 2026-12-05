# 🔢 Digital Logic and Computer Architecture: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **8 of 12** · 🟠 **P2** (number systems and Boolean algebra are 🔴 P1) · about **5–6 of 70** Preliminary MCQs, plus conversion, K-map, circuit-design and cache/pipeline numericals in the 150-mark written paper.\
> **Syllabus sub-topics:** Number systems and conversion · Signed numbers and complements · Codes (BCD, Gray, ASCII) · Floating point · Boolean algebra and logic gates · K-map simplification · Combinational circuits: adders, MUX, decoder · Sequential circuits: flip-flops, registers, counters · Memory: types, hierarchy, cache · CPU organisation, instruction cycle, addressing modes · RISC/CISC, pipelining · I/O and interrupts · 8085/8086 microprocessors.\
> **Practice after reading:** `Preliminary/ICT/02 - Digital Logic and Computer Architecture/DigitalLogic_MCQ` · **Written model answers:** `Written/ICT/09 - Computer Fundamentals and Architecture/CFA_Written`, `Written/ICT/12 - Microprocessor and Digital Logic/Microprocessor_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All numerical answers below were checked by computing them.

---

## 📑 Contents

1. 🔴 Number systems and conversion
2. 🔴 Signed numbers, complements and binary arithmetic
3. 🟠 Codes and floating point
4. 🔴 Boolean algebra and logic gates
5. 🔴 Canonical forms and K-map simplification
6. 🟠 Combinational circuits
7. 🟠 Sequential circuits: latches and flip-flops
8. 🟠 Registers and counters
9. 🟠 Memory organisation and cache
10. 🟠 CPU organisation and instruction execution
11. 🟠 Instruction sets, addressing modes, RISC/CISC and pipelining
12. 🟢 I/O organisation, buses and performance
13. 🟢 8085 and 8086 microprocessors
14. ⚠️ Exam traps and quick revision

---

## 🔴 1. Number systems and conversion

### 1.1 Positional number systems

| System | Base (radix) | Digits | Example |
|---|---|---|---|
| **Binary** | 2 | 0, 1 | (1011)₂ |
| **Octal** | 8 | 0–7 | (57)₈ |
| **Decimal** | 10 | 0–9 | (156)₁₀ |
| **Hexadecimal** | 16 | 0–9, A(10), B(11), C(12), D(13), E(14), F(15) | (9C)₁₆ |

Value of a number in base b = Σ dᵢ × bⁱ (position i counted from 0 at the right of the point; negative i after the point).

| Decimal | Binary | Octal | Hex |
|---|---|---|---|
| 0 | 0000 | 0 | 0 |
| 5 | 0101 | 5 | 5 |
| 8 | 1000 | 10 | 8 |
| 10 | 1010 | 12 | A |
| 15 | 1111 | 17 | F |
| 16 | 1 0000 | 20 | 10 |

### 1.2 Conversion methods

**Decimal → base b (integer part):** repeatedly **divide by b**, collect remainders **bottom to top**.\
**Decimal → base b (fraction):** repeatedly **multiply by b**, collect integer parts **top to bottom**.

**Example 1:** (156)₁₀ → binary\
156 ÷ 2 = 78 r 0 · 78 ÷ 2 = 39 r 0 · 39 ÷ 2 = 19 r 1 · 19 ÷ 2 = 9 r 1 · 9 ÷ 2 = 4 r 1 · 4 ÷ 2 = 2 r 0 · 2 ÷ 2 = 1 r 0 · 1 ÷ 2 = 0 r 1\
Read upward → **(10011100)₂** = (234)₈ = **(9C)₁₆**

**Example 2:** (0.625)₁₀ → binary\
0.625 × 2 = 1.25 → 1\
0.25 × 2 = 0.5 → 0\
0.5 × 2 = 1.0 → 1\
→ **(0.101)₂**. (Some fractions such as 0.1 never terminate in binary.)

**Base b → decimal:** multiply each digit by its place value and add.\
(101101.11)₂ = 32 + 8 + 4 + 1 + 0.5 + 0.25 = **45.75**\
(2AF)₁₆ = 2 × 256 + 10 × 16 + 15 = **687**\
(123)₅ = 1 × 25 + 2 × 5 + 3 = **38**

**Binary ↔ octal / hex (shortcut):** group bits from the binary point: **3 bits per octal digit**, **4 bits per hex digit**.\
(10011100)₂ → 10 | 011 | 100 → **(234)₈**; → 1001 | 1100 → **(9C)₁₆**\
**Octal → hex:** go through binary: (725)₈ = 111 010 101 = 1 1101 0101 = **(1D5)₁₆**

**Finding an unknown base (📝):** (121)ₓ = (49)₁₀ → x² + 2x + 1 = 49 → (x + 1)² = 49 → **x = 6**. (The base must be larger than every digit used.)

### 1.3 Units

| Unit | Size |
|---|---|
| Bit | 0 or 1 |
| **Nibble** | **4 bits** |
| **Byte** | **8 bits** |
| Word | Machine-dependent (16, 32 or 64 bits) |
| 1 KB / 1 KiB | 2¹⁰ = 1,024 bytes (binary convention) |
| 1 MB | 2²⁰ bytes |
| 1 GB | 2³⁰ bytes |
| 1 TB | 2⁴⁰ bytes |

📝 Storage makers use decimal units (1 GB = 10⁹ bytes), which is why a "500 GB" disk shows about 465 GiB. With n bits you can represent **2ⁿ** distinct values; to represent N distinct values you need **⌈log₂ N⌉** bits (e.g. 26 letters → 5 bits).

---

## 🔴 2. Signed numbers, complements and binary arithmetic

### 2.1 Representations of signed integers

| Representation | +5 (8-bit) | −5 (8-bit) | Range (n bits) | Zeros |
|---|---|---|---|---|
| **Sign-magnitude** (MSB = sign) | 00000101 | **1**0000101 | −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) | Two (+0, −0) |
| **1's complement** (invert all bits) | 00000101 | 11111010 | −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) | Two |
| **2's complement** (1's complement + 1) | 00000101 | **11111011** | **−2ⁿ⁻¹ to 2ⁿ⁻¹ − 1** | **One** |
| Unsigned | 00000101 | – | 0 to 2ⁿ − 1 | One |

**8-bit ranges:** unsigned 0 to 255 · sign-magnitude/1's complement −127 to +127 · **2's complement −128 to +127**.\
**16-bit 2's complement:** −32,768 to +32,767.

📝 **Why computers use 2's complement:** only one zero, and **subtraction is done with the same adder** (A − B = A + 2's complement of B).

**Shortcut for 2's complement:** copy bits from the right up to and including the first 1, then invert the rest.\
01011000 → 1's complement **10100111** → 2's complement **10101000**.

**Value of a 2's complement number:** MSB has weight −2ⁿ⁻¹. 11111011 = −128 + 64 + 32 + 16 + 8 + 2 + 1 = **−5**.

**r's and (r − 1)'s complement in any base:** 9's complement of 1234 = 8765; 10's complement = 8766.

### 2.2 Binary arithmetic

| Addition | Result |
|---|---|
| 0 + 0 | 0 |
| 0 + 1 | 1 |
| 1 + 1 | 0, carry 1 |
| 1 + 1 + 1 | 1, carry 1 |

**Subtraction using 2's complement (5-bit):**\
9 − 5: 01001 + 11011 (2's complement of 00101) = **1**00100 → discard the carry → **00100 = +4**\
5 − 9: 00101 + 10111 (2's complement of 01001) = 11100 → no carry, MSB = 1 → negative; 2's complement of 11100 = 00100 → **−4**

**Rule with 1's complement:** add the end-around carry back to the result.

### 2.3 Overflow

**Overflow** in signed addition happens when the result is outside the range:
- **Positive + positive gives a negative**, or **negative + negative gives a positive**.
- Adding numbers of **opposite signs can never overflow**.
- Hardware test: **carry into the MSB ≠ carry out of the MSB** (V = Cₙ ⊕ Cₙ₋₁).

**Example (8-bit):** 100 + 50 = 150 > 127 → 01100100 + 00110010 = **10010110**, which reads as **−106** → overflow.

📝 **Carry** is the unsigned-overflow indicator; **overflow (V) flag** is the signed one.

---

## 🟠 3. Codes and floating point

### 3.1 Binary codes

| Code | Description | Example |
|---|---|---|
| **BCD (8421)** | Each **decimal digit** coded separately in 4 bits; **1010–1111 are invalid** | 59 → 0101 1001 |
| **Excess-3 (XS-3)** | BCD + 3 (0011) for each digit; **self-complementing** (9's complement by inverting bits); non-weighted | 59 → 1000 1100 |
| 2421, 5421 | Other weighted BCD codes | |
| **Gray code** | Successive values differ in **exactly one bit**; **non-weighted**; used in **K-maps**, rotary encoders, error reduction | Binary 1011 → Gray **1110** |
| **ASCII** | **7-bit** character code (128 characters); extended ASCII uses 8 bits | 'A' = 65 = 41H, 'a' = 97 = 61H, '0' = 48 = 30H, space = 32 |
| EBCDIC | 8-bit code used on IBM mainframes | |
| **Unicode** | Universal character set (Bangla included); encodings **UTF-8** (1–4 bytes, ASCII-compatible), UTF-16, UTF-32 | 'অ' = U+0985 |
| Parity bit | Extra bit to make the number of 1s even/odd (error **detection**) | |
| Hamming code | Detects and corrects single-bit errors (see Data Communication) | |

**Binary → Gray:** keep the MSB; each next Gray bit = XOR of the current and previous binary bits (G = B ⊕ (B >> 1)).\
1011 → 1, 1⊕0 = 1, 0⊕1 = 1, 1⊕1 = 0 → **1110**

**Gray → binary:** keep the MSB; each next binary bit = previous **binary** bit ⊕ current Gray bit.\
1110 → 1, 1⊕1 = 0, 0⊕1 = 1, 1⊕0 = 1 → **1011**

**BCD addition:** add normally; if a digit sum is **> 9 or produces a carry**, **add 6 (0110)** to correct.\
7 + 5: 0111 + 0101 = 1100 (> 9, invalid) → + 0110 = **1 0010** → BCD **0001 0010 = 12** ✓

📝 'a' − 'A' = 32, so case conversion flips bit 5 (value 32). Digit characters: '7' − '0' = 7.

### 3.2 Floating-point numbers (IEEE 754)

A floating-point number is stored as **(−1)^sign × 1.mantissa × 2^(exponent − bias)**.

| Format | Total bits | Sign | Exponent | Mantissa (fraction) | Bias |
|---|---|---|---|---|---|
| **Single precision** (float) | **32** | 1 | **8** | **23** | **127** |
| **Double precision** (double) | **64** | 1 | **11** | **52** | **1023** |

**Example:** −6.75 in single precision\
6.75 = 110.11₂ = 1.1011 × 2²\
Sign = 1 · Exponent = 2 + 127 = 129 = 10000001 · Mantissa = 1011000…0\
→ 1 10000001 10110000000000000000000 = **C0D80000H**

- The leading 1 is **implied (hidden bit)**, so 23 stored bits give 24 bits of precision.
- **Special values:** exponent all 0s and mantissa 0 → **±0**; exponent all 1s and mantissa 0 → **±∞**; exponent all 1s and mantissa ≠ 0 → **NaN**; exponent all 0s and mantissa ≠ 0 → **denormalised** numbers.
- 0.1 cannot be stored exactly (3DCCCCCDH), which is why `0.1 + 0.2 ≠ 0.3` in programs. Use **decimal/fixed-point types for money**.
- **Fixed-point** numbers keep the binary point at a fixed position (simpler, limited range).

---

## 🔴 4. Boolean algebra and logic gates

### 4.1 Laws of Boolean algebra

| Law | OR form | AND form |
|---|---|---|
| Identity | A + 0 = A | A · 1 = A |
| Null (dominance) | A + 1 = 1 | A · 0 = 0 |
| Idempotent | A + A = A | A · A = A |
| Complement | A + A' = 1 | A · A' = 0 |
| Involution | (A')' = A | |
| Commutative | A + B = B + A | AB = BA |
| Associative | (A + B) + C = A + (B + C) | (AB)C = A(BC) |
| Distributive | **A + BC = (A + B)(A + C)** | A(B + C) = AB + AC |
| **Absorption** | **A + AB = A** | **A(A + B) = A** |
| Redundancy | **A + A'B = A + B** | A(A' + B) = AB |
| **De Morgan** | **(A + B)' = A'B'** | **(AB)' = A' + B'** |
| **Consensus** | **AB + A'C + BC = AB + A'C** | (A + B)(A' + C)(B + C) = (A + B)(A' + C) |

📝 **Duality principle:** swapping + ↔ · and 0 ↔ 1 in a valid identity gives another valid identity (A + 0 = A ↔ A · 1 = A).\
📝 The distributive law **A + BC = (A + B)(A + C)** holds in Boolean algebra but not in ordinary algebra.

**Simplification examples:**
- AB + AB' = A(B + B') = **A**
- A'B'C + A'BC + AB'C + ABC = A'C(B' + B) + AC(B' + B) = A'C + AC = **C**
- (A + B)(A + B') = A + BB' = **A**
- AB + A'C + BC = **AB + A'C** (BC is the consensus term)
- (A + B)' + (A' + B')' = A'B' + AB = **A ⊙ B** (XNOR)

### 4.2 Logic gates

| Gate | Symbol / expression | Output is 1 when | Truth table (AB = 00, 01, 10, 11) |
|---|---|---|---|
| **AND** | Y = A · B | **All** inputs are 1 | 0, 0, 0, 1 |
| **OR** | Y = A + B | **Any** input is 1 | 0, 1, 1, 1 |
| **NOT** | Y = A' | Input is 0 | (A = 0 → 1, A = 1 → 0) |
| **NAND** | Y = (AB)' | **Not all** inputs are 1 | 1, 1, 1, 0 |
| **NOR** | Y = (A + B)' | **All** inputs are 0 | 1, 0, 0, 0 |
| **XOR** | Y = A ⊕ B = A'B + AB' | Inputs **differ** (odd number of 1s) | 0, 1, 1, 0 |
| **XNOR** | Y = (A ⊕ B)' = AB + A'B' | Inputs are **equal** (even number of 1s) | 1, 0, 0, 1 |
| Buffer | Y = A | Same as input | |

**XOR properties:** A ⊕ 0 = A · A ⊕ 1 = A' · A ⊕ A = 0 · A ⊕ A' = 1 · XOR is commutative and associative. XOR is used for **parity**, adders, comparators and encryption (one-time pad).

### 4.3 Universal gates

**NAND and NOR are universal gates**: any Boolean function can be built using only NAND gates (or only NOR gates).

| To build | Using NAND only | Using NOR only |
|---|---|---|
| NOT | **1** (tie inputs together) | **1** |
| AND | **2** (NAND + NOT) | **3** |
| OR | **3** (NOT each input, then NAND) | **2** (NOR + NOT) |
| XOR | **4** | **5** |
| XNOR | 5 | 4 |
| NOR | 4 | – |
| NAND | – | 4 |

📝 **AND, OR, XOR and XNOR are not universal.** NAND-based designs are popular because NAND is the cheapest/fastest gate in CMOS.

**Number of Boolean functions of n variables = 2^(2ⁿ)** (n = 2 → 16; n = 3 → 256). Number of rows in a truth table = **2ⁿ**.

### 4.4 Logic families (🟢)

TTL (Transistor-Transistor Logic, 74xx series, fast, more power), **CMOS** (very low static power, high density: used in almost all modern chips), ECL (fastest, high power). **Fan-out** = number of gate inputs one output can drive; **propagation delay** = time for an input change to reach the output; **noise margin** = tolerance to unwanted voltage.

---

## 🔴 5. Canonical forms and K-map simplification

### 5.1 Minterms and maxterms

- **Minterm** (mᵢ): an AND term containing **every** variable once (complemented if the bit is 0). It is 1 for exactly one input combination. For 3 variables, m₅ = A B' C (101).
- **Maxterm** (Mᵢ): an OR term containing every variable; it is 0 for exactly one combination. M₅ = A' + B + C'.
- mᵢ' = Mᵢ.

| Form | Built from | Implemented by | Example |
|---|---|---|---|
| **SOP** (Sum of Products) | Minterms where F = 1 | AND-OR (or **NAND-NAND**) | F = Σm(1, 3, 5, 7) |
| **POS** (Product of Sums) | Maxterms where F = 0 | OR-AND (or **NOR-NOR**) | F = ΠM(0, 2, 4, 6) |

📝 Σm and ΠM of the same function use **complementary index lists**: F(A, B, C) = Σm(1, 3, 5, 7) = ΠM(0, 2, 4, 6) = **C**.

### 5.2 Karnaugh map rules

A **K-map** is a grid of the truth table arranged in **Gray-code order**, so adjacent cells differ in one variable.

```
  3-variable K-map                       4-variable K-map
          BC                                       CD
   A    00   01   11   10                  AB    00   01   11   10
   0    m0   m1   m3   m2                  00    m0   m1   m3   m2
   1    m4   m5   m7   m6                  01    m4   m5   m7   m6
                                           11    m12  m13  m15  m14
                                           10    m8   m9   m11  m10
```

**Grouping rules:**
1. Group 1s (for SOP) or 0s (for POS) in rectangles of **1, 2, 4, 8 or 16** cells (powers of 2).
2. Make groups **as large as possible** and use **as few groups as possible**.
3. Groups may **wrap around** the edges; the **four corners** are adjacent in a 4-variable map.
4. Every 1 must be covered at least once; groups may overlap.
5. **Don't-care (X)** cells may be treated as 1 or 0, whichever gives larger groups.
6. A group of 2ᵏ cells **eliminates k variables**.

**Example 1 (3 variables):** F = Σm(0, 2, 4, 6) → all four cells have C = 0 → **F = C'**.

**Example 2 (3 variables):** F = Σm(1, 3, 5, 6, 7)\
Group m1, m3, m5, m7 (C = 1) → **C**; group m6, m7 (A = 1, B = 1) → **AB** → **F = C + AB**.

**Example 3 (4 variables, classic):** F = Σm(0, 1, 2, 5, 8, 9, 10)

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | **1** (m0) | **1** (m1) | 0 | **1** (m2) |
| 01 | 0 | **1** (m5) | 0 | 0 |
| 11 | 0 | 0 | 0 | 0 |
| 10 | **1** (m8) | **1** (m9) | 0 | **1** (m10) |

- Four corners m0, m2, m8, m10 → **B'D'**
- m0, m1, m8, m9 → **B'C'**
- m1, m5 → **A'C'D**

**F = B'D' + B'C' + A'C'D**

**Example 4:** F = Σm(0, 2, 8, 10) → the four corners → **F = B'D'**.

**Terms:** **prime implicant** (a group that cannot be made larger) · **essential prime implicant** (the only group covering some 1; must be in the answer). For more than 5–6 variables, use the **Quine–McCluskey** tabular method.

---

## 🟠 6. Combinational circuits

**Combinational circuit:** output depends **only on the present inputs** (no memory, no clock).\
**Sequential circuit:** output depends on present inputs **and past states** (has memory, usually a clock).

### 6.1 Adders and subtractors

| Circuit | Inputs | Outputs |
|---|---|---|
| **Half adder** | A, B | **Sum S = A ⊕ B**, **Carry C = AB** |
| **Full adder** | A, B, Cin | **S = A ⊕ B ⊕ Cin**, **Cout = AB + Cin(A ⊕ B)** (= AB + BCin + ACin) |
| Half subtractor | A, B | **Difference D = A ⊕ B**, **Borrow = A'B** |
| Full subtractor | A, B, Bin | D = A ⊕ B ⊕ Bin, Bout = A'B + Bin(A ⊕ B)' |

- A **full adder = 2 half adders + 1 OR gate**.
- A half adder needs **1 XOR + 1 AND**. With NAND gates only: half adder = **5** NAND, full adder = **9** NAND.
- **Ripple-carry adder:** n full adders in a chain; each waits for the previous carry → delay grows **linearly** with n.
- **Carry look-ahead adder (CLA):** computes carries in parallel using **generate Gᵢ = AᵢBᵢ** and **propagate Pᵢ = Aᵢ ⊕ Bᵢ**: Cᵢ₊₁ = Gᵢ + PᵢCᵢ → much faster, more hardware.
- **Adder-subtractor:** XOR gates on the B inputs controlled by a mode bit M (M = 1 → B inverted and Cin = 1 → A − B in 2's complement).

### 6.2 Multiplexer and demultiplexer

- **Multiplexer (MUX, data selector):** **2ⁿ data inputs → 1 output**, chosen by **n select lines**. 4:1 MUX → 2 select lines; **8:1 → 3**; 16:1 → 4.
  4:1 MUX output: Y = S₁'S₀'I₀ + S₁'S₀I₁ + S₁S₀'I₂ + S₁S₀I₃
- A **2ⁿ:1 MUX can implement any function of n variables** (connect 1/0 to the data inputs), and with the "folding" trick any function of **n + 1** variables.
- **Building bigger MUXes:** 8:1 from 2:1 MUXes needs **7**; 16:1 from 4:1 MUXes needs **5** (4 + 1).
- **Demultiplexer (DEMUX):** **1 input → 2ⁿ outputs**, routed by n select lines (a decoder with an enable input works as a DEMUX).

### 6.3 Decoder, encoder and others

| Circuit | Function | Example |
|---|---|---|
| **Decoder** | **n inputs → 2ⁿ outputs**; exactly one output active (each output = one minterm) | 3:8 decoder, 2:4; used for **memory chip selection** and instruction decoding |
| **Encoder** | **2ⁿ inputs → n outputs** (reverse of decoder) | 8:3 octal-to-binary |
| **Priority encoder** | If several inputs are active, outputs the code of the **highest-priority** one | Interrupt controllers |
| **Comparator** | Compares two numbers: A > B, A = B, A < B | 1-bit: (A = B) = A ⊙ B, (A > B) = AB', (A < B) = A'B |
| **Parity generator/checker** | XOR chain | Error detection |
| BCD-to-7-segment decoder | Drives a seven-segment display | Calculators, digital clocks |
| Code converter | Binary ↔ Gray, BCD ↔ Excess-3 | |

📝 A 4:16 decoder can be built from **five** 2:4 decoders (or two 3:8 decoders with enables). A decoder + OR gates can implement any SOP function.

### 6.4 Hazards (🟢)

A **glitch** (momentary wrong output) caused by different path delays. **Static hazard:** output should stay constant but briefly changes; fixed by adding the **consensus term** (redundant K-map group).

---

## 🟠 7. Sequential circuits: latches and flip-flops

### 7.1 Latch vs flip-flop

| Latch | Flip-flop |
|---|---|
| **Level-triggered** (transparent while enable is active) | **Edge-triggered** (changes only at the clock's rising or falling edge) |
| Simpler, faster | More robust in synchronous designs |
| Can be asynchronous | Synchronous (clocked) |

Both store **1 bit**; they are **bistable multivibrators**.

### 7.2 SR latch

**NOR-based SR latch:** S = 1 sets Q = 1; R = 1 resets Q = 0; S = R = 0 holds; **S = R = 1 is invalid** (both outputs 0, then unpredictable when released).\
**NAND-based (S'R') latch:** active-low inputs; **S' = R' = 0 is invalid**.

### 7.3 Flip-flop types

| Flip-flop | Characteristic equation | Behaviour | Note |
|---|---|---|---|
| **SR** | Q⁺ = S + R'Q (with SR = 0) | 00 hold · 01 reset · 10 set · **11 invalid** | |
| **JK** | **Q⁺ = JQ' + K'Q** | 00 hold · 01 reset · 10 set · **11 toggle** | Fixes SR's invalid state |
| **D** (Data/Delay) | **Q⁺ = D** | Output follows D at the clock edge | Registers, memory |
| **T** (Toggle) | **Q⁺ = T ⊕ Q** | T = 0 hold · T = 1 toggle | Counters |

**Excitation tables (inputs needed for a given transition Q → Q⁺):**

| Q → Q⁺ | SR | JK | D | T |
|---|---|---|---|---|
| 0 → 0 | 0X | **0X** | 0 | 0 |
| 0 → 1 | 10 | **1X** | 1 | 1 |
| 1 → 0 | 01 | **X1** | 0 | 1 |
| 1 → 1 | X0 | **X0** | 1 | 0 |

- **Race-around condition:** in a level-triggered JK flip-flop with J = K = 1, the output toggles repeatedly while the clock is high. Fixed by **master-slave** JK or **edge triggering**.
- **Conversions:** JK → T: **J = K = T**; JK → D: **J = D, K = D'**; D → T: **D = T ⊕ Q**.
- **Preset and clear:** asynchronous inputs that force Q to 1 or 0 regardless of the clock.
- **Setup time:** input must be stable **before** the clock edge; **hold time:** stable **after** it. Violations cause **metastability**.

### 7.4 Finite-state machines

| Moore machine | Mealy machine |
|---|---|
| Output depends **only on the present state** | Output depends on the **present state and the input** |
| Outputs change only at clock edges (synchronous, glitch-free) | Outputs can change as soon as inputs change |
| Usually needs **more states** | Usually needs **fewer states** |

---

## 🟠 8. Registers and counters

### 8.1 Registers

A **register** is a group of flip-flops (usually D) storing a multi-bit word; n flip-flops store n bits.

| Shift register | Input → output | Clocks to load n bits |
|---|---|---|
| **SISO** (Serial In, Serial Out) | Bit by bit in and out | n (and n − 1 more to read out) |
| **SIPO** (Serial In, Parallel Out) | Serial in, all bits out at once | n — **serial-to-parallel conversion** |
| **PISO** (Parallel In, Serial Out) | All bits in at once, serial out | 1 — **parallel-to-serial conversion** |
| **PIPO** (Parallel In, Parallel Out) | All at once | 1 (fastest; used as a buffer) |
| Bidirectional / universal | Shift left or right; load in parallel | |

**Shifting left by one = multiply by 2; shifting right = divide by 2** (for unsigned numbers).

### 8.2 Counters

| Basis | **Asynchronous (ripple) counter** | **Synchronous counter** |
|---|---|---|
| Clock | Only the **first** flip-flop gets the external clock; each next one is clocked by the previous output | **All** flip-flops share the **same clock** |
| Speed | **Slower**: delays add up (ripple) | **Faster** |
| Glitches | Possible (decoding errors) | Fewer |
| Hardware | Simpler | Extra gating logic |

- **Mod-N counter** counts N states (0 to N − 1). Flip-flops needed = **⌈log₂ N⌉** (mod-10/decade counter → 4 flip-flops; mod-6 → 3).
- An n-bit binary counter counts **0 to 2ⁿ − 1** (mod 2ⁿ) and **divides the input frequency by 2ⁿ**. A 4-bit counter fed with 10 MHz gives **625 kHz** at its last output.
- **Ripple counter maximum frequency:** f_max = 1 / (n × t_pd). With 4 flip-flops of 25 ns delay → 1 / 100 ns = **10 MHz**.
- **Up / down / up-down** counters; **BCD (decade) counter** resets after 9.

| Special counter | States with n flip-flops | Note |
|---|---|---|
| **Ring counter** | **n** | One circulating 1 (1000 → 0100 → 0010 → 0001); output of last FF to first FF's input |
| **Johnson (twisted-ring) counter** | **2n** | Inverted output of the last FF fed back (0000 → 1000 → 1100 → 1110 → 1111 → 0111 → …) |
| Binary counter | **2ⁿ** | |

---

## 🟠 9. Memory organisation and cache

### 9.1 Memory hierarchy

```
            fastest, smallest, costliest per bit
                 /  Registers  \
                /  Cache (L1)   \
               /   Cache (L2, L3) \
              /   Main memory (RAM) \
             /   SSD / flash storage  \
            /   Magnetic disk (HDD)     \
           /  Tape, optical, cloud archive \
            slowest, largest, cheapest per bit
```

Moving down: access time ↑, capacity ↑, cost per bit ↓, frequency of access by the CPU ↓.\
**Primary memory** (registers, cache, RAM, ROM) is directly accessed by the CPU; **secondary memory** (disk, SSD) is not and is **non-volatile**.

### 9.2 RAM and ROM

| Basis | **SRAM** (Static RAM) | **DRAM** (Dynamic RAM) |
|---|---|---|
| Storage cell | **Flip-flop** (about 6 transistors) | **Capacitor** + 1 transistor |
| **Refresh** | **Not needed** | **Needed** every few milliseconds (charge leaks) |
| Speed | **Faster** | Slower |
| Density / cost | Lower density, **costly** | Higher density, **cheaper** |
| Power | Low when idle | Refresh consumes power |
| Use | **Cache memory** | **Main memory** |

**DRAM types:** SDRAM (synchronised with the system clock), **DDR SDRAM** (transfers on both clock edges: DDR3, DDR4, DDR5).

| ROM type | Programmed | Erased |
|---|---|---|
| Mask ROM | By the manufacturer | Never |
| **PROM** | Once by the user (fuses) | Never (**OTP**) |
| **EPROM** | By the user | With **ultraviolet light** (whole chip; has a quartz window) |
| **EEPROM** (E²PROM) | By the user | **Electrically**, **byte by byte** |
| **Flash** | By the user | **Electrically, in blocks** (faster; USB drives, SSDs, BIOS chips) |

📝 **RAM is volatile; ROM is non-volatile.** The BIOS/UEFI firmware is stored in flash ROM. **Cache** is made of SRAM.

### 9.3 Memory chip calculations (📝)

- A memory of **2ⁿ words × m bits** needs **n address lines** and **m data lines**.
- **64K × 8** → 2¹⁶ locations → **16 address lines, 8 data lines**; capacity 64 KB.
- **1M × 16** → 20 address lines, 16 data lines; capacity 2 MB.
- **Chips needed:** to build a **4K × 8** memory from **1K × 4** chips: (4K / 1K) × (8 / 4) = 4 × 2 = **8 chips**. Address lines needed = 12; a 2:4 decoder selects the chip row.
- An address bus of **32 bits** can address 2³² bytes = **4 GB**; **20 bits** → **1 MB** (8086); **16 bits** → **64 KB** (8085).

### 9.4 Cache memory

A **cache** is a small, fast SRAM memory between the CPU and main memory that keeps **copies of frequently used data/instructions**. It works because of **locality of reference**:
- **Temporal locality:** recently used items are likely to be used again soon (loop variables).
- **Spatial locality:** items near recently used addresses are likely to be used soon (array elements, sequential instructions).

**Hit** = data found in the cache; **miss** = not found. **Hit ratio** h = hits / total accesses.

**Average memory access time (AMAT)** = hit time + miss rate × miss penalty\
**Example:** hit time 1 ns, miss rate 5%, miss penalty 100 ns → AMAT = 1 + 0.05 × 100 = **6 ns**.\
**Alternative formula** (when the miss time is the full memory time): T = h × Tc + (1 − h) × Tm. With h = 0.9, Tc = 10 ns, Tm = 100 ns → 0.9 × 10 + 0.1 × 100 = **19 ns**.

**Mapping techniques:**

| Mapping | A memory block can go into | Hardware | Conflict misses |
|---|---|---|---|
| **Direct-mapped** | **Exactly one** cache line: line = block number mod number of lines | Simplest, fastest | **Highest** (thrashing between blocks mapping to the same line) |
| **Fully associative** | **Any** line | Costly (compare all tags in parallel) | None |
| **k-way set-associative** | Any line **within one set**: set = block number mod number of sets | Compromise | Low |

**Address split example:** main memory 64 KB (16-bit address), cache 2 KB, block size 16 bytes.\
Cache lines = 2 KB / 16 B = **128** (7 bits); block offset = log₂ 16 = **4 bits**.

| Mapping | Tag | Index (line/set) | Offset |
|---|---|---|---|
| Direct-mapped | 16 − 7 − 4 = **5** | 7 (line) | 4 |
| 2-way set-associative (64 sets) | 16 − 6 − 4 = **6** | 6 (set) | 4 |
| Fully associative | 16 − 4 = **12** | – | 4 |

**Write policies:**
- **Write-through:** write to the cache **and** main memory at the same time (simple, memory always up to date, more memory traffic).
- **Write-back:** write only to the cache; write to memory when the block is **replaced** (uses a **dirty bit**; less traffic).
- On a write miss: **write-allocate** (load the block, then write) or **no-write-allocate** (write directly to memory).

**Replacement policies** (associative caches): LRU, FIFO, random, LFU.

**Types of misses (3 Cs):** **compulsory** (first access to a block), **capacity** (cache too small), **conflict** (blocks compete for the same line/set).

**Multi-level caches:** L1 (smallest, fastest, per core, often split into instruction and data caches: a Harvard-style design), L2, L3 (shared among cores).

### 9.5 Other memory concepts

- **Virtual memory, paging and TLB:** see `05_OS_Notes` §7–8.
- **Memory interleaving:** consecutive addresses spread over several memory banks so they can be accessed in parallel.
- **Associative memory (CAM):** accessed by **content**, not address (used in TLBs and network switches).
- **Secondary storage:** HDD (magnetic, moving parts) vs **SSD** (flash, no moving parts, much faster, limited write cycles). Optical: CD (~700 MB), DVD (4.7 GB single layer), Blu-ray (25 GB single layer).

---

## 🟠 10. CPU organisation and instruction execution

### 10.1 Von Neumann vs Harvard architecture

| Basis | **Von Neumann** (Princeton) | **Harvard** |
|---|---|---|
| Memory | **One shared memory** for instructions and data (stored-program concept) | **Separate memories** for instructions and data |
| Buses | One set of buses | Separate buses |
| Simultaneous instruction fetch and data access | ❌ No → **Von Neumann bottleneck** | ✅ Yes → faster |
| Cost / complexity | Simpler, cheaper | More complex |
| Use | General-purpose computers | **DSPs, microcontrollers**; modern CPUs use a **modified Harvard** design (split L1 caches) |

The **stored-program concept** (John von Neumann, 1945): instructions are stored in memory as data, so a computer can run different programs without rewiring.

### 10.2 Main components

- **ALU (Arithmetic Logic Unit):** performs arithmetic (add, subtract) and logic (AND, OR, compare) operations.
- **CU (Control Unit):** fetches and decodes instructions and generates **control signals** to direct the other units.
- **Registers:** fastest storage inside the CPU.

| Register | Holds |
|---|---|
| **PC (Program Counter)** | **Address of the next instruction** to fetch |
| **IR (Instruction Register)** | The **current instruction** being decoded/executed |
| **MAR (Memory Address Register)** | The **address** of the memory location to read/write |
| **MDR / MBR (Memory Data/Buffer Register)** | The **data** read from or to be written to memory |
| **AC (Accumulator)** | Result of ALU operations (in accumulator machines) |
| **SP (Stack Pointer)** | Address of the top of the stack |
| **Flag / status register (PSW)** | Condition flags: zero, sign, carry, overflow, parity |
| General-purpose registers | Temporary data |
| Index / base registers | Address calculation |

### 10.3 Instruction cycle

```
   +--------+      +--------+      +------------------+      +---------+      +------------+
   | FETCH  | ---> | DECODE | ---> | FETCH OPERANDS   | ---> | EXECUTE | ---> | WRITE BACK | ---+
   +--------+      +--------+      | (if needed)      |      +---------+      +------------+    |
       ^                           +------------------+                                         |
       |                         check for interrupts <-----------------------------------------+
       +-----------------------------------------------------------------------------------------+
```

**Fetch micro-operations (register transfer):**\
T1: MAR ← PC\
T2: MDR ← M[MAR], PC ← PC + 1\
T3: IR ← MDR

After execution the CPU **checks for interrupts**; if one is pending, it saves the PC and jumps to the interrupt service routine.

- **Machine cycle:** basic operation such as one memory read. **Instruction cycle** = one or more machine cycles. **T-state** = one clock period.

### 10.4 Control unit design

| Hardwired control | Microprogrammed control |
|---|---|
| Control signals generated by **fixed logic circuits** | Control signals stored as **microinstructions** in a **control memory** (ROM) |
| **Faster** | Slower |
| Difficult to modify | **Easy to modify/extend** (change the microprogram) |
| Used in **RISC** | Used in **CISC** |

**Horizontal** microcode (one bit per control signal, wide, fast) vs **vertical** (encoded fields, narrow, needs decoding).

---

## 🟠 11. Instruction sets, addressing modes, RISC/CISC and pipelining

### 11.1 Instruction format

An instruction = **opcode** (operation) + **operand(s)** (data or addresses).

| Format | Example | Note |
|---|---|---|
| **3-address** | ADD R1, R2, R3 (R1 ← R2 + R3) | Short programs, long instructions |
| **2-address** | ADD R1, R2 (R1 ← R1 + R2) | Most common (x86) |
| **1-address** | ADD X (AC ← AC + M[X]) | Uses an **accumulator** |
| **0-address** | ADD (pop two, push sum) | **Stack** machines (JVM bytecode) |

**Instruction types:** data transfer (MOV, LOAD, STORE), arithmetic (ADD, SUB, MUL), logical (AND, OR, XOR, NOT), shift/rotate, **control transfer** (JMP, conditional branches, CALL, RET), I/O (IN, OUT), machine control (HLT, NOP).

📝 With an opcode field of n bits, the CPU can have at most **2ⁿ** distinct instructions (opcode 8 bits → 256).

### 11.2 Addressing modes

| Mode | Operand is | Example | Effective address (EA) |
|---|---|---|---|
| **Immediate** | **In the instruction itself** | MOV R1, #5 | No memory access (fastest) |
| **Register** | In a register | MOV R1, R2 | – |
| **Direct (absolute)** | In memory at the address given | LOAD 2050H | EA = address field |
| **Indirect** | Address given points to a location that holds the **address** of the operand | LOAD @2050H | EA = M[address field] (two memory accesses) |
| **Register indirect** | Register holds the operand's address | MOV R1, (R2) | EA = R2 |
| **Indexed** | Base address + index register | LOAD 1000(R2) | EA = address + index |
| **Base-register / displacement** | Base register + offset | | EA = base + displacement |
| **Relative (PC-relative)** | PC + offset | JMP +20 | EA = PC + offset (used for **branches**; position-independent code) |
| Auto-increment / decrement | Register indirect, then register ± 1 | (R2)+ | Array traversal, stacks |
| **Implied (implicit)** | Operand implied by the opcode | CMA (complement accumulator) | – |

📝 Immediate = fastest (no memory access); indirect = slowest (extra memory access). Arrays use **indexed** mode; branches use **relative** mode.

### 11.3 RISC vs CISC

| Basis | **RISC** (Reduced Instruction Set Computer) | **CISC** (Complex Instruction Set Computer) |
|---|---|---|
| Instructions | **Few, simple** | **Many, complex** |
| Instruction length | **Fixed** | Variable |
| Cycles per instruction | Mostly **one** | Multiple |
| Memory access | Only **LOAD/STORE** instructions (load-store architecture) | Many instructions can access memory |
| Registers | **Many** general-purpose registers | Fewer |
| Addressing modes | Few | Many |
| Control unit | **Hardwired** | **Microprogrammed** |
| Pipelining | **Easy and efficient** | Harder |
| Code size | Larger programs | Smaller programs |
| Compiler role | Heavier | Lighter |
| Examples | **ARM** (phones, Apple M-series), MIPS, **RISC-V**, SPARC, PowerPC | **Intel x86**, AMD64, Motorola 68000, VAX |

📝 Modern x86 CPUs translate CISC instructions into RISC-like **micro-operations** internally.

### 11.4 Pipelining

**Pipelining** overlaps the execution of several instructions by splitting the work into **stages**, like an assembly line. Classic **5-stage pipeline:** **IF** (instruction fetch) → **ID** (decode and register read) → **EX** (execute) → **MEM** (memory access) → **WB** (write back).

```
  Clock:    1    2    3    4    5    6    7
  I1        IF   ID   EX   MEM  WB
  I2             IF   ID   EX   MEM  WB
  I3                  IF   ID   EX   MEM  WB
```

**Formulas (k stages, n instructions, equal stage time τ):**\
Time without pipeline = n × k × τ\
Time with pipeline = **(k + n − 1) × τ**\
**Speedup = nk / (k + n − 1)** → approaches **k** for large n\
Efficiency = speedup / k; throughput = n / ((k + n − 1)τ)

**Example:** 5 stages, 100 instructions → pipelined cycles = 5 + 100 − 1 = **104**; non-pipelined = 500 → speedup = 500 / 104 ≈ **4.81**.\
**Unequal stages:** the clock period = the **slowest stage** (+ latch delay). Stages of 50, 60, 70, 80, 50 ns with 10 ns latches → cycle = 90 ns.

**Pipeline hazards:**

| Hazard | Cause | Solutions |
|---|---|---|
| **Structural** | Two instructions need the **same hardware** at once (one memory port) | Duplicate resources (split I/D caches), stall |
| **Data** | An instruction needs the **result of a previous one** not yet written (RAW: read after write; also WAR, WAW) | **Forwarding (bypassing)**, stalls (bubbles), compiler scheduling |
| **Control (branch)** | The next instruction depends on a **branch** outcome | **Branch prediction**, delayed branch, branch target buffer, flushing |

**Beyond simple pipelines:** **superscalar** (several instructions issued per cycle; multiple execution units), **out-of-order execution**, superpipelining (many short stages), **VLIW** (compiler packs parallel operations), **multicore** processors, **hyper-threading** (simultaneous multithreading: one core runs two threads).

### 11.5 Flynn's taxonomy

| Class | Instruction streams | Data streams | Example |
|---|---|---|---|
| **SISD** | Single | Single | Classic uniprocessor |
| **SIMD** | Single | **Multiple** | **GPUs**, vector processors, SSE/AVX instructions |
| MISD | Multiple | Single | Rare (fault-tolerant systems) |
| **MIMD** | Multiple | Multiple | **Multicore** CPUs, clusters |

---

## 🟢 12. I/O organisation, buses and performance

### 12.1 Buses

A **bus** is a shared set of wires connecting CPU, memory and I/O.

| Bus | Carries | Direction |
|---|---|---|
| **Address bus** | Memory/I/O **addresses** | **Unidirectional** (CPU → memory/devices) |
| **Data bus** | **Data** | **Bidirectional** |
| **Control bus** | Control signals (read, write, interrupt, clock, reset) | Mixed |

- **Address bus width decides addressable memory** (n lines → 2ⁿ locations). **Data bus width** decides how many bits move at once (word size).
- **System buses and interfaces:** PCI Express (expansion cards), SATA/NVMe (storage), USB (peripherals), front-side bus (older). **Bus arbitration** decides which master uses the bus (daisy chaining, centralised, distributed).
- **Synchronous bus** (common clock) vs **asynchronous** (handshaking).

### 12.2 I/O techniques

| Technique | How | CPU involvement |
|---|---|---|
| **Programmed I/O** | CPU repeatedly **polls** the device status | Highest (busy waiting) |
| **Interrupt-driven I/O** | Device **interrupts** the CPU when ready | Medium |
| **DMA** (Direct Memory Access) | A **DMA controller** moves blocks between device and memory **without the CPU**; interrupts once at the end | **Lowest**; best for high-speed bulk transfer |
| I/O processor (channel) | A dedicated processor handles I/O | Very low (mainframes) |

**DMA modes:** **burst** (block) mode, **cycle stealing** (takes the bus one cycle at a time), transparent mode.

**Memory-mapped I/O** (devices share the memory address space; ordinary load/store instructions) vs **isolated (I/O-mapped) I/O** (separate I/O address space and special IN/OUT instructions, as in 8085/8086).

### 12.3 Interrupts

- **Hardware interrupts** (from devices) vs **software interrupts** (INT instruction, system calls) vs **exceptions** (divide by zero, page fault).
- **Maskable** (can be disabled by the CPU) vs **non-maskable (NMI)** (cannot be disabled; e.g. power failure, memory parity error).
- **Vectored** (device supplies or the address is fixed per interrupt) vs **non-vectored** (CPU must poll to find the source).
- **Interrupt priority:** daisy chaining (hardware priority by position) or a **programmable interrupt controller** (8259 PIC).
- **Interrupt latency:** time from the interrupt request to the start of the ISR.

### 12.4 Endianness

How multi-byte data is stored in memory. Store **0x12345678** at address 1000:

| Address | 1000 | 1001 | 1002 | 1003 |
|---|---|---|---|---|
| **Big-endian** (most significant byte first) | 12 | 34 | 56 | 78 |
| **Little-endian** (least significant byte first) | 78 | 56 | 34 | 12 |

📝 **Network byte order is big-endian**; **Intel x86 is little-endian**; ARM can run either (normally little-endian).

### 12.5 Performance measures

**CPU time = Instruction count × CPI × Clock cycle time = (IC × CPI) / Clock rate**\
**Example:** 10⁹ instructions, CPI = 2, clock = 2 GHz → CPU time = 10⁹ × 2 / (2 × 10⁹) = **1 second**.\
**MIPS** = Clock rate / (CPI × 10⁶) = 2,000 MHz / 2 = **1,000 MIPS**.\
**FLOPS** = floating-point operations per second (supercomputer rankings).

**Amdahl's law:** overall speedup = 1 / ((1 − f) + f / s), where f = fraction that is improved, s = speedup of that part.\
**Example:** 80% of a program is sped up 4 times → 1 / (0.2 + 0.8 / 4) = 1 / 0.4 = **2.5×**. Even infinite speedup of that part gives at most 1 / 0.2 = 5×.

**Moore's law:** the number of transistors on a chip roughly **doubles about every two years** (Gordon Moore, 1965/1975).

### 12.6 Computer generations (🟢)

| Generation | Technology | Example |
|---|---|---|
| 1st (1940s–50s) | **Vacuum tubes** | ENIAC, UNIVAC |
| 2nd (1950s–60s) | **Transistors** | IBM 1401 |
| 3rd (1960s–70s) | **Integrated circuits (ICs)** | IBM System/360 |
| 4th (1970s–now) | **Microprocessors (VLSI)** | Intel 4004 (1971, first microprocessor), PCs |
| 5th | AI, parallel processing, ULSI | |

Integration scales: SSI (< 100 transistors/gates) → MSI → LSI → **VLSI** (100,000+) → ULSI.

---

## 🟢 13. 8085 and 8086 microprocessors

### 13.1 Comparison

| Feature | **Intel 8085** (1976) | **Intel 8086** (1978) |
|---|---|---|
| Type | **8-bit** microprocessor | **16-bit** microprocessor |
| Data bus | 8 bits | 16 bits |
| Address bus | **16 bits → 64 KB** memory | **20 bits → 1 MB** memory |
| Pins | 40 | 40 |
| Supply | +5 V | +5 V |
| Multiplexed bus | AD0–AD7 (address/data) | AD0–AD15 |
| Registers | A (accumulator), B, C, D, E, H, L (pairs BC, DE, HL), SP, PC | AX, BX, CX, DX; SP, BP, SI, DI; IP; segment registers **CS, DS, SS, ES** |
| Flags | **5**: Sign, Zero, Auxiliary carry, Parity, Carry | **9**: 6 status (CF, PF, AF, ZF, SF, OF) + 3 control (**TF** trap, **IF** interrupt, **DF** direction) |
| Memory organisation | Linear | **Segmented** (64 KB segments) |
| Pipelining | None | **6-byte instruction queue** (pre-fetch) |
| Internal units | Single unit | **BIU** (Bus Interface Unit: fetches, computes addresses, holds the queue) + **EU** (Execution Unit: decodes and executes) |
| Instructions | 74 instructions (246 opcodes) | Much larger set; multiply/divide in hardware |
| Arithmetic | No multiply/divide instruction | MUL, DIV, IMUL, IDIV |

### 13.2 8086 physical address

**Physical address = Segment × 10H + Offset** (shift the segment left by 4 bits, then add the 16-bit offset → 20-bit address).\
**Example:** CS = 1000H, IP = 0020H → 10000H + 0020H = **10020H**.\
Another: DS = 2345H, offset = 0100H → 23450H + 0100H = **23550H**.

Default pairs: **CS:IP** (code), **SS:SP/BP** (stack), **DS:SI/BX** (data), **ES:DI** (string destination).

**8086 modes:** **minimum mode** (single processor, MN/MX' = 1) and **maximum mode** (multiprocessor with the 8087 coprocessor, uses the 8288 bus controller).

### 13.3 8085 interrupts

| Interrupt | Type | Trigger | Vector address | Priority |
|---|---|---|---|---|
| **TRAP** (RST 4.5) | **Non-maskable**, vectored | Edge **and** level | **0024H** | **Highest** |
| **RST 7.5** | Maskable, vectored | Rising edge | **003CH** | 2 |
| RST 6.5 | Maskable, vectored | Level | 0034H | 3 |
| RST 5.5 | Maskable, vectored | Level | 002CH | 4 |
| **INTR** | Maskable, **non-vectored** (device supplies an RST n) | Level | From the device | **Lowest** |

**Vector address = RST number × 8** (RST 7.5 → 7.5 × 8 = 60 = **3CH**). Software interrupts RST 0–7 → 0000H, 0008H, … 0038H.\
**EI/DI** enable/disable interrupts; **SIM/RIM** set/read the interrupt masks.

### 13.4 8085 instructions and addressing modes

| Group | Examples |
|---|---|
| Data transfer | `MOV B, C` · `MVI A, 32H` · `LDA 2050H` · `STA 3000H` · `LXI H, 2050H` · `LHLD`, `XCHG` |
| Arithmetic | `ADD B` · `ADI 05H` · `SUB C` · `INR A` · `DCR B` · `INX H` · `DAD B` · `DAA` (decimal adjust for BCD) |
| Logical | `ANA B` · `ORA C` · `XRA A` (clears A) · `CMP B` · `CMA` · `RLC`, `RRC` (rotate) |
| Branch | `JMP`, `JZ`, `JNZ`, `JC`, `JNC` · `CALL`, `RET` · `RST n` |
| Machine control | `HLT` · `NOP` · `EI`, `DI` · `SIM`, `RIM` |

| 8085 addressing mode | Example |
|---|---|
| Immediate | `MVI A, 32H` |
| Register | `MOV A, B` |
| Direct | `LDA 2050H` |
| Register indirect | `MOV A, M` (address in HL) |
| Implied (implicit) | `CMA`, `RAL` |

📝 Instruction sizes: `MOV A, B` = 1 byte; `MVI A, 32H` = 2 bytes; `LDA 2050H` = 3 bytes (opcode + 16-bit address, stored **low byte first**). `XRA A` clears the accumulator and the carry flag.

**Other chips:** 8255 (programmable peripheral interface), 8253/8254 (programmable timer), **8259** (programmable interrupt controller), 8257/8237 (DMA controller), 8251 (USART, serial communication), 8279 (keyboard/display controller), **8087** (math coprocessor for 8086).

---

## ⚠️ 14. Exam traps and quick revision

### Exam traps

1. 8-bit 2's complement range is **−128 to +127** (not −127).
2. Sign-magnitude and 1's complement have **two zeros**; 2's complement has **one**.
3. Overflow can happen only when adding numbers of the **same sign**.
4. **NAND and NOR are universal**; XOR is not.
5. A + BC = (A + B)(A + C) is valid in Boolean algebra.
6. De Morgan: (AB)' = A' + B' (not A'B').
7. In a 4-variable K-map, the **four corners are adjacent**.
8. SR flip-flop: **S = R = 1 is invalid**; JK with J = K = 1 **toggles**.
9. **DRAM needs refresh; SRAM does not.** Cache = SRAM; main memory = DRAM.
10. EPROM is erased by **UV light**; EEPROM electrically **byte by byte**; flash electrically **in blocks**.
11. BCD codes 1010–1111 are invalid; **Gray** and **Excess-3** are **non-weighted**.
12. An n-bit **ring counter** has n states; a **Johnson counter** has **2n** states.
13. A 2ⁿ:1 MUX needs **n** select lines; an n:2ⁿ decoder has 2ⁿ outputs.
14. Address bus is **unidirectional**; data bus is **bidirectional**.
15. 8085 = 16 address lines (64 KB); 8086 = **20 address lines (1 MB)**; physical address = segment × 10H + offset.
16. TRAP is the **only non-maskable** 8085 interrupt and has the **highest** priority; INTR is the lowest and non-vectored.
17. Pipelined time = (k + n − 1) cycles; speedup approaches **k**, never exceeds it.
18. **Little-endian** stores the least significant byte first (x86); network order is **big-endian**.
19. **RISC** = fixed-length instructions, load/store, hardwired control; **CISC** = variable length, microprogrammed.
20. Number of Boolean functions of n variables = 2^(2ⁿ) (16 for n = 2).

### Quick revision table

| Topic | Remember |
|---|---|
| Conversions | ÷ base for integers, × base for fractions; 3 bits = octal digit, 4 bits = hex digit |
| 2's complement | Invert + 1; range −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1 |
| IEEE 754 | Single: 1 + 8 + 23, bias 127 · Double: 1 + 11 + 52, bias 1023 |
| Codes | BCD (8421) · Excess-3 (BCD + 3) · Gray (one-bit change, G = B ⊕ B>>1) · ASCII 'A' 65, 'a' 97, '0' 48 |
| Key laws | Absorption A + AB = A · Redundancy A + A'B = A + B · De Morgan · Consensus |
| NAND gates needed | NOT 1 · AND 2 · OR 3 · XOR 4 |
| Adders | Half: S = A ⊕ B, C = AB · Full: S = A ⊕ B ⊕ Cin, Cout = AB + Cin(A ⊕ B) |
| Flip-flops | SR (11 invalid) · JK (11 toggle) · D (Q⁺ = D) · T (Q⁺ = T ⊕ Q) |
| Counters | Mod-N needs ⌈log₂ N⌉ FFs · ring n states · Johnson 2n · ripple slower than synchronous |
| Memory | 2ⁿ × m → n address lines, m data lines · chips = (total words / chip words) × (word bits / chip bits) |
| Cache | AMAT = hit time + miss rate × miss penalty · direct / associative / set-associative |
| CPU registers | PC next address · IR current instruction · MAR address · MDR data |
| Pipeline | (k + n − 1) cycles · hazards: structural, data, control |
| Performance | CPU time = IC × CPI / clock rate · Amdahl 1 / ((1 − f) + f/s) |
| Flynn | SISD · SIMD (GPU) · MISD · MIMD (multicore) |
