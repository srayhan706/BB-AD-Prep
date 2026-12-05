# 🛠️ Software Engineering: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **9 of 12** · 🟠 **P2** · about **4–5 of 70** Preliminary MCQs (mostly definitions, so easy marks), plus SDLC-model comparisons, testing, UML and estimation numericals in the 150-mark written paper.\
> **Syllabus sub-topics:** Software and its characteristics · SDLC and process models (Waterfall, V, Incremental, Prototype, Spiral, RAD, RUP) · Agile, Scrum, Kanban, XP, DevOps · Requirements engineering and SRS · Analysis and design: DFD, cohesion and coupling, architecture, design patterns, SOLID · UML · Testing: levels, types, black-box and white-box techniques · Project management: estimation (COCOMO, FP), PERT/CPM, risk · Quality (CMMI, ISO), maintenance and configuration management.\
> **Practice after reading:** `Preliminary/ICT/03 - Software Engineering/SE_MCQ` · **Written model answers:** `Written/ICT/07 - Software Engineering/SE_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All numerical answers below were checked by computing them.

---

## 📑 Contents

1. 🟢 Software and software engineering
2. 🔴 SDLC phases
3. 🔴 Software process models
4. 🔴 Agile, Scrum, Kanban, XP and DevOps
5. 🔴 Requirements engineering
6. 🟠 Analysis and design
7. 🟠 UML
8. 🔴 Software testing
9. 🟠 Project management and estimation
10. 🟠 Quality, maintenance and configuration management
11. ⚠️ Exam traps and quick revision

---

## 🟢 1. Software and software engineering

### 1.1 Definitions

- **Software** = computer programs + associated **documentation** + **data** (configuration files, user manuals).
- **Software engineering (IEEE):** the application of a **systematic, disciplined, quantifiable approach** to the development, operation and maintenance of software. The term became popular at the **NATO Software Engineering Conference (1968)**, held because of the **software crisis**.
- **Software crisis:** projects were **late, over budget, unreliable and hard to maintain** as software grew larger and more complex. SE grew as the answer.

### 1.2 Characteristics of software

1. Software is **developed/engineered**, not manufactured in the classical sense (cost is in design, not production).
2. Software **does not wear out**, but it **deteriorates** because of changes (each change can introduce new defects).
3. Most software is still custom-built, though reuse (components, libraries) keeps increasing.

```
 Hardware failure rate: "bathtub curve"          Software failure rate: idealised vs actual
   failure                                         failure
   rate  \                         /               rate   \     change   change
          \  infant              /  wear out              \     /\       /\
           \ mortality          /                          \   /  \     /  \    actual curve
            \________________/                              \_/    \___/    \__ (rises with changes)
                 useful life                                 ______________________ idealised
           -------------------------> time                 -------------------------> time
```

### 1.3 Types of software

System software (OS, drivers, compilers) · application software (core banking, MS Office) · embedded software (ATMs, cars) · web and mobile apps · AI software · engineering/scientific software · product-line software. **Generic (product)** software is sold to many customers; **bespoke (custom)** software is built for one customer.

### 1.4 Software quality attributes

| Attribute | Meaning |
|---|---|
| **Correctness** | Meets the specification |
| **Reliability** | Works without failure for a given time under given conditions |
| **Efficiency / performance** | Good use of resources and response time |
| **Usability** | Easy to learn and use |
| **Maintainability** | Easy to fix and change |
| **Portability** | Easy to move to another platform |
| **Security** | Resists unauthorised access |
| **Scalability** | Handles growth in users or data |
| Reusability, interoperability, testability | |

📝 **McCall's quality model** groups factors into **product operation** (correctness, reliability, efficiency, integrity, usability), **product revision** (maintainability, flexibility, testability) and **product transition** (portability, reusability, interoperability). **ISO/IEC 25010** is the current product-quality standard (functional suitability, performance efficiency, compatibility, usability, reliability, security, maintainability, portability).

---

## 🔴 2. SDLC phases

The **Software Development Life Cycle (SDLC)** is the structured sequence of stages that a software product goes through.

| # | Phase | Main activities | Output |
|---|---|---|---|
| 1 | **Planning / feasibility study** | Define scope, check whether the project is worthwhile and possible | Feasibility report, project plan |
| 2 | **Requirements analysis** | Gather and analyse what users need | **SRS** (Software Requirements Specification) |
| 3 | **Design** | High-level (architecture, modules) and low-level (algorithms, data structures, database) design | **SDD** (Software Design Document) |
| 4 | **Implementation (coding)** | Write and unit-test the code | Source code |
| 5 | **Testing** | Integration, system and acceptance testing | Test reports, defect logs |
| 6 | **Deployment** | Install in the production environment, migrate data, train users | Live system |
| 7 | **Maintenance** | Fix defects, adapt and enhance | Updated versions |

📝 **The most expensive phase over a product's life is maintenance** (often 60% or more of total cost). Errors found later cost far more to fix: a requirements error found in production can cost **100 times** more than one found during requirements.

---

## 🔴 3. Software process models

### 3.1 Waterfall model

**Linear sequential** model (described by **Winston Royce, 1970**): each phase must be completed before the next begins, with little going back.

```
 Requirements --> Design --> Implementation --> Testing --> Deployment --> Maintenance
   (each phase "flows down" to the next; a signed-off document closes each phase)
```

| Advantages | Disadvantages |
|---|---|
| Simple, easy to understand and manage | **Inflexible**: changing requirements is hard and costly |
| Clear milestones and documentation | Working software appears **only late** |
| Good when requirements are **clear, fixed and well understood** | Errors found late are expensive |
| Suits small projects and fixed-price contracts | Customer sees the product only at the end; high risk |

### 3.2 V-model (Verification and Validation model)

An extension of waterfall in which **each development phase has a matching testing phase**. Test planning starts early.

```
 Requirements analysis  ------------------------------------>  Acceptance testing
      System design  -------------------------------->  System testing
         Architecture design  ------------------>  Integration testing
             Module design  ---------->  Unit testing
                          \            /
                           Coding (bottom of the V)
   (left side = verification)          (right side = validation)
```

- **Good for:** safety-critical systems (medical, aviation) and projects with **clear, stable requirements**.
- **Drawbacks:** as rigid as waterfall; no early prototypes.

### 3.3 Incremental model

The system is built and delivered in **increments** (small working parts). Each increment adds functionality; the first is often the **core product**.
- **Advantages:** early delivery of useful parts, easier testing, lower initial cost, customer feedback after each increment.
- **Disadvantages:** needs good planning and a clear overall architecture; total cost may be higher.

### 3.4 Iterative model

Start with a simple version of the whole system and **refine it in repeated cycles** (iterations) until it is complete. **Incremental** adds new pieces; **iterative** improves the same pieces. Most modern methods (Agile, RUP) are **iterative and incremental**.

### 3.5 Prototype model

Build a **quick working model (prototype)** to help users and developers understand requirements, then refine.

| Type | Description |
|---|---|
| **Throwaway (rapid) prototype** | Built quickly to clarify requirements, then **discarded**; the real system is built properly |
| **Evolutionary prototype** | Refined repeatedly until it **becomes the final system** |

- **Best when requirements are unclear** (users "know it when they see it"), and for user-interface design.
- **Risks:** users may think the prototype is nearly finished; poor design choices may survive into the product.

### 3.6 Spiral model (Barry Boehm, 1986)

A **risk-driven** model combining iterative development with the systematic steps of waterfall. Each loop of the spiral is a phase, divided into **four quadrants**:

```
               1. Determine objectives,          2. Evaluate alternatives;
                  alternatives, constraints          IDENTIFY AND RESOLVE RISKS
                               \                    /  (prototypes, analysis)
                                \      _______     /
                                 \    /  ___  \   /
                                     |  / o \  |          cost grows with each loop (radius)
                                 /    \  \___/ /  \
                                /      \______/    \
               4. Plan the next iteration          3. Develop and verify
                  (review with customer)              the next-level product
