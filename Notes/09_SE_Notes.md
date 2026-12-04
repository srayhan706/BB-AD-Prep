# 🛠️ Software Engineering: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **9 of 12** · 🟠 **P2** · about **4–5 of 70** Preliminary MCQs; mostly definition questions, so easy marks.\
> **Practice:** `Preliminary/ICT/03 - Software Engineering/SE_MCQ` · **Written:** `Written/ICT/07 - Software Engineering/SE_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. SDLC and process models

**SDLC phases:** feasibility/planning → requirements analysis (SRS) → design → implementation (coding) → testing → deployment → maintenance.

| Model | Key idea | Best when |
|---|---|---|
| **Waterfall** | Sequential phases, no going back | Requirements clear and fixed |
| **V-model** | Each development phase has a matching test phase | Safety-critical, clear requirements |
| Incremental | Deliver in working pieces | Early partial delivery needed |
| **Prototype** | Build a throwaway model to clarify requirements | Requirements unclear |
| **Spiral** (Boehm) | Iterations with **risk analysis** in each loop | Large, high-risk projects |
| RAD | Rapid component-based development | Short deadlines, modular systems |
| **Agile** | Short iterations, customer collaboration, change welcomed | Changing requirements |

**Agile Manifesto (4 values):** individuals and interactions over processes and tools · **working software** over comprehensive documentation · customer collaboration over contract negotiation · responding to change over following a plan.

| Scrum | |
|---|---|
| Roles | **Product Owner** (backlog, value) · **Scrum Master** (coach, removes impediments) · **Developers** |
| Events | **Sprint** (1–4 weeks) · Sprint Planning · **Daily Scrum (15 min)** · Sprint Review (show product) · Sprint Retrospective (improve process) |
| Artifacts | Product Backlog · Sprint Backlog · Increment |

**Others:** **Kanban** (visual board, WIP limits) · **XP** (pair programming, TDD, continuous integration) · **DevOps** (dev + ops, CI/CD pipelines).

## 🔴 2. Requirements

- **Functional:** what the system does ("transfer funds between accounts").
- **Non-functional:** how well (performance, security, usability, reliability, availability).
- **SRS** = Software Requirements Specification (IEEE 830). A good SRS is correct, unambiguous, complete, consistent, verifiable.
- **Feasibility:** technical, economic (cost-benefit), operational, schedule, legal.
- **Elicitation:** interviews, questionnaires, observation, workshops (JAD), prototypes.

## 🔴 3. Testing

| Verification | Validation |
|---|---|
| "Are we building the product **right**?" | "Are we building the **right** product?" |
| Static: reviews, inspections, walkthroughs | Dynamic: executing the software |
| Before validation | After verification |

| Black-box (behaviour) | White-box (code structure) |
|---|---|
| No code knowledge | Code knowledge needed |
| Equivalence partitioning, **boundary value analysis**, decision table, state transition | Statement, branch, path coverage; basis path |
| Done by testers | Done by developers |

- **BVA example:** valid range 1–100 → test 0, 1, 2, 99, 100, 101.
- **Levels:** unit → integration (top-down uses **stubs**, bottom-up uses **drivers**, big-bang) → system → acceptance (**alpha** at the developer's site, **beta** at the users' site).
- **Types:** regression (old features still work after a change) · smoke (build stable?) · sanity (specific fix works) · load (expected load) · stress (beyond limits) · performance · security · usability.
- **Error → fault (defect/bug) → failure:** a human error creates a fault in code, which causes a failure when executed.

## 🟠 4. Design quality and UML

- **Aim:** **high cohesion, low coupling**.
- **Cohesion (best → worst):** functional → sequential → communicational → procedural → temporal → logical → coincidental.
- **Coupling (best → worst):** data → stamp → control → external → common → content.

| Structural UML diagrams | Behavioural UML diagrams |
|---|---|
| Class, object, component, deployment, package, composite structure | Use case, activity, state machine, **sequence**, communication, timing, interaction overview |

- **Use case:** actors + system functions (`<<include>>` mandatory, `<<extend>>` optional). **Sequence:** messages over time. **Activity:** workflow (like a flowchart). **DFD:** level 0 = context diagram.

## 🟠 5. Metrics and estimation

- **Cyclomatic complexity** V(G) = E − N + 2P = decision points + 1 = number of regions (P = connected components). V(G) = number of independent paths to test.
- **COCOMO (basic):** Effort = a × (KLOC)ᵇ person-months; Time = 2.5 × (Effort)ᵈ months.

| Mode | a | b | d |
|---|---|---|---|
| Organic (small, familiar) | 2.4 | 1.05 | 0.38 |
| Semi-detached | 3.0 | 1.12 | 0.35 |
| Embedded (tight constraints) | 3.6 | 1.20 | 0.32 |

- **Function Points:** count inputs, outputs, inquiries, internal files, external interfaces, then adjust; language-independent (unlike LOC).
- **PERT:** expected time = (O + 4M + P) / 6. O = 2, M = 4, P = 12 → **5**. **Critical path** = longest path (zero slack); delaying it delays the project.
- **Risk management:** identify → analyse → plan → monitor. Gantt chart = schedule bars.

## 🟢 6. Patterns, principles, maintenance

- **Design patterns (GoF, 23):** creational (**Singleton**, Factory Method, Abstract Factory, Builder, Prototype) · structural (Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight) · behavioural (**Observer**, Strategy, Command, Iterator, State, Template Method, …). **MVC:** Model (data) · View (UI) · Controller (input).
- **SOLID:** Single responsibility · Open/closed · Liskov substitution · Interface segregation · Dependency inversion.
- **Maintenance:** corrective (fix bugs) · adaptive (new environment) · perfective (new features, performance; the largest share) · preventive (refactoring).
- **CMMI levels:** 1 Initial · 2 Managed · 3 Defined · 4 Quantitatively Managed · 5 Optimizing.
- **Configuration management:** version control (Git), baselines, change control.

## ⚠️ Exam traps

- Spiral = **risk-driven**; Prototype = **unclear requirements**.
- Stubs replace **called** modules (top-down); drivers replace **calling** modules (bottom-up).
- Alpha testing is done at the developer's site; beta at the customer's site.
- Coincidental cohesion and content coupling are the **worst**.
- Most maintenance effort is perfective, not corrective.
