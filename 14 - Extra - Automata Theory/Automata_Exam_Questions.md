# 🧠 Automata Theory: Question Bank for Bangladesh Bank AD (ICT)

> **Source:** *CSE 3204: Formal Language, Automata and Computability* (MMK@CSEDU slides, 114 pages)
> **Covers:** Basics → DFA/NFA/ε-NFA → Subset Construction → Minimization → Mealy/Moore → Regular Expressions → Arden's Theorem → Pumping Lemma → CFG → Simplification → CNF → CYK → Chomsky Hierarchy → PDA → Turing Machine → Undecidability & P vs NP
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written bank with full model answers. Part C is a one-page cheat sheet for the night before the exam.
>
> ⭐ = very frequently asked  |  📌 = taken directly from your slide examples

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a--mcq-preliminary)
  - [A1. History & Basics](#a1-history--basics)
  - [A2. Finite Automata (DFA / NFA / ε-NFA)](#a2-finite-automata-dfa--nfa--ε-nfa)
  - [A3. Mealy & Moore Machines](#a3-mealy--moore-machines)
  - [A4. Regular Expressions, Arden, Pumping Lemma](#a4-regular-expressions-arden-pumping-lemma)
  - [A5. CFG, Ambiguity, Simplification, CNF, CYK](#a5-cfg-ambiguity-simplification-cnf-cyk)
  - [A6. Chomsky Hierarchy, PDA, Turing Machine](#a6-chomsky-hierarchy-pda-turing-machine)
  - [A7. Decidability, P & NP](#a7-decidability-p--np)
- [Part B: Written Questions with Model Answers](#part-b--written-questions-with-model-answers)
- [Part C: Last-Minute Cheat Sheet](#part-c--last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. History & Basics

**1.** ⭐ Who first described finite automata (1943)?
- (a) Alan Turing
- (b) Stephen Kleene
- (c) Warren McCulloch & Walter Pitts
- (d) Mealy & Moore

<details><summary>Answer</summary>

**(c) McCulloch & Pitts**, two neurophysiologists, in 1943.
</details>

**2.** Who introduced **regular expressions** and regular sets?
- (a) Noam Chomsky
- (b) Stephen Kleene
- (c) Alonzo Church
- (d) John Backus

<details><summary>Answer</summary>

**(b) Stephen Kleene.** This is why `*` is called the **Kleene star**.
</details>

**3.** Lambda Calculus was introduced by:
- (a) Alan Turing
- (b) Alonzo Church
- (c) E.F. Moore
- (d) Kleene

<details><summary>Answer</summary>

**(b) Alonzo Church.** It influenced Lisp, Haskell and Scala.
</details>

**4.** ⭐ Which statement about the **Church–Turing Thesis** is TRUE?
- (a) It has been formally proven
- (b) It says every function computable by an algorithm can be computed by a Turing Machine
- (c) It says P = NP
- (d) It applies only to finite automata

<details><summary>Answer</summary>

**(b).** It is a hypothesis. It is widely accepted but **cannot be formally proven**.
</details>

**5.** Mealy and Moore generalized the theory of automata in the year:
- (a) 1936
- (b) 1943
- (c) 1955
- (d) 1971

<details><summary>Answer</summary>

**(c) 1955**
</details>

**6.** An **alphabet** is:
- (a) An infinite set of symbols
- (b) A finite, non-empty set of symbols
- (c) A set of strings
- (d) A set of languages

<details><summary>Answer</summary>

**(b)** A finite set of symbols, denoted **Σ**.
</details>

**7.** ⭐ If Σ = {a, b}, how many strings are in Σ³?
- (a) 3
- (b) 6
- (c) 8
- (d) 9

<details><summary>Answer</summary>

**(c) 8.** |Σᵏ| = |Σ|ᵏ = 2³ = 8.
</details>

**8.** Σ⁰ equals:
- (a) ∅
- (b) {ε}
- (c) Σ
- (d) {0}

<details><summary>Answer</summary>

**(b) {ε}.** It is the set containing only the empty string. Note: ∅ ≠ {ε}.
</details>

**9.** 📌 If ω = abd, then ω⁰ and ωᴿ are:
- (a) abd, abd
- (b) ε, dba
- (c) ∅, dba
- (d) ε, abd

<details><summary>Answer</summary>

**(b) ω⁰ = ε, ωᴿ = dba**
</details>

**10.** ⭐ How many **prefixes** (including ε and the string itself) does a string of length *n* have?
- (a) n
- (b) n + 1
- (c) 2ⁿ
- (d) n(n+1)/2

<details><summary>Answer</summary>

**(b) n + 1.** The number of **proper** prefixes (non-empty and not the whole string, per your slide) is **n − 1**.
</details>

**11.** The maximum number of **non-empty substrings** of a string of length n is:
- (a) n²
- (b) n(n+1)/2
- (c) 2ⁿ
- (d) n!

<details><summary>Answer</summary>

**(b) n(n+1)/2.** Add 1 if ε is counted.
</details>

**12.** In automata theory, a **"problem"** is formally:
- (a) Writing a program
- (b) Deciding whether a given string is a member of a particular language
- (c) Sorting strings
- (d) Counting states

<details><summary>Answer</summary>

**(b)** This is the language-membership formulation.
</details>

---

## A2. Finite Automata (DFA / NFA / ε-NFA)

**13.** ⭐ A DFA is formally defined as a:
- (a) 4-tuple
- (b) 5-tuple
- (c) 6-tuple
- (d) 7-tuple

<details><summary>Answer</summary>

**(b) 5-tuple (Q, Σ, δ, q₀, F)**
</details>

**14.** ⭐ The transition function of a DFA is:
- (a) δ: Q × Σ → 2^Q
- (b) δ: Q × Σ → Q
- (c) δ: Q × (Σ ∪ {ε}) → 2^Q
- (d) δ: Q → Σ

<details><summary>Answer</summary>

**(b) Q × Σ → Q.** NFA: Q × Σ → 2^Q. ε-NFA: Q × (Σ∪{ε}) → 2^Q.
</details>

**15.** How many initial states and final states can a DFA have?
- (a) One initial, exactly one final
- (b) One initial, zero or more final
- (c) Many initial, many final
- (d) Zero initial, one final

<details><summary>Answer</summary>

**(b)** Exactly **one** start state and **zero or more** final states.
</details>

**16.** ⭐ According to the slide, the **only difference** between a DFA and an NFA is:
- (a) Number of states
- (b) The type of value δ returns
- (c) The alphabet
- (d) Number of final states

<details><summary>Answer</summary>

**(b)** A DFA's δ returns a **single state**. An NFA's δ returns a **set of states**.
</details>

**17.** ⭐ Which is TRUE about the power of DFA and NFA?
- (a) NFA is more powerful than DFA
- (b) DFA is more powerful than NFA
- (c) Both accept exactly the regular languages
- (d) NFA accepts context-free languages

<details><summary>Answer</summary>

**(c)** DFA ≡ NFA ≡ ε-NFA ≡ Regular Expression. All describe the regular languages.
</details>

**18.** ⭐ An NFA with *n* states can be converted to a DFA with at most:
- (a) n states
- (b) 2n states
- (c) n² states
- (d) 2ⁿ states

<details><summary>Answer</summary>

**(d) 2ⁿ** (Subset Construction). Each DFA state is a subset of the NFA states.
</details>

**19.** The algorithm used to convert an NFA/ε-NFA to a DFA is:
- (a) Table-filling algorithm
- (b) Subset construction algorithm
- (c) CYK algorithm
- (d) Arden's theorem

<details><summary>Answer</summary>

**(b) Subset construction** (also called Powerset construction)
</details>

**20.** ⭐ ε-closure(T) is:
- (a) The set of states reachable from T on input ε only, excluding T
- (b) T plus all states reachable from any state in T using only ε-transitions
- (c) States reachable on any input
- (d) The set of final states

<details><summary>Answer</summary>

**(b).** The ε-closure of a state **always contains the state itself**.
</details>

**21.** A **dead (trap) state** in a DFA is:
- (a) The start state
- (b) A non-accepting state from which no accepting state can be reached
- (c) A final state with a self-loop
- (d) An unreachable state

<details><summary>Answer</summary>

**(b)**
</details>

**22.** ⭐ Minimum number of states in a DFA accepting binary strings with an **odd number of 0's** (any number of 1's):
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(b) 2.** The states are Even and Odd. Odd is the final state.
</details>

**23.** ⭐ Minimum states of a DFA accepting strings with **even number of 0's AND even number of 1's**:
- (a) 2
- (b) 3
- (c) 4
- (d) 8

<details><summary>Answer</summary>

**(c) 4:** (E,E), (E,O), (O,E), (O,O). Only (E,E) is final.
</details>

**24.** ⭐ Minimum states of a DFA over {0,1} accepting strings **ending with 011**:
- (a) 3
- (b) 4
- (c) 5
- (d) 6

<details><summary>Answer</summary>

**(b) 4.** Rule: "ends with a string of length k" needs **k + 1** states.
</details>

**25.** Minimum states of a DFA over {a,b} accepting strings that **start with baba**:
- (a) 4
- (b) 5
- (c) 6
- (d) 7

<details><summary>Answer</summary>

**(c) 6.** That is 5 states for progress (k + 1) plus 1 **dead state**. Rule: "starts with a string of length k" needs **k + 2** states.
</details>

**26.** Minimum states of a DFA over {a,b} accepting strings with **exactly two b's**:
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(c) 4.** States for 0, 1 and 2 b's, plus a dead state. "Exactly n" needs **n + 2** states. "At least n" needs **n + 1** states.
</details>

**27.** A DFA accepting binary numbers whose value is **divisible by 3** (i.e., n mod 3 = 0) needs minimum:
- (a) 2
- (b) 3
- (c) 4
- (d) 6

<details><summary>Answer</summary>

**(b) 3.** The states are remainders 0, 1, 2. "mod k" needs **k** states.
</details>

**28.** ⭐ The extended transition function δ̂(q, ε) equals:
- (a) ∅
- (b) q
- (c) q₀
- (d) F

<details><summary>Answer</summary>

**(b) q** (basis). Induction: δ̂(q, xa) = δ(δ̂(q, x), a).
</details>

**29.** Which method is used for **DFA minimization** and **equivalence testing** in the slides?
- (a) Subset construction
- (b) Table-filling (Myhill–Nerode) method
- (c) Arden's method
- (d) CYK

<details><summary>Answer</summary>

**(b) Table-filling method**
</details>

**30.** 📌 In the slide's minimization example (8 states A–H), which pairs were merged?
- (a) {A,B}, {C,D}, {E,F}
- (b) {A,E}, {B,H}, {D,F}
- (c) {A,C}, {B,G}
- (d) No merging was possible

<details><summary>Answer</summary>

**(b) {A,E}, {B,H}, {D,F}.** The minimized DFA has **5 states**: [A,E], [B,H], [D,F], C, G.
</details>

**31.** ⭐ Which of the following is **NOT** an application of finite automata?
- (a) Lexical analyzer of a compiler
- (b) Text search / pattern matching
- (c) Checking balanced parentheses of arbitrary depth
- (d) Vending machine / traffic light controller

<details><summary>Answer</summary>

**(c).** Balanced parentheses need a **stack** (PDA), because an FA has no memory beyond its states.
</details>

---

## A3. Mealy & Moore Machines

**32.** ⭐ Mealy and Moore machines are each a:
- (a) 5-tuple
- (b) 6-tuple
- (c) 7-tuple
- (d) 4-tuple

<details><summary>Answer</summary>

**(b) 6-tuple (Q, Σ, Δ, δ, λ, q₀)**. They have **no final states**.
</details>

**33.** ⭐ In a **Moore** machine, the output function λ is:
- (a) λ: Q × Σ → Δ
- (b) λ: Q → Δ
- (c) λ: Σ → Δ
- (d) λ: Δ → Q

<details><summary>Answer</summary>

**(b) Q → Δ.** The output depends on the **state only**. For a Mealy machine, λ: **Q × Σ → Δ** (state and input).
</details>

**34.** ⭐ For an input string of length *n*, the output length of Moore and Mealy machines is:
- (a) n, n
- (b) n+1, n
- (c) n, n+1
- (d) n+1, n+1

<details><summary>Answer</summary>

**(b) Moore = n + 1, Mealy = n.** A Moore machine also outputs for the start state.
</details>

**35.** 📌 Using the slide's Moore machine (A→7, B→8, C→7, D→9, E→8), the output for input **yyxzzy** starting at A is:
- (a) 777897
- (b) 7778978
- (c) 778978
- (d) 7789788

<details><summary>Answer</summary>

**(b) 7778978.** The path is A→A→A→B→D→C→E. There are 7 outputs for 6 inputs.
</details>

**36.** 📌 For the slide's Mealy machine with input **bbcacb** from A, the output is:
- (a) 110b01
- (b) 1101b0
- (c) 011b01
- (d) 110b0

<details><summary>Answer</summary>

**(a) 110b01.** The path is A→E→A→D→A→D→F.
</details>

**37.** Converting a Mealy machine with *n* states and *m* output symbols to a Moore machine may need up to:
- (a) n states
- (b) m states
- (c) m × n states (+1)
- (d) 2ⁿ states

<details><summary>Answer</summary>

**(c) m × n**, plus possibly one extra (dummy) start state. A state is split for each different output on its incoming edges.
</details>

**38.** Which machine is generally faster to react to input changes and needs fewer states?
- (a) Moore
- (b) Mealy
- (c) Both same
- (d) DFA

<details><summary>Answer</summary>

**(b) Mealy.** Its output responds immediately to input. Moore is synchronous and more stable.
</details>

---

## A4. Regular Expressions, Arden, Pumping Lemma

**39.** ⭐ ∅* equals:
- (a) ∅
- (b) ε
- (c) Σ*
- (d) Undefined

<details><summary>Answer</summary>

**(b) ε** (Identity I₄: ε* = ε and ∅* = ε)
</details>

**40.** ⭐ ∅R = ?
- (a) R
- (b) ε
- (c) ∅
- (d) R*

<details><summary>Answer</summary>

**(c) ∅** (I₂). But **∅ + R = R** (I₁) and **εR = R** (I₃).
</details>

**41.** ⭐ Which identity is correct?
- (a) (P + Q)* = P* + Q*
- (b) (P + Q)* = (P*Q*)*
- (c) (PQ)* = P*Q*
- (d) R*R* = R

<details><summary>Answer</summary>

**(b)** I₁₁: (P+Q)* = (P*Q*)* = (P* + Q*)*. Options (a) and (c) are common traps and are false.
</details>

**42.** (PQ)*P equals:
- (a) P(QP)*
- (b) (QP)*Q
- (c) P*Q*
- (d) PQ*

<details><summary>Answer</summary>

**(a) P(QP)*** (I₁₀)
</details>

**43.** ε + RR* equals:
- (a) R
- (b) R⁺
- (c) R*
- (d) ε

<details><summary>Answer</summary>

**(c) R*** (I₉). Also **RR* = R*R = R⁺**.
</details>

**44.** 📌 The RE for all binary strings **ending in 00** is:
- (a) 00(0+1)*
- (b) (0+1)*00
- (c) (00)*
- (d) 0*0*

<details><summary>Answer</summary>

**(b) (0+1)*00**
</details>

**45.** 📌 The RE for binary strings **beginning with 0 and ending with 1** is:
- (a) 0(0+1)*1
- (b) (0+1)*01
- (c) 01*
- (d) 0*1*

<details><summary>Answer</summary>

**(a) 0(0+1)*1**
</details>

**46.** 📌 The language {ε, 11, 1111, 111111, …} is denoted by:
- (a) 1*
- (b) (11)*
- (c) 11*
- (d) (1+11)*

<details><summary>Answer</summary>

**(b) (11)*.** Even number of 1's, including zero.
</details>

**47.** ⭐ RE for strings over {a,b} containing **at least one a**:
- (a) a*
- (b) (a+b)*a(a+b)*
- (c) a(a+b)
- (d) b*a

<details><summary>Answer</summary>

**(b)** Also equal to **b\*a(a+b)\***
</details>

**48.** The RE (0+1)*(00+11)(0+1)* (slide example) accepts strings that:
- (a) End in 00 or 11
- (b) Contain 00 or 11 as a substring
- (c) Have even length
- (d) Start with 00 or 11

<details><summary>Answer</summary>

**(b)** The string must contain two consecutive equal symbols somewhere.
</details>

**49.** ⭐ **Arden's theorem:** If P does not contain ε, then R = Q + RP has the unique solution:
- (a) R = PQ*
- (b) R = QP*
- (c) R = P*Q
- (d) R = Q*P

<details><summary>Answer</summary>

**(b) R = QP*.** The condition "**P must not contain ε**" is essential for uniqueness.
</details>

**50.** Arden's theorem is mainly used to:
- (a) Convert RE to FA
- (b) Convert FA to RE
- (c) Minimize DFA
- (d) Convert CFG to CNF

<details><summary>Answer</summary>

**(b) Convert FA to RE**
</details>

**51.** ⭐ The **Pumping Lemma** for regular languages is used to prove that a language is:
- (a) Regular
- (b) Not regular
- (c) Context-free
- (d) Decidable

<details><summary>Answer</summary>

**(b) Not regular.** The converse does not hold. Satisfying the lemma does **not** prove regularity.
</details>

**52.** In the Pumping Lemma (s = xyz), which condition is NOT part of it?
- (a) |y| > 0
- (b) |xy| ≤ p
- (c) xyⁱz ∈ L for all i ≥ 0
- (d) |z| > 0

<details><summary>Answer</summary>

**(d)** z **can** be empty. The three conditions are: xyⁱz ∈ L for all i ≥ 0, |y| > 0, and |xy| ≤ p.
</details>

**53.** The Pumping Lemma is based on which principle?
- (a) Induction
- (b) Pigeonhole principle
- (c) Diagonalization
- (d) Recursion

<details><summary>Answer</summary>

**(b) Pigeonhole.** A long string must revisit some state, which creates a loop.
</details>

**54.** ⭐ Which of these languages is **NOT regular**?
- (a) {aⁿ | n ≥ 0}
- (b) {aⁿbⁿ | n ≥ 0}
- (c) {aᵐbⁿ | m, n ≥ 0}
- (d) Strings with even number of a's

<details><summary>Answer</summary>

**(b) aⁿbⁿ.** It needs counting, which requires unbounded memory. The other three are regular. Option (c) is just a\*b\*.
</details>

**55.** ⭐ Regular languages are **NOT** closed under which operation?
- (a) Union
- (b) Complement
- (c) Intersection
- (d) None; they are closed under all of these

<details><summary>Answer</summary>

**(d)** Regular languages are closed under union, intersection, complement, concatenation, Kleene star, reversal, difference and homomorphism.
</details>

---

## A5. CFG, Ambiguity, Simplification, CNF, CYK

**56.** ⭐ A Context-Free Grammar is a:
- (a) 3-tuple
- (b) 4-tuple (V, T, P, S)
- (c) 5-tuple
- (d) 7-tuple

<details><summary>Answer</summary>

**(b) G = (V, T, P, S).** Productions have the form A → α, where A ∈ V and α ∈ (V ∪ T)*.
</details>

**57.** 📌 The grammar P → ε | 0 | 1 | 0P0 | 1P1 generates:
- (a) All binary strings
- (b) Binary palindromes
- (c) 0ⁿ1ⁿ
- (d) Strings of even length

<details><summary>Answer</summary>

**(b) Palindromes over {0,1}**
</details>

**58.** ⭐ A grammar is **ambiguous** if some string has:
- (a) More than one parse tree, or more than one leftmost derivation
- (b) Exactly one parse tree
- (c) No derivation
- (d) Both a leftmost and a rightmost derivation

<details><summary>Answer</summary>

**(a).** Every string has both a leftmost and a rightmost derivation, so (d) is a trap. Ambiguity means **two different parse trees**, or equivalently two different leftmost (or rightmost) derivations.
</details>

**59.** 📌 Is E → E + E | E * E | (E) | x | y | z ambiguous?
- (a) Yes
- (b) No
- (c) Only for *
- (d) Cannot be determined

<details><summary>Answer</summary>

**(a) Yes.** "x + y + z" has two parse trees: (x+y)+z and x+(y+z).
</details>

**60.** Which step is NOT part of simplifying (reducing) a CFG?
- (a) Remove useless symbols
- (b) Remove ε-productions
- (c) Remove unit productions
- (d) Remove all terminals

<details><summary>Answer</summary>

**(d)**
</details>

**61.** A **useless** symbol is one that is:
- (a) Non-generating or non-reachable
- (b) A terminal
- (c) The start symbol
- (d) Nullable

<details><summary>Answer</summary>

**(a).** A useful symbol must be both generating (it derives a terminal string) **and** reachable from S.
</details>

**62.** A → B (one variable on the RHS) is called a:
- (a) Null production
- (b) Unit production
- (c) Terminal production
- (d) Recursive production

<details><summary>Answer</summary>

**(b) Unit production**
</details>

**63.** ⭐ Which production is **valid** in Chomsky Normal Form?
- (a) A → aB
- (b) A → BCD
- (c) A → BC
- (d) A → B

<details><summary>Answer</summary>

**(c) A → BC.** The CNF forms are **A → BC**, **A → a**, and S → ε only if needed.
</details>

**64.** ⭐ In CNF, the derivation of a string of length *n* (n ≥ 1) takes exactly:
- (a) n steps
- (b) 2n steps
- (c) 2n − 1 steps
- (d) n² steps

<details><summary>Answer</summary>

**(c) 2n − 1 steps.** That is n − 1 uses of A → BC plus n uses of A → a. The parse tree is a **binary tree**.
</details>

**65.** ⭐ The correct **order** of steps before converting to CNF (as per slide):
- (a) Remove unit → Remove ε → Remove useless
- (b) Remove ε → Remove unit → Remove useless
- (c) Remove useless → Remove unit → Remove ε
- (d) Any order

<details><summary>Answer</summary>

**(b) Remove ε-productions → Remove unit productions → Remove useless symbols → Convert to CNF**
</details>

**66.** ⭐ The **CYK algorithm** is used for:
- (a) Minimizing DFA
- (b) Deciding membership of a string in a CFL (grammar in CNF)
- (c) Converting NFA to DFA
- (d) Proving non-regularity

<details><summary>Answer</summary>

**(b).** It uses **dynamic programming** and needs the grammar in **CNF**. Time complexity is **O(n³)**.
</details>

**67.** CYK stands for:
- (a) Cook-Yang-Knuth
- (b) Cocke-Younger-Kasami
- (c) Chomsky-Younger-Kleene
- (d) Church-Young-Kasami

<details><summary>Answer</summary>

**(b) Cocke–Younger–Kasami**
</details>

**68.** Context-free languages are **NOT** closed under:
- (a) Union
- (b) Concatenation
- (c) Kleene star
- (d) Intersection and complement

<details><summary>Answer</summary>

**(d).** Note that **CFL ∩ Regular = CFL**.
</details>

---

## A6. Chomsky Hierarchy, PDA, Turing Machine

**69.** ⭐⭐ Match the Chomsky hierarchy (very common):

| Type | Grammar | Language | Machine |
|---|---|---|---|
| 0 | Unrestricted | Recursively Enumerable | ? |
| 1 | Context-Sensitive | Context-Sensitive | ? |
| 2 | Context-Free | Context-Free | ? |
| 3 | Regular | Regular | ? |

<details><summary>Answer</summary>

| Type | Machine |
|---|---|
| 0 | **Turing Machine** |
| 1 | **Linear Bounded Automaton (LBA)** |
| 2 | **Pushdown Automaton (PDA)** |
| 3 | **Finite Automaton (FA)** |

Inclusion: Regular ⊂ CFL ⊂ CSL ⊂ REL
</details>

**70.** ⭐ The machine that accepts Context-Sensitive Languages is:
- (a) PDA
- (b) FA
- (c) Linear Bounded Automaton
- (d) Mealy machine

<details><summary>Answer</summary>

**(c) LBA**
</details>

**71.** ⭐ A PDA is a:
- (a) 5-tuple
- (b) 6-tuple
- (c) 7-tuple
- (d) 4-tuple

<details><summary>Answer</summary>

**(c) 7-tuple (Q, Σ, Γ, δ, q₀, Z₀, F).** Γ is the stack alphabet and Z₀ is the initial stack symbol.
</details>

**72.** In a PDA move δ(q, a, X) = (p, γ), if γ = ε then:
- (a) X is pushed
- (b) The stack is popped
- (c) The stack is unchanged
- (d) The machine halts

<details><summary>Answer</summary>

**(b) Pop.** If γ = X, the stack is unchanged. If γ = YZ, X is replaced by Z and then Y is pushed on top.
</details>

**73.** ⭐ Which data structure gives a PDA more power than an FA?
- (a) Queue
- (b) Stack
- (c) Tape
- (d) Array

<details><summary>Answer</summary>

**(b) Stack (LIFO)**
</details>

**74.** ⭐ Which is TRUE?
- (a) DPDA and NPDA are equivalent
- (b) NPDA is more powerful than DPDA
- (c) DPDA is more powerful than NPDA
- (d) DFA is more powerful than NFA

<details><summary>Answer</summary>

**(b).** For example, {wwᴿ} is accepted by an NPDA but **not by any DPDA**. Compare: DFA ≡ NFA, and DTM ≡ NTM.
</details>

**75.** 📌 The language L = {wwᴿ | w ∈ (0+1)*} is accepted by:
- (a) DFA
- (b) DPDA
- (c) Non-deterministic PDA
- (d) Not accepted by any PDA

<details><summary>Answer</summary>

**(c) NPDA.** It must "guess" the middle of the string.
</details>

**76.** For a non-deterministic PDA, acceptance by final state and acceptance by empty stack are:
- (a) Not equivalent
- (b) Equivalent
- (c) Empty stack is more powerful
- (d) Final state is less powerful

<details><summary>Answer</summary>

**(b) Equivalent.** Each can be converted to the other. CFG ⇄ PDA (empty stack) ⇄ PDA (final state).
</details>

**77.** ⭐ A Turing Machine is a:
- (a) 5-tuple
- (b) 6-tuple
- (c) 7-tuple (Q, Σ, Γ, δ, q₀, B, F)
- (d) 8-tuple

<details><summary>Answer</summary>

**(c) 7-tuple.** δ: Q × Γ → Q × Γ × {L, R}
</details>

**78.** In a Turing Machine, the blank symbol B belongs to:
- (a) Σ only
- (b) Γ but not Σ
- (c) Both Σ and Γ
- (d) Neither

<details><summary>Answer</summary>

**(b) B ∈ Γ, B ∉ Σ.** Also Σ ⊆ Γ.
</details>

**79.** ⭐ Which is the most powerful model of computation?
- (a) DFA
- (b) PDA
- (c) LBA
- (d) Turing Machine

<details><summary>Answer</summary>

**(d) Turing Machine.** It models a general-purpose computer.
</details>

**80.** 📌 The slide's Turing machine (states q₀–q₄, symbols X, Y) accepts:
- (a) {0ⁿ1ⁿ | n ≥ 1}
- (b) {wwᴿ}
- (c) {0ⁿ1ⁿ2ⁿ}
- (d) All binary strings

<details><summary>Answer</summary>

**(a) {0ⁿ1ⁿ | n ≥ 1}.** It marks a 0 as X, then finds and marks the matching 1 as Y, and repeats.
</details>

**81.** {aⁿbⁿcⁿ | n ≥ 1} is:
- (a) Regular
- (b) Context-free, not regular
- (c) Context-sensitive, not context-free
- (d) Not recursively enumerable

<details><summary>Answer</summary>

**(c) Context-sensitive.** A single stack cannot match three counts.
</details>

---

## A7. Decidability, P & NP

**82.** ⭐⭐ The **Halting Problem** is:
- (a) Decidable
- (b) Undecidable
- (c) In P
- (d) NP-complete

<details><summary>Answer</summary>

**(b) Undecidable.** It was proved by Alan Turing in **1936**.
</details>

**83.** An undecidable problem is one that:
- (a) Takes exponential time
- (b) Cannot be solved by any Turing machine (no algorithm always halts with the correct answer)
- (c) Is in NP
- (d) Has no input

<details><summary>Answer</summary>

**(b)**
</details>

**84.** ⭐ NP is the class of decision problems whose "yes" instance can be:
- (a) Solved in polynomial time
- (b) Verified in polynomial time
- (c) Never solved
- (d) Solved in exponential time only

<details><summary>Answer</summary>

**(b) Verified in polynomial time.** NP stands for **Nondeterministic Polynomial**.
</details>

**85.** If P = NP were proved, it would mean:
- (a) Every problem that can be verified efficiently can also be solved efficiently
- (b) The Halting problem becomes decidable
- (c) All problems are undecidable
- (d) Nothing changes

<details><summary>Answer</summary>

**(a).** It would **not** make undecidable problems decidable. Undecidable problems lie outside NP entirely.
</details>

**86.** Which of the following is **decidable**?
- (a) Halting problem
- (b) Whether a CFG is ambiguous
- (c) Whether a string w belongs to a CFL
- (d) Whether two CFGs generate the same language

<details><summary>Answer</summary>

**(c) Membership in a CFL.** It is decided by the CYK algorithm. The other three are undecidable.
</details>

**87.** Which is the first known NP-complete problem (Cook's theorem)?
- (a) Travelling Salesman
- (b) SAT (Boolean satisfiability)
- (c) Sorting
- (d) Shortest path

<details><summary>Answer</summary>

**(b) SAT**
</details>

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