```

- **Radius** of the spiral = **cumulative cost**; **angle** = progress.
- **Best for:** **large, complex, high-risk** projects (new technology, mission-critical systems).
- **Drawbacks:** expensive, needs risk-assessment expertise, complex to manage; overkill for small projects.

📝 **Spiral = risk-driven**; **Prototype = unclear requirements**; **Waterfall = clear, fixed requirements**; **Agile = frequently changing requirements**.

### 3.7 RAD (Rapid Application Development)

Fast development (e.g. 60–90 days) using **component reuse**, code generators/4GL tools, prototyping and parallel teams. Phases: business modelling → data modelling → process modelling → application generation → testing and turnover.
- **Needs:** well-modularised systems, skilled developers, committed users. **Not suited** to high-risk or performance-critical systems or to projects that cannot be split into modules.

### 3.8 RUP (Rational Unified Process)

An iterative, use-case-driven, architecture-centric process (IBM Rational) with **four phases**: **Inception** (scope, business case) → **Elaboration** (architecture, major risks) → **Construction** (build) → **Transition** (deploy to users). Each phase has several iterations across disciplines (requirements, design, implementation, test).

### 3.9 Other models

- **Big Bang:** little planning; code first (only for tiny/experimental projects).
- **Component-based development (CBSE):** assemble the system from reusable components.
- **Formal methods model:** mathematical specification and verification (safety-critical systems).
- **Cleanroom:** formal specification + statistical testing to prevent defects.

### 3.10 Comparison of models

| Model | Requirements | Risk handling | Customer involvement | Flexibility | Best for |
|---|---|---|---|---|---|
| **Waterfall** | Clear and fixed | Low | At start and end | Low | Small, well-understood projects |
| **V-model** | Clear and fixed | Low–medium | Low | Low | Safety-critical, test-heavy projects |
| **Incremental** | Mostly clear, can grow | Medium | After each increment | Medium | Early partial delivery |
| **Prototype** | **Unclear** | Medium | **High** | High | UI-heavy, unclear needs |
| **Spiral** | Can evolve | **High (explicit risk analysis)** | Medium | High | **Large, high-risk** projects |
| **RAD** | Clear, modular | Low | High | Medium | Short deadlines, modular systems |
| **Agile** | **Changing** | Medium (short feedback loops) | **Continuous** | **Very high** | Dynamic business needs |

---

## 🔴 4. Agile, Scrum, Kanban, XP and DevOps

### 4.1 Agile Manifesto (2001)

Written by 17 developers at Snowbird, Utah. **Four values** (the items on the left are valued **more**, though the right still has value):

1. **Individuals and interactions** over processes and tools
2. **Working software** over comprehensive documentation
3. **Customer collaboration** over contract negotiation
4. **Responding to change** over following a plan

**Some of the 12 principles:** satisfy the customer through **early and continuous delivery**; **welcome changing requirements**, even late; deliver working software **frequently** (weeks rather than months); business people and developers work **together daily**; build projects around **motivated individuals**; **face-to-face conversation**; **working software is the primary measure of progress**; sustainable pace; technical excellence; **simplicity** (maximising the work not done); **self-organising teams**; regular **reflection and adjustment**.

| Basis | Traditional (Waterfall) | Agile |
|---|---|---|
| Approach | Plan-driven, sequential | Iterative and incremental |
| Requirements | Fixed upfront | Evolve; change welcomed |
| Delivery | One big release at the end | Frequent small releases |
| Customer | Involved at start and end | **Continuously involved** |
| Documentation | Heavy | Just enough |
| Testing | After coding | **Continuous**, within each iteration |
| Team | Hierarchical, role-based | Self-organising, cross-functional |
| Measure of progress | Phase completion, documents | **Working software** |
| Risk | Found late | Found early |

### 4.2 Scrum

**Scrum** is the most popular Agile framework (Ken Schwaber and Jeff Sutherland; defined in the *Scrum Guide*). Work is done in fixed-length iterations called **sprints**.

```
 Product Backlog --> Sprint Planning --> Sprint Backlog --> [ Sprint: 1-4 weeks; Daily Scrum ]
                                                                         |
                                                                         v
                     Sprint Retrospective <-- Sprint Review <-- Increment (usable, "Done")
