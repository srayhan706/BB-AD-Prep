# 🛠️ Software Engineering: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 7):** SDLC Models, Waterfall, Spiral · Agile, Scrum · Requirement Analysis, Software Design · Unit, Integration, System, Acceptance Testing · Black-box vs White-box Testing · Verification vs Validation · Cohesion vs Coupling, UML Diagrams · Design Patterns, Software Maintenance · COCOMO Model
> (Reference texts: Pressman *Software Engineering: A Practitioner's Approach*; Sommerville *Software Engineering*; Rajib Mall *Fundamentals of Software Engineering*; Gamma *et al.* *Design Patterns*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. SDLC and Process Models](#a1-sdlc-and-process-models)
  - [A2. Agile and Scrum](#a2-agile-and-scrum)
  - [A3. Requirements and Design (Cohesion, Coupling, UML)](#a3-requirements-and-design-cohesion-coupling-uml)
  - [A4. Testing, Verification and Validation](#a4-testing-verification-and-validation)
  - [A5. Design Patterns, Maintenance, Metrics, COCOMO](#a5-design-patterns-maintenance-metrics-cocomo)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. SDLC and Process Models

**1.** ⭐ The correct order of the classical Waterfall phases is:
- (a) Design → Requirements → Coding → Testing → Maintenance
- (b) Requirements → Design → Implementation → Testing → Deployment → Maintenance
- (c) Coding → Testing → Design → Maintenance
- (d) Requirements → Coding → Design → Testing

<details><summary>Answer</summary>

**(b).** Each phase completes before the next begins; best when requirements are **stable and well understood**.
</details>

**2.** ⭐ Which model is risk-driven and combines prototyping with the Waterfall model?
- (a) V-model
- (b) Spiral model
- (c) RAD
- (d) Big Bang

<details><summary>Answer</summary>

**(b) Spiral** (Barry Boehm, 1986). Each loop has four quadrants: objectives, **risk analysis**, development & testing, planning the next iteration. Suited to large, high-risk projects.
</details>

**3.** The V-model is an extension of the Waterfall model that emphasizes:
- (a) Prototyping
- (b) A testing phase corresponding to each development phase
- (c) Risk analysis
- (d) Customer collaboration

<details><summary>Answer</summary>

**(b)** Requirements ↔ Acceptance testing, System design ↔ System testing, Architecture ↔ Integration testing, Module design ↔ Unit testing. Also called Verification and Validation model.
</details>

**4.** Which model is best when requirements are unclear and the user wants to see a working sample early?
- (a) Waterfall
- (b) Prototyping
- (c) V-model
- (d) Big Bang

<details><summary>Answer</summary>

**(b) Prototyping:** throwaway or evolutionary prototype helps clarify requirements.
</details>

**5.** RAD (Rapid Application Development) typically delivers a system in:
- (a) 60–90 days using reusable components and small teams
- (b) 5 years
- (c) One waterfall pass
- (d) Only with formal methods

<details><summary>Answer</summary>

**(a).** Requires a well-modularized system, user involvement and reusable components.
</details>

**6.** Who is considered the originator of the Waterfall model (1970)?
- (a) Barry Boehm
- (b) Winston W. Royce
- (c) Kent Beck
- (d) Ivar Jacobson

<details><summary>Answer</summary>

**(b) Winston Royce** (who actually recommended iteration as well). Boehm = Spiral & COCOMO. Kent Beck = XP. Jacobson = use cases / UML.
</details>

**7.** The incremental model delivers:
- (a) The entire product at once
- (b) A series of releases, each adding functionality
- (c) Only prototypes
- (d) Only documentation

<details><summary>Answer</summary>

**(b).** First increment = core product. Iterative = refine the same features repeatedly; incremental = add new pieces.
</details>

**8.** CMMI Level 5 is called:
- (a) Initial
- (b) Managed
- (c) Defined
- (d) Optimizing

<details><summary>Answer</summary>

**(d) Optimizing.** Levels: 1 Initial, 2 Managed (Repeatable in CMM), 3 Defined, 4 Quantitatively Managed, 5 Optimizing.
</details>

## A2. Agile and Scrum

**9.** ⭐ Which is NOT one of the four values of the Agile Manifesto?
- (a) Individuals and interactions over processes and tools
- (b) Working software over comprehensive documentation
- (c) Contract negotiation over customer collaboration
- (d) Responding to change over following a plan

<details><summary>Answer</summary>

**(c)** The manifesto says **customer collaboration over contract negotiation**. Published 2001 with 12 principles.
</details>

**10.** ⭐ In Scrum, a time-boxed iteration (usually 1–4 weeks) is called a:
- (a) Release
- (b) Sprint
- (c) Epic
- (d) Milestone

<details><summary>Answer</summary>

**(b) Sprint.**
</details>

**11.** ⭐ Who owns and prioritizes the Product Backlog?
- (a) Scrum Master
- (b) Product Owner
- (c) Development team
- (d) Project manager

<details><summary>Answer</summary>

**(b) Product Owner.** Scrum Master = servant-leader, removes impediments, coaches Scrum. Developers = self-organizing, cross-functional.
</details>

**12.** The daily stand-up in Scrum is limited to:
- (a) 15 minutes
- (b) 1 hour
- (c) 4 hours
- (d) No limit

<details><summary>Answer</summary>

**(a) 15 minutes** (Daily Scrum). Other events: Sprint Planning, Sprint Review (demo to stakeholders), Sprint Retrospective (process improvement).
</details>

**13.** Pair programming and test-driven development are core practices of:
- (a) Waterfall
- (b) Extreme Programming (XP)
- (c) Spiral
- (d) RUP

<details><summary>Answer</summary>

**(b) XP** (Kent Beck): pair programming, TDD, continuous integration, small releases, refactoring, collective ownership.
</details>

**14.** A chart showing remaining work vs time in a sprint is a:
- (a) Gantt chart
- (b) Burndown chart
- (c) PERT chart
- (d) Pareto chart

<details><summary>Answer</summary>

**(b) Burndown chart.** Velocity = story points completed per sprint.
</details>

**15.** Kanban focuses on:
- (a) Fixed-length sprints
- (b) Visualizing workflow and limiting work in progress (WIP)
- (c) Heavy documentation
- (d) Formal verification

<details><summary>Answer</summary>

**(b) Visual board + WIP limits,** continuous flow (no fixed sprints).
</details>

## A3. Requirements and Design (Cohesion, Coupling, UML)

**16.** ⭐ "The system shall respond within 2 seconds" is a:
- (a) Functional requirement
- (b) Non-functional requirement
- (c) Domain requirement
- (d) User story

<details><summary>Answer</summary>

**(b) Non-functional** (performance). Functional = what the system does (e.g. "transfer funds"). NFRs: performance, security, reliability, usability, scalability, maintainability.
</details>

**17.** The document that records the agreed requirements is the:
- (a) SRS
- (b) SDD
- (c) Test plan
- (d) User manual

<details><summary>Answer</summary>

**(a) SRS** (Software Requirements Specification; IEEE 830 / ISO 29148). Good SRS: correct, complete, unambiguous, consistent, verifiable, traceable, modifiable.
</details>

**18.** ⭐ A good design has:
- (a) High coupling, low cohesion
- (b) Low coupling, high cohesion
- (c) High coupling, high cohesion
- (d) Low coupling, low cohesion

<details><summary>Answer</summary>

**(b) Low coupling, high cohesion.**
</details>

**19.** ⭐ The best (most desirable) type of cohesion is:
- (a) Coincidental
- (b) Logical
- (c) Functional
- (d) Temporal

<details><summary>Answer</summary>

**(c) Functional.** Worst → best: Coincidental < Logical < Temporal < Procedural < Communicational < Sequential < Functional.
</details>

**20.** ⭐ The worst type of coupling is:
- (a) Data coupling
- (b) Stamp coupling
- (c) Control coupling
- (d) Content coupling

<details><summary>Answer</summary>

**(d) Content coupling** (one module modifies another's internals). Best → worst: Data < Stamp < Control < External < Common < Content.
</details>

**21.** ⭐ Which UML diagram shows the interactions between actors and the system?
- (a) Class diagram
- (b) Use case diagram
- (c) Sequence diagram
- (d) Deployment diagram

<details><summary>Answer</summary>

**(b) Use case diagram.** Relationships: `<<include>>` (always), `<<extend>>` (optional/conditional), generalization.
</details>

**22.** ⭐ Which UML diagram shows the time-ordered exchange of messages between objects?
- (a) Activity diagram
- (b) Sequence diagram
- (c) Component diagram
- (d) State diagram

<details><summary>Answer</summary>

**(b) Sequence diagram** (lifelines, activation bars, messages). Communication (collaboration) diagram shows the same with emphasis on links.
</details>

**23.** Which of the following is a structural UML diagram?
- (a) Sequence
- (b) Use case
- (c) Class
- (d) Activity

<details><summary>Answer</summary>

**(c) Class.** Structural: class, object, component, deployment, package, composite structure, profile. Behavioural: use case, activity, state machine, sequence, communication, timing, interaction overview. UML 2.x has **14** diagrams.
</details>

**24.** In a UML class diagram, a filled diamond represents:
- (a) Aggregation
- (b) Composition
- (c) Inheritance
- (d) Dependency

<details><summary>Answer</summary>

**(b) Composition** (strong ownership; part dies with the whole). Hollow diamond = aggregation. Hollow triangle = generalization. Dashed arrow = dependency. Dashed line + hollow triangle = realization (interface).
</details>

**25.** In a Data Flow Diagram (DFD), a Level-0 DFD is also called a:
- (a) Context diagram
- (b) ER diagram
- (c) Flowchart
- (d) Structure chart

<details><summary>Answer</summary>

**(a) Context diagram:** the whole system as one process with external entities. DFD elements: process, data flow, data store, external entity.
</details>

## A4. Testing, Verification and Validation

**26.** ⭐ "Are we building the product right?" refers to:
- (a) Validation
- (b) Verification
- (c) Certification
- (d) Acceptance

<details><summary>Answer</summary>

**(b) Verification** (static: reviews, walkthroughs, inspections). **Validation** = "Are we building the right product?" (dynamic: executing software against user needs). (Boehm)
</details>

**27.** ⭐ Testing without knowledge of internal code structure is:
- (a) White-box testing
- (b) Black-box testing
- (c) Glass-box testing
- (d) Structural testing

<details><summary>Answer</summary>

**(b) Black-box** (functional / behavioural). Techniques: equivalence partitioning, boundary value analysis, decision tables, state transition, cause-effect graphing.
</details>

**28.** ⭐ Which is a white-box technique?
- (a) Boundary value analysis
- (b) Equivalence partitioning
- (c) Basis path testing / statement coverage
- (d) Decision table testing

<details><summary>Answer</summary>

**(c).** White-box: statement, branch/decision, condition, path coverage, basis path (cyclomatic), data-flow, loop testing.
</details>

**29.** 🧮 A field accepts ages 18 to 60. Using boundary value analysis, the test values are:
- (a) 18, 60
- (b) 17, 18, 19, 59, 60, 61
- (c) 0, 100
- (d) 30, 40

<details><summary>Answer</summary>

**(b) 17, 18, 19, 59, 60, 61** (min−1, min, min+1, max−1, max, max+1). Equivalence classes: <18 (invalid), 18–60 (valid), >60 (invalid).
</details>

**30.** ⭐ 🧮 Cyclomatic complexity V(G) of a control-flow graph with 9 edges and 7 nodes (one connected component) is:
- (a) 2
- (b) 4
- (c) 16
- (d) 3

<details><summary>Answer</summary>

**(b) 4:** V(G) = E − N + 2P = 9 − 7 + 2 = 4. Also = number of decision (predicate) nodes + 1 = number of regions. It gives the number of independent paths (minimum test cases for basis path coverage).
</details>

**31.** ⭐ Testing performed by end users at the developer's site is:
- (a) Beta testing
- (b) Alpha testing
- (c) Regression testing
- (d) Smoke testing

<details><summary>Answer</summary>

**(b) Alpha** (developer's site, controlled). **Beta** = at customer's site, real environment. Both are forms of acceptance testing.
</details>

**32.** ⭐ Re-running tests after a change to ensure that existing functionality still works is:
- (a) Regression testing
- (b) Stress testing
- (c) Sanity testing
- (d) Unit testing

<details><summary>Answer</summary>

**(a) Regression testing.** Smoke = quick build verification of critical paths. Sanity = narrow check of a specific fix.
</details>

**33.** In top-down integration testing, missing lower-level modules are replaced by:
- (a) Drivers
- (b) Stubs
- (c) Mocks only
- (d) Harnesses

<details><summary>Answer</summary>

**(b) Stubs.** Bottom-up integration uses **drivers** (to call the lower modules). Sandwich = both.
</details>

**34.** Testing a system beyond normal load to find its breaking point is:
- (a) Load testing
- (b) Stress testing
- (c) Usability testing
- (d) Recovery testing

<details><summary>Answer</summary>

**(b) Stress testing.** Load testing = expected peak load. Volume testing = large data. Performance testing is the umbrella.
</details>

**35.** An error made by a human that results in a fault in code, which may cause a failure at run time, describes the chain:
- (a) Failure → fault → error
- (b) Error (mistake) → fault (defect/bug) → failure
- (c) Bug → error → crash
- (d) Fault → mistake → failure

<details><summary>Answer</summary>

**(b) Error → Fault → Failure** (IEEE terminology).
</details>

**36.** The testing level that checks the interfaces between modules is:
- (a) Unit
- (b) Integration
- (c) System
- (d) Acceptance

<details><summary>Answer</summary>

**(b) Integration.** Unit = individual module (by developers); System = whole system against SRS (by testers, functional + non-functional); Acceptance = by customer against business needs (UAT).
</details>

## A5. Design Patterns, Maintenance, Metrics, COCOMO

**37.** ⭐ The Singleton pattern ensures:
- (a) A class has only one instance with a global access point
- (b) Objects are created without specifying concrete classes
- (c) An object notifies dependents of changes
- (d) Incompatible interfaces work together

<details><summary>Answer</summary>

**(a).** (b) = Factory/Abstract Factory, (c) = Observer, (d) = Adapter.
</details>

**38.** ⭐ GoF design patterns are classified into:
- (a) Creational, Structural, Behavioral
- (b) Static, Dynamic, Hybrid
- (c) Front-end, Back-end, Database
- (d) Functional, Non-functional, Domain

<details><summary>Answer</summary>

**(a)** 23 patterns by the "Gang of Four" (Gamma, Helm, Johnson, Vlissides, 1994). Creational 5, Structural 7, Behavioral 11.
</details>

**39.** Observer, Strategy and Command are ______ patterns.
- (a) Creational
- (b) Structural
- (c) Behavioral
- (d) Architectural

<details><summary>Answer</summary>

**(c) Behavioral.** Structural examples: Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight.
</details>

**40.** MVC is an example of an:
- (a) Architectural pattern
- (b) Creational pattern
- (c) Testing technique
- (d) SDLC model

<details><summary>Answer</summary>

**(a) Architectural pattern:** Model (data/logic), View (presentation), Controller (handles input). Others: layered, client-server, microservices, pipe-and-filter, event-driven.
</details>

**41.** ⭐ Modifying software to adapt to a new OS or hardware is ______ maintenance.
- (a) Corrective
- (b) Adaptive
- (c) Perfective
- (d) Preventive

<details><summary>Answer</summary>

**(b) Adaptive.** Corrective = fix bugs. Perfective = add features / improve performance (largest share, about 50%). Preventive = refactor to prevent future problems.
</details>

**42.** The process of analyzing a system to extract its design and specifications from code is:
- (a) Forward engineering
- (b) Reverse engineering
- (c) Re-engineering
- (d) Refactoring

<details><summary>Answer</summary>

**(b) Reverse engineering.** Re-engineering = reverse + restructure + forward. Refactoring = improve internal structure without changing external behaviour.
</details>

**43.** ⭐ In COCOMO, the project type with small teams, familiar environment and well-understood requirements is:
- (a) Organic
- (b) Semi-detached
- (c) Embedded
- (d) Detached

<details><summary>Answer</summary>

**(a) Organic** (2–50 KLOC). Semi-detached = medium, mixed experience (50–300 KLOC). Embedded = tight hardware/regulatory constraints (>300 KLOC, e.g. ATM, avionics).
</details>

**44.** ⭐ 🧮 Basic COCOMO organic: Effort = 2.4 × (KLOC)^1.05. For 10 KLOC (10^1.05 ≈ 11.22), the effort is approximately:
- (a) 24 PM
- (b) 26.9 PM
- (c) 10 PM
- (d) 50 PM

<details><summary>Answer</summary>

**(b) ≈ 26.9 person-months:** 2.4 × 11.22 ≈ 26.9.
</details>

**45.** Function Point analysis measures software size based on:
- (a) Lines of code
- (b) External inputs, outputs, inquiries, internal logical files and external interface files
- (c) Number of developers
- (d) Number of test cases

<details><summary>Answer</summary>

**(b)** The five components (EI, EO, EQ, ILF, EIF), adjusted by 14 general system characteristics. FP is language-independent (Allan Albrecht, IBM).
</details>

**46.** The critical path in a project network is:
- (a) The shortest path
- (b) The longest path, which determines the minimum project duration
- (c) The path with most resources
- (d) Any path with zero cost

<details><summary>Answer</summary>

**(b) The longest path;** activities on it have **zero slack**. Techniques: CPM, PERT (expected time = (O + 4M + P)/6).
</details>

**47.** Software configuration management (SCM) mainly deals with:
- (a) Hardware setup
- (b) Version control, change control and baselines
- (c) Payroll
- (d) Code obfuscation

<details><summary>Answer</summary>

**(b).** Tools: Git, SVN. A **baseline** is a formally reviewed and agreed work product that changes only through change control.
</details>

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
