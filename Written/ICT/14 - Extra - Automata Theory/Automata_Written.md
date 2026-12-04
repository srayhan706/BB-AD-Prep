# 🧠 Automata Theory: Written Question Bank for Bangladesh Bank AD (ICT)

> **Source:** *CSE 3204: Formal Language, Automata and Computability* (MMK@CSEDU slides, 114 pages)
> **Covers:** Basics → DFA/NFA/ε-NFA → Subset Construction → Minimization → Mealy/Moore → Regular Expressions → Arden's Theorem → Pumping Lemma → CFG → Simplification → CNF → CYK → Chomsky Hierarchy → PDA → Turing Machine → Undecidability & P vs NP
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/14 - Extra - Automata Theory/Automata_MCQ.md`.
>
> ⭐ = very frequently asked  |  📌 = taken directly from your slide examples

---

## 📑 Table of Contents

- [Part B: Written Questions with Model Answers](#part-b--written-questions-with-model-answers)
- [Part C: Last-Minute Cheat Sheet](#part-c--last-minute-cheat-sheet)

---

# Part B: Written Questions with Model Answers

> 💡 **Written exam tip:** For every design question, give (1) the formal tuple, (2) a transition table, and (3) a short explanation of each state. Examiners award marks for each part.

---

### Q1. ⭐ Define Automata Theory. Why do we study it? Mention its applications.

**Answer:**
Automata theory is a theoretical branch of computer science that studies **abstract machines (automata)** and the **computational problems that can be solved** using them.

**Goals:**
1. To model the human thought process in a machine.
2. To formally understand what can and cannot be computed.

**Applications:**
- Compilers and interpreters (lexical analysis uses FA; parsing uses CFG/PDA)
- Text editors and processors (find/replace, `grep`, regex)
- Search engines (pattern matching)
- System/hardware verification (model checking, protocol design)
- Digital circuits, vending machines, traffic controllers (Mealy/Moore)

**It also studies the limits of computation:**
- What problems can a computer solve? (Computability)
- What problems can it solve **efficiently**? (Complexity: P vs NP)

---

### Q2. ⭐ Define alphabet, string, language, Σ*, Σ⁺, prefix, suffix with examples.

| Term | Definition | Example |
|---|---|---|
| **Alphabet (Σ)** | A finite set of symbols | Σ = {0,1} |
| **String** | A finite sequence of symbols from Σ | 0011 |
| **Empty string (ε)** | A string of length 0 | \|ε\| = 0 |
| **Σᵏ** | All strings of length k | Σ = {a,b}: Σ² = {aa, ab, ba, bb} |
| **Σ\*** | All strings over Σ, including ε | Σ⁰ ∪ Σ¹ ∪ Σ² ∪ … |
| **Σ⁺** | All non-empty strings | Σ* − {ε} |
| **Language (L)** | Any subset of Σ* | L = {0ⁿ1ⁿ \| n ≥ 1} |
| **Prefix** | Leading part of a string | Prefixes of abc: ε, a, ab, abc |
| **Proper prefix/suffix** | Non-empty and not equal to the string | Proper prefixes of abc: a, ab |

**String operations (ω = abd, α = ce):**
- Concatenation: ωα = abdce
- Exponentiation: ω³ = abdabdabd, ω⁰ = ε
- Reversal: ωᴿ = dba

---

### Q3. ⭐⭐ Define DFA formally. Differentiate between DFA and NFA.

**DFA:** A Deterministic Finite Automaton is a 5-tuple **M = (Q, Σ, δ, q₀, F)** where:
- Q is a finite set of states
- Σ is a finite input alphabet
- δ: Q × Σ → Q is the transition function
- q₀ ∈ Q is the single initial state
- F ⊆ Q is the set of final states (zero or more)

| Basis | DFA | NFA |
|---|---|---|
| Transition function | δ: Q × Σ → **Q** | δ: Q × Σ → **2^Q** (a subset of Q) |
| Moves per (state, symbol) | Exactly **one** | Zero, one or **many** |
| ε-transitions | Not allowed | Allowed in ε-NFA |
| Dead state | Often needed | Not needed |
| Construction | Harder | Easier |
| Execution / checking | Faster, one path | Slower, many paths |
| Power | Same: **regular languages** | Same |
| Conversion | n states | NFA with n states → DFA with ≤ 2ⁿ states |

---

### Q4. ⭐ 📌 Design a DFA over Σ = {0,1} that accepts strings with an **odd number of 0's** (any number of 1's).

M = ({qₑ, qₒ}, {0,1}, δ, qₑ, {qₒ})

| State | 0 | 1 |
|---|---|---|
| → qₑ (even 0's) | qₒ | qₑ |
| \* qₒ (odd 0's) | qₑ | qₒ |

Reading 0 toggles the parity. Reading 1 changes nothing.

---

### Q5. ⭐⭐ 📌 Design a DFA for L = {w : w has an even number of 0's and an even number of 1's}. Check whether **110101** is accepted using the extended transition function.

States: q₀ = (even 0, even 1), q₁ = (even 0, odd 1), q₂ = (odd 0, even 1), q₃ = (odd 0, odd 1)

| State | 0 | 1 |
|---|---|---|
| → \* q₀ | q₂ | q₁ |
| q₁ | q₃ | q₀ |
| q₂ | q₀ | q₃ |
| q₃ | q₁ | q₂ |

**Extended transition function:** δ̂(q, ε) = q and δ̂(q, xa) = δ(δ̂(q, x), a)

| Prefix | δ̂(q₀, prefix) |
|---|---|
| ε | q₀ |
| 1 | δ(q₀,1) = q₁ |
| 11 | δ(q₁,1) = q₀ |
| 110 | δ(q₀,0) = q₂ |
| 1101 | δ(q₂,1) = q₃ |
| 11010 | δ(q₃,0) = q₁ |
| 110101 | δ(q₁,1) = **q₀** |

q₀ ∈ F, so **110101 is accepted** (it has four 1's and two 0's).

---

### Q6. ⭐⭐ 📌 Design a DFA over {0,1} that accepts strings **ending with 011**.

| State | Meaning | 0 | 1 |
|---|---|---|---|
| → q₀ | nothing matched | q₁ | q₀ |
| q₁ | seen "0" | q₁ | q₂ |
| q₂ | seen "01" | q₁ | q₃ |
| \* q₃ | seen "011" | q₁ | q₀ |

Key idea: on a mismatch, go to the state for the longest suffix of the input that is still a prefix of "011".

---

### Q7. ⭐ 📌 Design a DFA over {a,b} accepting strings with **exactly one a**.

| State | a | b |
|---|---|---|
| → q₀ (no a yet) | q₁ | q₀ |
| \* q₁ (exactly one a) | q₂ | q₁ |
| q₂ (**dead**: 2+ a's) | q₂ | q₂ |

**Dead state:** a non-accepting state from which no accepting state can be reached. Here it has only a self-loop.

---

### Q8. ⭐⭐ 📌 Design DFAs over {0,1} that accept strings with **001 as a substring** and with **001 as a subsequence**. What is the difference?

**(a) Substring (contiguous 001):**

| State | 0 | 1 |
|---|---|---|
| → q₀ | q₁ | q₀ |
| q₁ ("0") | q₂ | q₀ |
| q₂ ("00") | q₂ | q₃ |
| \* q₃ (found) | q₃ | q₃ |

**(b) Subsequence (0…0…1, not necessarily adjacent):**

| State | 0 | 1 |
|---|---|---|
| → q₀ | q₁ | q₀ |
| q₁ (one 0 seen) | q₂ | **q₁** |
| q₂ (two 0's seen) | q₂ | q₃ |
| \* q₃ | q₃ | q₃ |

**Difference:** in the substring DFA, a 1 in state q₁ **resets** to q₀. In the subsequence DFA it **stays** in q₁, because other symbols in between are allowed. Example: 0101 contains 001 as a subsequence but not as a substring.

---

### Q9. ⭐ 📌 Practice DFAs from the slide (over {a,b})

**(i) Contains substring "aba"**

| State | a | b |
|---|---|---|
| → q₀ | q₁ | q₀ |
| q₁ ("a") | q₁ | q₂ |
| q₂ ("ab") | q₃ | q₀ |
| \* q₃ | q₃ | q₃ |

**(ii) Starts with "baba"** (6 states including dead state D)

| State | a | b |
|---|---|---|
| → q₀ | D | q₁ |
| q₁ | q₂ | D |
| q₂ | D | q₃ |
| q₃ | q₄ | D |
| \* q₄ | q₄ | q₄ |
| D | D | D |

**(iii) Ends with "abba"**

| State | a | b |
|---|---|---|
| → q₀ | q₁ | q₀ |
| q₁ ("a") | q₁ | q₂ |
| q₂ ("ab") | q₁ | q₃ |
| q₃ ("abb") | q₄ | q₀ |
| \* q₄ ("abba") | q₁ | q₂ |

**(iv) Exactly two b's**

| State | a | b |
|---|---|---|
| → q₀ | q₀ | q₁ |
| q₁ | q₁ | q₂ |
| \* q₂ | q₂ | q₃ |
| q₃ (dead) | q₃ | q₃ |

---

### Q10. ⭐⭐ 📌 Design an NFA for binary strings **ending with 01** and convert it to a DFA (Subset Construction).

**NFA:**

| State | 0 | 1 |
|---|---|---|
| → q₀ | {q₀, q₁} | {q₀} |
| q₁ | ∅ | {q₂} |
| \* q₂ | ∅ | ∅ |

**Subset construction.** Start with {q₀} and compute only the reachable subsets:

| DFA State | 0 | 1 |
|---|---|---|
| → A = {q₀} | {q₀,q₁} = B | {q₀} = A |
| B = {q₀,q₁} | {q₀,q₁} = B | {q₀,q₂} = C |
| \* C = {q₀,q₂} | {q₀,q₁} = B | {q₀} = A |

A DFA state is **final if it contains any NFA final state** (here q₂). The result has 3 reachable states instead of the worst case 2³ = 8.

**Subset construction steps (for ε-NFA):**
1. DFA start state = ε-closure(q₀).
2. For each new DFA state T and each symbol a: U = ε-closure(move(T, a)).
3. Add U as a new state if it is not already present. Repeat until no new states appear.
4. Any DFA state containing an NFA final state is a final state.

---

### Q11. ⭐ Define ε-closure. Write the ε-NFA definition.

**ε-closure(T)** = T ∪ {all states reachable from any state in T using **only ε-transitions**}. A state is always in its own ε-closure.

**ε-NFA:** a 5-tuple (Q, Σ, δ, q₀, F) where δ: Q × (Σ ∪ {ε}) → 2^Q.

(Slide answers for its example graph: ε-closure(D) = {D, A}, ε-closure(A) = {A}, ε-closure(C, E) = {A, C, D, E}, ε-closure(δ(B, a)) = { }.)

---

### Q12. ⭐ Explain the Table-Filling algorithm for DFA minimization.

1. **Remove unreachable states** from the start state.
2. Draw a table of all **pairs of states** (p, q).
3. **Mark** every pair where one state is final and the other is not. These are distinguishable by ε.
4. **Repeat:** for each unmarked pair (p, q) and each symbol a, if the pair (δ(p,a), δ(q,a)) is marked, then mark (p, q).
5. Stop when a full pass marks nothing new.
6. **Unmarked pairs are equivalent.** Merge them into a single state.

📌 Slide example: the 8-state DFA (A–H) gives equivalent pairs **{A,E}, {B,H}, {D,F}**. The minimized DFA has **5 states**.

**Equivalence testing of two DFAs:** put both DFAs together and run table-filling. They are equivalent if and only if their **start states are not distinguishable**.

---

### Q13. ⭐⭐ Define Mealy and Moore machines and differentiate them.

**Moore machine:** a 6-tuple (Q, Σ, Δ, δ, λ, q₀) where δ: Q × Σ → Q and **λ: Q → Δ**. The output is attached to the **state**.

**Mealy machine:** the same 6-tuple except **λ: Q × Σ → Δ**. The output is attached to the **transition**.

| Basis | Moore | Mealy |
|---|---|---|
| Output depends on | Present state only | Present state **and** input |
| Output function | λ: Q → Δ | λ: Q × Σ → Δ |
| Output length for input length n | **n + 1** | **n** |
| Number of states | Usually more | Usually fewer |
| Response to input | One clock later (synchronous) | Immediate (asynchronous) |
| Output written | Inside the state | On the edge (input/output) |

**Moore → Mealy:** for every transition δ(q, a) = p, set the Mealy output λ'(q, a) = λ(p), the output of the *destination* state.

**Mealy → Moore:** for each state q, look at the different outputs on transitions **entering** q. If there is more than one, **split q** into q₀, q₁, … (one per output). Then build the Moore table. If the start state needs an output, add a dummy start state.

📌 Slide example: Mealy states q₂ and q₄ received outputs 0 and 1, so they split into **q₂₀, q₂₁, q₄₀, q₄₁**.

---

### Q14. ⭐⭐ Define Regular Expression recursively. Write the important identities.

**Definition (over Σ):**
1. ∅, ε, and every a ∈ Σ are REs.
2. If R₁, R₂ are REs, then **R₁ + R₂** (union) is a RE.
3. **R₁R₂** (concatenation) is a RE.
4. **R\*** (Kleene closure) is a RE.
5. **(R)** is a RE.
6. Only expressions obtained by rules 1–5 are REs.

**Identities:**

| No. | Identity |
|---|---|
| I₁ | ∅ + R = R |
| I₂ | ∅R = R∅ = ∅ |
| I₃ | εR = Rε = R |
| I₄ | ε\* = ε, ∅\* = ε |
| I₅ | R + R = R |
| I₆ | R\*R\* = R\* |
| I₇ | RR\* = R\*R |
| I₈ | (R\*)\* = R\* |
| I₉ | ε + RR\* = R\* = ε + R\*R |
| I₁₀ | (PQ)\*P = P(QP)\* |
| I₁₁ | (P+Q)\* = (P\*Q\*)\* = (P\* + Q\*)\* |
| I₁₂ | (P+Q)R = PR + QR; R(P+Q) = RP + RQ |

---

### Q15. ⭐ Write regular expressions for the following (over {0,1} or {a,b}).

| Language | Regular Expression |
|---|---|
| 📌 Strings ending in 00 | `(0+1)*00` |
| 📌 Begin with 0 and end with 1 | `0(0+1)*1` |
| 📌 {ε, 11, 1111, …} | `(11)*` |
| Contains 00 or 11 | `(0+1)*(00+11)(0+1)*` |
| At least one a | `(a+b)*a(a+b)*` |
| Exactly two b's | `a*ba*ba*` |
| At least two b's | `(a+b)*b(a+b)*b(a+b)*` |
| Even length strings | `((a+b)(a+b))*` |
| Length divisible by 3 | `((a+b)(a+b)(a+b))*` |
| Start and end with the same symbol | `a(a+b)*a + b(a+b)*b + a + b` |
| No two consecutive 1's | `(0+10)*(ε+1)` |
| Contains substring aba | `(a+b)*aba(a+b)*` |
| Starts with baba | `baba(a+b)*` |
| Ends with abba | `(a+b)*abba` |

---

### Q16. ⭐⭐ State and prove Arden's Theorem.

**Statement:** Let P and Q be two REs over Σ. If **P does not contain ε**, then the equation

  **R = Q + RP**  … (1)

has a **unique** solution **R = QP\***.

**Proof (it is a solution):**
Substitute R = QP* into the right-hand side:
Q + (QP\*)P = Q(ε + P\*P) = **QP\*** by I₉. So R = QP* satisfies (1).

**Proof (uniqueness):** Replace R by Q + RP repeatedly:

R = Q + RP
 = Q + (Q + RP)P = Q + QP + RP²
 = …
 = Q(ε + P + P² + … + Pⁱ) + RPⁱ⁺¹  for every i ≥ 0.

Take any string w ∈ R with |w| = i. Because P does not contain ε, every string in RPⁱ⁺¹ has length ≥ i + 1. So w ∉ RPⁱ⁺¹, which means w ∈ Q(ε + P + … + Pⁱ) ⊆ QP\*. Hence R ⊆ QP\*. Together with the first part, R = QP\*, so the solution is **unique**. ∎

---

### Q17. ⭐⭐ 📌 Convert the FA to a RE using Arden's theorem.

**FA (slide):** q₁ (start): a → q₁, a → q₂ | q₂: b → q₂, b → q₁, a → q₃ | q₃ (final): a → q₂

**Equations** (incoming edges; add ε to the start state):
- q₁ = q₁a + q₂b + ε
- q₂ = q₁a + q₂b + q₃a
- q₃ = q₂a

**Solve:**
- Put q₃ into q₂: q₂ = q₁a + q₂b + q₂aa = q₁a + q₂(b + aa)
 By Arden: **q₂ = q₁a(b + aa)\***
- Put q₂ into q₁: q₁ = ε + q₁a + q₁a(b+aa)\*b = ε + q₁(a + a(b+aa)\*b)
 By Arden: **q₁ = (a + a(b+aa)\*b)\***
- Final state: q₃ = q₂a

**RE = (a + a(b+aa)\*b)\* a(b+aa)\* a**

**Second slide FA (A start, D final):** A: 0 → A, 1 → B | B: 1 → B, 0 → C | C: 0 → A, 1 → D | D: 0 → A, 1 → B
- A = ε + A0 + C0 + D0, B = A1 + B1 + D1, C = B0, D = C1 = B01
- B = A1 + B(1 + 011) gives B = A1(1+011)\*
- A = ε + A0 + B00 + B010 = ε + A(0 + 1(1+011)\*(00+010)) gives A = (0 + 1(1+011)\*(00+010))\*
- **RE = D = (0 + 1(1+011)\*(00+010))\* 1(1+011)\*01**

---

### Q18. ⭐ 📌 Construct a finite automaton for the RE (0+1)\*(00+11)(0+1)\*.

**Steps (as on the slide):**
1. A —[(0+1)\*(00+11)(0+1)\*]→ D
2. Split the concatenation: A —(0+1)\*→ B —(00+11)→ C —(0+1)\*→ D
3. Replace each star with an ε-loop state: A —ε→ E(loop 0,1) —ε→ B and C —ε→ F(loop 0,1) —ε→ D
4. Split the union 00+11: B —0→ G —0→ C and B —1→ H —1→ C
5. Remove ε-moves to get the final NFA:

| State | 0 | 1 |
|---|---|---|
| → A | {A, G} | {A, H} |
| G | {D} | ∅ |
| H | ∅ | {D} |
| \* D | {D} | {D} |

Rules: **R₁ + R₂** gives parallel paths, **R₁R₂** gives a series path, and **R\*** gives a loop with ε-edges.

---

### Q19. ⭐⭐ State the Pumping Lemma for regular languages. Prove that L = {0ⁿ1ⁿ | n ≥ 1} is not regular.

**Statement:** If L is regular, there exists an integer **p** (the pumping length) such that any string s ∈ L with |s| ≥ p can be written as **s = xyz** where:
1. xyⁱz ∈ L for every i ≥ 0
2. |y| > 0
3. |xy| ≤ p

**Proof:**
1. Assume L is regular. Let p be its pumping length.
2. Choose **s = 0ᵖ1ᵖ** ∈ L, with |s| = 2p ≥ p.
3. Since |xy| ≤ p, both x and y lie in the first p symbols, so **y = 0ᵏ with k ≥ 1**.
4. Pump with i = 2: xy²z = **0ᵖ⁺ᵏ1ᵖ**. The number of 0's is not equal to the number of 1's, so xy²z ∉ L.
5. This contradicts the lemma. **Hence L is not regular.** ∎

**Why it works (intuition):** a DFA with p states reading a string of length ≥ p must repeat a state (pigeonhole principle). The repeated part forms a loop y that can be repeated any number of times.

---

### Q20. ⭐ 📌 Prove that the language of palindromes over {a,b} is not regular.

1. Assume L is regular with pumping length p.
2. Choose **s = aᵖbᵖaᵖ** ∈ L (it is a palindrome and |s| ≥ p).
3. |xy| ≤ p, so y lies in the first block of a's: **y = aᵏ, k ≥ 1**.
4. **Pump down (i = 0):** xz = aᵖ⁻ᵏbᵖaᵖ, which is not a palindrome.
5. **Pump up (i = 2):** aᵖ⁺ᵏbᵖaᵖ, which is not a palindrome.
6. This contradicts the lemma, so **palindromes are not regular**. (They are context-free: P → ε | a | b | aPa | bPb.)

---

### Q21. ⭐⭐ Define CFG. Explain derivation, parse tree, leftmost and rightmost derivation with an example.

**CFG:** G = (V, T, P, S)
- V: variables (non-terminals)
- T: terminals
- P: productions of the form A → α, where A ∈ V and α ∈ (V ∪ T)\*
- S: start symbol

📌 **Example:** S → AS | ε, A → A1 | 0A1 | 01. Derive **0110011**.

**Leftmost derivation** (always expand the leftmost variable):
S ⇒ AS ⇒ A1S ⇒ 011S ⇒ 011AS ⇒ 0110A1S ⇒ 0110011S ⇒ 0110011

**Rightmost derivation** (always expand the rightmost variable):
S ⇒ AS ⇒ AAS ⇒ AA ⇒ A0A1 ⇒ A0011 ⇒ A10011 ⇒ 0110011

**Parse tree:** a tree whose root is S, whose internal nodes are variables and whose leaves (read left to right) form the string. Each parse tree has **one unique leftmost** and **one unique rightmost** derivation.

---

### Q22. ⭐⭐ What is an ambiguous grammar? Show that E → E + E | E \* E | (E) | x | y | z is ambiguous.

**Ambiguous grammar:** a CFG is ambiguous if at least one string has **more than one parse tree**, which means more than one leftmost (or rightmost) derivation.

**String: x + y \* z**

**Leftmost derivation 1** (+ at the root, meaning x + (y\*z)):
E ⇒ E + E ⇒ x + E ⇒ x + E \* E ⇒ x + y \* E ⇒ x + y \* z

**Leftmost derivation 2** (\* at the root, meaning (x+y) \* z):
E ⇒ E \* E ⇒ E + E \* E ⇒ x + E \* E ⇒ x + y \* E ⇒ x + y \* z

```
      E                    E
    / | \                / | \
   E  +  E              E  *  E
   |   / | \          / | \   |
   x  E  *  E        E  +  E  z
      |     |        |     |
      y     z        x     y