```

**Accountabilities (roles):**

| Role | Responsibilities |
|---|---|
| **Product Owner** | Owns and **orders the Product Backlog**; maximises the **value** of the product; represents stakeholders; one person, not a committee |
| **Scrum Master** | **Servant-leader and coach**; ensures Scrum is understood and followed; **removes impediments**; facilitates events. Not a project manager |
| **Developers** | Cross-functional, self-managing people who **create the increment** each sprint (typically **10 or fewer** people in the whole Scrum team) |

**Events (timeboxes for a one-month sprint):**

| Event | Purpose | Timebox |
|---|---|---|
| **Sprint** | Container for all other events; produces a usable increment | **1 month or less** (often 2 weeks) |
| **Sprint Planning** | Decide the **sprint goal** and what to do and how | Up to **8 hours** |
| **Daily Scrum** | Developers inspect progress toward the sprint goal and plan the next 24 hours | **15 minutes** |
| **Sprint Review** | Show the increment to stakeholders; adapt the Product Backlog | Up to **4 hours** |
| **Sprint Retrospective** | Inspect the team's **process** and plan improvements | Up to **3 hours** |

**Artifacts (with commitments):**

| Artifact | Commitment |
|---|---|
| **Product Backlog**: ordered list of everything needed in the product | **Product Goal** |
| **Sprint Backlog**: sprint goal + selected items + delivery plan | **Sprint Goal** |
| **Increment**: usable, done work | **Definition of Done** |

📝 **Sprint Review** inspects the **product**; **Sprint Retrospective** inspects the **process**. Only the Product Owner can cancel a sprint.

**Related Agile terms:**
- **User story:** "As a **〈user〉**, I want **〈goal〉** so that **〈benefit〉**." Good stories follow **INVEST**: Independent, Negotiable, Valuable, Estimable, Small, Testable. **Acceptance criteria** define when a story is complete.
- **Epic:** a large story split into smaller ones.
- **Story points:** relative effort estimates (often Fibonacci-like 1, 2, 3, 5, 8, 13); estimated with **Planning Poker**.
- **Velocity:** story points completed per sprint (used for forecasting).
- **Burndown chart:** remaining work vs time; **burnup chart:** completed work vs time.
- **Definition of Done (DoD):** shared checklist for "done" (coded, reviewed, tested, documented).
- **Backlog refinement (grooming):** ongoing detailing and estimating of backlog items.
- **Timeboxing:** fixed maximum duration for an activity.

### 4.3 Kanban

A **visual, flow-based** method (from Toyota's lean manufacturing).
- **Kanban board** with columns such as To Do → In Progress → Testing → Done.
- **WIP (Work-In-Progress) limits** per column prevent overload and expose bottlenecks.
- **Continuous flow**, no fixed sprints; measures **lead time** (request to delivery) and **cycle time** (start to finish).

| Scrum | Kanban |
|---|---|
| Fixed-length sprints | Continuous flow |
| Defined roles (PO, SM, Developers) | No required roles |
| Changes wait for the next sprint | Changes can be added any time (within WIP limits) |
| Velocity | Lead time and cycle time |
| Board reset each sprint | Persistent board |

### 4.4 Extreme Programming (XP)

**XP** (Kent Beck, late 1990s) emphasises engineering practices. Values: **communication, simplicity, feedback, courage, respect**.

**Practices:** **pair programming** (two developers at one computer: driver and navigator) · **Test-Driven Development (TDD)** · **continuous integration** · **refactoring** · **small releases** · simple design · collective code ownership · coding standards · on-site customer · sustainable pace (40-hour week) · planning game.

**TDD cycle: Red → Green → Refactor:** write a failing test first, write just enough code to pass it, then clean up the code.

### 4.5 Lean and other methods

- **Lean software development:** eliminate waste, build quality in, deliver fast, defer commitment, respect people, optimise the whole.
- **FDD** (Feature-Driven Development), **DSDM** (uses **MoSCoW** prioritisation), **Crystal**, **SAFe** (Scaled Agile Framework for large organisations).
- **BDD** (Behaviour-Driven Development): tests written as scenarios in plain language (Given–When–Then).

### 4.6 DevOps and CI/CD

**DevOps** combines **development and operations** through culture, automation and shared responsibility to deliver software **faster and more reliably**.

```
   Plan --> Code --> Build --> Test --> Release --> Deploy --> Operate --> Monitor --+
    ^                                                                              |
    +------------------------------ feedback ---------------------------------------+
```

| Term | Meaning |
|---|---|
| **Continuous Integration (CI)** | Developers merge code into a shared repository **frequently** (several times a day); each merge triggers an **automated build and tests** |
| **Continuous Delivery (CD)** | Code is always in a **releasable** state; release to production needs a **manual approval** |
| **Continuous Deployment** | Every change that passes the pipeline is released to production **automatically** |
| **Infrastructure as Code (IaC)** | Servers and networks defined in code (Terraform, Ansible) |
| Blue-green deployment | Two identical environments; switch traffic to the new one, roll back instantly |
| Canary release | Release to a small share of users first |
| **DevSecOps** | Security checks built into the pipeline |

**Tools:** Git/GitHub/GitLab (version control) · **Jenkins**, GitHub Actions, GitLab CI (CI/CD) · Maven, Gradle (build) · **Docker**, **Kubernetes** (containers) · Ansible, Terraform (configuration/IaC) · Prometheus, Grafana, ELK (monitoring) · Selenium, JUnit (testing) · SonarQube (code quality).

---

## 🔴 5. Requirements engineering

### 5.1 Types of requirements

| Basis | **Functional requirements** | **Non-functional requirements (NFRs)** |
|---|---|---|
| Describe | **What** the system must do (features, behaviour) | **How well** the system does it (qualities, constraints) |
| Example (bank) | "The system shall transfer funds between a customer's own accounts." | "A fund transfer shall complete within 3 seconds for 95% of requests." |
| Other examples | Login, generate statement, calculate interest | Performance, security, availability (99.9%), usability, scalability, reliability, maintainability, legal compliance |
| Testing | Functional testing | Performance, security, usability testing |
| If missing | Feature is absent | System may be unusable even though features exist |

- **Domain requirements:** come from the application domain (e.g. interest calculation rules set by Bangladesh Bank circulars).
- **User requirements** (natural language, for customers) vs **system requirements** (detailed, for developers).

### 5.2 Requirements engineering process

```
 Feasibility --> Elicitation --> Analysis and negotiation --> Specification (SRS) --> Validation
                                                                                       |
                         Requirements management (change control, traceability) <------+
