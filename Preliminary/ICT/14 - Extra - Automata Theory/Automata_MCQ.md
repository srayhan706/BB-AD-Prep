# 🧠 Automata Theory: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Not in circular 95/2026 or `wholesyllabus.png`; kept from earlier prep. DFA/NFA, regular expressions, CFG, PDA, Turing machine, decidability
> (Reference texts: John C. Martin *Introduction to Languages and the Theory of Computation*; Hopcroft, Motwani & Ullman)
>
> **How to use:** Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. History & Basics](#a1-history--basics)
  - [A2. Finite Automata (DFA / NFA / ε-NFA)](#a2-finite-automata-dfa--nfa--ε-nfa)
  - [A3. Mealy & Moore Machines](#a3-mealy--moore-machines)
  - [A4. Regular Expressions, Arden, Pumping Lemma](#a4-regular-expressions-arden-pumping-lemma)
  - [A5. CFG, Ambiguity, Simplification, CNF, CYK](#a5-cfg-ambiguity-simplification-cnf-cyk)
  - [A6. Chomsky Hierarchy, PDA, Turing Machine](#a6-chomsky-hierarchy-pda-turing-machine)
  - [A7. Decidability, P & NP](#a7-decidability-p--np)
  - [A8. Previous-Exam Questions: Automata, Discrete Maths and Numerical Methods](#a8-previous-exam-questions-automata-discrete-maths-and-numerical-methods)

---

# Part A: Core MCQs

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

## A8. Previous-Exam Questions: Automata, Discrete Maths and Numerical Methods

From the **49th BCS Computer Science (2025)** paper. Discrete mathematics and numerical methods are **outside the Bangladesh Bank circular**; they are kept here only because the BCS paper tested them. Do these last.

**88.** ⭐ 📜 Which is true for a DFA? *(49th BCS CS 2025)*
- (a) It can have ε-transitions
- (b) It accepts all context-free languages
- (c) It accepts exactly the regular languages
- (d) It can have several transitions on one symbol from a state

<details><summary>Answer</summary>

**(c) It accepts exactly the regular languages:** ε-moves and multiple transitions are NFA features; context-free languages need a PDA.
</details>

**89.** 📜 Pushdown automata are equivalent in power to: *(49th BCS CS 2025)*
- (a) Regular expressions
- (b) Context-free grammars
- (c) Context-sensitive grammars
- (d) Turing machines

<details><summary>Answer</summary>

**(b) Context-free grammars:** PDAs recognise exactly the context-free languages.
</details>

**90.** 📜 A relation R on a set is an **equivalence relation** if it is: *(49th BCS CS 2025)*
- (a) Reflexive and symmetric
- (b) Reflexive and transitive
- (c) Symmetric and transitive
- (d) Reflexive, symmetric and transitive

<details><summary>Answer</summary>

**(d) Reflexive, symmetric and transitive:** All three properties are required by definition.
</details>

**91.** 📜 The **contrapositive** of "If it rains, the home team wins" is: *(49th BCS CS 2025)*
- (a) If the home team wins, it rains
- (b) If the home team does not win, it does not rain
- (c) If it does not rain, the home team does not win
- (d) The home team wins whenever it rains

<details><summary>Answer</summary>

**(b) If the home team does not win, it does not rain:** Contrapositive of p → q is ¬q → ¬p (logically equivalent). (a) is the converse and (c) the inverse.
</details>

**92.** 🧮 📜 The number of binary strings of length 5 is: *(49th BCS CS 2025)*
- (a) 10
- (b) 25
- (c) 32
- (d) 64

<details><summary>Answer</summary>

**(c) 32:** Each position has 2 choices: 2⁵ = 32.
</details>

**93.** 📜 Newton's **backward** interpolation formula works best when the interpolation point is: *(49th BCS CS 2025)*
- (a) Near the beginning of the table
- (b) Near the end of the table
- (c) Between unequally spaced points
- (d) Outside the table

<details><summary>Answer</summary>

**(b) Near the end of the table:** Backward differences start from the last tabulated value; the forward formula is used near the start. Both need equal spacing.
</details>

**94.** 📜 The **bisection** method is used to: *(49th BCS CS 2025)*
- (a) Find eigenvalues
- (b) Solve linear systems
- (c) Find roots of non-linear equations
- (d) Integrate numerically

<details><summary>Answer</summary>

**(c) Find roots of non-linear equations:** It repeatedly halves an interval [a, b] where f(a) and f(b) have opposite signs.
</details>

**95.** 📜 Which is an **iterative** method for linear systems? *(49th BCS CS 2025)*
- (a) Gauss elimination
- (b) Gauss-Seidel
- (c) Cramer's rule
- (d) Matrix inversion

<details><summary>Answer</summary>

**(b) Gauss-Seidel:** Gauss-Seidel refines a guess repeatedly; the others are direct methods.
</details>

**96.** 📜 Which numerical method finds the dominant **eigenvalue** of a matrix? *(49th BCS CS 2025)*
- (a) Gauss elimination
- (b) Power method
- (c) Newton interpolation
- (d) Trapezoidal rule

<details><summary>Answer</summary>

**(b) Power method:** The power method multiplies a vector by the matrix repeatedly until it converges to the dominant eigenvector.
</details>