```

There are two different parse trees, so the grammar is **ambiguous**. (The slide shows the same thing with x + y + z.)

**Why it matters:** compilers would compute different results, such as different operator precedence or associativity.

**Unambiguous version:**
```
E → E + T | T
T → T * F | F
F → (E) | x | y | z
```

---

### Q23. ⭐⭐ 📌 Simplify / reduce the CFGs (remove useless symbols).

**(a)** `S → AB, A → a, B → b | D, E → c`
- **Generating:** W₁ = {A, B, E} → W₂ = {S, A, B, E} (stop). D is non-generating, so remove B → D.
- **Reachable from S:** {S, A, B, a, b}. E is unreachable, so remove it.
- **Result:** `S → AB, A → a, B → b`

**(b)** `S → aAa, A → Sb | bCC | DaA, C → abb | DD, E → aC, D → aDA`
- D → aDA never terminates, so **D is non-generating**. Remove A → DaA and C → DD.
- E is not reachable from S, so remove it.
- **Result:** `S → aAa, A → Sb | bCC, C → abb`

**(c)** `S → AB | CA, B → BC | AB, A → a, C → aB | b`
- **B is non-generating** (every B-production contains B). Remove S → AB, B → …, and C → aB.
- **Result:** `S → CA, A → a, C → b`

> ⚠️ **Order matters:** first remove **non-generating** symbols, then **non-reachable** symbols.

---

### Q24. ⭐ 📌 Remove null (ε) productions and unit productions.

**Null productions:** `S → aS | AB, A → ε, B → ε, D → b`
- Nullable: W₁ = {A, B} → W₂ = {S, A, B} → stop.
- For every production, add a version with each subset of nullable symbols removed:
- **Result:** `S → aS | a | AB | A | B, D → b`
 (If ε ∈ L(G), keep S → ε separately.)

**Unit productions:** `S → AB, A → a, B → C | b, C → D, D → E, E → ab | aBa`
- Unit closure: W(B) = {B, C, D, E}, W(C) = {C, D, E}, W(D) = {D, E}
- Replace each unit chain with the non-unit productions it reaches:
- **Result:**
```
S → AB
A → a
B → b | ab | aBa
C → ab | aBa
D → ab | aBa
E → ab | aBa
```
(C, D, E are now unreachable and can be removed as useless symbols.)

---

### Q25. ⭐⭐ Define CNF. 📌 Convert to CNF: S → aAD, A → aB | bAB, B → b, D → d

**CNF:** every production has the form **A → BC** (two variables) or **A → a** (one terminal), plus S → ε only if ε ∈ L.

**Steps:** (1) remove ε-productions, (2) remove unit productions, (3) remove useless symbols, (4) replace terminals in long right-hand sides with new variables, (5) break right-hand sides longer than 2 into chains.

There are no null or unit productions here, so convert directly:
- Introduce **P → a** (and reuse B → b for terminal b).
- S → aAD becomes S → PAD, then break it: **S → PQ, Q → AD**
- A → aB becomes **A → PB**
- A → bAB becomes A → BAB, then break it: **A → BR, R → AB**

**Final CNF:**
```
S → PQ      Q → AD      P → a
A → PB | BR R → AB
B → b       D → d
```

**📌 Second example:** S → aAbB, A → aA | a, B → bB | b
```
S → MN    M → PA    N → DB
A → PA | a
B → DB | b
P → a     D → b
```

---

### Q26. ⭐⭐ 📌 Explain the CYK algorithm. Is "baaba" in L(G)?

G (in CNF): `S → AB | BC, A → BA | a, B → CC | b, C → AB | a`

**Idea:** Xᵢⱼ = the set of variables that derive the substring from position i to position j. Fill the table bottom-up (dynamic programming):
- Length 1: Xᵢᵢ = {A | A → wᵢ}
- Length > 1: Xᵢⱼ = {A | A → BC, B ∈ Xᵢₖ, C ∈ Xₖ₊₁,ⱼ for some k}
- w ∈ L(G) **if and only if S ∈ X₁ₙ**. Time complexity is **O(n³·|G|)**.

**Table (w = b a a b a):**

| Length ↓ / position → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | **{S, A, C}** | | | | |
| **4** | ∅ | {S, A, C} | | | |
| **3** | ∅ | {B} | {B} | | |
| **2** | {S, A} | {B} | {S, C} | {S, A} | |
| **1** | {B} | {A, C} | {A, C} | {B} | {A, C} |
| | **b** | **a** | **a** | **b** | **a** |

**S ∈ X₁₅ = {S, A, C}, so "baaba" ∈ L(G). ✅**

---

### Q27. ⭐⭐⭐ Explain the Chomsky hierarchy with a diagram and table.

```
┌──────────────────────────────────────────────┐
│ Type 0: Recursively Enumerable (Turing M.)   │
│  ┌────────────────────────────────────────┐  │
│  │ Type 1: Context-Sensitive (LBA)        │  │
│  │  ┌──────────────────────────────────┐  │  │
│  │  │ Type 2: Context-Free (PDA)       │  │  │
│  │  │  ┌────────────────────────────┐  │  │  │
│  │  │  │ Type 3: Regular (FA)       │  │  │  │
│  │  │  └────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────┘  │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