```

**1. Feasibility study:**

| Type | Question |
|---|---|
| **Technical** | Can it be built with available technology and skills? |
| **Economic** | Do the benefits exceed the costs (**cost-benefit analysis**, ROI, payback period)? |
| **Operational** | Will users accept and use it? Does it fit business processes? |
| **Schedule** | Can it be finished in time? |
| **Legal** | Does it comply with laws and regulations (data protection, banking rules)? |

Memory aid: **TELOS** (Technical, Economic, Legal, Operational, Schedule).

**2. Elicitation techniques:** **interviews** (structured or unstructured), **questionnaires/surveys** (many users), **observation** (watching users work), **document analysis**, **workshops / JAD** (Joint Application Development) sessions, **brainstorming**, **prototyping**, **use cases** and scenarios, focus groups.

**3. Analysis:** detect conflicts, ambiguities and gaps; prioritise. **MoSCoW prioritisation:** **M**ust have · **S**hould have · **C**ould have · **W**on't have (this time).

**4. Specification:** write the **SRS**.

**5. Validation:** check that the requirements describe what the customer really wants: **reviews/inspections**, prototyping, test-case generation, checking with a requirements traceability matrix.

**6. Requirements management:** controlled change process; **Requirements Traceability Matrix (RTM)** links each requirement to design elements, code and test cases (forward and backward traceability).

### 5.3 SRS (Software Requirements Specification)

The SRS is the formal document that describes **what** the system will do (not how). Standard: **IEEE 830** (now ISO/IEC/IEEE 29148).

**Typical contents:** introduction (purpose, scope, definitions, references) · overall description (product perspective, functions, user classes, constraints, assumptions) · specific requirements (functional, external interfaces, performance, security, other NFRs) · appendices.

**Characteristics of a good SRS:** **correct**, **unambiguous** (only one interpretation), **complete**, **consistent** (no conflicts), **ranked** for importance/stability, **verifiable** (testable), **modifiable**, **traceable**.

📝 "The system shall be user-friendly" is **not verifiable**; "a new teller can complete a deposit within 2 minutes after 1 hour of training" is.

---

## 🟠 6. Analysis and design

### 6.1 Structured analysis tools

**Data Flow Diagram (DFD):** shows how **data flows** through a system (not control or timing).

| Symbol (Yourdon/DeMarco) | Gane-Sarson | Meaning |
|---|---|---|
| **Circle (bubble)** | Rounded rectangle | **Process** (transforms data) |
| **Arrow** | Arrow | **Data flow** |
| **Open rectangle / parallel lines** | Open-ended rectangle | **Data store** |
| **Rectangle (square)** | Square | **External entity** (source/sink: customer, bank) |

- **Level 0 DFD = context diagram:** the whole system as **one process** with its external entities.
- Level 1, 2 … decompose processes further (**levelling**); inputs and outputs must balance between levels.
- Rules: data cannot flow directly between two external entities or two data stores; every process needs at least one input and one output.

**Other tools:**
- **Data dictionary:** central repository of definitions of all data elements, flows and stores (name, type, size, meaning).
- **ERD** (entity-relationship diagram): data structure (see `02_DBMS_Notes`).
- **Structure chart:** hierarchy of modules and their calls (structured design).
- **Decision table / decision tree:** represent complex business rules (conditions → actions). A decision table with n binary conditions has **2ⁿ** rules.
- **Flowchart:** control flow (oval = start/end, rectangle = process, **diamond = decision**, parallelogram = input/output).
- **Pseudocode / structured English.**
- **State transition diagram:** states and events (useful for ATM sessions).

### 6.2 Design concepts

- **Abstraction:** focus on essential features, hide details (procedural and data abstraction).
- **Modularity:** divide software into separately named, addressable **modules**.
- **Information hiding (Parnas, 1972):** each module hides its design decisions behind an interface.
- **Stepwise refinement (Wirth):** top-down decomposition from general to detailed.
- **Separation of concerns**, **functional independence** (measured by cohesion and coupling), **refactoring**.
- **Top-down design** (start from the main function and decompose) vs **bottom-up design** (build from reusable components upward).

### 6.3 Cohesion and coupling

**Goal: high cohesion and low coupling.**

- **Cohesion** = how strongly the elements **inside one module** belong together (intra-module).
- **Coupling** = how strongly **different modules depend on each other** (inter-module).

**Cohesion types (best → worst):**

| # | Cohesion | Elements are grouped because they … | Example |
|---|---|---|---|
| 1 | **Functional** (best) | All contribute to **one single, well-defined task** | `calculateInterest()` |
| 2 | **Sequential** | Output of one is the input of the next | Read → validate → format a record |
| 3 | **Communicational** | Operate on the **same data** | Functions that all use the customer record |
| 4 | **Procedural** | Follow a fixed order of execution (but different data) | |
| 5 | **Temporal** | Are executed at the **same time** | Initialisation/startup routines |
| 6 | **Logical** | Are logically similar; one is selected by a flag | "All input routines" module |
| 7 | **Coincidental** (worst) | Have **no meaningful relationship** | A "Utilities" module of unrelated functions |

**Coupling types (best → worst):**

| # | Coupling | Modules share … |
|---|---|---|
| 1 | **No coupling** / **Data** (best) | Only **elementary data parameters** |
| 2 | **Stamp** | A **whole data structure**, of which only part is used |
| 3 | **Control** | **Control flags** that direct the other module's logic |
| 4 | **External** | An externally imposed format, protocol or device |
| 5 | **Common** | **Global data** |
| 6 | **Content** (worst) | One module **directly modifies or jumps into** another's internals |

Memory aids: cohesion **"Fun Sequential Communication Procedures Take Logical Coincidences"**; coupling **"Data Stamps Control External Common Content"**.

### 6.4 Software architecture styles

| Style | Description | Example |
|---|---|---|
| **Layered (n-tier)** | Layers each use only the one below (presentation → business → data) | Internet banking |
| **Client-server** | Clients request services from servers | ATM ↔ bank host |
| **MVC** (Model-View-Controller) | **Model** (data and business logic), **View** (UI), **Controller** (handles input, updates model/view) | Web frameworks (Spring MVC, Django, Laravel) |
| **Microservices** | Small, independently deployable services communicating over APIs | Modern digital banking platforms |
| **Monolithic** | One single deployable unit | Older core banking systems |
| **Event-driven** | Components react to events (publish/subscribe, message queues) | Fraud alerts on transactions |
| **Pipe-and-filter** | Data passes through a chain of processing steps | Compilers, ETL |
| **SOA** (Service-Oriented Architecture) | Reusable services via an enterprise service bus (often SOAP) | Bank integration layer |
| Repository (data-centred) | Components share a central data store | IDEs, CASE tools |
| Peer-to-peer | Nodes are both clients and servers | BitTorrent, blockchain |

| Monolith | Microservices |
|---|---|
| One codebase, one deployment | Many small services, deployed independently |
| Simple to start, test and deploy | Complex (network calls, distributed data, monitoring) |
| One failure can bring down everything | Failures isolated |
| Scale the whole app | Scale each service separately |
| One technology stack | Each service can use different technology |

### 6.5 Design principles

**SOLID (Robert C. Martin):**

| Principle | Meaning |
|---|---|
| **S**ingle Responsibility | A class should have **only one reason to change** |
| **O**pen/Closed | Open for **extension**, closed for **modification** |
| **L**iskov Substitution | Objects of a subclass must be usable wherever the parent is expected without breaking behaviour |
| **I**nterface Segregation | Many small, specific interfaces are better than one large general one |
| **D**ependency Inversion | Depend on **abstractions**, not concrete classes |

**Others:** **DRY** (Don't Repeat Yourself) · **KISS** (Keep It Simple) · **YAGNI** (You Aren't Gonna Need It) · **Law of Demeter** (talk only to immediate friends) · composition over inheritance.

### 6.6 Design patterns

**Design patterns** are reusable solutions to common design problems; the classic catalogue of **23 patterns** is by the **"Gang of Four" (GoF)**: Gamma, Helm, Johnson, Vlissides (1994).

| Category | Purpose | Patterns |
|---|---|---|
| **Creational** (5) | Object creation | **Singleton** (only one instance, global access: logger, configuration), **Factory Method**, **Abstract Factory**, **Builder**, **Prototype** |
| **Structural** (7) | Composing classes/objects | **Adapter** (converts one interface to another), **Decorator** (adds behaviour dynamically), **Facade** (simple interface to a complex subsystem), **Proxy** (placeholder controlling access), Composite (tree of objects), Bridge, Flyweight |
| **Behavioural** (11) | Communication between objects | **Observer** (publish/subscribe: notify all dependents), **Strategy** (interchangeable algorithms), **Command**, **Iterator**, **State**, **Template Method**, Chain of Responsibility, Mediator, Memento, Visitor, Interpreter |

**Anti-patterns:** common bad solutions: God object, spaghetti code, copy-paste programming, golden hammer.

---

## 🟠 7. UML

### 7.1 Overview

**UML (Unified Modeling Language)** is the standard visual language for modelling object-oriented systems, created by the "**Three Amigos**" (**Grady Booch, James Rumbaugh, Ivar Jacobson**) at Rational and standardised by the **OMG** (Object Management Group). **UML 2.x has 14 diagram types.**

| Structural (static) diagrams: 7 | Behavioural (dynamic) diagrams: 7 |
|---|---|
| **Class** | **Use case** |
| **Object** | **Activity** |
| **Component** | **State machine** (statechart) |
| **Deployment** | **Sequence** (interaction) |
| **Package** | **Communication** (collaboration) (interaction) |
| Composite structure | Timing (interaction) |
| Profile | Interaction overview (interaction) |

📝 **Interaction diagrams** (a subset of behavioural) = sequence, communication, timing, interaction overview.

### 7.2 Class diagram

```
   +---------------------------+
   |         Account           |   <- class name
   +---------------------------+
   | - accNo : String          |   <- attributes
   | - balance : double        |
   +---------------------------+
   | + deposit(amt : double)   |   <- operations
   | + getBalance() : double   |
   +---------------------------+
