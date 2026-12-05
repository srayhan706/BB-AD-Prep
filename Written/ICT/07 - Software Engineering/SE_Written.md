# 🛠️ Software Engineering: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 7):** SDLC Models, Waterfall, Spiral · Agile, Scrum · Requirement Analysis, Software Design · Unit, Integration, System, Acceptance Testing · Black-box vs White-box Testing · Verification vs Validation · Cohesion vs Coupling, UML Diagrams · Design Patterns, Software Maintenance · COCOMO Model
> (Reference texts: Pressman *Software Engineering: A Practitioner's Approach*; Sommerville *Software Engineering*; Rajib Mall *Fundamentals of Software Engineering*; Gamma *et al.* *Design Patterns*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/03 - Software Engineering/SE_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For model comparison questions, give the **diagram, advantages, disadvantages and "when to use"**. For COCOMO, write the formula and the constants table first.

---

### Q1. ⭐⭐⭐ What is SDLC? Explain its phases.

**SDLC (Software Development Life Cycle):** a structured process for planning, creating, testing and deploying software.

| Phase | Activities | Output |
|---|---|---|
| 1. Planning / Feasibility | Scope, cost, schedule; technical, economic, operational, legal feasibility | Feasibility report, project plan |
| 2. Requirement analysis | Gather functional and non-functional requirements (interviews, questionnaires, JAD, observation) | SRS |
| 3. Design | High-level (architecture, modules) and low-level (algorithms, DB schema, interfaces) | SDD, DFD, ER, UML |
| 4. Implementation / Coding | Write code using standards | Source code, unit tests |
| 5. Testing | Unit, integration, system, acceptance | Test reports, defect log |
| 6. Deployment | Install, migrate data, train users | Live system |
| 7. Maintenance | Corrective, adaptive, perfective, preventive | Updated releases |

---

### Q2. ⭐⭐⭐ Compare Waterfall, Spiral and Agile models.

| Point | Waterfall | Spiral | Agile (Scrum) |
|---|---|---|---|
| Approach | Linear, sequential | Iterative, risk-driven | Iterative and incremental |
| Requirements | Fixed up front | Refined each loop | Evolving, welcome change |
| Customer involvement | Start and end | At each loop review | Continuous (Product Owner) |
| Risk handling | Poor (late discovery) | Explicit risk analysis each cycle | Short sprints reduce risk |
| Working software | Only at the end | After prototypes in each loop | Every sprint (1–4 weeks) |
| Documentation | Heavy | Moderate to heavy | Light ("just enough") |
| Cost of change | Very high late | Moderate | Low |
| Best for | Small, stable, well-defined projects; regulated domains | Large, complex, high-risk projects | Projects with changing requirements, fast time-to-market |

**Spiral diagram (one loop):**
```
              Determine objectives │ Identify & resolve risks
              alternatives,        │ (prototype, analysis)
              constraints          │
          ─────────────────────────┼──────────────────────────
              Plan next            │ Develop & verify
              iteration            │ next-level product
```

---

### Q3. ⭐⭐⭐ Explain Scrum: roles, artifacts and events.

```
 Product Backlog ──► Sprint Planning ──► Sprint Backlog ──► [ Sprint 1–4 weeks ]
       ▲                                                     │ Daily Scrum (15 min)
       │                                                     ▼
   Retrospective ◄── Sprint Review ◄── Potentially shippable Increment
```

| Category | Item | Description |
|---|---|---|
| **Roles** | Product Owner | Maximizes product value, owns & orders the backlog |
| | Scrum Master | Coaches the team, removes impediments, facilitates events |
| | Developers | Self-organizing, cross-functional team (typically ≤ 10 people) |
| **Artifacts** | Product Backlog | Ordered list of everything needed (user stories) |
| | Sprint Backlog | Items selected for the sprint + plan |
| | Increment | Done, usable product at sprint end ("Definition of Done") |
| **Events** | Sprint | Time-box of 1–4 weeks |
| | Sprint Planning | What and how for the sprint |
| | Daily Scrum | 15-minute sync |
| | Sprint Review | Demo to stakeholders, adapt backlog |
| | Retrospective | Improve the process |

**User story format:** "As a *bank customer*, I want to *view my last 10 transactions* so that *I can check my spending*." Good stories are **INVEST**: Independent, Negotiable, Valuable, Estimable, Small, Testable.

---

### Q4. ⭐⭐⭐ Differentiate Verification and Validation.

| Point | Verification | Validation |
|---|---|---|
| Question | Are we building the product right? | Are we building the right product? |
| Checks against | Specification / design documents | User needs and expectations |
| Type | Static (no code execution) | Dynamic (code executed) |
| Methods | Reviews, walkthroughs, inspections, desk-checking | Testing: unit to acceptance |
| Timing | Earlier, throughout development | After a build exists |
| Done by | QA team, peers | Testing team, end users |
| Finds | Defects early (cheaper) | Defects that verification missed |

---

### Q5. ⭐⭐⭐ Differentiate Black-box and White-box testing.

| Point | Black-box | White-box |
|---|---|---|
| Knowledge of code | Not needed | Required |
| Also called | Functional / behavioural / closed-box | Structural / glass-box / clear-box |
| Basis | Requirements & specifications | Code structure and logic |
| Techniques | Equivalence partitioning, BVA, decision table, state transition, cause-effect | Statement, branch, condition, path coverage; basis path; loop & data-flow testing |
| Performed by | Testers, end users | Developers |
| Levels | System, acceptance (mostly) | Unit, integration (mostly) |
| Finds | Missing functions, interface errors | Logic errors, unreachable code |

**Grey-box** testing combines both (partial knowledge of internals, e.g. DB schema).

---

### Q6. ⭐⭐ 🧮 Draw the control-flow graph and compute cyclomatic complexity.

```c
int grade(int m) {
1   if (m >= 80)           // decision 1
2       return 'A';
3   else if (m >= 60)      // decision 2
4       return 'B';
5   else if (m >= 40)      // decision 3
6       return 'C';
7   return 'F';
}
```

**CFG nodes:** 1(if m≥80), 2(A), 3(if m≥60), 4(B), 5(if m≥40), 6(C), 7(F), 8(exit)\
**Edges:** 1→2, 1→3, 3→4, 3→5, 5→6, 5→7, 2→8, 4→8, 6→8, 7→8 = **10 edges, 8 nodes**

- V(G) = E − N + 2 = 10 − 8 + 2 = **4**
- V(G) = predicate nodes + 1 = 3 + 1 = **4**

**Independent paths (test cases):**
1. m = 90 → 1-2-8 (A)
2. m = 70 → 1-3-4-8 (B)
3. m = 50 → 1-3-5-6-8 (C)
4. m = 20 → 1-3-5-7-8 (F)

Guideline: V(G) ≤ 10 for maintainable modules (McCabe).

---

### Q7. ⭐⭐⭐ Explain cohesion and coupling with their types.

**Cohesion:** degree to which elements *inside* a module belong together. **Want high.**

| Type (worst → best) | Description |
|---|---|
| Coincidental | Unrelated tasks grouped randomly (e.g. "Utils") |
| Logical | Logically similar tasks, selected by a flag (all I/O routines) |
| Temporal | Tasks executed at the same time (initialization) |
| Procedural | Tasks follow a sequence of control |
| Communicational | Tasks operate on the same data |
| Sequential | Output of one is input of the next |
| **Functional** | All parts contribute to a single well-defined task (e.g. computeInterest) |

**Coupling:** degree of interdependence *between* modules. **Want low.**

| Type (best → worst) | Description |
|---|---|
| **Data** | Pass only needed elementary data as parameters |
| Stamp | Pass a whole data structure, only part used |
| Control | Pass a flag that controls the other's logic |
| External | Share an externally imposed format/protocol/device |
| Common | Share global data |
| Content | One module modifies or relies on another's internals |

**Why it matters:** high cohesion + low coupling → easier understanding, testing, reuse and maintenance; changes have local effect.

---

### Q8. ⭐⭐⭐ 🧮 Explain the COCOMO model and solve a problem.

**COCOMO (Constructive Cost Model)** by Barry Boehm (1981) estimates effort, time and staff from size (KLOC).

**Basic COCOMO:**
- Effort E = a × (KLOC)^b person-months
- Development time D = c × (E)^d months
- Average staff = E / D

| Type | a | b | c | d |
|---|---|---|---|---|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-detached | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 |

**Problem:** estimate effort, time and staff for a 32 KLOC organic project.
- 32^1.05 = e^(1.05 × ln 32) = e^(1.05 × 3.466) = e^3.639 ≈ 38.05
- E = 2.4 × 38.05 ≈ **91.3 PM**
- D = 2.5 × 91.3^0.38: ln 91.3 = 4.514; × 0.38 = 1.715; e^1.715 ≈ 5.56 → D ≈ 2.5 × 5.56 ≈ **13.9 months**
- Staff ≈ 91.3 / 13.9 ≈ **6.6 ≈ 7 persons**
- Productivity = 32,000 / 91.3 ≈ **350 LOC/PM**

**Intermediate COCOMO:** E = a × KLOC^b × **EAF**, where EAF is the product of 15 cost drivers (product, hardware, personnel, project attributes; e.g. RELY, CPLX, ACAP, TOOL). **COCOMO II** uses application composition, early design and post-architecture models with scale factors.

---

### Q9. ⭐⭐ Explain the levels of software testing.

```
  Requirements ───────────────────────► Acceptance testing (customer, UAT, alpha/beta)
     System design ────────────────► System testing (whole system vs SRS)
        Architecture ──────────► Integration testing (interfaces between modules)
           Module design ───► Unit testing (individual functions/classes)
                    \       /
                     Coding
```

| Level | Who | Focus | Approach |
|---|---|---|---|
| Unit | Developer | Single module | White-box, stubs/drivers, JUnit/pytest |
| Integration | Developer/tester | Interfaces & data flow | Big-bang, top-down (stubs), bottom-up (drivers), sandwich |
| System | Independent testers | Complete system: functional + non-functional (performance, security, load, stress, recovery, usability) | Black-box |
| Acceptance | Customer/users | Business requirements, readiness | Alpha (developer site), beta (user site), UAT |

---

### Q10. ⭐⭐ Explain any three design patterns with code.

**(a) Singleton (Creational):** one instance, global access (e.g. DB connection pool, logger).
```java
public class Logger {
    private static volatile Logger instance;
    private Logger() {}
    public static Logger getInstance() {
        if (instance == null) {
            synchronized (Logger.class) {
                if (instance == null) instance = new Logger();   // double-checked locking
            }
        }
        return instance;
    }
}
```

**(b) Factory Method (Creational):** subclasses decide which class to instantiate.
```java
interface Account { void open(); }
class Savings implements Account { public void open() { /* … */ } }
class Current implements Account { public void open() { /* … */ } }
class AccountFactory {
    static Account create(String type) {
        return type.equals("SAVINGS") ? new Savings() : new Current();
    }
}
```

**(c) Observer (Behavioral):** one-to-many dependency; when the subject changes, all observers are notified (e.g. SMS + email alerts on a transaction).
```java
interface Observer { void update(String msg); }
class Account {
    private List<Observer> observers = new ArrayList<>();
    void attach(Observer o) { observers.add(o); }
    void withdraw(double amt) {
        // … debit …
        for (Observer o : observers) o.update("Withdrawn: " + amt);
    }
}
```

Other common ones: **Adapter** (convert interface), **Decorator** (add behaviour dynamically), **Facade** (simple interface to a subsystem), **Proxy** (placeholder controlling access), **Strategy** (interchangeable algorithms), **MVC**.

---

### Q11. ⭐⭐ Explain the types of software maintenance.

| Type | Purpose | Example | Share (approx.) |
|---|---|---|---|
| **Corrective** | Fix discovered faults | Fix interest calculation bug | ~20% |
| **Adaptive** | Adapt to environment changes | Move to new OS, new tax law, new DB version | ~25% |
| **Perfective** | Add/improve features, performance | New report, faster query | ~50% |
| **Preventive** | Improve future maintainability | Refactoring, updating documentation | ~5% |

Maintenance typically accounts for **60–80%** of total lifetime cost. **Lehman's laws**: continuing change, increasing complexity, etc.

---

### Q12. ⭐⭐ Draw a use case diagram for an ATM system.

```
                    ┌──────────────── ATM System ─────────────────┐
                    │                                              │
   ┌──────────┐     │   ( Withdraw Cash ) ──<<include>>──┐         │
   │ Customer │─────┼── ( Check Balance ) ──<<include>>──┼─► (Authenticate PIN)
   │  (actor) │─────┼── ( Transfer Funds ) ─<<include>>──┘         │
   └──────────┘─────┼── ( Change PIN )                             │
                    │        ▲                                     │
                    │        └──<<extend>── ( Print Receipt )      │
                    │                                              │
   ┌──────────┐     │   ( Refill Cash )                            │       ┌──────────┐
   │Technician│─────┼── ( Maintenance )                            │───────│ Bank Host│
   └──────────┘     └──────────────────────────────────────────────┘       └──────────┘
```

- **Actors:** Customer (primary), Technician, Bank host system (secondary).
- **`<<include>>`:** Authenticate PIN is always part of Withdraw / Balance / Transfer.
- **`<<extend>>`:** Print Receipt optionally extends a transaction.

---

### Q13. ⭐ What is requirement engineering? Describe its process.

1. **Feasibility study:** is it technically, economically, operationally feasible?
2. **Elicitation:** interviews, questionnaires, workshops (JAD), observation, prototyping, brainstorming, document analysis.
3. **Analysis:** resolve conflicts, prioritize (MoSCoW: Must, Should, Could, Won't), model (DFD, use cases, ER).
4. **Specification:** write the SRS.
5. **Validation:** reviews, prototyping, test-case generation to check the SRS is correct and complete.
6. **Management:** track changes, traceability matrix.

**Functional vs Non-functional:**

| Functional | Non-functional |
|---|---|
| What the system does | How well it does it (quality attributes) |
| "Customer can transfer money" | "Transfer completes in < 3 s; 99.9% uptime" |
| Verified by functional testing | Verified by performance/security/usability testing |
| Mandatory for the system to work | Constrain the design |

---

### Q14. ⭐⭐ 📜 Draw a class diagram: a token-ring LAN consists of nodes around which packets are sent. Every node has a unique name and refers to its next node. Workstations originate messages; servers and printers are nodes that can receive messages. Packets contain an originator, a destination and content. A LAN is a circular configuration of nodes. *(BB Assistant Programmer 2023 written)*

**Step 1: find classes (nouns):** LAN, Node, Workstation, Server, Printer, Packet.\
**Step 2: attributes and operations:** Node has `name` (unique) and `next`; Packet has `originator`, `destination`, `content`.\
**Step 3: relationships:** Workstation, Server and Printer **are** Nodes (generalisation); each Node **refers to one next Node** (self-association, which makes the ring); a LAN **is composed of** nodes; a Packet **refers to** an originator (Workstation) and a destination (Node).

```
                         +---------------------------+
                         |            LAN            |
                         +---------------------------+
                         | + addNode(n : Node)       |
                         | + send(p : Packet)        |
                         +---------------------------+
                                     ◆ 1
                                     |  consists of (composition)
                                     | 2..*
                         +---------------------------+   next   1
                         |       Node {abstract}     |---------------+
                         +---------------------------+               |
                         | - name : String {unique}  | 1             |
                         | - next : Node             |<--------------+   (self-association)
                         +---------------------------+
                         | + receive(p : Packet)     |
                         | + forward(p : Packet)     |
                         +---------------------------+
                                     △
                 +-------------------+-------------------+
                 |                   |                   |
     +---------------------+ +----------------+ +----------------+
     |     Workstation     | |     Server     | |    Printer     |
     +---------------------+ +----------------+ +----------------+
     | + originate(dest,   | | + receive(p)   | | + receive(p)   |
     |   content) : Packet | |                | | + print()      |
     +---------------------+ +----------------+ +----------------+
                |  1 originator                         ^
                |                                       | 1 destination (any Node)
                v  0..*                                 |
     +---------------------------------------------------------+
     |                         Packet                          |
     +---------------------------------------------------------+
     | - originator : Workstation                              |
     | - destination : Node                                    |
     | - content : String                                      |
     +---------------------------------------------------------+
```

**Notation used:** △ = generalisation (inheritance) · ◆ = composition · plain line = association · `-` private, `+` public · multiplicities `1`, `0..*`, `2..*`.

**Design notes:** Node is abstract because every concrete node is one of the three kinds. Only Workstation has `originate()`, matching "workstations are originators". `forward()` passes a packet to `next` until it reaches its destination, which models the circular token-ring flow.

---

# Part C: Last-Minute Cheat Sheet

- **SDLC:** Planning → Requirements → Design → Coding → Testing → Deployment → Maintenance.
- **Waterfall** (Royce 1970): linear, stable requirements. **V-model:** each dev phase ↔ test phase. **Spiral** (Boehm 1986): risk-driven, 4 quadrants. **Prototype:** unclear requirements. **Incremental:** release in pieces. **RAD:** 60–90 days, reusable components.
- **Agile Manifesto (2001):** Individuals & interactions > processes & tools; Working software > documentation; Customer collaboration > contract negotiation; Responding to change > following a plan. 12 principles.
- **Scrum:** roles (PO, SM, Developers); artifacts (Product Backlog, Sprint Backlog, Increment); events (Sprint, Planning, Daily Scrum 15 min, Review, Retrospective).
- **XP:** pair programming, TDD, CI, refactoring. **Kanban:** WIP limits.
- **CMMI levels:** Initial, Managed, Defined, Quantitatively Managed, Optimizing.
- **Requirements:** functional (what) vs non-functional (how well). SRS = IEEE 830.
- **Cohesion (worst → best):** Coincidental, Logical, Temporal, Procedural, Communicational, Sequential, Functional.
- **Coupling (best → worst):** Data, Stamp, Control, External, Common, Content.
- **UML (14):** structural 7 (class, object, component, deployment, package, composite structure, profile); behavioural 7 (use case, activity, state, sequence, communication, timing, interaction overview).
- **Class diagram arrows:** ◆ composition, ◇ aggregation, ▷ generalization, dashed ▷ realization, dashed → dependency.
- **Use case:** include = always, extend = optional.
- **DFD level 0** = context diagram.
- **V&V:** Verification = built right (static); Validation = right product (dynamic).
- **Black-box:** EP, BVA, decision table, state transition. **White-box:** statement, branch, path, basis path.
- **BVA for [a, b]:** a−1, a, a+1, b−1, b, b+1.
- **Cyclomatic complexity:** E − N + 2P = predicates + 1 = regions.
- **Levels:** Unit → Integration (top-down uses stubs, bottom-up uses drivers) → System → Acceptance (alpha at developer, beta at user).
- **Regression** = retest after changes. **Smoke** = build check. **Stress** = beyond limits.
- **Error → Fault → Failure.**
- **GoF:** 23 patterns: Creational (Singleton, Factory Method, Abstract Factory, Builder, Prototype), Structural (Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy), Behavioral (Observer, Strategy, Command, Iterator, State, Template Method, …).
- **Maintenance:** Corrective (bugs), Adaptive (environment), Perfective (features, ~50%), Preventive (refactor).
- **Reverse engineering** = code → design. **Refactoring** = restructure without changing behaviour.
- **COCOMO (Boehm 1981):** E = a·KLOC^b, D = 2.5·E^d. Organic (2.4, 1.05, 0.38), Semi-detached (3.0, 1.12, 0.35), Embedded (3.6, 1.20, 0.32).
- **Function points:** EI, EO, EQ, ILF, EIF + 14 adjustment factors.
- **PERT:** te = (O + 4M + P) / 6. **Critical path** = longest path, zero slack.