| Type | Grammar | Production form | Language | Automaton | Example |
|---|---|---|---|---|---|
| 0 | Unrestricted | α → β (α contains a variable) | Recursively Enumerable | **Turing Machine** | Halting-related languages |
| 1 | Context-Sensitive | αAβ → αγβ, \|LHS\| ≤ \|RHS\| | Context-Sensitive | **Linear Bounded Automaton** | aⁿbⁿcⁿ |
| 2 | Context-Free | A → γ | Context-Free | **Pushdown Automaton** | aⁿbⁿ, wwᴿ, palindromes |
| 3 | Regular | A → aB \| a | Regular | **Finite Automaton** | a\*b\*, (0+1)\*01 |

**Inclusion:** Regular ⊂ CFL ⊂ CSL ⊂ Recursively Enumerable

---

### Q28. ⭐⭐ Define PDA formally. 📌 Design a PDA for L = {wwᴿ | w ∈ (0+1)\*}.

**PDA:** a 7-tuple **P = (Q, Σ, Γ, δ, q₀, Z₀, F)**
- Q: states; Σ: input alphabet; **Γ: stack alphabet**
- δ: Q × (Σ ∪ {ε}) × Γ → finite subsets of Q × Γ\*
- q₀: start state; **Z₀: initial stack symbol**; F: final states
- δ(q, a, X) = (p, γ): if γ = ε the stack is popped; if γ = X it is unchanged; if γ = YZ, X is replaced by Z and then Y is pushed.