```

| Visibility symbol | Meaning |
|---|---|
| `+` | Public |
| `-` | Private |
| `#` | Protected |
| `~` | Package |

**Relationships:**

| Relationship | Notation | Meaning |
|---|---|---|
| **Association** | Plain line | Objects are connected |
| **Aggregation** | Line with **hollow diamond** ◇ at the whole | "Has-a"; part can exist alone |
| **Composition** | Line with **filled diamond** ◆ at the whole | "Part-of"; part dies with the whole |
| **Generalisation (inheritance)** | Line with **hollow triangle** at the parent | "Is-a" |
| **Realisation** | **Dashed** line with hollow triangle | A class implements an interface |
| **Dependency** | **Dashed arrow** | One class uses another temporarily |

**Multiplicity:** `1` (exactly one) · `0..1` (zero or one) · `*` or `0..*` (many) · `1..*` (at least one). Example: Customer `1` —— `0..*` Account.

### 7.3 Use case diagram

- **Actor** (stick figure): a role outside the system (Customer, Teller, Bangladesh Bank system).
- **Use case** (ellipse): a function that gives value to an actor (Withdraw Cash, Check Balance).
- **System boundary** (rectangle).
- **`<<include>>`:** the base use case **always** includes another (Withdraw Cash includes Authenticate User). Arrow points **to the included** use case.
- **`<<extend>>`:** **optional/conditional** behaviour added to a base use case (Print Receipt extends Withdraw Cash). Arrow points **to the base** use case.
- **Generalisation** between actors or between use cases.

### 7.4 Other key diagrams

- **Sequence diagram:** objects arranged horizontally with vertical **lifelines**; **messages in time order** (top to bottom); activation bars show when an object is active. Good for showing a single scenario (e.g. ATM withdrawal: Customer → ATM → Bank Server → Account).
- **Communication (collaboration) diagram:** the same interactions but emphasising **links between objects**, with numbered messages.
- **Activity diagram:** **workflow** of activities (like a flowchart) with decisions, **fork/join** bars for parallel activities, and **swimlanes** for responsibilities.
- **State machine diagram:** **states** of one object and **transitions** triggered by events (account: Active → Dormant → Closed).
- **Component diagram:** software components and their interfaces. **Deployment diagram:** hardware **nodes** and the software artifacts deployed on them. **Package diagram:** grouping of model elements.

---

## 🔴 8. Software testing

### 8.1 Basic terms

- **Testing:** executing software to **find defects** and check it meets requirements. **Testing shows the presence of defects, not their absence** (Dijkstra).
- **Error (mistake)** → **Fault (defect/bug)** → **Failure:** a human **error** introduces a **fault** into the code or document; when the faulty code runs, it may cause a **failure** (observable wrong behaviour).
- **Debugging** = locating and fixing the cause of a failure (done by developers); testing = finding failures (by testers).
- **Test case:** inputs, preconditions, steps and **expected result**. **Test suite:** a set of test cases. **Test plan:** scope, approach, resources, schedule, entry/exit criteria (**IEEE 829**). **Test oracle:** the source of expected results.

**Seven testing principles (ISTQB):**
1. Testing shows the presence of defects, not their absence.
2. **Exhaustive testing is impossible** (use risk-based selection).
3. **Early testing** saves time and money (shift left).
4. **Defects cluster together** (a few modules contain most defects: Pareto 80/20).
5. **Pesticide paradox:** repeating the same tests stops finding new bugs; update the tests.
6. Testing is **context-dependent** (a banking app is tested differently from a game).
7. **Absence-of-errors fallacy:** bug-free software that does not meet users' needs is still useless.

### 8.2 Verification vs validation

| Basis | **Verification** | **Validation** |
|---|---|---|
| Question | "Are we building the product **right**?" | "Are we building the **right product**?" |
| Checks | Conformance to the **specification** | Meets the **user's real needs** |
| Type | **Static**: reviews, walkthroughs, inspections, desk-checking | **Dynamic**: executing the software (testing) |
| When | During development, before validation | After verification, on the built product |
| By | QA team, developers | Testers, users |
| V-model side | Left | Right |

### 8.3 Levels of testing

| Level | What is tested | By | Notes |
|---|---|---|---|
| **Unit testing** | Individual functions/classes in isolation | Developers | White-box; frameworks JUnit, NUnit, pytest |
| **Integration testing** | Interfaces and interaction between modules | Developers/testers | Approaches below |
| **System testing** | The **complete, integrated system** against the SRS | Independent test team | Functional + non-functional; black-box |
| **Acceptance testing (UAT)** | Whether the system is acceptable to **users/customer** | Users/customer | Decides go-live |

**Integration approaches:**

| Approach | How | Needs |
|---|---|---|
| **Big bang** | Integrate everything at once | Nothing; but faults are hard to locate |
| **Top-down** | Start with top modules; lower modules not ready are simulated | **Stubs** (simulate **called**, lower modules) |
| **Bottom-up** | Start with lowest modules; higher modules simulated | **Drivers** (simulate **calling**, higher modules) |
| **Sandwich (hybrid)** | Combination of top-down and bottom-up | Both |
| Incremental | Add one module at a time | |

📝 **Stub** = dummy **called** module (top-down). **Driver** = dummy **calling** module (bottom-up).

**Acceptance testing types:**
- **Alpha testing:** by internal staff/selected users **at the developer's site**, in a controlled environment.
- **Beta testing:** by real users **at their own sites** (field testing) before the final release.
- Operational acceptance (backup, recovery, maintenance), contract and regulatory acceptance.

### 8.4 Types of testing

| Type | Purpose |
|---|---|
| **Functional testing** | Checks features against functional requirements |
| **Regression testing** | Re-runs tests after a change to make sure **existing features still work** (heavily automated) |
| **Smoke testing** ("build verification") | Quick, **broad, shallow** check that the critical functions of a **new build** work, so deeper testing can start |
| **Sanity testing** | Quick, **narrow, deep** check that a **specific fix or change** works |
| **Re-testing (confirmation)** | Re-runs a failed test after its defect is fixed |
| **Performance testing** | Speed, response time, throughput |
| **Load testing** | Behaviour under **expected** peak load |
| **Stress testing** | Behaviour **beyond** normal limits, to find the breaking point and check recovery |
| Spike testing | Sudden large increases in load |
| Soak / endurance testing | Sustained load over a long period (memory leaks) |
| Volume testing | Large amounts of data |
| Scalability testing | Growth in users/data |
| **Security testing** | Vulnerabilities (penetration testing, VA) |
| **Usability testing** | Ease of use with real users |
| Compatibility testing | Different browsers, devices, OSs |
| Recovery testing | Recovery after crashes and failures |
| Installation testing | Install, upgrade, uninstall |
| Localisation / internationalisation | Language, currency, date formats (Bangla, BDT) |
| **Exploratory testing** | Simultaneous learning, test design and execution without scripts |
| Ad hoc / monkey testing | Random, informal testing |
| Mutation testing | Deliberately change code ("mutants") to check whether the tests catch it (measures test quality) |
| A/B testing | Compare two versions with real users |

