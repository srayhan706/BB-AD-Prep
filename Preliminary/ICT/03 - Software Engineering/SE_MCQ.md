# 🛠️ Software Engineering: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Software Engineering* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: SDLC, Waterfall, Spiral · Agile, Scrum · Requirements, Design · Testing levels, Black/White-box · Verification vs Validation · Cohesion, Coupling, UML · Design Patterns, Maintenance · COCOMO
> (Reference texts: Roger Pressman *Software Engineering: A Practitioner's Approach*; Ian Sommerville *Software Engineering*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. SDLC and Process Models](#a1-sdlc-and-process-models)
  - [A2. Agile and Scrum](#a2-agile-and-scrum)
  - [A3. Requirements and Design (Cohesion, Coupling, UML)](#a3-requirements-and-design-cohesion-coupling-uml)
  - [A4. Testing, Verification and Validation](#a4-testing-verification-and-validation)
  - [A5. Design Patterns, Maintenance, Metrics, COCOMO](#a5-design-patterns-maintenance-metrics-cocomo)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Software Engineering Basics and Process Models](#b1-software-engineering-basics-and-process-models)
  - [B2. Agile, Scrum and DevOps](#b2-agile-scrum-and-devops)
  - [B3. Requirements Engineering and Analysis](#b3-requirements-engineering-and-analysis)
  - [B4. Design, Modularity and UML](#b4-design-modularity-and-uml)
  - [B5. Testing and Quality](#b5-testing-and-quality)
  - [B6. Project Management, Estimation, Maintenance and Patterns](#b6-project-management-estimation-maintenance-and-patterns)
  - [B7. Previous-Exam Questions](#b7-previous-exam-questions)

---

# Part A: Core MCQs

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

# Part B: Practice Set

## B1. Software Engineering Basics and Process Models

**48.** The term **"software engineering"** was popularised at the:
- (a) 1968 NATO conference in Garmisch, Germany
- (b) 1985 IEEE conference
- (c) 2001 Agile meeting in Utah
- (d) 1970 Royce paper

<details><summary>Answer</summary>

**(a) 1968 NATO conference in Garmisch, Germany:** It was called in response to the "software crisis": projects running late, over budget and unreliable.
</details>

**49.** ⭐ Which statement about software is TRUE?
- (a) Software wears out like hardware
- (b) Software does not wear out, but it deteriorates as changes introduce defects
- (c) Software failure rate follows a bathtub curve
- (d) Software is manufactured, not developed

<details><summary>Answer</summary>

**(b) Software does not wear out, but it deteriorates as changes introduce defects:** The bathtub curve describes hardware. Software's failure rate spikes after each change, then settles slightly higher than before.
</details>

**50.** ⭐ The SDLC phase that usually consumes the **largest share** of lifetime cost is:
- (a) Requirements
- (b) Design
- (c) Coding
- (d) Maintenance

<details><summary>Answer</summary>

**(d) Maintenance:** Maintenance commonly takes 60–70% of total lifetime cost.
</details>

**51.** The cost of fixing a defect generally:
- (a) Is the same in every phase
- (b) Rises sharply the later in the life cycle it is found
- (c) Is highest during requirements
- (d) Falls after release

<details><summary>Answer</summary>

**(b) Rises sharply the later in the life cycle it is found:** A requirements error found in production may cost 100 times more to fix than one found during analysis. This is why reviews and early testing pay off.
</details>

**52.** Checking whether the organisation has the money and whether benefits exceed costs is:
- (a) Technical feasibility
- (b) Economic feasibility
- (c) Operational feasibility
- (d) Schedule feasibility

<details><summary>Answer</summary>

**(b) Economic feasibility:** Economic feasibility is cost-benefit analysis. The full checklist is TELOS: Technical, Economic, Legal, Operational, Schedule.
</details>

**53.** A prototype that is discarded after clarifying requirements is a(n):
- (a) Evolutionary prototype
- (b) Throwaway (rapid) prototype
- (c) Incremental release
- (d) Beta release

<details><summary>Answer</summary>

**(b) Throwaway (rapid) prototype:** An evolutionary prototype is refined step by step until it becomes the final system.
</details>

**54.** ⭐ In the **Spiral** model, each loop of the spiral represents:
- (a) One line of code
- (b) One phase of the process, with risk analysis in every loop
- (c) One test case
- (d) A maintenance release only

<details><summary>Answer</summary>

**(b) One phase of the process, with risk analysis in every loop:** Boehm's four quadrants: determine objectives, identify and resolve risks, develop and test, plan the next iteration. The radius shows cumulative cost.
</details>

**55.** ⭐ The **Waterfall** model is most suitable when:
- (a) Requirements are unclear and changing
- (b) Requirements are well understood and stable
- (c) The customer wants frequent releases
- (d) Risk is very high

<details><summary>Answer</summary>

**(b) Requirements are well understood and stable:** Each phase finishes before the next starts, so changing requirements late is expensive.
</details>

**56.** The four phases of the **Rational Unified Process (RUP)** are:
- (a) Plan, Do, Check, Act
- (b) Inception, Elaboration, Construction, Transition
- (c) Analysis, Design, Coding, Testing
- (d) Sprint, Review, Retrospective, Release

<details><summary>Answer</summary>

**(a) Plan, Do, Check, Act:** Each phase contains iterations that cover all the disciplines (requirements, design, implementation, test).
</details>

**57.** **CMMI Level 3** is called:
- (a) Initial
- (b) Managed
- (c) Defined
- (d) Quantitatively Managed

<details><summary>Answer</summary>

**(c) Defined:** 1 Initial → 2 Managed → 3 Defined (organisation-wide standard process) → 4 Quantitatively Managed → 5 Optimizing.
</details>

**58.** The international standard for **software product quality** characteristics (functional suitability, reliability, usability, security, etc.) is:
- (a) ISO 9001
- (b) ISO/IEC 25010 (successor to ISO 9126)
- (c) ISO 27001
- (d) IEEE 802.3

<details><summary>Answer</summary>

**(b) ISO/IEC 25010 (successor to ISO 9126):** ISO 9001 covers quality management systems, ISO 27001 covers information security management, and IEEE 802.3 is Ethernet.
</details>

**59.** Which is **not** an evolutionary process model?
- (a) Incremental
- (b) Spiral
- (c) Prototyping
- (d) Classical Waterfall

<details><summary>Answer</summary>

**(d) Classical Waterfall:** Evolutionary models produce increasingly complete versions; Waterfall delivers once at the end.
</details>

**60.** ⭐ In the V-model, **acceptance testing** corresponds to which development phase?
- (a) Coding
- (b) Detailed (module) design
- (c) Architectural design
- (d) Requirements analysis

<details><summary>Answer</summary>

**(d) Requirements analysis:** The pairs are: requirements ↔ acceptance, system design ↔ system testing, architecture ↔ integration testing, module design ↔ unit testing.
</details>

**61.** Pressman's five generic **framework activities** are:
- (a) Communication, Planning, Modeling, Construction, Deployment
- (b) Analysis, Design, Coding, Testing, Maintenance
- (c) Plan, Do, Check, Act, Repeat
- (d) Initiate, Plan, Execute, Monitor, Close

<details><summary>Answer</summary>

**(a) Communication, Planning, Modeling, Construction, Deployment:** Umbrella activities (risk management, QA, SCM, etc.) run across all five.
</details>

**62.** **Cleanroom** software engineering emphasises:
- (a) Debugging by the programmer
- (b) Defect prevention through formal verification and statistical usage testing
- (c) Unit testing only
- (d) Coding without design

<details><summary>Answer</summary>

**(b) Defect prevention through formal verification and statistical usage testing:** Developers do not execute their own code; correctness is shown by verification, and reliability is certified by testing that follows the expected usage profile.
</details>

**63.** **RAD** is best suited when:
- (a) The system is safety-critical with high technical risk
- (b) The system can be modularised and users are available, under a tight deadline
- (c) Requirements are completely unknown
- (d) Only one developer is available

<details><summary>Answer</summary>

**(b) The system can be modularised and users are available, under a tight deadline:** RAD uses reusable components and time-boxed teams (often 60–90 days) and needs committed users.
</details>

## B2. Agile, Scrum and DevOps

**64.** ⭐ The **Agile Manifesto** was written in:
- (a) 1990
- (b) 2001
- (c) 2010
- (d) 1995

<details><summary>Answer</summary>

**(b) 2001:** Written by 17 practitioners at Snowbird, Utah: 4 values and 12 principles.
</details>

**65.** ⭐ In Scrum, who removes impediments and coaches the team on the process?
- (a) Product Owner
- (b) Scrum Master
- (c) Project Manager
- (d) Stakeholder

<details><summary>Answer</summary>

**(b) Scrum Master:** The Scrum Master is a servant-leader. The Product Owner maximises value and owns the Product Backlog; the Developers build the increment.
</details>

**66.** ⭐ The Scrum event for inspecting the team's way of working and planning improvements is the:
- (a) Sprint Review
- (b) Sprint Retrospective
- (c) Daily Scrum
- (d) Sprint Planning

<details><summary>Answer</summary>

**(b) Sprint Retrospective:** The Review inspects the product increment with stakeholders; the Retrospective inspects the process.
</details>

**67.** The **Sprint Backlog** is owned by:
- (a) The Product Owner
- (b) The Developers
- (c) The Scrum Master
- (d) The customer

<details><summary>Answer</summary>

**(b) The Developers:** It holds the sprint goal, the selected Product Backlog items and the plan to deliver them.
</details>

**68.** The standard **user story** template is:
- (a) "The system shall …"
- (b) "As a <role>, I want <goal> so that <benefit>"
- (c) "Given … When … Then …"
- (d) "If … then … else …"

<details><summary>Answer</summary>

**(b) "As a <role>, I want <goal> so that <benefit>":** "Given/When/Then" is the format for acceptance criteria (BDD). Good stories follow INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable.
</details>

**69.** Story points are commonly estimated in agile teams using:
- (a) COCOMO
- (b) Planning Poker with a Fibonacci-like scale
- (c) Function points
- (d) PERT

<details><summary>Answer</summary>

**(b) Planning Poker with a Fibonacci-like scale:** Each member reveals a card at the same time; outliers explain their reasoning, and the team re-votes.
</details>

**70.** ⭐ 🧮 A team completed 21, 24 and 27 story points in its last three sprints. Its average **velocity** is:
- (a) 21
- (b) 24
- (c) 27
- (d) 72

<details><summary>Answer</summary>

**(b) 24:** (21 + 24 + 27) ÷ 3 = 24 points per sprint. Velocity is used to forecast how many sprints the remaining backlog needs.
</details>

**71.** The XP practice of improving code structure **without changing its behaviour** is:
- (a) Refactoring
- (b) Re-engineering
- (c) Reverse engineering
- (d) Regression

<details><summary>Answer</summary>

**(a) Refactoring:** Refactoring is safe when automated tests confirm that behaviour is unchanged.
</details>

**72.** ⭐ The **TDD** cycle is:
- (a) Code → Test → Deploy
- (b) Red → Green → Refactor
- (c) Plan → Do → Check → Act
- (d) Design → Code → Debug

<details><summary>Answer</summary>

**(b) Red → Green → Refactor:** Write a failing test (red), write the minimum code to pass it (green), then clean up (refactor).
</details>

**73.** **Continuous Integration (CI)** means:
- (a) Integrating all code once at the end of the project
- (b) Developers merge to a shared mainline frequently, and each merge is automatically built and tested
- (c) Deploying to production every minute
- (d) Integrating hardware and software

<details><summary>Answer</summary>

**(b) Developers merge to a shared mainline frequently, and each merge is automatically built and tested:** Continuous Delivery keeps every build releasable; Continuous Deployment releases automatically. Jenkins and GitHub Actions are common CI tools.
</details>

**74.** Which of these is **not** an agile method?
- (a) Extreme Programming (XP)
- (b) DSDM
- (c) Crystal
- (d) V-model

<details><summary>Answer</summary>

**(d) V-model:** The V-model is plan-driven like Waterfall. Feature-Driven Development (FDD) and Lean are also agile.
</details>

**75.** In agile, a large user story that must be split into smaller ones is a(n):
- (a) Spike
- (b) Epic
- (c) Task
- (d) Increment

<details><summary>Answer</summary>

**(b) Epic:** A spike is a time-boxed research activity to reduce uncertainty before estimating.
</details>

**76.** The central idea of **Lean** software development is to:
- (a) Write extensive documentation
- (b) Eliminate waste and deliver value fast
- (c) Freeze requirements early
- (d) Maximise team size

<details><summary>Answer</summary>

**(b) Eliminate waste and deliver value fast:** It comes from the Toyota Production System. Waste includes partially done work, extra features, hand-offs and waiting.
</details>

**77.** ⭐ **DevOps** primarily aims to:
- (a) Separate development and operations teams strictly
- (b) Bring development and operations together, with automation, to deliver software faster and more reliably
- (c) Replace testing with monitoring
- (d) Eliminate version control

<details><summary>Answer</summary>

**(b) Bring development and operations together, with automation, to deliver software faster and more reliably:** Its key practices are CI/CD, infrastructure as code, monitoring and a shared culture of responsibility.
</details>

## B3. Requirements Engineering and Analysis

**78.** ⭐ The correct order of requirements engineering activities is:
- (a) Specification → Elicitation → Validation → Analysis
- (b) Elicitation → Analysis → Specification → Validation
- (c) Validation → Elicitation → Specification → Analysis
- (d) Analysis → Validation → Elicitation → Specification

<details><summary>Answer</summary>

**(b) Elicitation → Analysis → Specification → Validation:** Requirements management (tracking changes) runs throughout.
</details>

**79.** **JAD** stands for:
- (a) Java Application Development
- (b) Joint Application Development
- (c) Just Agile Delivery
- (d) Joint Analysis Document

<details><summary>Answer</summary>

**(b) Joint Application Development:** It is a structured workshop in which users and developers define requirements together.
</details>

**80.** ⭐ "The system shall allow a customer to transfer funds between own accounts" is a:
- (a) Non-functional requirement
- (b) Functional requirement
- (c) Domain constraint
- (d) Design constraint

<details><summary>Answer</summary>

**(b) Functional requirement:** It states a behaviour the system must provide. "Transfers shall complete within 3 seconds" would be non-functional.
</details>

**81.** "All stored passwords must be hashed with a salted algorithm" is a:
- (a) Functional requirement
- (b) Non-functional (security) requirement
- (c) User story
- (d) Test case

<details><summary>Answer</summary>

**(b) Non-functional (security) requirement:** Non-functional requirements state quality attributes: security, performance, usability, reliability, portability.
</details>

**82.** Which is **not** a desirable characteristic of a good SRS (IEEE 830)?
- (a) Unambiguous
- (b) Verifiable
- (c) Traceable
- (d) Contains detailed implementation design

<details><summary>Answer</summary>

**(d) Contains detailed implementation design:** An SRS says **what** the system does, not **how**. The other good qualities are correct, complete, consistent, ranked and modifiable.
</details>

**83.** A **Requirements Traceability Matrix** links:
- (a) Developers to salaries
- (b) Each requirement to its design elements and test cases
- (c) Bugs to developers
- (d) Modules to memory addresses

<details><summary>Answer</summary>

**(b) Each requirement to its design elements and test cases:** It shows that every requirement is implemented and tested, and it helps with impact analysis when a requirement changes.
</details>

**84.** ⭐ In a use-case diagram, a behaviour that is **always** performed as part of another use case is shown with:
- (a) `<<extend>>`
- (b) `<<include>>`
- (c) Generalisation
- (d) Association only

<details><summary>Answer</summary>

**(b) `<<include>>`:** `<<include>>` is mandatory (e.g. "Withdraw Cash" includes "Authenticate"); `<<extend>>` is optional or conditional.
</details>

**85.** In a use-case diagram, an **actor** is:
- (a) A class inside the system
- (b) An external user or system that interacts with the system
- (c) A database table
- (d) A test case

<details><summary>Answer</summary>

**(b) An external user or system that interacts with the system:** Actors are drawn outside the system boundary, for example Customer, Teller or a payment gateway.
</details>

**86.** **MoSCoW** prioritisation classifies requirements as:
- (a) Major, Optional, Small, Critical, Wish
- (b) Must have, Should have, Could have, Won't have (this time)
- (c) Mandatory, Secondary, Cosmetic, Waste
- (d) Model, Specify, Code, Write

<details><summary>Answer</summary>

**(b) Must have, Should have, Could have, Won't have (this time):** It is often used in DSDM and agile release planning.
</details>

**87.** Uncontrolled growth of requirements after the project has started is called:
- (a) Gold plating
- (b) Scope creep
- (c) Refactoring
- (d) Feature freeze

<details><summary>Answer</summary>

**(b) Scope creep:** Gold plating is developers adding features nobody asked for. Change control limits both.
</details>

**88.** ⭐ In a **DFD**, a data store is drawn as:
- (a) A circle
- (b) A rectangle
- (c) Two parallel lines (an open-ended rectangle)
- (d) A diamond

<details><summary>Answer</summary>

**(c) Two parallel lines (an open-ended rectangle):** In Yourdon/DeMarco notation, a process is a circle (bubble), an external entity a rectangle, and a data flow a labelled arrow. Diamonds belong to flowcharts and ER diagrams.
</details>

**89.** A **data dictionary** contains:
- (a) The program's source code
- (b) Definitions of all data items, flows and stores used in the DFDs and models
- (c) A list of test cases
- (d) User manuals

<details><summary>Answer</summary>

**(b) Definitions of all data items, flows and stores used in the DFDs and models:** It keeps names and formats consistent across the analysis models.
</details>

**90.** Complex business rules with many combinations of conditions are best documented with a:
- (a) Gantt chart
- (b) Decision table
- (c) Class diagram
- (d) Deployment diagram

<details><summary>Answer</summary>

**(b) Decision table:** Each column is a rule (a combination of conditions → actions). The table also produces test cases directly.
</details>

## B4. Design, Modularity and UML

**91.** ⭐ The **worst** (least desirable) type of cohesion is:
- (a) Functional
- (b) Sequential
- (c) Temporal
- (d) Coincidental

<details><summary>Answer</summary>

**(d) Coincidental:** From best to worst: Functional > Sequential > Communicational > Procedural > Temporal > Logical > Coincidental.
</details>

**92.** ⭐ The **best** (loosest) type of coupling is:
- (a) Content
- (b) Common
- (c) Control
- (d) Data

<details><summary>Answer</summary>

**(d) Data:** From best to worst: Data < Stamp < Control < External < Common < Content. Modules should share only the parameters they need.
</details>

**93.** Module A passes a flag that decides **which logic** module B executes. This is:
- (a) Data coupling
- (b) Stamp coupling
- (c) Control coupling
- (d) Content coupling

<details><summary>Answer</summary>

**(c) Control coupling:** Common coupling is sharing global data; content coupling is one module modifying another's internals.
</details>

**94.** **Information hiding** (Parnas, 1972) means:
- (a) Encrypting the source code
- (b) Modules hide their design decisions behind stable interfaces
- (c) Hiding the UI from users
- (d) Removing comments from code

<details><summary>Answer</summary>

**(b) Modules hide their design decisions behind stable interfaces:** Changes then stay inside one module. It is the basis of encapsulation.
</details>

**95.** ⭐ "Software entities should be open for extension but closed for modification" is the:
- (a) Single Responsibility Principle
- (b) Open/Closed Principle
- (c) Liskov Substitution Principle
- (d) Dependency Inversion Principle

<details><summary>Answer</summary>

**(b) Open/Closed Principle:** SOLID: Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion.
</details>

**96.** The **Liskov Substitution Principle** requires that:
- (a) A class has only one reason to change
- (b) Objects of a subclass can replace objects of the base class without breaking correctness
- (c) High-level modules depend on abstractions
- (d) Clients should not depend on interfaces they do not use

<details><summary>Answer</summary>

**(b) Objects of a subclass can replace objects of the base class without breaking correctness:** The classic violation is Square extending Rectangle: setting the width changes the height, which surprises clients.
</details>

**97.** UML 2.x defines how many diagram types?
- (a) 9
- (b) 12
- (c) 14
- (d) 23

<details><summary>Answer</summary>

**(c) 14:** 7 structural (class, object, component, deployment, package, composite structure, profile) and 7 behavioural (use case, activity, state machine, sequence, communication, timing, interaction overview).
</details>

**98.** ⭐ Which UML diagram models **workflow**, with swimlanes and fork/join bars?
- (a) Class diagram
- (b) Activity diagram
- (c) Deployment diagram
- (d) Object diagram

<details><summary>Answer</summary>

**(b) Activity diagram:** It is the UML version of a flowchart, also used for business processes.
</details>

**99.** The UML diagram that shows **physical nodes** (servers, devices) and the artefacts deployed on them is the:
- (a) Component diagram
- (b) Deployment diagram
- (c) Package diagram
- (d) Sequence diagram

<details><summary>Answer</summary>

**(b) Deployment diagram:** A component diagram shows software components and their interfaces.
</details>

**100.** ⭐ In a UML class diagram, a solid line with a **hollow triangle** arrowhead means:
- (a) Association
- (b) Aggregation
- (c) Generalisation (inheritance)
- (d) Dependency

<details><summary>Answer</summary>

**(c) Generalisation (inheritance):** Hollow diamond = aggregation; filled diamond = composition; dashed arrow = dependency; dashed line with hollow triangle = realisation (implements an interface).
</details>

**101.** In UML, the visibility symbols `+`, `-`, `#` and `~` mean:
- (a) public, private, protected, package
- (b) private, public, package, protected
- (c) static, final, abstract, virtual
- (d) public, protected, private, static

<details><summary>Answer</summary>

**(a) public, private, protected, package:** Static members are underlined; abstract members are written in italics.
</details>

**102.** The multiplicity `1..*` on an association end means:
- (a) Exactly one
- (b) Zero or one
- (c) One or more
- (d) Zero or more

<details><summary>Answer</summary>

**(c) One or more:** `0..1` = optional, `*` (or `0..*`) = zero or more, `1` = exactly one.
</details>

**103.** A module with high **fan-in** is:
- (a) Bad, because it is too complex
- (b) Generally good: many modules reuse it
- (c) Always a sign of tight coupling
- (d) A module that calls many others

<details><summary>Answer</summary>

**(b) Generally good: many modules reuse it:** Fan-out is the number of modules it calls; very high fan-out suggests poor decomposition.
</details>

**104.** Which architectural style processes data through a chain of independent transformations?
- (a) Layered
- (b) Pipe-and-filter
- (c) Client-server
- (d) Repository

<details><summary>Answer</summary>

**(b) Pipe-and-filter:** Unix pipes (`cat | grep | sort`) and compiler phases are classic examples.
</details>

**105.** ⭐ Compared with a monolith, a **microservices** architecture:
- (a) Must use one shared database for all services
- (b) Splits the application into small, independently deployable services communicating over APIs
- (c) Cannot be scaled horizontally
- (d) Is always simpler to operate

<details><summary>Answer</summary>

**(b) Splits the application into small, independently deployable services communicating over APIs:** Each service can be scaled and deployed independently, at the cost of distributed-system complexity (network failures, data consistency, monitoring).
</details>

**106.** The principle **"You Aren't Gonna Need It" (YAGNI)** advises:
- (a) Building every feature that might be needed later
- (b) Not adding functionality until it is actually needed
- (c) Avoiding all comments
- (d) Using only one design pattern

<details><summary>Answer</summary>

**(b) Not adding functionality until it is actually needed:** It is related to KISS (Keep It Simple) and DRY (Don't Repeat Yourself).
</details>

## B5. Testing and Quality

**107.** In **bottom-up** integration testing, the missing higher-level modules are simulated by:
- (a) Stubs
- (b) Drivers
- (c) Mocks of the database only
- (d) Oracles

<details><summary>Answer</summary>

**(b) Drivers:** Drivers call the module under test from above. Stubs replace missing **lower** modules in top-down integration.
</details>

**108.** ⭐ 🧮 A field accepts integers 18 to 60. With **equivalence partitioning**, the minimum number of test cases is:
- (a) 2
- (b) 3
- (c) 4
- (d) 6

<details><summary>Answer</summary>

**(b) 3:** Three classes: below 18 (invalid), 18–60 (valid), above 60 (invalid). Pick one value from each.
</details>

**109.** ⭐ Which coverage criterion is **stronger**?
- (a) Statement coverage
- (b) Branch (decision) coverage
- (c) Both are equal
- (d) Neither implies anything

<details><summary>Answer</summary>

**(b) Branch (decision) coverage:** 100% branch coverage implies 100% statement coverage, but not the reverse (an `if` without `else` can be fully covered with only its true branch).
</details>

**110.** ⭐ 🧮 A function has 4 simple decision points (`if`/`while` conditions). Its cyclomatic complexity is:
- (a) 3
- (b) 4
- (c) 5
- (d) 8

<details><summary>Answer</summary>

**(c) 5:** V(G) = number of predicate nodes + 1 = 5. It is also the number of independent paths, i.e. the minimum test cases for basis-path testing.
</details>

**111.** ⭐ **Beta testing** is performed by:
- (a) Developers at their own site
- (b) Real users at their own site, without the developers present
- (c) Testers using white-box techniques
- (d) Automated tools only

<details><summary>Answer</summary>

**(b) Real users at their own site, without the developers present:** Alpha testing is done by users or internal testers at the developer's site.
</details>

**112.** A quick check that a new build's critical functions work before deeper testing is:
- (a) Smoke testing
- (b) Mutation testing
- (c) Soak testing
- (d) Acceptance testing

<details><summary>Answer</summary>

**(a) Smoke testing:** Also called build verification testing. Sanity testing is a narrow check of one specific fix or feature.
</details>

**113.** Which is **not** a black-box technique?
- (a) Equivalence partitioning
- (b) Boundary value analysis
- (c) Decision table testing
- (d) Basis path testing

<details><summary>Answer</summary>

**(d) Basis path testing:** Basis path testing needs the control-flow graph of the code, so it is white-box. State-transition and cause-effect graphing are black-box.
</details>

**114.** **Mutation testing** is used to:
- (a) Test genetic algorithms
- (b) Measure the quality of a test suite by checking whether it detects small, deliberately introduced faults
- (c) Change requirements
- (d) Encrypt test data

<details><summary>Answer</summary>

**(b) Measure the quality of a test suite by checking whether it detects small, deliberately introduced faults:** A mutant "killed" by a failing test shows the tests are sensitive. Surviving mutants reveal weak tests.
</details>

**115.** Reviews, walkthroughs and inspections are forms of:
- (a) Dynamic testing
- (b) Static testing
- (c) Load testing
- (d) Regression testing

<details><summary>Answer</summary>

**(b) Static testing:** Static testing examines artefacts without executing code. Fagan inspection is the most formal type.
</details>

**116.** Running a system under normal load for a **long period** to detect memory leaks or degradation is:
- (a) Spike testing
- (b) Endurance (soak) testing
- (c) Stress testing
- (d) Smoke testing

<details><summary>Answer</summary>

**(b) Endurance (soak) testing:** Load testing checks expected peak load; stress testing goes beyond it to find the breaking point; spike testing applies sudden bursts.
</details>

**117.** The difference between **testing** and **debugging** is:
- (a) They are the same
- (b) Testing reveals failures; debugging locates and fixes their cause
- (c) Debugging is done by testers only
- (d) Testing is done after release only

<details><summary>Answer</summary>

**(b) Testing reveals failures; debugging locates and fixes their cause:** Testers usually test; developers usually debug.
</details>

**118.** ⭐ 🧮 MTTF = 90 hours and MTTR = 10 hours. Availability is:
- (a) 80%
- (b) 90%
- (c) 95%
- (d) 100%

<details><summary>Answer</summary>

**(b) 90%:** Availability = MTTF ÷ (MTTF + MTTR) = 90 ÷ 100. MTBF = MTTF + MTTR = 100 h.
</details>

**119.** 🧮 A 15 KLOC module has 30 known defects. Its defect density is:
- (a) 0.5 per KLOC
- (b) 2 per KLOC
- (c) 15 per KLOC
- (d) 450 per KLOC

<details><summary>Answer</summary>

**(b) 2 per KLOC:** Defect density = defects ÷ size = 30 ÷ 15.
</details>

**120.** 🧮 **Fault seeding:** 20 faults are seeded. Testing finds 15 seeded faults and 30 real faults. The estimated total number of real faults is:
- (a) 30
- (b) 40
- (c) 45
- (d) 60

<details><summary>Answer</summary>

**(b) 40:** Assume the same detection rate: 15/20 = 30/N, so N = 40 (and an estimated 10 remain).
</details>

**121.** "Testing can show the presence of bugs, but never their absence" is attributed to:
- (a) Barry Boehm
- (b) Edsger Dijkstra
- (c) Fred Brooks
- (d) Grady Booch

<details><summary>Answer</summary>

**(b) Edsger Dijkstra:** It underlies ISTQB's principle that exhaustive testing is impossible.
</details>

**122.** The **pesticide paradox** in testing means:
- (a) Bugs cluster in a few modules
- (b) Running the same tests repeatedly stops finding new defects
- (c) Testing needs pesticides
- (d) Early testing saves cost

<details><summary>Answer</summary>

**(b) Running the same tests repeatedly stops finding new defects:** Tests must be reviewed and new ones added. Defect clustering is a separate principle.
</details>

**123.** Testing with **partial** knowledge of the internal structure (e.g. database schema, API design) is:
- (a) Black-box testing
- (b) White-box testing
- (c) Grey-box testing
- (d) Monkey testing

<details><summary>Answer</summary>

**(c) Grey-box testing:** Monkey testing is random input without any plan.
</details>

**124.** **Acceptance testing** mainly decides:
- (a) Whether individual functions work
- (b) Whether the system meets business needs and the customer will accept delivery
- (c) How fast the code compiles
- (d) Whether module interfaces work

<details><summary>Answer</summary>

**(b) Whether the system meets business needs and the customer will accept delivery:** User Acceptance Testing (UAT) is usually done by the client against agreed acceptance criteria.
</details>

## B6. Project Management, Estimation, Maintenance and Patterns

**125.** ⭐ Adding new features requested by users after delivery is ______ maintenance.
- (a) Corrective
- (b) Adaptive
- (c) Perfective
- (d) Preventive

<details><summary>Answer</summary>

**(c) Perfective:** Corrective = fixing bugs; adaptive = coping with environment changes; preventive = restructuring to ease future maintenance.
</details>

**126.** Refactoring and updating documentation **to make future maintenance easier** is:
- (a) Corrective maintenance
- (b) Preventive maintenance
- (c) Adaptive maintenance
- (d) Emergency maintenance

<details><summary>Answer</summary>

**(b) Preventive maintenance:** Preventive maintenance improves maintainability before problems appear.
</details>

**127.** ⭐ **Brooks's law** states that:
- (a) Work expands to fill the time available
- (b) Adding manpower to a late software project makes it later
- (c) Software must continually change or become less useful
- (d) 80% of defects are in 20% of modules

<details><summary>Answer</summary>

**(b) Adding manpower to a late software project makes it later:** New people need training, and communication paths grow as n(n − 1)/2. Option (c) is Lehman's first law; (a) is Parkinson's law.
</details>

**128.** The COCOMO mode for projects with **tight hardware, software and operational constraints** (e.g. avionics) is:
- (a) Organic
- (b) Semi-detached
- (c) Embedded
- (d) Agile

<details><summary>Answer</summary>

**(c) Embedded:** Organic projects are small and familiar; semi-detached projects fall in between.
</details>

**129.** 🧮 A project needs 60 person-months of effort over a 10-month schedule. The average team size is:
- (a) 6 persons
- (b) 10 persons
- (c) 50 persons
- (d) 600 persons

<details><summary>Answer</summary>

**(a) 6 persons:** Staff = Effort ÷ Duration = 60 ÷ 10.
</details>

**130.** ⭐ 🧮 Unadjusted function points = 100 and the sum of the 14 complexity factors ΣFᵢ = 45. The adjusted FP is:
- (a) 100
- (b) 110
- (c) 145
- (d) 65

<details><summary>Answer</summary>

**(b) 110:** VAF = 0.65 + 0.01 × ΣFᵢ = 1.10, and FP = UFP × VAF = 110.
</details>

**131.** ⭐ 🧮 PERT estimates for a task: optimistic 2 days, most likely 4 days, pessimistic 12 days. The expected time is:
- (a) 4 days
- (b) 5 days
- (c) 6 days
- (d) 18 days

<details><summary>Answer</summary>

**(b) 5 days:** tₑ = (o + 4m + p) ÷ 6 = (2 + 16 + 12) ÷ 6 = 5. Standard deviation = (p − o) ÷ 6 ≈ 1.67.
</details>

**132.** The **slack (float)** of every activity on the critical path is:
- (a) Maximum
- (b) Zero
- (c) Negative always
- (d) Equal to project duration

<details><summary>Answer</summary>

**(b) Zero:** Delaying a critical activity delays the whole project.
</details>

**133.** 🧮 A risk has a 30% probability and would cost Tk 50,000 if it occurs. Its **risk exposure** is:
- (a) Tk 15,000
- (b) Tk 35,000
- (c) Tk 50,000
- (d) Tk 150,000

<details><summary>Answer</summary>

**(a) Tk 15,000:** RE = Probability × Loss = 0.3 × 50,000. Risks are ranked by RE.
</details>

**134.** A **Gantt chart** primarily shows:
- (a) Class relationships
- (b) Tasks plotted against a calendar timeline, with durations and progress
- (c) Data flows
- (d) Network packet flow

<details><summary>Answer</summary>

**(b) Tasks plotted against a calendar timeline, with durations and progress:** PERT/CPM networks show dependencies and the critical path better.
</details>

**135.** In software configuration management, a **baseline** is:
- (a) The first line of code
- (b) A formally reviewed and approved version of a work product that changes only through formal change control
- (c) The minimum hardware requirement
- (d) The project budget

<details><summary>Answer</summary>

**(b) A formally reviewed and approved version of a work product that changes only through formal change control:** Examples: the approved SRS or a release build. Changes to it go through a Change Control Board.
</details>

**136.** ⭐ The design pattern that **converts the interface of a class into another interface clients expect** is:
- (a) Adapter
- (b) Facade
- (c) Decorator
- (d) Proxy

<details><summary>Answer</summary>

**(a) Adapter:** Adapter is a structural pattern, like a power-plug adapter.
</details>

**137.** The pattern that provides **one simplified interface to a complex subsystem** is:
- (a) Facade
- (b) Singleton
- (c) Observer
- (d) Builder

<details><summary>Answer</summary>

**(a) Facade:** For example, a `PaymentFacade.pay()` method hiding calls to fraud-check, ledger and notification classes.
</details>

**138.** The pattern that **adds responsibilities to an object dynamically** by wrapping it is:
- (a) Decorator
- (b) Factory Method
- (c) Template Method
- (d) Iterator

<details><summary>Answer</summary>

**(a) Decorator:** Java I/O streams are the classic example: `new BufferedReader(new FileReader(f))`.
</details>

**139.** The "Gang of Four" catalogue describes how many design patterns?
- (a) 12
- (b) 23
- (c) 30
- (d) 7

<details><summary>Answer</summary>

**(b) 23:** 5 creational, 7 structural and 11 behavioural patterns (Gamma, Helm, Johnson, Vlissides, 1994).
</details>

**140.** A class that knows or does far too much (an **anti-pattern**) is called a:
- (a) God object
- (b) Singleton
- (c) Facade
- (d) Value object

<details><summary>Answer</summary>

**(a) God object:** Spaghetti code and copy-paste programming are other well-known anti-patterns.
</details>

**141.** **Halstead's** software science metrics are computed from:
- (a) Lines of code
- (b) The numbers of distinct and total operators and operands
- (c) Cyclomatic complexity
- (d) Function points

<details><summary>Answer</summary>

**(b) The numbers of distinct and total operators and operands:** Vocabulary n = n₁ + n₂, length N = N₁ + N₂, volume V = N log₂ n.
</details>

**142.** **Technical debt** refers to:
- (a) Money owed to software vendors
- (b) The future rework cost of choosing a quick, sub-optimal solution now
- (c) Unpaid licence fees
- (d) Hardware depreciation

<details><summary>Answer</summary>

**(b) The future rework cost of choosing a quick, sub-optimal solution now:** Like financial debt, it gathers "interest": each later change becomes harder until the debt is repaid by refactoring.
</details>

## B7. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025**, **BB Assistant Programmer 2023** and **49th BCS Computer Science (2025)** papers. Past-exam ideas already in this bank: who owns the Product Backlog (Q11), top-down/bottom-up integration (Q33, Q107).

**143.** 📜 In Agile, the **backlog** is the list of: *(49th BCS CS 2025)*
- (a) Completed tasks
- (b) Pending bugs only
- (c) Features and tasks still to be developed
- (d) Rejected requirements

<details><summary>Answer</summary>

**(c) Features and tasks still to be developed:** The product backlog is the ordered list of features, enhancements, fixes and tasks to be built.
</details>

**144.** ⭐ 📜 ______ testing is performed without knowledge of the internal implementation. *(49th BCS CS 2025)*
- (a) White-box
- (b) Black-box
- (c) Unit
- (d) Integration

<details><summary>Answer</summary>

**(b) Black-box:** Black-box testing checks behaviour against the specification (inputs and outputs) only.
</details>

**145.** 📜 In Agile, software is delivered: *(49th BCS CS 2025)*
- (a) At the end of the project
- (b) In small, incremental iterations
- (c) After complete documentation
- (d) Only when all features are done

<details><summary>Answer</summary>

**(b) In small, incremental iterations:** Agile delivers working software frequently in short sprints, each adding an increment.
</details>

**146.** ⭐ 📜 **Adaptive** maintenance is required when: *(49th BCS CS 2025)*
- (a) Errors are found
- (b) User requirements are stable
- (c) Documentation is missing
- (d) The environment (OS, hardware, regulations) changes

<details><summary>Answer</summary>

**(d) The environment (OS, hardware, regulations) changes:** Adaptive = adapt to a changed environment. Fixing bugs is corrective; adding features is perfective; refactoring is preventive.
</details>

**147.** ⭐ 📜 The major drawback of the **Waterfall** model is that it: *(BB AD ICT 2025)*
- (a) Is difficult to manage
- (b) Needs too many resources
- (c) Is inflexible and unsuitable for changing requirements
- (d) Lacks documentation

<details><summary>Answer</summary>

**(c) Is inflexible and unsuitable for changing requirements:** Each phase is frozen before the next starts, so late requirement changes are costly; working software appears only at the end.
</details>

**148.** ⭐ 📜 Integration testing tests the ______ between two software units or modules. *(BB AD ICT 2025)*
- (a) Performance
- (b) Interface
- (c) Functionality
- (d) Security

<details><summary>Answer</summary>

**(b) Interface:** Integration testing checks that modules exchange data and calls correctly through their interfaces.
</details>

**149.** 📜 The design notation that shows the **hierarchical** structure of modules (which module calls which) is a: *(BB Asst. Programmer 2023)*
- (a) Structure chart
- (b) DFD
- (c) ERD
- (d) Use-case diagram

<details><summary>Answer</summary>

**(a) Structure chart:** A structure chart shows the module hierarchy and calls in structured design. A DFD shows data flow, an ERD shows data relationships.
</details>