**PDA for wwᴿ:** P = ({q₀, q₁, q₂}, {0,1}, {0,1,Z₀}, δ, q₀, Z₀, {q₂})

| Move | Meaning |
|---|---|
| δ(q₀, 0, Z₀) = (q₀, 0Z₀); δ(q₀, 1, Z₀) = (q₀, 1Z₀) | Push the first symbol |
| δ(q₀, 0, 0) = (q₀, 00); δ(q₀, 0, 1) = (q₀, 01); δ(q₀, 1, 0) = (q₀, 10); δ(q₀, 1, 1) = (q₀, 11) | Keep pushing (reading w) |
| δ(q₀, ε, Z₀) = (q₁, Z₀); δ(q₀, ε, 0) = (q₁, 0); δ(q₀, ε, 1) = (q₁, 1) | **Guess the middle** (non-deterministic) |
| δ(q₁, 0, 0) = (q₁, ε); δ(q₁, 1, 1) = (q₁, ε) | Pop a matching symbol (reading wᴿ) |
| δ(q₁, ε, Z₀) = (q₂, Z₀) | Accept |

**Example run for 0110:** push 0, push 1, guess the middle, pop on 1, pop on 0, see Z₀, go to q₂ → **accepted**.

---

### Q29. ⭐ What is a DPDA? Write its conditions. Compare DPDA and NPDA.