### 8.5 Black-box testing techniques

**Black-box testing** checks behaviour against the specification **without knowledge of the internal code**. Done by testers; used at all levels, especially system and acceptance.

**1. Equivalence partitioning (EP):** divide inputs into classes expected to behave the same; test **one value from each class**.\
Example: transfer amount valid from 100 to 50,000 → partitions: < 100 (invalid), 100–50,000 (valid), > 50,000 (invalid) → test 50, 10,000, 60,000.

**2. Boundary Value Analysis (BVA):** errors cluster at **edges**, so test at and around each boundary.\
Example: valid range **1–100** → test **0, 1, 2, 99, 100, 101** (min − 1, min, min + 1, max − 1, max, max + 1).\
📝 For n independent variables, basic BVA (min, min+, nominal, max−, max for each, one variable at a time) gives **4n + 1** test cases; robust BVA (adding min− and max+) gives **6n + 1**.

**3. Decision table testing:** list combinations of conditions and the resulting actions (business rules: loan approval by income and credit score). n binary conditions → up to **2ⁿ** rules.

**4. State transition testing:** test valid and invalid transitions between states (ATM card: three wrong PINs → card blocked).

**5. Use case testing, error guessing, cause-effect graphing, pairwise (all-pairs) testing.**

### 8.6 White-box testing techniques

**White-box (glass-box, structural) testing** uses knowledge of the **internal code**. Done mostly by developers at the unit level.

| Coverage | Requirement | Strength |
|---|---|---|
| **Statement coverage** | Every **statement** executed at least once | Weakest |
| **Branch (decision) coverage** | Every **branch** (true and false of each decision) taken | Stronger: 100% branch ⇒ 100% statement |
| Condition coverage | Every boolean sub-condition true and false | |
| Multiple-condition coverage | All combinations of sub-conditions | |
| **Path coverage** | Every possible **path** executed | Strongest; often infeasible with loops |
| **Basis path testing** (McCabe) | One test per **independent path**; number = cyclomatic complexity | |

Others: **loop testing** (skip the loop, one pass, two passes, typical, max), **data-flow testing** (definition-use pairs).

### 8.7 Cyclomatic complexity (📝 numerical)

**Cyclomatic complexity V(G)** (Thomas **McCabe, 1976**) measures the number of **linearly independent paths** through a program, i.e. the **minimum number of test cases for basis path coverage**.

Three equivalent formulas (for a connected control-flow graph):
- **V(G) = E − N + 2P** (E = edges, N = nodes, P = number of connected components, usually 1)
- **V(G) = number of decision (predicate) nodes + 1**
- **V(G) = number of regions** in the planar flow graph (including the outer region)

**Example 1:** a flow graph with 9 edges and 7 nodes → V(G) = 9 − 7 + 2 = **4**.

**Example 2:**
```c
int classify(int amt) {
    if (amt <= 0) return -1;          /* decision 1 */
    while (amt > 1000) {              /* decision 2 */
        amt -= 1000;
    }
    if (amt > 500) return 2;          /* decision 3 */
    return 1;
}
```
3 decisions + 1 = **V(G) = 4** → at least 4 test cases for basis path coverage.

**Interpretation:** 1–10 simple, low risk · 11–20 moderate · 21–50 complex, high risk · > 50 untestable. A compound condition `if (a && b)` counts as **two** decisions.

| Basis | Black-box testing | White-box testing |
|---|---|---|
| Knowledge of code | **Not needed** | **Required** |
| Based on | Requirements/specification | Internal structure |
| Done by | Testers, users | Developers |
| Levels | System, acceptance (also integration) | **Unit**, integration |
| Techniques | EP, BVA, decision table, state transition | Statement, branch, path coverage, basis path |
| Finds | Missing/incorrect functions, interface errors | Logic errors, unreachable code, wrong paths |
| Also called | Behavioural, functional, closed-box | Structural, glass-box, clear-box |

**Grey-box testing** uses partial knowledge of internals (common in integration and security testing).

### 8.8 Static testing

Finding defects **without executing** the code.

| Technique | Formality | Led by | Purpose |
|---|---|---|---|
| Informal review | Lowest | Anyone | Quick feedback |
| **Walkthrough** | Low–medium | **The author** | Author explains the work; learning and understanding |
| Technical review (peer review) | Medium | Moderator/technical lead | Technical consensus |
| **Inspection** (Fagan) | **Highest**: defined roles (moderator, author, reader, recorder), checklists, entry/exit criteria, metrics | **Trained moderator** | Find defects formally |

**Static analysis tools** (SonarQube, linters) find coding-standard violations, unused variables, possible null dereferences and security flaws.

### 8.9 Defect management

**Defect life cycle:** New → Assigned → Open → Fixed → **Retest** → Verified → **Closed** (or Reopened; also Rejected, Deferred, Duplicate).

| Basis | **Severity** | **Priority** |
|---|---|---|
| Meaning | **Impact** of the defect on the system | **Urgency** of fixing it |
| Decided by | Tester (technical) | Product owner/manager (business) |
| High severity, low priority | Crash in a rarely used old report | |
| Low severity, high priority | Bank's logo misspelt on the home page | |

**Defect density** = defects / size (per KLOC or per function point).

### 8.10 Test automation

Automate repetitive tests (regression, smoke, performance). Tools: **Selenium** (web UI), **JUnit/TestNG** (Java unit tests), Appium (mobile), **JMeter/LoadRunner** (performance), Postman (API), Cucumber (BDD). Not everything should be automated: exploratory and usability testing need people.

---

## 🟠 9. Project management and estimation

### 9.1 Project management basics

- **Triple constraint (iron triangle):** **scope, time and cost**, with **quality** in the middle. Changing one affects the others.
- **4 Ps of software project management:** **People, Product, Process, Project**.
- **Activities:** planning, estimation, scheduling, staffing, risk management, monitoring and control, reporting.
- **WBS (Work Breakdown Structure):** hierarchical decomposition of the project into **work packages**.
- **Milestone:** a significant point/event (zero duration); **deliverable:** a product delivered to the customer.
- **Brooks's law** (*The Mythical Man-Month*, 1975): "**Adding manpower to a late software project makes it later**" (new people need training and add communication paths: n(n − 1)/2).

### 9.2 Scheduling: Gantt, PERT and CPM