A **DPDA** has **at most one** possible move in any configuration. Two conditions:
1. For every q ∈ Q, s ∈ Σ ∪ {ε}, t ∈ Γ: **|δ(q, s, t)| ≤ 1**.
2. If δ(q, ε, t) ≠ ∅, then δ(q, s, t) = ∅ for every s ∈ Σ. (An ε-move and an input move cannot both be possible.)

| | DPDA | NPDA |
|---|---|---|
| Moves | At most one | Several choices |
| Power | **Less** (deterministic CFLs) | **All CFLs** |
| Example | {wcwᴿ} (center marker c) | {wwᴿ} (needs a guess) |
| Use | Parsers (LR parsing) | Theory |

---

### Q30. ⭐ Explain PDA acceptance by final state vs empty stack and their conversion.

- **By final state:** L(P) = {w | (q₀, w, Z₀) ⊢\* (q, ε, α), q ∈ F}. The stack contents at the end do not matter.
- **By empty stack:** N(P) = {w | (q₀, w, Z₀) ⊢\* (q, ε, ε)}. The final state does not matter.

**Empty stack → final state:** add a new start state p₀ and a new bottom marker X₀. The first move is p₀ —ε, X₀/Z₀X₀→ q₀. From **every** state add the move ε, X₀/ε to a new final state R. (Seeing X₀ means the original stack has become empty.)

**Final state → empty stack:** add the same new bottom marker X₀. From every final state add ε-moves to a new "sink" state that **pops everything**, including X₀. The marker X₀ stops the stack from emptying by accident before acceptance.

**Summary:** CFG ⇄ PDA (empty stack) ⇄ PDA (final state). All three are equivalent.

---

### Q31. ⭐⭐ Define Turing Machine formally. 📌 Design a TM for {0ⁿ1ⁿ | n ≥ 1}.

**TM:** a 7-tuple **M = (Q, Σ, Γ, δ, q₀, B, F)**
- Γ: tape symbols, with **Σ ⊆ Γ**
- **B ∈ Γ − Σ**: the blank symbol
- δ: Q × Γ → Q × Γ × {L, R}. δ(q, X) = (p, Y, D) means: go to state p, write Y, move the head in direction D.

**Idea:** replace the leftmost 0 with X, move right to the leftmost 1 and replace it with Y, move back left to the next 0, and repeat. When no 0's remain, check that only Y's are left.

| State | 0 | 1 | X | Y | B |
|---|---|---|---|---|---|
| q₀ | (q₁, X, R) | – | – | (q₃, Y, R) | – |
| q₁ | (q₁, 0, R) | (q₂, Y, L) | – | (q₁, Y, R) | – |
| q₂ | (q₂, 0, L) | – | (q₀, X, R) | (q₂, Y, L) | – |
| q₃ | – | – | – | (q₃, Y, R) | (q₄, B, R) |
| \* q₄ | – | – | – | – | – |