- **Gantt chart** (Henry Gantt): horizontal **bars** showing tasks against time; easy to read; shows progress, but dependencies are weak.
- **PERT** (Program Evaluation and Review Technique): network method for **uncertain** activity durations, using three estimates.
- **CPM** (Critical Path Method): network method with **deterministic** durations; finds the **critical path**.

**PERT expected time:** **tₑ = (O + 4M + P) / 6**, standard deviation **σ = (P − O) / 6**, variance σ².\
Example: O = 2, M = 4, P = 12 days → tₑ = (2 + 16 + 12) / 6 = **5 days**; σ = 10 / 6 ≈ **1.67**; variance ≈ **2.78**.

**Critical path:** the **longest path** through the network; it gives the **minimum project duration**. Activities on it have **zero slack (float)**: delaying any of them delays the whole project.

**Worked example:**

| Activity | Duration (days) | Depends on |
|---|---|---|
| A | 3 | – |
| B | 4 | A |
| C | 2 | A |
| D | 5 | B |
| E | 3 | C |
| F | 2 | D, E |

```
             +--> B (4) --> D (5) --+
   A (3) ----+                      +--> F (2)
             +--> C (2) --> E (3) --+
```

Paths: A-B-D-F = 3 + 4 + 5 + 2 = **14** · A-C-E-F = 3 + 2 + 3 + 2 = 10\
**Critical path = A-B-D-F, project duration = 14 days.** Slack of C and E = 14 − 10 = **4 days**.

**Terms:** ES (earliest start), EF = ES + duration, LS (latest start), LF, **slack = LS − ES = LF − EF**. Forward pass gives ES/EF; backward pass gives LS/LF.

### 9.3 Size and effort estimation

**LOC (Lines of Code):** simple, but language-dependent and available only late; KLOC = thousands of LOC.

**Function Point (FP) analysis** (Allan Albrecht, IBM, 1979): measures **functionality delivered to the user**, independent of language; can be done early from requirements.

| Component | Average weight (IFPUG) |
|---|---|
| **EI** (External Inputs) | 4 |
| **EO** (External Outputs) | 5 |
| **EQ** (External Inquiries) | 4 |
| **ILF** (Internal Logical Files) | 10 |
| **EIF** (External Interface Files) | 7 |

**FP = UFP × VAF**, where **VAF = 0.65 + 0.01 × ΣFᵢ** (14 general system characteristics, each rated 0–5, so ΣFᵢ is 0–70 and VAF ranges 0.65–1.35).

**Example:** 3 EI, 2 EO, 2 EQ, 1 ILF, 1 EIF (all average):\
UFP = 3 × 4 + 2 × 5 + 2 × 4 + 1 × 10 + 1 × 7 = **47**\
With ΣFᵢ = 30 → VAF = 0.65 + 0.30 = 0.95 → **FP = 47 × 0.95 = 44.65**

**COCOMO** (Constructive Cost Model, **Barry Boehm, 1981**):\
**Effort E = a × (KLOC)ᵇ person-months** · **Development time D = c × Eᵈ months** (c = 2.5) · Average staff = E / D

| Mode | Project type | a | b | c | d |
|---|---|---|---|---|---|
| **Organic** | Small team, familiar, flexible requirements (e.g. payroll) | 2.4 | 1.05 | 2.5 | 0.38 |
| **Semi-detached** | Medium size, mixed experience | 3.0 | 1.12 | 2.5 | 0.35 |
| **Embedded** | Tight hardware/regulatory constraints (e.g. ATM firmware, avionics) | 3.6 | 1.20 | 2.5 | 0.32 |

**Example: 32 KLOC**

| Mode | Effort (person-months) | Time (months) | Average staff |
|---|---|---|---|
| Organic | 2.4 × 32^1.05 ≈ **91** | 2.5 × 91^0.38 ≈ **13.9** | ≈ 6.6 |
| Semi-detached | ≈ 146 | ≈ 14.3 | ≈ 10.2 |
| Embedded | ≈ 230 | ≈ 14.3 | ≈ 16.2 |

- **Intermediate COCOMO** multiplies the effort by an **EAF** (Effort Adjustment Factor) from **15 cost drivers** (product, hardware, personnel, project attributes).
- **Detailed COCOMO** applies cost drivers to each phase. **COCOMO II** (1995/2000) suits modern processes (application composition, early design, post-architecture models).

**Other estimation methods:** expert judgement, **Delphi** (anonymous expert rounds until consensus), analogy (compare with similar past projects), **Planning Poker** and story points (Agile), use case points.

### 9.4 Risk management

A **risk** is an uncertain event that, if it happens, affects the project. **Risk exposure = probability × impact (loss)**.\
Example: 30% chance of losing a key developer, cost Tk 5 lakh → exposure = **Tk 1.5 lakh**.

| Risk category | Examples |
|---|---|
| **Project risks** | Schedule slips, budget overrun, staff turnover |
| **Technical (product) risks** | New technology fails, performance not achievable, integration problems |
| **Business risks** | Market change, loss of management support, regulatory change |

**Process:** **identify → analyse (probability, impact) → plan (avoid, mitigate, transfer, accept; contingency plans) → monitor and control**. **RMMM** = Risk Mitigation, Monitoring and Management plan. A **risk register** records each risk, its owner and response.

**Proactive** risk management (plan before problems occur) is better than **reactive** ("fire-fighting").

---

## 🟠 10. Quality, maintenance and configuration management

### 10.1 Quality assurance and control

| Basis | **Quality Assurance (QA)** | **Quality Control (QC)** |
|---|---|---|
| Focus | **Process**: prevent defects | **Product**: find defects |
| Nature | Proactive | Reactive |
| Activities | Process definition, audits, standards, training | **Testing**, inspections, reviews of deliverables |
| Responsibility | Whole team/organisation | Testers, QC team |

**SQA activities:** setting standards, reviews and audits, testing, defect tracking, metrics, change control.

### 10.2 CMMI (Capability Maturity Model Integration)

Developed by the **SEI (Software Engineering Institute), Carnegie Mellon University**. Five **maturity levels**:

| Level | Name | Characteristic |
|---|---|---|
| 1 | **Initial** | Ad hoc, chaotic; success depends on individuals ("heroes") |
| 2 | **Managed** (Repeatable in the old CMM) | Basic project management: requirements, planning, tracking; successes can be repeated |
| 3 | **Defined** | Organisation-wide **standard processes**, documented and tailored |
| 4 | **Quantitatively Managed** | Processes measured and controlled with **statistics/metrics** |
| 5 | **Optimizing** | **Continuous process improvement**, innovation, defect prevention |

📝 Memory aid: "**I M D Q O**" (I Must Do Quality Often).

### 10.3 Other quality standards and methods

- **ISO 9001:** quality management systems (general, all industries); certifiable.
- **ISO/IEC 12207:** software life-cycle processes; **ISO/IEC 25010:** software product quality.
- **Six Sigma:** reduce variation to **3.4 defects per million opportunities**; DMAIC (Define, Measure, Analyse, Improve, Control).
- **TQM (Total Quality Management):** organisation-wide continuous improvement and customer focus.
- **PDCA (Deming) cycle:** Plan → Do → Check → Act.