**Instantaneous descriptions for 0011:**
q₀0011 ⊢ Xq₁011 ⊢ X0q₁11 ⊢ Xq₂0Y1 ⊢ q₂X0Y1 ⊢ Xq₀0Y1 ⊢ XXq₁Y1 ⊢ XXYq₁1 ⊢ XXq₂YY ⊢ Xq₂XYY ⊢ XXq₀YY ⊢ XXYq₃Y ⊢ XXYYq₃B ⊢ XXYYq₄B → **Accepted** (q₄ is the final state)

---

### Q32. ⭐⭐ What is the Halting Problem? Why is it undecidable?

**Halting problem:** given a program (Turing machine) M and an input w, decide whether M **halts** on w or runs forever. Turing proposed it in **1936** and proved it is **undecidable**.

**Proof sketch (by contradiction / diagonalization):**
1. Suppose a TM **H(M, w)** exists that always answers "halts" or "loops" correctly.
2. Build a new machine **D(M)**: run H(M, M). If H says "halts", D loops forever. If H says "loops", D halts.
3. Run **D(D)**:
   - If D(D) halts, then H said "loops", so D(D) should loop. Contradiction.
   - If D(D) loops, then H said "halts", so D(D) should halt. Contradiction.
4. So H cannot exist. **The halting problem is undecidable.** ∎

**Significance:** some problems cannot be solved by any algorithm, however powerful the computer. This led to approximation algorithms and heuristics.

---

### Q33. ⭐⭐ Explain P, NP, and the relation between undecidable and NP problems.