### 10.4 Reliability metrics

- **MTTF** (Mean Time To Failure): average operating time before a failure.
- **MTTR** (Mean Time To Repair): average time to fix and restore.
- **MTBF** (Mean Time Between Failures) = **MTTF + MTTR**.
- **Availability = MTTF / (MTTF + MTTR) = MTTF / MTBF**.\
  Example: MTTF = 98 hours, MTTR = 2 hours → availability = 98 / 100 = **98%**.
- **ROCOF** (rate of occurrence of failures), **POFOD** (probability of failure on demand).

### 10.5 Software maintenance

| Type | Purpose | Share of effort (typical) |
|---|---|---|
| **Corrective** | **Fix defects** found after delivery | ~20% |
| **Adaptive** | Adapt to a **changed environment** (new OS, new regulation, new interest-rate rules) | ~25% |
| **Perfective** | **Add features**, improve performance or usability (user requests) | **~50% (largest)** |
| **Preventive** | Improve maintainability to **prevent future problems** (refactoring, documentation) | ~5% |

📝 **Perfective maintenance** takes the largest share of maintenance effort, not corrective.

**Related terms:**
- **Legacy system:** an old system still in critical use (COBOL core banking), costly to maintain and risky to replace.
- **Reverse engineering:** analysing existing software to recover its design/specification (from code to design).
- **Re-engineering:** reverse engineering + restructuring + forward engineering to improve an existing system.
- **Refactoring:** changing internal structure **without changing external behaviour** to improve readability and maintainability.
- **Technical debt:** future cost of rework caused by choosing quick, easy solutions now.
- **Code smells:** long methods, duplicated code, large classes (signals for refactoring).

**Lehman's laws of software evolution (selected):** **continuing change** (a system in use must keep changing or become less useful) and **increasing complexity** (complexity grows unless work is done to reduce it).

### 10.6 Software Configuration Management (SCM)

**SCM** controls **changes** to software artifacts throughout the life cycle.

- **Configuration item (CI):** any artifact under control (code, SRS, design, test cases, manuals).
- **Baseline:** a formally reviewed and agreed version that can be changed **only through formal change control**.
- **Version control:** tracking versions of files. **Centralised** (SVN, CVS) vs **distributed** (**Git**, Mercurial).
- **Change control:** change request → impact analysis → approval/rejection by a **Change Control Board (CCB)** → implementation → verification.
- **Configuration status accounting** (records changes) and **configuration audit** (checks integrity).
- **Release management:** packaging and delivering versions. **Semantic versioning:** MAJOR.MINOR.PATCH (2.4.1).

**Git basics:** `git clone` (copy a repository) · `git add` (stage) · `git commit` (save a snapshot locally) · `git push` / `git pull` (sync with a remote) · `git branch` / `git checkout` / `git merge` · pull requests for code review. Git was created by **Linus Torvalds (2005)**.

### 10.7 CASE tools and documentation (🟢)

- **CASE (Computer-Aided Software Engineering) tools:** **upper CASE** (analysis and design: UML modelling tools) and **lower CASE** (coding, testing, debugging); integrated CASE covers the whole life cycle.
- **Documentation:** user documentation (manuals, help) and system documentation (SRS, design, code comments, test plans).

---

## ⚠️ 11. Exam traps and quick revision

### Exam traps

1. **Spiral** is **risk-driven** (Boehm); **Prototype** suits **unclear requirements**; **Waterfall** suits **fixed** requirements.
2. The V-model pairs **each development phase with a testing phase**.
3. **Stubs** replace **called** (lower) modules in **top-down** integration; **drivers** replace **calling** (higher) modules in **bottom-up**.
4. **Alpha** testing at the **developer's** site; **beta** at the **customer's** site.
5. **Verification** = building the product right (static); **validation** = building the right product (dynamic).
6. Aim for **high cohesion, low coupling**. **Functional** cohesion and **data** coupling are best; **coincidental** cohesion and **content** coupling are worst.
7. Most maintenance effort is **perfective**, not corrective.
8. **Sprint Review** inspects the product; **Retrospective** inspects the process; Daily Scrum = **15 minutes**.
9. The Scrum Master is a **servant-leader**, not a project manager; the **Product Owner** orders the backlog.
10. **Smoke** testing = broad and shallow on a new build; **sanity** testing = narrow and deep on a fix.
11. **Load** testing = expected load; **stress** testing = beyond the limits.
12. **Regression** testing checks that old features still work after changes.
13. V(G) = E − N + 2P = decisions + 1 = regions; it equals the minimum number of basis-path tests.
14. 100% **branch** coverage implies 100% **statement** coverage, not the reverse.
15. BVA for 1–100 tests 0, 1, 2, 99, 100, 101.
16. PERT tₑ = (O + 4M + P) / 6; the **critical path is the longest** path and has zero slack.
17. COCOMO organic: a = 2.4, b = 1.05; development time uses 2.5 × E^0.38.
18. Function points are **language-independent**; LOC is not.
19. CMMI level 2 = Managed, level 3 = Defined, level 5 = Optimizing.
20. `<<include>>` is mandatory; `<<extend>>` is optional. UML 2 has **14** diagrams.

### Quick revision table

| Topic | Remember |
|---|---|
| SDLC | Planning → Requirements (SRS) → Design → Coding → Testing → Deployment → Maintenance |
| Models | Waterfall (Royce 1970) · V · Incremental · Prototype · Spiral (Boehm 1986, risk) · RAD · RUP (Inception, Elaboration, Construction, Transition) · Agile |
| Agile values | Individuals · Working software · Customer collaboration · Responding to change |
| Scrum | PO, SM, Developers · Sprint ≤ 1 month · Planning, Daily (15 min), Review, Retrospective · Product/Sprint Backlog, Increment |
| Requirements | Functional (what) vs non-functional (how well) · SRS IEEE 830 · feasibility TELOS · MoSCoW |
| DFD | Process (circle) · Data flow (arrow) · Data store · External entity · Level 0 = context diagram |
| Cohesion best→worst | Functional, Sequential, Communicational, Procedural, Temporal, Logical, Coincidental |
| Coupling best→worst | Data, Stamp, Control, External, Common, Content |
| SOLID | Single responsibility · Open/closed · Liskov · Interface segregation · Dependency inversion |
| GoF patterns | 23: Creational 5 · Structural 7 · Behavioural 11 |
| Testing levels | Unit → Integration → System → Acceptance |
| Black-box | EP, BVA, decision table, state transition |
| White-box | Statement < branch < path coverage · V(G) |
| Estimation | FP = UFP × (0.65 + 0.01ΣF) · COCOMO E = a(KLOC)ᵇ · PERT (O + 4M + P)/6 |
| Reliability | MTBF = MTTF + MTTR · Availability = MTTF / MTBF |
| Maintenance | Corrective · Adaptive · Perfective (largest) · Preventive |
| CMMI | Initial · Managed · Defined · Quantitatively Managed · Optimizing |