- **P:** decision problems that can be **solved** in polynomial time (e.g., sorting, shortest path).
- **NP (Nondeterministic Polynomial):** decision problems whose "yes" answer can be **verified** in polynomial time (e.g., SAT, Hamiltonian cycle, Sudoku).
- **P ⊆ NP.** Whether **P = NP** is the most famous open problem in computer science.
  - If P = NP: every problem that is easy to verify is also easy to solve.
  - If P ≠ NP: some problems are easy to verify but hard to solve.
- **NP-complete:** the hardest problems in NP (SAT, TSP-decision, 3-coloring, Vertex Cover).

**Undecidable vs NP:**

| Undecidable | NP |
|---|---|
| **No algorithm at all** can solve it | An algorithm exists (possibly exponential time) |
| Beyond the reach of computation | Within computation; only efficiency is the question |
| Halting problem | SAT, TSP |

Undecidable problems lie **outside** NP.

---

### Q34. ⭐ Compare FA, PDA, LBA and TM.

| Feature | FA | PDA | LBA | TM |
|---|---|---|---|---|
| Memory | None (states only) | Stack (LIFO) | Tape limited to input length | Infinite tape |
| Head movement | Left to right only | Left to right only | Both directions | Both directions |
| Language | Regular | Context-free | Context-sensitive | Recursively enumerable |
| Tuple | 5 | 7 | 8 (with end markers) | 7 |
| Deterministic = Non-deterministic? | ✅ Yes | ❌ No | Unknown | ✅ Yes |
| Example | (0+1)\*01 | aⁿbⁿ | aⁿbⁿcⁿ | Any computable function |

---

# Part C: Last-Minute Cheat Sheet

### 🔢 Tuples to memorize
| Machine | Tuple | Components |
|---|---|---|
| DFA / NFA | **5** | Q, Σ, δ, q₀, F |
| Mealy / Moore | **6** | Q, Σ, Δ, δ, λ, q₀ (no F) |
| CFG | **4** | V, T, P, S |
| PDA | **7** | Q, Σ, Γ, δ, q₀, Z₀, F |
| TM | **7** | Q, Σ, Γ, δ, q₀, B, F |

### 👤 People and years
- **1936:** Turing (TM, Halting problem); Church (Lambda calculus)
- **1943:** McCulloch & Pitts (finite automata)
- **1950s:** Kleene (regular expressions); **1955:** Mealy & Moore
- **Chomsky:** hierarchy of grammars | **Cook:** SAT is NP-complete

### 📏 DFA minimum-state shortcuts (|Σ| = 2)
| Condition | States |
|---|---|
| Ends with a string of length k | k + 1 |
| Starts with a string of length k | k + 2 (includes dead state) |
| Contains a substring of length k | k + 1 |
| Exactly n occurrences of a symbol | n + 2 |
| At least n occurrences | n + 1 |
| At most n occurrences | n + 2 |
| Count mod k | k |
| \|w\| mod m = 0 and #a mod n = 0 | m × n |

### 🔁 Equivalences and power
- DFA ≡ NFA ≡ ε-NFA ≡ RE (regular languages)
- **DPDA < NPDA** (the only class where non-determinism adds power)
- DTM ≡ NTM ≡ multi-tape TM
- NFA (n states) → DFA (≤ 2ⁿ states)
- Mealy (n states, m outputs) → Moore (≤ m·n + 1 states)

### 🔒 Closure properties
| Operation | Regular | CFL |
|---|---|---|
| Union | ✅ | ✅ |
| Concatenation | ✅ | ✅ |
| Kleene star | ✅ | ✅ |
| Intersection | ✅ | ❌ (✅ with a regular language) |
| Complement | ✅ | ❌ |
| Reversal | ✅ | ✅ |

### ⚖️ Decidable vs undecidable
| Problem | Regular | CFL | TM |
|---|---|---|---|
| Membership | ✅ | ✅ (CYK) | ❌ |
| Emptiness | ✅ | ✅ | ❌ |
| Equivalence | ✅ | ❌ | ❌ |
| Ambiguity | n/a | ❌ | n/a |
| Halting | n/a | n/a | ❌ |

### 🧮 Key formulas
- Arden: **R = Q + RP ⇒ R = QP\*** (P must not contain ε)
- Pumping lemma: **s = xyz, |y| > 0, |xy| ≤ p, xyⁱz ∈ L for all i ≥ 0**
- CNF derivation of length n takes **2n − 1** steps; CYK is **O(n³)**
- Moore output length = **n + 1**; Mealy = **n**
- **∅\* = ε**, ∅R = ∅, ∅ + R = R, εR = R
- (P+Q)\* = (P\*Q\*)\* ≠ P\* + Q\*

### 🎯 Classic non-regular languages (need a PDA or more)
aⁿbⁿ · wwᴿ · palindromes · balanced parentheses · aᵖ (p prime) · a^(n²) · aⁿbⁿcⁿ (not even context-free)

---

> 🍀 **Best of luck for the Bangladesh Bank AD (ICT) exam!** Practice drawing the DFAs in Q4–Q10 and solving Q17 (Arden), Q19 (Pumping Lemma), Q25 (CNF) and Q26 (CYK) by hand. These are the most likely written problems.
