# SOFTWARE ENGINEERING — COMPLETE EXAM PREPARATION GUIDE
## Code: PC3203CS | KU College of Engineering & Technology (KUCET)
### Compiled from ALL Previous Year Question Papers (2017–2026)
#### Papers: 2018-Mid | 2017-Sessional | 2023-Mid | 2024-Sessional | 2024-Sem(5039/3) | 2025-Mid-I | 2025-Mid-II | 2025-Sem(5039/5) | 2026-Sessional

---

> STAR MARKS KEY: [2M] = 2/Short Answer | [7M] = 7 Marks | [10M] = 10 Marks | [12M] = 12 Marks
> FREQUENCY: (Freq=3) appeared 3 times across papers — prioritize these!

---

## TABLE OF CONTENTS

1. [UNIT I — Introduction to Software Engineering](#unit-i)
2. [UNIT II — Software Requirements & System Models](#unit-ii)
3. [UNIT III — Design Engineering](#unit-iii)
4. [UNIT IV — Software Testing & Product Metrics](#unit-iv)
5. [UNIT V — Risk, Quality & Process Management](#unit-v)
6. [MASTER IMPORTANT QUESTIONS TABLE](#important-questions)

---

# ============================================================
# UNIT I — INTRODUCTION TO SOFTWARE ENGINEERING
# ============================================================

TOPICS: Software definition | Evolving role | Changing nature | Software Myths |
        Layered Technology | Process Framework | CMMI | PSP/TSP | Process Patterns |
        Process Assessment | Waterfall | Incremental | Evolutionary | Unified Process | Agile

---

## [2M] SHORT ANSWER QUESTIONS — UNIT I

---

### Q1. [2M] Define Software Engineering — IEEE Definition
Appears in: 2026-Sessional, 2025-Mid, 2024-Sessional, 2023-Mid (Freq=4)

IEEE Definition (IEEE Std 610.12-1990):
"Software Engineering is the application of a systematic, disciplined, quantifiable approach to
the development, operation, and maintenance of software; that is, the application of engineering
to software."

Alternative (Fritz Bauer):
"Establishment and use of sound engineering principles in order to obtain economically software
that is reliable and works efficiently on real machines."

Key Points:
- SYSTEMATIC: Follows a defined process
- DISCIPLINED: Applies engineering principles rigorously  
- QUANTIFIABLE: Outcomes can be measured
- Covers: Development + Operation + Maintenance

---

### Q2. [2M] Define Software
Appears in: 2023-Mid, 2018-Mid

Software = Programs + Data Structures + Documentation

Components:
1. Programs — Instructions that perform the desired task
2. Data structures — Enable programs to manipulate information adequately
3. Documentation — Describes operation and use of the programs

Types of Software:
+------------------------+----------------------------------+--------------------+
| Type                   | Description                      | Example            |
+------------------------+----------------------------------+--------------------+
| System Software        | Controls computer hardware       | OS, Device Drivers |
| Application Software   | End-user problem solving         | MS Word, Chrome    |
| Engineering/Scientific | Number-crunching algorithms      | MATLAB, AutoCAD    |
| Embedded Software      | Controls products/systems        | Washing machine FW |
| Web Applications       | Network-based applications       | Gmail, YouTube     |
| AI Software            | Pattern recognition, inference   | Chatbots, Alexa    |
+------------------------+----------------------------------+--------------------+

---

### Q3. [2M] Define Process Framework / Software Process Framework
Appears in: 2024-Sessional, 2018-Mid

A Software Engineering Process Framework defines the foundation for a complete software process.

5 Framework Activities (Mnemonic: CPMCD):
1. COMMUNICATION  — Understand stakeholder requirements, gather info
2. PLANNING       — Define project plan, schedule, risks, resources
3. MODELING       — Create analysis and design models
4. CONSTRUCTION   — Code generation + unit testing
5. DEPLOYMENT     — Deliver software, gather feedback

Umbrella Activities (run throughout the project):
- Project tracking and control
- Risk management
- Software quality assurance (SQA)
- Configuration management (SCM)
- Technical reviews
- Work product preparation and production
- Measurement

---

### Q4. [2M] Define CMMI (Capability Maturity Model Integration)
Appears in: 2024-Sessional, 2026-Sessional, 2025-Mid (Freq=3)

CMMI = process improvement approach developed by SEI (Carnegie Mellon University)
Goal: Guide organizations in improving software processes

5 Maturity Levels:

  Level 5: OPTIMIZING    <-- Continuous process improvement, defect prevention
      |
  Level 4: QUANTITATIVELY MANAGED  <-- Statistical process control, measurable
      |
  Level 3: DEFINED       <-- Org-wide standard processes, documentation
      |
  Level 2: MANAGED       <-- Project planning, tracking, basic QA
      |
  Level 1: INITIAL       <-- Ad-hoc, chaotic, depends on individuals

Memory trick: "I Make Decisions Quite Often" (Initial, Managed, Defined, Quantitative, Optimizing)

---

### Q5. [2M] Define TSP (Team Software Process)
Appears in: 2024-Sessional, 2018-Mid

TSP was developed by Watts Humphrey at SEI.
Goal: Help development teams improve their performance.

TSP Goals:
- Build self-directed engineering teams
- Show managers how to coach and motivate teams
- Accelerate software process improvement
- Provide improvement guidance to high-maturity organizations

TSP Roles in a Team:
- Team Leader
- Development Manager  
- Planning Manager
- Quality/Process Manager
- Support Manager

Relationship: PSP (Personal) -> TSP (Team) -> CMMI (Organization)

---

### Q6. [2M] Define SCM (Software Configuration Management)
Appears in: 2024-Sessional

SCM = Set of activities designed to control change throughout the software lifecycle.

4 SCM Activities:
1. Configuration Identification — Identify items to control
2. Version Control            — Track all changes to software items
3. Change Control             — Evaluate, approve/reject changes formally
4. Configuration Audit        — Verify software items are correctly built & documented

Tools: Git, SVN, ClearCase, Perforce
Purpose: Maintain integrity and traceability of software

---

### Q7. [2M] Define Process Assessment
Appears in: 2024-Sessional

Process Assessment = Evaluation of a software process against a standard to determine
capability level and maturity level.

Types:
- Internal Assessment: Organization assesses itself
- External Assessment: Third-party auditors evaluate

Standards: CMMI, ISO/IEC 15504 (SPICE)
Output: Assessment report with strengths, weaknesses, improvement recommendations

---

### Q8. [2M] Define Incremental Model
Appears in: 2025-Mid, 2026-Sessional

Incremental Model delivers software in increments (small, deliverable portions).

Diagram:
Req -> Design -> Code -> Test -> [INCREMENT 1 DELIVERED]
                  -> Design -> Code -> Test -> [INCREMENT 2 DELIVERED]
                                  -> Design -> Code -> Test -> [INCREMENT 3 DELIVERED]

Features:
- Each increment is a fully functional portion of the system
- Customer gets early working software
- Later increments add more features
- Reduces risk through staged delivery

Example: Online Banking
- Increment 1: Login + View Balance
- Increment 2: Fund Transfer  
- Increment 3: Loan Management + Reports

---

### Q9. [2M] Software Engineering — A Layered Technology
Appears in: 2023-Mid, 2025-Sem(5039/5)

  +-------------------------------------+
  |              TOOLS                  | <- Automated/semi-automated tools (CASE tools)
  +-------------------------------------+
  |             METHODS                 | <- Technical how-to (design, coding, testing)
  +-------------------------------------+
  |             PROCESS                 | <- Framework for managing delivery
  +-------------------------------------+
  |    QUALITY FOCUS  (Foundation)      | <- Commitment to quality culture
  +-------------------------------------+

- Quality Focus: Foundation — the bedrock
- Process: Glue that holds everything together
- Methods: Technical how-to's
- Tools: Provide automated support for process & methods

---

### Q10. [2M] Write briefly about Evolution / Changing Nature of Software
Appears in: 2023-Mid, 2018-Mid

Eras of Software Evolution:
+--------+-------------+--------------------------------------------------+
| Era    | Period      | Characteristics                                  |
+--------+-------------+--------------------------------------------------+
| First  | 1950s-1960s | Batch processing, individual, no documentation   |
| Second | 1960s-1970s | Multi-user, real-time, software crisis begins    |
| Third  | 1970s-1990s | Distributed, embedded, structured programming    |
| Fourth | 1990s-2000s | OOP, client-server, Internet era, PC explosion   |
| Fifth  | 2000s-now   | Cloud, mobile, AI/ML, microservices, open source |
+--------+-------------+--------------------------------------------------+

Changing Nature: Software has evolved from a product (sold on disks) to a SERVICE
delivered over the internet (SaaS = Software as a Service).

---

### Q11. [2M] Define Unified Process (UP)
Appears in: 2023-Mid, semester.pdf(5039/1)

The Unified Process is an iterative, use-case driven software development framework.

4 Phases:
1. INCEPTION    — Define scope, feasibility, business case
2. ELABORATION  — Refine requirements, define architecture, risk resolution
3. CONSTRUCTION — Build software iteratively (most of the coding)
4. TRANSITION   — Deploy, user training, bug fixes

Key Characteristics:
- Use-case driven
- Architecture-centric  
- Iterative and incremental
- RUP (Rational Unified Process) is the commercial version
- UML is the primary modeling language

---

### Q12. [2M] What is Blocking State in Waterfall Model?
Appears in: 2024-Sem(5039/3)

In the Waterfall Model, a "blocking state" occurs when a phase cannot proceed because
it is waiting for the completion of the previous phase.

- Each phase must be fully completed before next begins
- If Phase 2 (Design) cannot start until Phase 1 (Requirements) is done → Phase 2 is BLOCKED
- This is the main rigidity/weakness of Waterfall
- Contrast with iterative models where activities can overlap

---

### Q13. [2M] Define Task Pattern / Process Pattern
Appears in: 2024-Sem(5039/3)

A Process Pattern describes a process-related problem, the environment where the problem
appears, and a suggested solution.

Task Pattern: Defines a problem associated with a software engineering action or task,
the environment where this problem occurs, and the recommended solution.

Types of Patterns:
1. Stage Patterns — Address problems associated with a framework activity
2. Task Patterns  — Define problems related to a specific SE action/task
3. Phase Patterns — Define sequence of framework activities

---

### Q14. [2M] What is Requirements Identification?
Appears in: 2024-Sem(5039/3)

Requirements Identification is the process of discovering, extracting, and defining
what the stakeholders need from the software system.

Also called: Requirements Elicitation
Techniques: Interviews, questionnaires, observation, use cases, prototyping
Output: Preliminary requirements list

---

### Q15. [2M] Define Software Architecture
Appears in: 2024-Sem(5039/3)

Software Architecture = The overall structure of software (components, relationships, principles).

IEEE Definition: "The fundamental organization of a system embodied in its components,
their relationships to each other and to the environment, and the principles guiding its design."

Why important?
- Provides blueprint for development
- Impacts performance, maintainability, scalability
- Helps in risk identification

---

### Q16. [2M] List Different Users of UI
Appears in: 2024-Sem(5039/3)

Categories of UI Users:
1. Novice Users     — First-time users, no knowledge of system (need tutorials, wizards)
2. Intermittent Users — Occasional use, know basics (need reminders, help features)
3. Expert Users     — Frequent, experienced users (want shortcuts, keyboard commands)
4. System Managers  — Manage system administration and configuration
5. Customers        — May differ from actual end-users

UI must cater to ALL categories simultaneously.

---

### Q17. [2M] Define White Box Testing
Appears in: 2024-Sem(5039/3)

White Box Testing (= Structural Testing = Glass Box Testing):
Tests the INTERNAL structure/code of software.
Tester has FULL knowledge of source code.

Focus: How the system works (code paths, branches, logic)
Who: Developers
Techniques: Statement coverage, branch coverage, path coverage, cyclomatic complexity

Example:
def divide(a, b):
    if b == 0:           <- Branch 1: b is zero
        return "Error"   <- Path 1
    return a / b         <- Path 2 (Branch 2: b not zero)

White box test: Test both paths (b=0 and b!=0)

---

### Q18. [2M] Define SML — Software Maturity Index (SMI)
Appears in: 2024-Sem(5039/3)

SMI = Software Maturity Index, measures stability and maturity of a software product.

Formula: SMI = [MT - (Fa + Fc + Fd)] / MT

Where:
- MT = Total number of modules in current release
- Fa = Number of modules ADDED in current release
- Fc = Number of modules CHANGED in current release
- Fd = Number of modules DELETED in current release

Interpretation:
- SMI approaching 1.0 → Software is stable and mature
- SMI approaching 0.0 → Software has undergone major changes

---

### Q19. [2M] What are the Characteristics of Risk?
Appears in: 2024-Sem(5039/3)

Two Key Characteristics of Risk:
1. UNCERTAINTY — Risk may or may not happen (probability < 1.0)
2. LOSS        — If risk occurs, unwanted consequences occur (project delay, cost overrun, failure)

Categories:
- Project risks   → affect schedule, resources
- Technical risks → affect quality, implementation
- Business risks  → affect viability of product

---

### Q20. [2M] What is Software Quality Control?
Appears in: 2024-Sem(5039/3)

Software Quality Control = A series of inspections, reviews, and tests used throughout the
software process to ensure each work product meets requirements.

Activities:
- Code inspections
- Technical reviews
- Walk-throughs
- Software testing
- Configuration audits

Goal: Find defects EARLY before they become expensive to fix.
Difference from QA: QC finds defects; QA prevents them.

---

### Q21. [2M] What is Art of Debugging?
Appears in: 2025-Sem(5039/5)

Debugging is the process of finding and fixing the cause of a known software failure.

Debugging Process:
[Test Failure Identified] -> [Locate Bug] -> [Fix Bug] -> [Regression Test] -> [Done]

Debugging Strategies:
1. Brute Force  — Add print statements everywhere (inefficient but simple)
2. Backtracking — Trace backward from failure point
3. Cause Elimination — Hypothesize cause, test hypothesis
4. Program Slicing — Focus only on variables relevant to the failure

"Art" because: Requires intuition, experience, systematic thinking — not just mechanics.

---

### Q22. [2M] What is Formal Technical Review? Why needed?
Appears in: 2025-Sem(5039/5)

Formal Technical Review (FTR) = A structured meeting where technical staff evaluate a
software work product to find defects before testing.

Types: Walkthroughs, Inspections, Round-robin reviews

Why needed?
- Find defects early (60-90% of defects can be found)
- Share knowledge across team
- Improve documentation quality
- Provide training for junior engineers
- Baseline for improvement measurement

---

### Q23. [2M] Define Domain Analysis
Appears in: 2018-Mid

Domain Analysis = Identifying, analyzing, and specifying common, reusable requirements,
objects, functions, and abstractions from a problem domain.

Purpose: Create reusable components by understanding the problem domain deeply.
Output: Domain model (objects, functions, relationships, constraints)

Used in: Component-Based Software Engineering (CBSE)

---

### Q24. [2M] Define OCL (Object Constraint Language)
Appears in: 2018-Mid

OCL = A formal language used to describe expressions and constraints on UML models.
Part of the UML standard.

Purpose: Add precision to UML diagrams (UML alone can be ambiguous)
Example: 
  context BankAccount
  inv: self.balance >= 0   <- Invariant: balance must always be non-negative
  pre: amount > 0           <- Precondition for deposit
  post: balance = balance@pre + amount  <- Postcondition

---

## [7M / 10M / 12M] LONG ANSWER QUESTIONS — UNIT I

---

### Q25. [7M] Explain Waterfall Model in Detail *** MOST FREQUENT ***
Appears in: 2026-Sessional, 2025-Mid, 2024-Sessional, 2018-Mid (Freq=4)

DEFINITION:
The Waterfall Model (Classic Life Cycle) is the oldest, most widely-known process model,
proposed by Winston Royce in 1970. It follows a sequential, non-iterative approach where
each phase must be fully completed before the next begins — like water flowing downward.

DIAGRAM:
+----------------------------------------------------------+
|                    WATERFALL MODEL                        |
|                                                           |
|  +---------------------------+                            |
|  | 1. COMMUNICATION          |  Requirements gathering,  |
|  |    (Requirements)         |  stakeholder interviews   |
|  +---------------------------+                            |
|              |                                            |
|              v                                            |
|  +---------------------------+                            |
|  | 2. PLANNING               |  Schedule, cost, risk     |
|  |    (Project Planning)     |  estimation               |
|  +---------------------------+                            |
|              |                                            |
|              v                                            |
|  +---------------------------+                            |
|  | 3. MODELING               |  Analysis model,          |
|  |    (System Design)        |  Design model (HLD+LLD)   |
|  +---------------------------+                            |
|              |                                            |
|              v                                            |
|  +---------------------------+                            |
|  | 4. CONSTRUCTION           |  Coding + Unit testing    |
|  |    (Implementation)       |  Integration testing      |
|  +---------------------------+                            |
|              |                                            |
|              v                                            |
|  +---------------------------+                            |
|  | 5. DEPLOYMENT             |  System testing,          |
|  |    (Testing + Delivery)   |  Acceptance, Maintenance  |
|  +---------------------------+                            |
+----------------------------------------------------------+

PHASES IN DETAIL:

Phase 1: Communication (Requirements Analysis)
- Gather ALL requirements from client before starting
- Stakeholder interviews, document review
- Output: SRS (Software Requirements Specification)
- Stakeholders: Clients, users, business analysts

Phase 2: Planning
- Define scope, resources, schedule, budget
- Risk assessment, feasibility analysis
- Output: Project Plan, Work Breakdown Structure (WBS), Gantt chart

Phase 3: Modeling (System Design)
- Transform requirements into software blueprint
- High-Level Design (HLD): Architecture, components, database schema
- Low-Level Design (LLD): Algorithms, data structures, module interfaces
- Output: Design Document, ERD, DFD, Class Diagrams

Phase 4: Construction (Implementation)
- Developers write source code following design
- Unit testing of individual modules by developers
- Integration testing — combine and test modules
- Output: Source code, test reports, tested modules

Phase 5: Deployment (Testing & Delivery)
- System Testing: Full system tested against requirements
- Acceptance Testing: Customer validates (UAT)
- Delivery to customer
- Maintenance: Bug fixes, enhancements, adaptation

ADVANTAGES:
✓ Simple, easy to understand and use
✓ Rigid structure — easy to manage (one phase at a time)
✓ Good documentation produced at each phase
✓ Works well for small, well-understood projects
✓ Clear milestones — progress easily measured

DISADVANTAGES:
✗ NOT suitable for complex, long, or changing-requirement projects
✗ Testing phase comes very late — errors found late are expensive
✗ Customer doesn't see working product until very late
✗ High risk: No early feedback from users
✗ Not flexible — hard to accommodate changes once phase is done
✗ Doesn't handle real-world uncertainty well

WHEN TO USE:
- Requirements are very stable and clearly defined
- Technology is well-understood by the team
- Short project duration (< 6 months)
- Safety-critical systems where documentation is mandatory

REAL-WORLD EXAMPLES:
- NASA Space Shuttle Software — Fixed requirements, safety-critical
- Government defense contracts — Documentation-heavy, fixed scope
- Banking core system replacements — Well-defined, regulated

---

### Q26. [7M] Explain Software Myths in Detail *** MOST FREQUENT ***
Appears in: 2026-Sessional, 2025-Mid, 2024-Sessional (Freq=3)

DEFINITION:
Software myths are misbeliefs, misconceptions, or false beliefs held by managers, customers,
and developers about software and the processes used to build it. These myths lead to poor
decisions, failed projects, and damaged relationships.

CATEGORIZATION OF SOFTWARE MYTHS:

=== CATEGORY 1: MANAGEMENT MYTHS ===

MYTH 1: "We have a book full of standards and procedures. Won't that be enough?"
REALITY: The book of standards may exist but practitioners rarely read or use it.
         Software engineering requires culture + commitment, not just documentation.
         Having standards without enforcement is useless.

MYTH 2: "If we're behind schedule, we can add more programmers and catch up."
REALITY: THIS IS BROOKS' LAW — "Adding manpower to a late software project makes it later."
         Why?
         a) New people need training time (ramp-up period = months)
         b) Communication channels increase exponentially:
            4 people = 6 channels, 8 people = 28 channels, 16 people = 120 channels!
         c) Existing programmers must train new ones, losing productivity
         Example: A project with 4 people is 2 months late. Adding 4 more people
                  actually delays it further by 1-2 months.

MYTH 3: "If I outsource the project, I can relax and let them handle it."
REALITY: If you can't manage software internally, you can't manage an outsourced project.
         You must still: Define requirements, review progress, test deliverables,
         manage contract, and handle issues.

=== CATEGORY 2: CUSTOMER MYTHS ===

MYTH 4: "A general statement of objectives is sufficient to start writing programs."
REALITY: This is the MAIN CAUSE of failed projects. Vague requirements lead to:
         - Misunderstandings between developer and customer
         - Frequent requirement changes during development
         - Cost overruns (changes are 10-100x more expensive to fix later)
         - Software that doesn't meet real needs
         PROPER: Detailed, reviewed, and baselined SRS before development begins.

MYTH 5: "Requirements change all the time, but software is flexible so changes are easy."
REALITY: While software CAN be changed, changes are COSTLY:
         - A change in requirements ripples through: SRS → Design → Code → Tests → Docs
         - Late changes (after coding) cost 10-200x more than early changes
         - "Flexible" doesn't mean "cheap to change"

=== CATEGORY 3: PRACTITIONER'S MYTHS ===

MYTH 6: "Once the program runs, our job is done."
REALITY: Studies show 60-80% of total software effort is spent AFTER delivery (maintenance).
         Software maintenance includes:
         a) Corrective: Fix bugs
         b) Adaptive: Adapt to new OS, hardware, regulations
         c) Perfective: Add new features, improve performance
         d) Preventive: Restructure for future maintainability
         The job is NEVER done until software is retired.

MYTH 7: "I can't assess quality until I have running code."
REALITY: Software reviews (walkthroughs, inspections) applied FROM THE BEGINNING
         find 60-90% of ALL defects — BEFORE coding even starts!
         Cheaper to find defects in review than in testing or production.
         Quality can and should be measured at every phase.

MYTH 8: "The only deliverable is the working program."
REALITY: Working program is just ONE part of a software configuration. You also need:
         - SRS Document (for maintenance reference)
         - Design Documents (for future enhancement)
         - Test Plans and Test Cases (for regression testing)
         - User Manuals (for support)
         - Configuration data (for deployment)

MYTH 9: "Software engineering = heavy documentation that slows us down."
REALITY: Software engineering is NOT bureaucracy. The RIGHT documents, created properly,
         SPEED UP the project by preventing rework, miscommunication, and mistakes.
         Modern SE (Agile) keeps documentation minimal but essential.

SUMMARY TABLE:
+---------------+----------------------------------------+---------------------------------------+
| Category      | Myth                                   | Reality                               |
+---------------+----------------------------------------+---------------------------------------+
| Management    | Add programmers → catch up             | Brooks' Law: Makes it later           |
| Management    | Standards book = good process          | Must be actively used, not just exist |
| Management    | Outsource = relax                      | Still need active management          |
| Customer      | General statement → start coding       | Main cause of project failure         |
| Customer      | Software changes are easy              | Changes are costly, ripple everywhere |
| Practitioner  | Done when code runs                    | 60-80% effort is POST-delivery        |
| Practitioner  | Quality assessed only at runtime       | Reviews find 60-90% defects early     |
| Practitioner  | Only deliverable = working program     | Configuration = code + docs + tests   |
+---------------+----------------------------------------+---------------------------------------+

---

### Q27. [10M] Explain Evolutionary Process Models
Appears in: 2023-Mid

DEFINITION:
Evolutionary process models acknowledge that software evolves over time. Requirements are
rarely complete at the start — they emerge and change. These models are iterative and allow
the software to "grow" toward a complete system.

WHY EVOLUTIONARY?
- Customer often doesn't know exactly what they want
- Technical issues emerge during development
- Business/market conditions change
- Requirements need to be explored through prototypes

TYPES OF EVOLUTIONARY MODELS:

=== 1. PROTOTYPING MODEL ===

Concept: Build a quick, rough working model (prototype) to understand requirements,
then build the real system.

Diagram:
  [Listen to Customer]
         |
         v
  [Build/Revise Mock-up] <--------+
         |                        |
         v                        |
  [Customer evaluates mock-up]    |
         |                        |
         v                        |
  [Customer satisfied?] ---No---->+
         |
        Yes
         |
         v
  [Develop full system based on prototype]

Types:
a) Throwaway Prototype: Built only for learning requirements, then discarded
b) Evolutionary Prototype: Prototype is refined into the final system

Advantages:
- Customer sees and touches the system early
- Reduces requirements risk
- Better requirement accuracy through exploration

Disadvantages:
- Customer may think prototype IS the final product
- Poor quality prototype code may get retained
- May lead to endless prototyping (scope creep)

=== 2. SPIRAL MODEL (Barry Boehm, 1988) ===

Concept: Combines systematic Waterfall approach with iterative Prototyping,
with STRONG emphasis on risk analysis at every iteration.

Diagram:
              QUADRANT 2: RISK ANALYSIS
              (Identify & resolve risks)
                   /                \
                  /                  \
QUADRANT 1:      /      SPIRAL        \      QUADRANT 3:
PLANNING        /     (each loop is    \     ENGINEERING
(Objectives,   <       an iteration)    >    (Design, Code,
constraints,    \                      /     Test)
alternatives)    \                    /
                  \                  /
              QUADRANT 4: CUSTOMER EVALUATION
              (Customer reviews iteration result)

Each spiral loop:
1. Determine objectives, alternatives, constraints
2. Evaluate alternatives, identify and resolve RISKS
3. Develop and validate (build prototype or actual product)
4. Plan the next phase (customer reviews, feedback)

Inner loops = early iterations (concept, requirements)
Outer loops = later iterations (design, implementation, testing)

Advantages:
✓ Risk is explicitly and continuously managed
✓ Combines benefits of Waterfall and Prototyping
✓ Suitable for large, complex, high-risk projects
✓ Customer sees intermediate results
✓ Quality objectives are defined early

Disadvantages:
✗ Risk assessment expertise required (specialized skill)
✗ Expensive — risk analysis at every iteration
✗ Complex to manage
✗ Not suitable for small projects
✗ End date hard to determine

Best For: Large, complex, safety-critical projects
Examples: Aerospace software, Military defense systems

=== 3. CONCURRENT DEVELOPMENT MODEL ===

Concept: Multiple activities happen concurrently, each in its own state.
Defines series of events that trigger state transitions.

States for each activity:
[Inactive] -> [Under Development] -> [Awaiting Changes] -> [Under Review] -> [Baselined] -> [Done]

Example:
- Requirements Engineering: [Under Review]
- Design Activity: [Under Development]
- Coding: [Inactive] (waiting for design)
- Testing: [Inactive] (waiting for code)
— All CONCURRENTLY!

Key Feature: Activities are ALWAYS happening — just in different states.
Used in: Client-server systems, web applications

=== 4. COMPONENT-BASED DEVELOPMENT ===

Concept: Use existing, commercially available, reusable components to build software.

Process:
[Identify candidate components] -> [Look up component library] ->
[Extract available components] -> [Build system with components] ->
[Build custom parts for missing functionality]

Advantages: Faster development, proven components, lower cost
Disadvantages: Components may not perfectly fit requirements

COMPARISON:
+----------------------+--------------+-----------+------------------+
| Model                | Risk Handling | Customer  | Best For         |
|                      |               | Involve.  |                  |
+----------------------+--------------+-----------+------------------+
| Prototyping          | Low          | Very High | Unclear reqts    |
| Spiral               | Very High    | High      | Large/risky proj |
| Concurrent           | Medium       | Medium    | Parallel teams   |
| Component-Based      | Low-Medium   | Low       | Reuse-heavy proj |
+----------------------+--------------+-----------+------------------+

---

### Q28. [10M] Explain CMMI and Its 5 Levels in Detail
Appears in: 2025-Mid, 2026-Sessional, 2018-Mid (Freq=3)

DEFINITION:
CMMI (Capability Maturity Model Integration) was developed by the Software Engineering
Institute (SEI) at Carnegie Mellon University. It is a process improvement approach that
provides organizations with essential elements of effective processes.

PURPOSE:
- Guide process improvement across a project, division, or organization
- Help organizations evaluate their process maturity
- Provide a framework for benchmarking with other organizations

TWO REPRESENTATIONS:
1. Staged Representation: Focus on ORGANIZATIONAL maturity (5 levels)
2. Continuous Representation: Focus on PROCESS AREA capability (6 levels per process area)

THE 5 MATURITY LEVELS IN DETAIL:

+========================================================+
|| LEVEL 5: OPTIMIZING                                   ||
||                                                        ||
|| Focus: Continuous process improvement                  ||
|| Key Process Areas:                                     ||
||   - Organizational Innovation & Deployment            ||
||   - Causal Analysis & Resolution                      ||
||                                                        ||
|| Characteristics:                                       ||
|| - Defect prevention built into culture               ||
|| - Technology change management                        ||
|| - Process improvement is quantified                   ||
|| - Organization proactively improves processes         ||
||                                                        ||
|| Companies: Very few — top tier IT companies           ||
+========================================================+
           ↑
+========================================================+
|| LEVEL 4: QUANTITATIVELY MANAGED                       ||
||                                                        ||
|| Focus: Measured and controlled processes              ||
|| Key Process Areas:                                     ||
||   - Quantitative Project Management                   ||
||   - Organizational Process Performance                ||
||                                                        ||
|| Characteristics:                                       ||
|| - Statistical process control applied                 ||
|| - Productivity and quality are MEASURABLE            ||
|| - Processes are predictable within bounds             ||
|| - Quantitative quality goals established              ||
||                                                        ||
|| Companies: TCS, Infosys (historically)                ||
+========================================================+
           ↑
+========================================================+
|| LEVEL 3: DEFINED                                      ||
||                                                        ||
|| Focus: Standard processes defined organization-wide  ||
|| Key Process Areas:                                     ||
||   - Requirements Development                          ||
||   - Technical Solution                                ||
||   - Product Integration                               ||
||   - Verification & Validation                         ||
||   - Organizational Process Focus                      ||
||   - Organizational Process Definition                 ||
||   - Organizational Training                           ||
||   - Integrated Project Management                     ||
||   - Risk Management                                   ||
||   - Decision Analysis & Resolution                    ||
||                                                        ||
|| Characteristics:                                       ||
|| - Processes tailored from org-wide standard           ||
|| - Peer reviews established                            ||
|| - Training programs formalized                        ||
||                                                        ||
+========================================================+
           ↑
+========================================================+
|| LEVEL 2: MANAGED                                      ||
||                                                        ||
|| Focus: Project management practices established       ||
|| Key Process Areas:                                     ||
||   - Requirements Management                           ||
||   - Project Planning                                  ||
||   - Project Monitoring & Control                      ||
||   - Supplier Agreement Management                     ||
||   - Measurement & Analysis                            ||
||   - Process & Product Quality Assurance               ||
||   - Configuration Management (SCM)                   ||
||                                                        ||
|| Characteristics:                                       ||
|| - Repeatable: Lessons learned from past projects      ||
|| - Projects planned and tracked                        ||
|| - Basic quality assurance in place                    ||
||                                                        ||
+========================================================+
           ↑
+========================================================+
|| LEVEL 1: INITIAL                                      ||
||                                                        ||
|| Focus: None — Ad-hoc and chaotic                      ||
||                                                        ||
|| Characteristics:                                       ||
|| - No stable process environment                       ||
|| - Success depends on individual "heroes"              ||
|| - Processes improvised during projects                ||
|| - Unpredictable schedule, budget, quality             ||
|| - Overcommitment is common                            ||
||                                                        ||
|| Most small companies start here                       ||
+========================================================+

BENEFITS OF CMMI:
1. Improved schedule and budget predictability
2. Higher productivity
3. Improved product quality (fewer defects)
4. Improved customer satisfaction
5. Improved employee morale (clearer processes)
6. Better ROI (Return on Investment)
7. Competitive advantage (CMMI certification required for some contracts)

REAL-WORLD EXAMPLE:
Infosys, Wipro, TCS — achieved CMMI Level 5 to win large US government contracts
because US DoD requires CMMI Level 3+ for defense software contracts.

---

### Q29. [8M] Explain Waterfall, RAD, Prototype, and Spiral Models
Appears in: 2024-Sessional

[Waterfall covered in Q25, Spiral in Q27]

RAD (Rapid Application Development) Model:

DEFINITION: RAD is a type of incremental software development process that emphasizes
an extremely short development cycle (60-90 days) using:
- Component-based construction
- Multiple parallel development teams
- Time-boxing (strict time limits)

DIAGRAM:
Team 1: [Biz Model]->[Data Model]->[Process Model]->[App Gen]->[Testing]
Team 2:      [Biz Model]->[Data Model]->[Process Model]->[App Gen]->[Testing]  
Team 3:           [Biz Model]->[Data Model]->[Process Model]->[App Gen]->[Testing]
         <-----------------------------60-90 Days-------------------------------->

PHASES:
1. Business Modeling   — Model information flow in business functions
2. Data Modeling       — Identify data objects needed to support business
3. Process Modeling    — Transform data objects to add business value
4. Application Generation — Use reusable components, CASE tools, automatic code gen
5. Testing & Turnover  — Test only new components (reused parts already tested)

ADVANTAGES: Rapid delivery, heavy customer involvement, reuse of components
DISADVANTAGES: Requires large team, only for modularizable systems,
               difficult if high-performance tuning needed

WHEN TO USE: Large, modular projects with clear business requirements

---

### Q30. [7M] Explain Agile Development Model
Appears in: Topics

DEFINITION:
Agile is a family of software development methodologies based on the Agile Manifesto (2001).
It emphasizes: People over processes, Working software over docs, Customer collaboration
over contracts, Responding to change over following a plan.

THE AGILE MANIFESTO VALUES:
1. Individuals and interactions OVER processes and tools
2. Working software OVER comprehensive documentation
3. Customer collaboration OVER contract negotiation
4. Responding to change OVER following a plan
(Right side has value, but LEFT side has MORE value)

KEY AGILE PRINCIPLES (12 principles):
1. Highest priority: Customer satisfaction through early, continuous delivery
2. Welcome changing requirements, even late in development
3. Deliver working software frequently (2 weeks to 2 months)
4. Business people and developers work TOGETHER daily
5. Build projects around MOTIVATED individuals
6. Face-to-face conversation is most efficient communication
7. Working software = primary measure of progress
8. Sustainable development pace (not death marches)
9. Continuous attention to technical excellence and good design
10. Simplicity — maximize the work NOT done
11. Self-organizing teams produce best architectures and designs
12. Regularly REFLECT and adjust behavior

SCRUM FRAMEWORK (Most popular Agile):

+----------+   Sprint    +-------------------+    Sprint     +------------------+
| Product  | ----------> | Sprint Planning   | -----------> | Daily Standups    |
| Backlog  |  Backlog    | (Select from PBL) |              | (15 min, 3 qns)   |
| (All     |             |                   |              | 1.What I did?     |
| features)|             |                   |              | 2.What I'll do?   |
+----------+             +-------------------+              | 3.Any blockers?   |
                                |                           +------------------+
                                v                                    |
                         [Sprint Work]                               v
                         (2-4 weeks)                   +------------------+
                                |                      | Sprint Review     |
                                +--------------------> | (Demo to customer)|
                                                       | Sprint Retrospect |
                                                       | (Team improvement)|
                                                       +------------------+

SCRUM ROLES:
- Product Owner: Represents customer, manages backlog
- Scrum Master: Facilitates process, removes impediments
- Development Team: Self-organizing, cross-functional (5-9 people)

AGILE vs WATERFALL:
+---------------------------+------------------+-------------------+
| Feature                   | Waterfall        | Agile             |
+---------------------------+------------------+-------------------+
| Requirements              | Fixed upfront    | Evolve over time  |
| Documentation             | Heavy            | Lightweight       |
| Customer Involvement      | Start & end only | Continuous        |
| Team Size                 | Large            | Small (5-9)       |
| Testing                   | End of project   | Every sprint      |
| Change Accommodation      | Difficult        | Welcomed          |
| Delivery                  | One final release| Frequent releases |
+---------------------------+------------------+-------------------+

ADVANTAGES:
✓ Fast delivery of working software
✓ Highly adaptive to change
✓ High customer satisfaction
✓ Continuous improvement through retrospectives
✓ Early defect detection

DISADVANTAGES:
✗ Hard to predict final cost and timeline
✗ Requires active customer involvement
✗ Heavy on communication overhead
✗ Documentation may be lacking

---

### Q31. [12M] Explain Process Patterns and Process Assessment
Appears in: 2025-Sem(5039/5)

[Process Patterns]
DEFINITION: A process pattern describes a process-related problem, the environment where it
appears, and a recommended solution. Patterns provide a template for solving common SE problems.

TYPES OF PROCESS PATTERNS:
1. Stage Patterns: Address problems associated with a framework activity
   Example: "EstablishCommunication" pattern for the Communication activity
   
2. Task Patterns: Define problems related to a specific engineering action/task
   Example: "RequirementsGathering" pattern for elicitation
   
3. Phase Patterns: Define sequences of activities across the entire process
   Example: Linear, Iterative, Evolutionary, Parallel patterns

PATTERN TEMPLATE:
- Pattern Name: Unique name
- Forces: Issues that cause the problem
- Type: Stage/Task/Phase
- Initial Context: Conditions before pattern applies
- Problem: The problem the pattern addresses
- Solution: Description of the recommended approach
- Resulting Context: Conditions after applying the pattern
- Related Patterns: Other patterns that work with this one

[Process Assessment]
DEFINITION: Process assessment is a systematic evaluation of an organization's software
process against a standard (like CMMI or ISO/IEC 15504) to determine:
- Current capability level
- Gaps and weaknesses
- Areas for improvement

PURPOSE: Not just to give a rating — but to drive process improvement.

PROCESS ASSESSMENT APPROACHES:
1. CMMI-Based Assessment (SCAMPI):
   - SCAMPI A: Most rigorous (leads to official rating)
   - SCAMPI B: Moderate rigor (prepare for SCAMPI A)
   - SCAMPI C: Least rigorous (quick sanity check)

2. ISO/IEC 15504 (SPICE) Assessment:
   - International standard for process assessment
   - 6 capability levels (0-5)

ASSESSMENT PROCESS STEPS:
Step 1: Planning        — Define scope, select team, schedule
Step 2: Preparation     — Train team, collect data, review documents
Step 3: On-site Review  — Conduct interviews, observe activities
Step 4: Preliminary     — Analyze findings, identify ratings
Step 5: Final Report    — Document findings, present to management
Step 6: Action Planning — Create Process Improvement Plan (PIP)

ASSESSMENT OUTPUT:
- Strengths (things done well)
- Weaknesses (areas needing improvement)
- Observations (neutral findings)
- Recommended actions
- CMMI maturity level (for SCAMPI A)

[Personal & Team Process Models]

PSP (Personal Software Process):
- Developed by Watts Humphrey at SEI
- Helps individual engineers understand and control their own work
- Tracks: Time spent, defects introduced, defects found/removed, program size
- PSP Levels: PSP0 -> PSP0.1 -> PSP1 -> PSP1.1 -> PSP2 -> PSP2.1 -> PSP3

TSP (Team Software Process):
- Extension of PSP to teams
- Helps teams: Plan work, track progress, produce quality products
- TSP Launch: Structured 3-day planning activity at project start
- Team roles: Team Leader, Development Manager, Quality Manager, Planning Manager

Benefits:
- More accurate estimates
- Better quality (defects found early)
- Improved productivity
- Greater predictability

---

# ============================================================
# UNIT II — SOFTWARE REQUIREMENTS & SYSTEM MODELS
# ============================================================

TOPICS: Functional/Non-functional requirements | User requirements | System requirements |
        Interface specification | SRS document | Requirements engineering process |
        Feasibility studies | Requirements elicitation | Validation | Management |
        Context models | Behavioral models | Data models | Object models | Structured methods

---

## [2M] SHORT ANSWER QUESTIONS — UNIT II

---

### Q32. [2M] Define Requirements
Appears in: 2025-Mid, 2026-Sessional

A requirement is a statement that identifies a capability, characteristic, or quality
factor of a system needed by a user to solve a problem or achieve an objective.

IEEE Definition: "A condition or capability needed by a user to solve a problem or
achieve an objective."

Types:
1. Functional Requirements    — What system must DO
2. Non-Functional Requirements — How well system does it (quality)
3. User Requirements           — High-level, customer language
4. System Requirements         — Detailed, technical specification

---

### Q33. [2M] Define System Models / Write briefly about System Models
Appears in: 2023-Mid

System models = Abstract, simplified representations of a system used for:
- Understanding system structure and behavior
- Communicating with stakeholders
- Generating system implementation

5 Types of System Models:
+-------------------+----------------------------------+--------------------+
| Model Type        | Shows                            | Notation           |
+-------------------+----------------------------------+--------------------+
| Context Models    | System boundaries, environment   | Block diagrams     |
| Behavioral Models | System behavior, dynamics        | DFD, State charts  |
| Data Models       | Data structure, relationships    | ER Diagrams        |
| Object Models     | Objects and their relationships  | Class Diagrams     |
| Structural Models | System architecture              | Component Diagrams |
+-------------------+----------------------------------+--------------------+

---

### Q34. [2M] Define Use Case Diagram with Examples
Appears in: 2025-Mid, 2026-Sessional, 2025-Sem(5039/5)

Use Case Diagram = UML behavioral diagram showing interactions between actors and system.
Shows WHAT the system does (not HOW).

Elements:
- Actor: User or external system (stick figure symbol)
- Use Case: System function/service (oval/ellipse)
- Association: Line connecting actor to use case
- Include: One use case always includes another (dashed arrow <<include>>)
- Extend: Optional extension of use case (dashed arrow <<extend>>)
- System Boundary: Rectangle around all use cases

Example — Library Management System:

  +---------------------------------------------+
  |          LIBRARY MANAGEMENT SYSTEM           |
  |                                             |
  | [Search Book]     [View Account]            |
  | [Borrow Book]     [Pay Fines]               |
  | [Return Book]     [Reserve Book]            |
  |                                             |
  +---------------------------------------------+
  [Member] ---connects to all member use cases
  [Librarian] ---connects to [Add Book], [Remove Book], [Generate Report]
  [Admin] ---connects to [Manage Users], [System Config]

---

### Q35. [2M] Define Model
Appears in: 2025-Mid, 2026-Sessional

A model is an abstract representation of a system that helps understand, analyze, design,
and communicate system properties BEFORE implementation.

Purpose:
- Reduce complexity (abstraction hides unnecessary detail)
- Help think about system before building it
- Communicate with stakeholders
- Document design decisions

Types: Context model, Behavioral model, Data model, Object model, Structural model

---

### Q36. [2M] List out Examples of Class Diagrams
Appears in: 2025-Mid, 2026-Sessional

Class Diagram = UML structural diagram showing classes, attributes, methods, and relationships.

Example — University System:

+------------------+     enrolls in    +------------------+
|     Student      |                   |     Course       |
+------------------+  1          0..*  +------------------+
| -studentId: int  |-------------------| -courseId: int   |
| -name: String    |                   | -title: String   |
| -gpa: float      |                   | -credits: int    |
+------------------+                   +------------------+
| +enroll()        |                   | +getDetails()    |
| +getGrade()      |                   | +addStudent()    |
+------------------+                   +------------------+

Relationship Types:
- Association (line): Basic relationship
- Aggregation (hollow diamond): "Has-a" (weak)
- Composition (filled diamond): "Contains-a" (strong, lifecycle dependency)
- Inheritance (hollow arrowhead): "Is-a"
- Dependency (dashed arrow): Uses

---

### Q37. [2M] List Users of User Requirements
Appears in: 2024-Sem(5039/3)

Users of User Requirements (who reads the user requirements document):
1. Clients/Customers        — Ensure requirements capture their needs
2. Managers (both sides)    — Plan project based on requirements
3. System Engineers         — Understand what to develop
4. System Test Engineers    — Create validation tests
5. System Architects        — Use to design the system

---

### Q38. [2M] List 5 Key Types of Diagrams for System Modeling
Appears in: 2024-Sem(5039/3)

1. Use Case Diagram    — Actors and system interactions (behavioral)
2. Class Diagram       — Classes, attributes, relationships (structural)
3. Sequence Diagram    — Time-ordered interactions between objects (behavioral)
4. State Machine Diagram — States and transitions of an object (behavioral)
5. Component Diagram   — Physical components and their relationships (structural)

---

## [7M / 10M / 12M] LONG ANSWER QUESTIONS — UNIT II

---

### Q39. [6M] Explain Functional and Non-Functional Requirements *** FREQUENT ***
Appears in: 2024-Sessional, 2025-Sem(5039/5), semester(5039/1) (Freq=3)

DEFINITION:
Requirements describe what a system should do and how well it should do it.

=== FUNCTIONAL REQUIREMENTS ===

Definition: Statements of services the system should provide, how it should react to
specific inputs, and how it should behave in particular situations.

Characteristics:
- Describe system BEHAVIOR
- Describe what system MUST DO
- Can be tested directly through test cases
- Written as: "The system shall [verb] [object]"

Examples for Online Banking System:
+-----+--------------------------------------------------------+
| FR1 | The system shall allow users to log in with username & |
|     | password                                               |
+-----+--------------------------------------------------------+
| FR2 | The system shall display account balance on login       |
+-----+--------------------------------------------------------+
| FR3 | The system shall allow fund transfers to registered    |
|     | accounts                                               |
+-----+--------------------------------------------------------+
| FR4 | The system shall send SMS alerts for transactions > ₹1000|
+-----+--------------------------------------------------------+
| FR5 | Admin shall be able to create, modify, delete accounts  |
+-----+--------------------------------------------------------+

=== NON-FUNCTIONAL REQUIREMENTS ===

Definition: Constraints on the services or functions offered by the system. They describe
SYSTEM QUALITIES rather than specific behaviors.

Classification Tree:
Non-Functional Requirements
├── Product Requirements (system itself)
│   ├── Usability    — How easy to use ("learnability < 1 hour")
│   ├── Efficiency
│   │   ├── Performance — Speed ("response < 2 seconds")
│   │   └── Space       — Memory ("uses < 512MB RAM")
│   ├── Dependability
│   │   ├── Reliability  — Failure rate ("MTBF > 1000 hours")
│   │   ├── Availability — Uptime ("99.9% availability")
│   │   └── Safety       — No catastrophic failure
│   └── Security     — Access control, encryption
├── Organizational Requirements
│   ├── Environmental — Development environment standards
│   ├── Operational   — System operation procedures
│   └── Development   — Coding standards, tools
└── External Requirements
    ├── Regulatory    — Legal compliance (RBI guidelines for banking)
    ├── Ethical       — System must not enable harm
    └── Legislative   — Privacy laws (IT Act, GDPR)

Examples for Online Banking:
+------+------------------------------------------------+------------------+
| NFR1 | System response time < 2 seconds under load    | Performance      |
+------+------------------------------------------------+------------------+
| NFR2 | System available 99.9% of time (24/7)          | Availability     |
+------+------------------------------------------------+------------------+
| NFR3 | System supports 10,000 concurrent users        | Scalability      |
+------+------------------------------------------------+------------------+
| NFR4 | All data encrypted with AES-256                | Security         |
+------+------------------------------------------------+------------------+
| NFR5 | System complies with RBI cybersecurity guidelines| Regulatory      |
+------+------------------------------------------------+------------------+
| NFR6 | New employee learns system basics in 2 hours   | Usability        |
+------+------------------------------------------------+------------------+

DIFFERENCE TABLE:
+--------------------+--------------------------------+--------------------------------+
| Feature            | Functional Requirements        | Non-Functional Requirements    |
+--------------------+--------------------------------+--------------------------------+
| Definition         | What system DOES               | How WELL system does it        |
| Focus              | System behavior                | System quality                 |
| Testing            | Functional testing             | Performance/security/load test |
| Example            | "System shall login user"      | "Login completes in < 1 sec"  |
| If violated        | System does wrong thing        | System does slowly/poorly      |
| Documentation      | Use cases, user stories        | Metrics, benchmarks            |
+--------------------+--------------------------------+--------------------------------+

---

### Q40. [7M] Explain SRS (Software Requirements Document) *** VERY FREQUENT ***
Appears in: 2025-Mid, 2026-Sessional, 2024-Sessional (Freq=3)

DEFINITION:
The SRS (Software Requirements Specification) is the official document that describes
what the software system should do. It serves as a CONTRACT between:
- Developer and Customer
- Customer (what I want) ↔ Developer (what I'll build)

Also called: System Requirements Specification (SRS), Requirements Document (RD)

IEEE STANDARD STRUCTURE (IEEE 830-1998):

SRS Document
├── 1. INTRODUCTION
│   ├── 1.1 Purpose         — Why this document exists
│   ├── 1.2 Scope           — What software does/does not do
│   ├── 1.3 Definitions     — Acronyms, terms defined
│   ├── 1.4 References      — Related documents
│   └── 1.5 Overview        — Organization of this document
│
├── 2. OVERALL DESCRIPTION
│   ├── 2.1 Product Perspective  — Context, interfaces with other systems
│   ├── 2.2 Product Functions    — Summary of major functions
│   ├── 2.3 User Characteristics — User population description
│   ├── 2.4 Constraints          — Hardware, software, regulatory
│   └── 2.5 Assumptions & Dependencies
│
├── 3. SPECIFIC REQUIREMENTS
│   ├── 3.1 External Interfaces  — UI, hardware, software, communication
│   ├── 3.2 Functional Requirements  — Detailed functional specs
│   ├── 3.3 Performance Requirements — Speed, capacity, reliability
│   ├── 3.4 Design Constraints   — Standards, hardware limitations
│   └── 3.5 Quality Attributes   — Portability, maintainability, security
│
├── 4. APPENDICES
└── 5. INDEX

CHARACTERISTICS OF A GOOD SRS:
+------------------+----------------------------------------------------------+
| Quality          | Description                                              |
+------------------+----------------------------------------------------------+
| Correct          | Every stated requirement is actually needed              |
| Unambiguous      | Each requirement has ONE and only ONE interpretation     |
| Complete         | All requirements included, nothing missing               |
| Consistent       | No contradicting or conflicting requirements             |
| Ranked/Prioritized | Requirements ordered by importance (MoSCoW)          |
| Verifiable       | Each requirement can be tested/verified                  |
| Modifiable       | Easy to change without extensive rework                  |
| Traceable        | Source of each requirement is known                      |
+------------------+----------------------------------------------------------+

WHO USES SRS:
+--------------------+-------------------------------+
| Stakeholder        | How they use SRS              |
+--------------------+-------------------------------+
| Clients            | Validate correctness          |
| Project Managers   | Plan project                  |
| System Engineers   | Design & build                |
| Testers            | Create test cases             |
| Maintenance team   | Understand system intent      |
+--------------------+-------------------------------+

REAL-WORLD EXAMPLE — Hospital Management System SRS:
- Purpose: Automate patient records and billing at KUCET Hospital
- Scope: Patient registration, appointment booking, billing, reports
- Functional: 
  * Patient registration with unique ID
  * Doctor schedules and appointment booking
  * Prescription management
  * Automated billing with insurance
- Non-Functional:
  * Response time < 3 seconds
  * 99.5% uptime
  * HIPAA compliant data handling
  * 1000 concurrent users

---

### Q41. [10M] Explain Requirements Engineering Process *** FREQUENT ***
Appears in: 2023-Mid, 2024-Sem(5039/3), 2025-Sem(5039/5) (Freq=3)

DEFINITION:
Requirements Engineering (RE) is the process of discovering, analyzing, documenting, and
maintaining system requirements. It transforms stakeholder needs into a complete, consistent
specification that serves as the basis for system design.

OVERVIEW DIAGRAM:
+-----------------------------------------------------------------------+
|                 REQUIREMENTS ENGINEERING PROCESS                      |
|                                                                       |
| [Feasibility] -> [Elicitation] -> [Analysis] -> [Specification]     |
|      |               |                |                |              |
|      v               v                v                v              |
| Is project     Gather from       Resolve           Write SRS         |
| viable?        stakeholders      conflicts         document           |
|                                                        |              |
|                     <- VALIDATION <--------------------+              |
|                     Check completeness                                |
|                                                                       |
|                    <- MANAGEMENT <-- ongoing throughout              |
|                    Handle changes                                     |
+-----------------------------------------------------------------------+

STEP 1: FEASIBILITY STUDY

Purpose: Determine if the project is worth pursuing BEFORE committing resources.

3 Types of Feasibility:
- Technical Feasibility: Can we build it with available technology and expertise?
  * Is the required technology mature enough?
  * Do we have people with the necessary skills?
  
- Economic Feasibility: Will it save/earn more money than it costs?
  * Cost-Benefit Analysis (CBA)
  * Return on Investment (ROI) calculation
  * Payback period analysis
  
- Organizational Feasibility: Is it consistent with organizational goals?
  * Does it align with business strategy?
  * Will users accept the system?
  * Does management support it?

Output: Feasibility Report (go/no-go decision)

---

STEP 2: REQUIREMENTS ELICITATION & ANALYSIS

Phase 2A: Requirements Elicitation

Definition: The process of gathering requirements from stakeholders through various techniques.

Stakeholders: Clients, end-users, managers, domain experts, regulators

ELICITATION TECHNIQUES:
+-------------------+-----------------------------------------+-----------------------+
| Technique         | How                                     | Best For              |
+-------------------+-----------------------------------------+-----------------------+
| Interviews        | One-on-one or group discussions         | Understanding needs   |
| Questionnaires    | Written/online surveys                  | Large user groups     |
| Observation       | Watch users doing their actual work     | Real workflow capture |
| JAD Workshops     | Joint Application Design sessions       | Getting consensus     |
| Prototyping       | Build quick mock-up for feedback        | Unclear requirements  |
| Document Analysis | Review existing docs, forms, procedures | Current system study  |
| Use Case Analysis | Define actors and system interactions   | Functional discovery  |
| Focus Groups      | Small group discussion with facilitator | Exploratory research  |
+-------------------+-----------------------------------------+-----------------------+

Challenges:
- Stakeholders may not know what they want
- Different stakeholders have conflicting needs
- Organizational politics interfere
- Domain knowledge gap between user and developer
- Unstated assumptions by users ("of course it should do X")

Phase 2B: Requirements Analysis

Activities:
1. Build a domain model (understand the problem domain)
2. Classify requirements (functional/non-functional)
3. Identify conflicts and negotiate solutions
4. Prioritize requirements using MoSCoW:
   - MUST have (critical, project fails without it)
   - SHOULD have (important, but not critical)
   - COULD have (desirable if time/budget allows)
   - WON'T have this time (deferred to future release)

---

STEP 3: REQUIREMENTS SPECIFICATION

Create formal documentation of requirements (the SRS document).

Methods of expressing requirements:
+-------------------------+-----------------------------------------------------+
| Method                  | Example                                             |
+-------------------------+-----------------------------------------------------+
| Natural Language        | "The system shall allow users to log in"            |
| Structured Natural Lang | Use template with: Function, Input, Output, Pre/Post|
| Design Description Lang | Structured specification languages                  |
| Formal Specification    | Z Notation, VDM — mathematical precision            |
| Graphical/Diagrams      | Use cases, DFDs, class diagrams                     |
+-------------------------+-----------------------------------------------------+

Output: Complete SRS Document (see Q40)

---

STEP 4: REQUIREMENTS VALIDATION

Purpose: Confirm the SRS is complete, correct, consistent, and feasible BEFORE development.

Validation Techniques:
1. Requirements Reviews: Team walkthrough of requirements document
2. Prototyping: Build prototype to validate requirements
3. Test Case Generation: Write test cases to check requirements are testable
4. Model Checking: Formal mathematical verification of consistency
5. User Scenario Walkthrough: Walk through how user would use the system

Requirements Checklist:
✓ Is each requirement uniquely identifiable?
✓ Is each requirement clear and unambiguous?
✓ Is each requirement testable/verifiable?
✓ Are requirements consistent with each other?
✓ Are all functional and non-functional requirements complete?
✓ Are requirements traceable to stakeholder needs?

---

STEP 5: REQUIREMENTS MANAGEMENT

Purpose: Manage changes to requirements after the SRS baseline is approved.

Change Management Process:
[Change Request] -> [Impact Analysis] -> [Change Review Board] -> [Approved?]
    -> YES: [Update SRS] -> [Update Design/Code] -> [Notify Stakeholders]
    -> NO:  [Document rejection reason] -> [Inform requester]

Tools: JIRA, IBM DOORS, Confluence, Requirements Traceability Matrix (RTM)

Traceability Matrix:
+------------------+--------+--------+--------+--------+
| Requirement      | Design | Code   | Test   | Status |
+------------------+--------+--------+--------+--------+
| FR1: Login       | D1.2   | M3.1   | TC-001 | Done   |
| FR2: Balance View| D1.3   | M3.2   | TC-002 | Done   |
| NFR1: < 2 sec   | D4.1   | M7.1   | PT-001 | Pending|
+------------------+--------+--------+--------+--------+

SUMMARY TABLE:
+------------------+-------------------+---------------------+---------------------+
| Phase            | Input             | Key Activities      | Output              |
+------------------+-------------------+---------------------+---------------------+
| Feasibility      | Business need     | CBA, technical eval | Feasibility Report  |
| Elicitation      | Stakeholder needs | Interviews, JAD     | Raw requirements    |
| Analysis         | Raw requirements  | Classify, negotiate | Analyzed reqts      |
| Specification    | Analyzed reqts    | SRS writing         | SRS Document        |
| Validation       | SRS Document      | Review, prototype   | Validated SRS       |
| Management       | Change requests   | Impact analysis     | Updated SRS         |
+------------------+-------------------+---------------------+---------------------+

---

### Q42. [10M] Explain Various System Models *** FREQUENT ***
Appears in: 2024-Sem(5039/3), 2025-Sem(5039/5) (Freq=2)

DEFINITION:
System models are formal, abstract representations of a software system created during
requirements engineering and design phases to understand and communicate system structure
and behavior.

=== 1. CONTEXT MODELS ===

Purpose: Define the boundaries of the system — what is IN scope and what is outside.

Context Diagram (highest level DFD):
Example: Library System

  [Student] ---> (LIBRARY SYSTEM) <--- [Librarian]
  [Student] <---                   ---> [Library DB]
  [Student] <---                   ---> [Email Server]
  
Shows: System boundaries, external entities, main data flows
Does NOT show: Internal details

=== 2. BEHAVIORAL MODELS (DFD — Data Flow Diagram) ===

Shows: HOW the system processes data; the flow of data between processes, stores, and entities.

Notation:
- Rectangle/Square: External Entity (outside system boundary)
- Rounded Rectangle/Circle: Process (transforms data)
- Open Rectangle: Data Store (data at rest)
- Arrow: Data Flow (labeled with data name)

Example — Level 0 (Context) DFD: Order Processing System
  [Customer] --> (Order System) --> [Manager]
               <--                <-- [Supplier]
                                  --> [Order DB]

Example — Level 1 DFD: Order Processing System
  [Customer] --Order--> (1.0 Validate Order) --Valid Order--> (2.0 Process Order)
                              |                                       |
                         [Error] --> [Customer]                  [Order DB]
                                                                      |
                                                          ---> (3.0 Ship Order)
                                                                      |
                                                                 [Customer]

=== 3. DATA MODELS (ER Diagram) ===

Purpose: Model the data structure and relationships in the system.

Notation (Chen's notation):
- Rectangle: Entity (real-world object)
- Ellipse: Attribute (property of entity)
- Diamond: Relationship (how entities relate)
- Lines: Connections with cardinality (1, N, M)

Example — University System ER Diagram:

  [STUDENT] ---<enrolls_in>--- [COURSE] ---<taught_by>--- [TEACHER]
    |                              |
  sid, name, age             course_id, title, credits

Cardinality:
- 1:1 (one to one):   Employee has one Passport
- 1:N (one to many):  Department has many Employees  
- M:N (many to many): Students enroll in many Courses, Courses have many Students

=== 4. OBJECT MODELS (Class Diagrams) ===

Purpose: Model system as objects with attributes and methods.
Used in: Object-Oriented systems

Example — E-commerce System:

+-------------------+      places       +-------------------+
|     Customer      |                   |      Order        |
+-------------------+ 1            0..* +-------------------+
| -customerId: int  |-----------------> | -orderId: int     |
| -name: String     |                   | -orderDate: Date  |
| -email: String    |                   | -status: String   |
+-------------------+                   +-------------------+
| +placeOrder()     |                   | +addItem()        |
| +viewHistory()    |                   | +calculateTotal() |
+-------------------+                   +-------------------+
                                               |
                                           contains  (Composition)
                                               |
                                    +-------------------+
                                    |    OrderItem      |
                                    +-------------------+
                                    | -itemId: int      |
                                    | -quantity: int    |
                                    | -price: float     |
                                    +-------------------+

=== 5. STRUCTURED METHODS (SSM — Structured System Methods) ===

Uses structured approaches including:
- Data Flow Diagrams (DFDs)
- Data Dictionaries
- Entity-Relationship Diagrams
- Structure Charts (for procedural decomposition)

Structure Chart: Shows software structure (calling hierarchy)

+---MAIN---+
|          |
+--MOD1--+ +--MOD2--+ +--MOD3--+
  |
+--SUBMOD1--+ +--SUBMOD2--+

---

### Q43. [10M] Explain Data Modeling Concepts
Appears in: semester.pdf(5039/1), 2018-Mid

DEFINITION:
Data modeling is the process of creating a formal representation (model) of the data and
its relationships within a software system. The primary tool is the Entity-Relationship (ER) diagram.

KEY CONCEPTS:

1. ENTITY:
   - A real-world object or concept about which data is stored
   - Strong Entity: Exists independently (Student, Product)
   - Weak Entity: Depends on another entity for existence (OrderItem depends on Order)

2. ATTRIBUTE:
   - A property or characteristic of an entity
   Types:
   - Simple: Cannot be divided further (Age, Price)
   - Composite: Can be divided (Address = Street + City + State + ZIP)
   - Derived: Calculated from other attributes (Age derived from Date of Birth)
   - Multi-valued: Can have multiple values (Phone numbers)
   - Key: Uniquely identifies an entity (StudentID)

3. RELATIONSHIP:
   - Association between entities
   - Cardinality: 1:1, 1:N, M:N
   - Participation: Total (must) or Partial (may)

4. PRIMARY KEY: Attribute(s) that uniquely identify each entity instance
5. FOREIGN KEY: Primary key of one entity appearing in another entity

EXTENDED ER CONCEPTS:
- GENERALIZATION: Multiple entities grouped under a supertype (Savings Account, Current Account → Account)
- SPECIALIZATION: Supertype divided into subtypes
- AGGREGATION: Relationship involving another relationship

FULL ER DIAGRAM EXAMPLE — Hospital System:

  [PATIENT] ---<is treated by>--- [DOCTOR]
     |                                |
   pid, name, age              doc_id, name, specialty
     |
   <has>
     |
  [APPOINTMENT]
  appt_id, date, time
     |
  <is in>
     |
  [WARD]
  ward_id, name, capacity

---

# ============================================================
# UNIT III — DESIGN ENGINEERING
# ============================================================

TOPICS: Design process | Design quality | Design concepts | Design model |
        Software architecture | Data design | Architectural styles & patterns |
        UML diagrams (Class, Sequence, Collaboration, Use case, Component) |
        User Interface Design | Golden Rules

---

## [2M] SHORT ANSWER QUESTIONS — UNIT III

---

### Q44. [2M] Define Analysis Modeling
Appears in: 2025-Sessional

Analysis modeling creates a technical representation of the software that captures
the information domain, functional model, and behavior model of software.

Models Created:
1. Data Model         — ER diagrams (what data?)
2. Functional Model   — DFDs (what functions?)
3. Behavioral Model   — State diagrams (what states/transitions?)
4. Object Model       — Class diagrams (what objects?)

Purpose: Bridge between requirements and design. "What" to build, not "How".

---

### Q45. [2M] Define Process
Appears in: 2025-Sessional

A software process is a coherent set of activities, actions, and tasks performed to
create a specified software product.

4 Core Fundamental Activities:
1. Software Specification — Define requirements and constraints
2. Software Development  — Design and implement the software
3. Software Validation    — Verify it meets stakeholder requirements
4. Software Evolution     — Change in response to changing needs

Every process has:
- Input: Some form of data/document
- Output: Transformed result
- Pre-conditions: Must be true before starting
- Post-conditions: True when finished

---

### Q46. [2M] Define Design Concepts
Appears in: 2024-Sem(5039/3) (Describe design concepts)

Key Design Concepts:
1. Abstraction: Hide implementation details, show only essential features
2. Architecture: Overall structure of software (modules and connections)
3. Patterns: Proven solutions to recurring design problems
4. Separation of Concerns: Divide system into parts with minimal overlap
5. Modularity: Divide software into separate, manageable modules
6. Information Hiding: Internal details of module hidden from outside (encapsulation)
7. Functional Independence: High cohesion + Low coupling
   - Cohesion: How well elements within a module belong together (HIGH = GOOD)
   - Coupling: How dependent modules are on each other (LOW = GOOD)
8. Refinement: Step-by-step elaboration of design detail (top-down)
9. Refactoring: Improve internal structure without changing external behavior

---

## [7M / 10M / 12M] LONG ANSWER QUESTIONS — UNIT III

---

### Q47. [7M] Explain Golden Rules for Interface Design *** FREQUENT ***
Appears in: 2017-Sessional, 2025-Sem(5039/5) (Freq=2)

DEFINITION:
Shneiderman's 8 Golden Rules are the most widely cited principles for user interface design.
They ensure usability, efficiency, and user satisfaction.

THE 8 GOLDEN RULES (Ben Shneiderman, 1987):

RULE 1: STRIVE FOR CONSISTENCY
- Use consistent sequences of actions for similar situations
- Consistent terminology throughout prompts, menus, and help screens
- Same color, layout, font, and button placement across all screens

BAD:  "Delete" button on left in one screen, on right in another
GOOD: "Delete" always red and top-right; "Cancel" always gray and left of "OK"

EXAMPLE: Gmail always shows [Compose] button in same position. Inbox, Sent,
         Drafts all look the same layout-wise.

---

RULE 2: ENABLE FREQUENT USERS TO USE SHORTCUTS (Universal Usability)
- Cater to BOTH novice users AND expert/frequent users
- Provide abbreviations, special keys, macros for experts
- Novice users use menus; expert users use keyboard shortcuts

BAD:  Only mouse-based navigation (experts frustrated)
GOOD: Ctrl+S to save (expert), AND visible "Save" button (novice)

EXAMPLE: Microsoft Word — both menu (Format > Bold) and Ctrl+B shortcut

---

RULE 3: OFFER INFORMATIVE FEEDBACK
- Every user action must receive appropriate system feedback
- For small/frequent actions: modest feedback
- For large/infrequent actions: substantial feedback

BAD:  File upload shows nothing, user wonders if it worked
GOOD: Progress bar with percentage, then "Upload complete!" notification

EXAMPLE: Google Docs auto-save shows "Saving..." then "All changes saved"

---

RULE 4: DESIGN DIALOGS TO YIELD CLOSURE
- Actions should have a beginning, middle, and END
- Give users a clear sense of completion when task is done
- Closure notification satisfies user and signals readiness for next task

BAD:  Online form submits and page just refreshes
GOOD: "Thank you! Your order #12345 has been placed. Expected delivery: July 10."

EXAMPLE: Amazon order process: Cart → Checkout → Payment → ORDER CONFIRMED (closure)

---

RULE 5: PREVENT ERRORS
- Design system so users CANNOT make serious errors
- Disable options that aren't currently applicable (grey them out)
- If error occurs, detect it and give clear instructions for recovery

BAD:  Allow user to submit form with empty required fields → server error
GOOD: Disable "Submit" until all required fields filled; validate in real-time

EXAMPLE: Date picker calendar prevents impossible dates.
         Credit card field only accepts numbers (blocks letters).

---

RULE 6: PERMIT EASY REVERSAL OF ACTIONS
- Actions should be reversible (UNDO functionality)
- Relieves user anxiety — users explore more freely when they know mistakes can be fixed
- Can be single action, data entry, or group of actions (undo history)

BAD:  Delete file permanently with no confirmation and no recycle bin
GOOD: Delete sends to Trash; Ctrl+Z undoes recent action; "Restore" available

EXAMPLE: Gmail "Undo Send" (30-second window); MS Word Ctrl+Z multi-level undo

---

RULE 7: SUPPORT INTERNAL LOCUS OF CONTROL (Keep Users in Control)
- Users should INITIATE actions, not respond to them
- Users should feel they control the system, not vice versa
- Avoid surprising system changes without user initiation

BAD:  Auto-logout without any warning; auto-updates during work
GOOD: Warning "You'll be logged out in 5 minutes. Click to stay logged in."

EXAMPLE: Windows asks "Restart now or later?" before installing updates.

---

RULE 8: REDUCE SHORT-TERM MEMORY LOAD
- Don't make users remember information from one screen to another
- Human short-term memory: 7 ± 2 items maximum
- Display necessary information where needed

BAD:  Multi-page checkout doesn't show cart contents → user must memorize
GOOD: Show order summary on EVERY step of the checkout process

EXAMPLE: Shopping checkout shows items list, prices, and total on every page.
         Breadcrumb navigation (Home > Products > Electronics > Laptops)

SUMMARY TABLE:
+------+----------------------------+---------------------------+
| Rule | Key Principle              | Practical Example         |
+------+----------------------------+---------------------------+
| 1    | Consistency throughout     | Same button positions     |
| 2    | Shortcuts for experts      | Keyboard shortcuts + menus|
| 3    | Always give feedback       | Progress bars, confirmations|
| 4    | Clear task endings         | "Order confirmed!" screen |
| 5    | Prevent errors proactively | Disable invalid options   |
| 6    | Allow undo                 | Ctrl+Z, Trash bin         |
| 7    | User stays in control      | Warn before auto-logout   |
| 8    | Minimize memory burden     | Show context on each page |
+------+----------------------------+---------------------------+

---

### Q48. [12M] Explain Architectural Styles and Patterns *** FREQUENT ***
Appears in: 2023-Mid, 2024-Sem(5039/3), 2025-Sem(5039/5) (Freq=3)

DEFINITION:
An architectural style (or pattern) is a named collection of design decisions applicable
in a given development context, that constrains architectural design decisions specific to a
system within that context, and elicits beneficial qualities in each resulting system.

WHY ARCHITECTURAL STYLES MATTER:
- Provides proven, reusable solutions to common architecture problems
- Helps in communication — naming styles creates shared vocabulary
- Helps predict system properties before full implementation

MAJOR ARCHITECTURAL STYLES:

=== 1. LAYERED ARCHITECTURE ===

Concept: Organize system into horizontal layers, each providing services to layer above.

+--------------------------------+
|    Presentation Layer (UI)     |  <- User interacts here
+--------------------------------+
|    Business Logic Layer        |  <- Application rules and processes
+--------------------------------+
|    Data Access Layer (DAL)     |  <- Database operations
+--------------------------------+
|    Database Layer              |  <- Actual data storage
+--------------------------------+

Rules:
- Each layer only communicates with adjacent layers
- Upper layer is CLIENT; lower layer is SERVER
- Enables separation of concerns

Example: MVC Framework (Model-View-Controller)
  View (Presentation) → Controller (Business Logic) → Model (Data Access)
  
Pros: Easy to test each layer, easy to replace one layer, separation of concerns
Cons: Performance overhead, strict layers may not fit all problems
Used in: Enterprise applications, banking systems, SAP, web apps

---

=== 2. REPOSITORY ARCHITECTURE ===

Concept: All components interact through a central shared data store (repository).

[Component A] ──┐
[Component B] ──┤
[Component C] ──┼──→ [CENTRAL REPOSITORY]
[Component D] ──┤
[Component E] ──┘

All reads/writes go through shared repository.
Components do NOT communicate directly with each other.

Pros: Easy data sharing, data consistency, easy to add new components
Cons: Single point of failure, performance bottleneck, all components tied to schema
Used in: IDEs (Eclipse), CASE tools, version control systems

---

=== 3. CLIENT-SERVER ARCHITECTURE ===

Concept: Server provides services; multiple clients request services.

[Client 1] ──┐
[Client 2] ──┼──→ [SERVER] ──→ [DATABASE]
[Client 3] ──┘    (handles
                   requests)
                   
Types: 2-tier, 3-tier, N-tier

3-tier Example:
[Browser Client] → [Web Server (Apache)] → [App Server] → [Database Server]

Pros: Centralized management, easy updates (update server once)
Cons: Server = single point of failure, network dependency, scalability limits
Used in: Web applications, email (SMTP), file sharing, banking online portals

---

=== 4. PIPE AND FILTER ARCHITECTURE ===

Concept: Data flows through a sequence of processing steps (filters) connected by pipes.

[Source] → [Filter 1] → [Pipe] → [Filter 2] → [Pipe] → [Filter 3] → [Sink]
             (Parse)               (Transform)             (Format)

Each filter:
- Reads data from input pipe
- Processes/transforms data
- Writes result to output pipe
- Is independent (no shared state)

Example: Unix Shell Pipeline:
  cat access.log | grep "ERROR" | sort | uniq -c | sort -rn | head -10

Compilers use pipe & filter:
[Source Code] → [Lexer] → [Parser] → [Semantic Analyzer] → [Code Generator] → [Object Code]

Pros: Easy to add/remove filters, supports parallel processing, reusable filters
Cons: Not good for interactive systems, shared state difficult
Used in: Compilers, signal processing, data transformation pipelines

---

=== 5. EVENT-DRIVEN ARCHITECTURE ===

Concept: Components communicate by generating and consuming events through an event bus.

[Event Producers]     [Event Bus/Message Broker]     [Event Consumers]
  [User clicks]  ──>       [Kafka/RabbitMQ]      ──>  [Order Service]
  [API Gateway]  ──>                             ──>  [Email Service]
  [IoT Sensor]   ──>                             ──>  [Analytics]

Types:
- Publish/Subscribe: Publisher doesn't know who receives
- Event Streaming: Consumers replay events

Pros: Loose coupling, highly scalable, real-time processing, flexible
Cons: Complex debugging, event ordering issues, eventual consistency
Used in: E-commerce (order processing), IoT systems, social media notifications

---

=== 6. MICROSERVICES ARCHITECTURE ===

Concept: Decompose application into small, independently deployable services.

         [API GATEWAY]
              |
+-----+-------+-------+-------+
|     |       |       |       |
[User] [Order] [Pay] [Notif] [Inventory]
[Svc]  [Svc]  [Svc]  [Svc]  [Svc]
  |      |      |      |       |
[DB]   [DB]   [DB]   [Q]     [DB]

Each service:
- Independent deployment
- Independent scaling
- Own database
- Communicates via APIs/events

Pros: Independent scaling, technology flexibility, fault isolation, smaller teams
Cons: Complex inter-service communication, data consistency, operational overhead
Used in: Netflix, Amazon, Uber, Airbnb

COMPARISON TABLE:
+-------------------+-----------+-------------+---------------------+
| Style             | Coupling  | Scalability | Best For            |
+-------------------+-----------+-------------+---------------------+
| Layered           | Medium    | Medium      | Enterprise apps     |
| Repository        | High      | Low         | IDEs, CASE tools    |
| Client-Server     | Low       | Medium      | Web apps            |
| Pipe & Filter     | Very Low  | High        | Data transformation |
| Event-Driven      | Very Low  | Very High   | Real-time systems   |
| Microservices     | Very Low  | Very High   | Large-scale apps    |
+-------------------+-----------+-------------+---------------------+

---

### Q49. [10M] Explain UML Diagrams with Examples
Appears in: 2018-Mid (Class-based component design), 2024-Sem (system modeling diagrams)

SEQUENCE DIAGRAM:
Shows time-ordered interactions between objects for a specific scenario.

Example — User Login Sequence:
  :User      :Browser    :AuthServer   :Database
    |    login  |              |              |
    |---------->|  authenticate|              |
    |           |------------->| query user   |
    |           |              |------------->|
    |           |              |<-- user data-|
    |           |<-- token ----|              |
    |<-- logged-|              |              |
    |   in      |              |              |

COLLABORATION DIAGRAM (Communication Diagram):
Shows interactions with object relationships and message numbering.

Example:
  :User --1: login()--> :LoginController --2: authenticate()--> :AuthService
                                          <-3: token-----------
  :User <--4: success--

COMPONENT DIAGRAM:
Shows software components and their dependencies.

+----------------+       uses      +----------------+
|   <<component>>|---------------->|   <<component>>|
|  UserInterface |                 | BusinessLogic  |
+----------------+                 +----------------+
                                         | uses
                                         v
                                   +----------------+
                                   |   <<component>>|
                                   |  DataAccess    |
                                   +----------------+
                                         | uses
                                         v
                                   +----------------+
                                   |   <<database>> |
                                   |    Database    |
                                   +----------------+

---

### Q50. [12M] Describe Design Concepts / Design Principles
Appears in: 2024-Sem(5039/3), 2025-Sem(5039/5) (elements for data and component design)

ABSTRACTION:
- Hide unnecessary details, show only essential features
- Procedural abstraction: Named sequence of instructions with details hidden
- Data abstraction: Named collection of data describing an object
- Example: Stack as abstract data type — push/pop visible; implementation hidden

MODULARITY:
- Divide software into separate modules that can be developed independently
- Benefits: Easier to understand, test, maintain, reuse
- Decomposable: Can be broken into smaller sub-problems
- Composable: Components can be combined

MODULE COUPLING (want LOW coupling):
+------------------+------------------------------------------------------------------+
| Coupling Type    | Description                                                      |
+------------------+------------------------------------------------------------------+
| Content (WORST)  | One module directly modifies another's data or code              |
| Common           | Modules share global data                                        |
| Control          | One module controls behavior of another via flags                |
| Stamp            | Modules share composite data structure but use only part        |
| Data             | Modules share data through parameters only                       |
| No Coupling (BEST)| Modules are completely independent                              |
+------------------+------------------------------------------------------------------+

MODULE COHESION (want HIGH cohesion):
+-------------------+--------------------------------------------------------------+
| Cohesion Type     | Description                                                  |
+-------------------+--------------------------------------------------------------+
| Coincidental(WORST)| Unrelated elements grouped together                         |
| Logical           | Elements perform logically similar functions                 |
| Temporal          | Elements executed at same time                               |
| Procedural        | Elements in same control flow sequence                       |
| Communicational   | Elements work on same data                                   |
| Sequential        | Output of one is input of another                           |
| Functional (BEST) | All elements contribute to single, well-defined task        |
+-------------------+--------------------------------------------------------------+

DATA DESIGN:
1. Identify all data objects (from analysis model)
2. Define data attributes
3. Choose data structures for each object
4. Apply data design principles:
   - Hide data structure inside the module
   - Develop a data dictionary (catalog of all data items)
   - Delay low-level data design decisions
   - Use abstract data types

COMPONENT DESIGN (Using UML Class Diagram for design):
Design each class with:
- Attributes (data members with types)
- Methods (operations with parameters and return types)
- Visibility (public, private, protected)
- Relationships (associations, inheritance, composition)

---

# ============================================================
# UNIT IV — SOFTWARE TESTING & PRODUCT METRICS
# ============================================================

TOPICS: White box & Black box testing | Testing for specialized environments |
        Test strategies | Validation testing | System testing | Debugging |
        Software quality metrics | Analysis model metrics | Design model metrics |
        Source code metrics | Testing metrics | Maintenance metrics

---

## [2M] SHORT ANSWER QUESTIONS — UNIT IV

---

### Q51. [2M] What is Unit Testing?
Appears in: 2017-Sessional

Unit Testing = Testing of individual software units (functions, methods, classes)
in isolation from the rest of the system.

Goal: Verify that each unit works correctly in isolation.
Who: Developers (not QA testers)
When: During Construction phase (immediately after coding a unit)

Unit Test Example:
  Function: calculateTax(income, rate)
  Test 1: calculateTax(100000, 0.30) -> Expected: 30000 ✓
  Test 2: calculateTax(0, 0.30) -> Expected: 0 ✓
  Test 3: calculateTax(-5000, 0.30) -> Expected: Error (negative income) ✓

Tools: JUnit (Java), pytest (Python), Jest (JavaScript), NUnit (.NET)

Stubs: Simulate modules that unit CALLS (bottom-up)
Drivers: Simulate modules that CALL the unit (top-down)

---

### Q52. [2M] What is Data Modeling?
Appears in: 2017-Sessional

[Already covered as Q43 above - brief version:]
Data Modeling = Creating ER diagrams and data dictionaries to model data structure.

Key elements: Entities, Attributes, Relationships, Cardinality (1:1, 1:N, M:N)

---

### Q53. [2M] What are Metrics for Maintenance?
Appears in: 2017-Sessional

+-----------------------------+---------------------------------------+
| Metric                      | Description                           |
+-----------------------------+---------------------------------------+
| MTTR (Mean Time to Repair)  | Avg time to fix a defect              |
| MTBF (Mean Time Between Fail)| Time between system failures         |
| Defect Density              | Defects per KLOC                      |
| Change Request Rate         | Changes per month/release             |
| SMI (Software Maturity Index)| [MT-(Fa+Fc+Fd)]/MT                  |
| Maintenance Cost %          | % of total cost spent on maintenance  |
+-----------------------------+---------------------------------------+

SMI Formula: SMI = [MT - (Fc + Fa + Fd)] / MT
MT = modules in current release
Fa = added modules, Fc = changed modules, Fd = deleted modules

---

### Q54. [2M] List Function-Based Metrics (Analysis Model)
Appears in: 2017-Sessional

Function Point (FP) Analysis — Counts software functionality:

5 Information Domain Values:
1. External Inputs (EI)         — Unique input types
2. External Outputs (EO)        — Unique output types
3. External Inquiries (EQ)      — Unique input/output interactions
4. Internal Logical Files (ILF) — Internal data groups
5. External Interface Files (EIF)— External data referenced

Count each weighted by Complexity (Simple, Average, Complex)

FP Formula: FP = Count_total × [0.65 + 0.01 × ΣFi]
Where: Fi = 14 complexity adjustment factors (0-5 each)
       ΣFi ranges from 0 to 70

---

### Q55. [2M] Define Project Metrics
Appears in: 2025-Sessional

Project Metrics = Quantitative measures used to manage software projects.

Common Project Metrics:
+---------------------------+------------------------------------------+
| Metric                    | Description                              |
+---------------------------+------------------------------------------+
| Effort (person-months)    | Total effort spent on project            |
| Duration (months)         | Time from start to completion            |
| Cost (currency)           | Total development cost                   |
| Schedule Variance (SV)    | SV = BCWP - BCWS (earned value)         |
| Cost Variance (CV)        | CV = BCWP - ACWP (cost performance)     |
| Defect Rate               | Defects found per time period            |
| Velocity (Agile)          | Story points completed per sprint        |
| LOC/person-month          | Code productivity                        |
+---------------------------+------------------------------------------+

---

### Q56. [2M] Define Software Project Scheduling
Appears in: 2025-Sessional

Software Project Scheduling = Process of distributing effort across the planned duration
by allocating resources to tasks.

Steps:
1. Identify all project tasks (WBS)
2. Estimate effort/duration for each task
3. Identify task dependencies (which must finish before others start)
4. Create schedule (Gantt chart, PERT chart)
5. Assign resources to tasks
6. Identify critical path (longest path = determines minimum project duration)

Tools: Microsoft Project, Jira, Gantt charts, PERT/CPM

Critical Path: The sequence of tasks with no slack — any delay delays the whole project.

---

### Q57. [2M] List Metrics for Software Quality
Appears in: 2025-Sessional

Quality Metrics by Category:
Reliability: MTBF, MTTF, Failure rate (λ = 1/MTTF)
Maintainability: MTTR, SMI (Software Maturity Index)
Complexity: Cyclomatic Complexity V(G) = E - N + 2P
Portability: % machine-independent code
Testability: Code coverage %, branch coverage %
Defect Quality: Defect Density = Defects / KLOC

---

### Q58. [2M] Define Testability of Software
Appears in: 2025-Sessional

Testability = Degree to which a software component supports testing.

Characteristics (ODCSSS):
O - Operability    — Works well enough to be tested
D - Decomposability — Can be tested in isolation
C - Controllability — Inputs can be controlled
S - Stability      — Few changes during testing
S - Simplicity     — Less complex = easier to test
S - Observability  — Results are easily observable (outputs visible)

High testability → Easier to find bugs → Higher quality software

---

## [7M / 10M / 12M] LONG ANSWER QUESTIONS — UNIT IV

---

### Q59. [12M] Explain Black Box and White Box Testing *** MOST FREQUENT ***
Appears in: 2017-Sessional, 2025-Sessional, 2025-Sem(5039/5) (Freq=3)

=== BLACK BOX TESTING ===

DEFINITION:
Black Box Testing (= Behavioral Testing = Specification-Based Testing = Functional Testing)
tests software WITHOUT any knowledge of internal code structure.
Tester treats the system as a "black box" — only knows inputs and expected outputs.

CONCEPT:
         ┌──────────────────────┐
  Inputs │                      │ Outputs
  ──────>│   ??? BLACK BOX ???  │──────>
  Known  │                      │ Verified
         └──────────────────────┘
         [Internal code UNKNOWN to tester]

WHO: QA testers, end-users, customers
WHEN: System testing, acceptance testing
BASIS: Requirements specification (SRS)
FOCUS: What the system DOES (functionality)

BLACK BOX TECHNIQUES:

--- Technique 1: Equivalence Partitioning (EP) ---
Divide input into valid and invalid partitions. Test ONE value from each partition.

Example: Age Field (valid: 18 to 60 years):
+-----------------------+----------+--------------+
| Partition             | Class    | Test Value   |
+-----------------------+----------+--------------+
| Age < 18              | Invalid  | Test: age=10 |
| 18 <= Age <= 60       | Valid    | Test: age=30 |
| Age > 60              | Invalid  | Test: age=70 |
+-----------------------+----------+--------------+

Why: If one value in a partition works/fails, all values in same partition behave similarly.

--- Technique 2: Boundary Value Analysis (BVA) ---
Test at the BOUNDARIES of partitions (where errors most often occur).

Example: Age Field (valid: 18 to 60):
Boundary values: 17, 18, 19 and 59, 60, 61
Test: age=17 (invalid), age=18 (valid boundary), age=19 (just inside)
      age=59 (just inside), age=60 (valid boundary), age=61 (invalid)

Why: Most programming bugs occur at boundary conditions (off-by-one errors).

--- Technique 3: Decision Table Testing ---
Create table of all input condition combinations and expected outputs.

Example: Loan Approval:
+---------------------+----+----+----+----+
| Rule                | R1 | R2 | R3 | R4 |
+---------------------+----+----+----+----+
| Good Credit Score?  | Y  | Y  | N  | N  |
| Stable Employment?  | Y  | N  | Y  | N  |
+---------------------+----+----+----+----+
| Approve Loan        | Y  | N  | N  | N  |
+---------------------+----+----+----+----+

--- Technique 4: State Transition Testing ---
Test system as it moves through different states.

Example: ATM States:
[Idle] --card inserted--> [Card Inserted] --PIN entered--> [Authenticated]
        --transaction--> [Processing] --complete--> [Transaction Done]
        --eject card--> [Idle]

Test: Verify all valid transitions AND invalid transitions (invalid PIN 3 times → [Card Retained])

--- Technique 5: Error Guessing ---
Use experience to guess likely errors and test specifically for them.
Examples: Empty fields, null values, special characters (&, <, >), very long inputs,
          negative numbers where positive expected, division by zero

ADVANTAGES of Black Box:
✓ No programming knowledge needed for testers
✓ Tests from the user's perspective
✓ Effective for large code bases (treat as black box)
✓ Tester and developer can work independently
✓ Can detect missing functionality

DISADVANTAGES of Black Box:
✗ Not all code paths are guaranteed to be exercised
✗ Without code knowledge, testing may be redundant
✗ Cannot test complex internal logic systematically
✗ Hard to write optimal test cases without code knowledge

=== WHITE BOX TESTING ===

DEFINITION:
White Box Testing (= Structural Testing = Glass Box Testing = Clear Box Testing)
tests the INTERNAL structure, logic, and code of software.
Tester has FULL access to source code.

CONCEPT:
         ┌──────────────────────┐
  Inputs │  if(x>0):            │ Outputs
  ──────>│    y = x*2      GLASS│──────>
  Known  │  else:           BOX │ Verified
         │    y = x+1           │
         └──────────────────────┘
         [Internal code VISIBLE to tester]

WHO: Developers, software engineers
WHEN: Unit testing, integration testing
BASIS: Source code, design documents
FOCUS: How the system WORKS internally

WHITE BOX TECHNIQUES:

--- Technique 1: Statement Coverage ---
Every executable statement must be executed at least once.

Code Example:
def process_order(quantity, price):
    total = quantity * price          # Statement 1
    if total > 1000:                  # Statement 2
        discount = total * 0.10       # Statement 3
        total = total - discount      # Statement 4
    return total                      # Statement 5

Test to achieve 100% statement coverage:
Test 1: quantity=20, price=60  → total=1200 > 1000 → covers S1,S2,S3,S4,S5
Test 2: quantity=5, price=100  → total=500, not >1000 → covers S1,S2,S5 (S3,S4 not covered!)
Need both tests for 100% statement coverage.

--- Technique 2: Branch Coverage (Decision Coverage) ---
Every decision branch (true AND false) must be tested.

Code Example:
if (age >= 18):           # Decision 1
    vote = "Eligible"     # Branch: True
else:
    vote = "Not Eligible" # Branch: False

if (citizen):             # Decision 2  
    vote = "Yes"          # Branch: True
else:
    vote = "No"           # Branch: False

Need: Test where age>=18 AND age<18 (Decision 1 both branches)
      Test where citizen=True AND citizen=False (Decision 2 both branches)
Minimum 2 test cases for 100% branch coverage.

--- Technique 3: Path Coverage ---
Test ALL unique paths through the code.

Example: Code with 2 decisions has 4 paths:
  (T,T), (T,F), (F,T), (F,F)

Note: Complete path coverage is often impractical for complex code.
McCabe's Basis Path Testing focuses on independent paths.

--- Technique 4: Cyclomatic Complexity (McCabe's Metric) ---

Formula: V(G) = E - N + 2P
Where: E = number of edges in control flow graph
       N = number of nodes in control flow graph
       P = number of connected components (usually 1 for single function)

Alternative Formula: V(G) = number of decisions + 1

Example:
Code with 3 if-else statements → V(G) = 3 + 1 = 4 → Need 4 independent paths tested

Interpretation:
+----------+-------------------+-----------------------------+
| V(G)     | Risk              | Action                      |
+----------+-------------------+-----------------------------+
| 1-10     | Low               | Manageable complexity       |
| 11-20    | Moderate          | May need refactoring        |
| 21-50    | High              | Needs refactoring urgently  |
| > 50     | Very High (Untestable)| Must refactor            |
+----------+-------------------+-----------------------------+

--- Technique 5: Control Flow Graph (CFG) ---
Represent code as a directed graph with nodes (statements) and edges (control flow).

Example code:
1. start
2. read x
3. if x > 0 then
4.   y = x * 2
5. else
6.   y = x + 1
7. print y
8. end

Control Flow Graph:
[1] -> [2] -> [3] -> (x>0?) 
                -> True  -> [4] -> [7] -> [8]
                -> False -> [6] -> [7] -> [8]

ADVANTAGES of White Box:
✓ Thorough — can test ALL code paths systematically
✓ Can identify dead code (unreachable code)
✓ Can find hidden bugs in complex logic
✓ Can optimize code (find redundant operations)
✓ Security vulnerability testing (can find injection points)

DISADVANTAGES of White Box:
✗ Requires programming knowledge
✗ Very time-consuming for large systems
✗ Cannot detect MISSING functionality (only tests what's there)
✗ Tests may not reflect real user scenarios

COMPARISON TABLE:
+------------------+-------------------------------+-------------------------------+
| Feature          | Black Box Testing             | White Box Testing             |
+------------------+-------------------------------+-------------------------------+
| Knowledge Needed | No code knowledge             | Full code knowledge           |
| Tester           | QA/customer                   | Developer                     |
| Perspective      | User's view                   | Developer's view              |
| Basis            | Requirements (SRS)            | Source code                   |
| Focus            | What system does              | How system works              |
| Coverage         | Requirement coverage          | Code/path coverage            |
| Missing features | Can detect                    | Cannot detect                 |
| Hidden logic bugs | May miss                     | Can detect                    |
| Testing level    | System, Acceptance            | Unit, Integration             |
| Techniques       | EP, BVA, Decision Table       | Statement, Branch, Path, CFG  |
+------------------+-------------------------------+-------------------------------+

WHEN TO USE:
+----------------------------+--------------------+
| Situation                  | Recommended        |
+----------------------------+--------------------+
| User perspective testing   | Black Box          |
| Early unit testing         | White Box          |
| Security vulnerability     | Both               |
| Acceptance testing         | Black Box          |
| Code optimization          | White Box          |
| Regression testing         | Both               |
+----------------------------+--------------------+

COMBINED APPROACH (Gray Box Testing):
Uses both black box AND white box techniques together.
Tester has PARTIAL knowledge of internal structure.
Example: API testing where tester knows the data structures but not algorithms.

---

### Q60. [12M] Explain Metrics for Software Quality *** FREQUENT ***
Appears in: 2017-Sessional, 2025-Sem(5039/5) (Freq=2)

DEFINITION:
Software quality metrics provide quantitative measures of software quality to help
teams assess, monitor, and improve software quality systematically.

MCCALL'S QUALITY FACTOR MODEL:
Software quality factors are grouped into 3 categories:

PRODUCT OPERATION (Use the software):
- Correctness    — Does it do what it's supposed to?
- Reliability    — Does it do it right EVERY time?
- Efficiency     — Does it use resources well?
- Integrity      — Is it secure?
- Usability      — Is it easy to use?

PRODUCT REVISION (Change the software):
- Maintainability — Is it easy to fix?
- Flexibility     — Is it easy to modify?
- Testability     — Is it easy to test?

PRODUCT TRANSITION (Move the software):
- Portability     — Does it work on different environments?
- Reusability     — Can components be reused?
- Interoperability— Does it work with other systems?

DETAILED METRICS:

--- RELIABILITY METRICS ---

1. MTTF (Mean Time to Failure):
   MTTF = Total operating time / Number of failures
   
2. MTTR (Mean Time to Repair):
   MTTR = Total repair time / Number of repairs
   
3. MTBF (Mean Time Between Failures):
   MTBF = MTTF + MTTR
   
4. Availability:
   Availability = MTTF / (MTTF + MTTR) × 100%
   
5. Failure Rate (λ):
   λ = 1 / MTTF (failures per hour)

EXAMPLE CALCULATION:
System runs 10,000 hours with 5 failures. Average repair = 10 hours.
- MTTF = 10,000 / 5 = 2,000 hours
- MTTR = 10 hours  
- MTBF = 2,000 + 10 = 2,010 hours
- Availability = 2000 / 2010 × 100% = 99.5%
- Failure Rate λ = 1/2000 = 0.0005 failures/hour

--- COMPLEXITY METRICS ---

Cyclomatic Complexity (McCabe, 1976):
V(G) = E - N + 2P

Lower complexity → Better quality, more maintainable, easier to test.

Halstead Complexity Measures:
- n1 = number of distinct operators
- n2 = number of distinct operands
- N1 = total operator occurrences
- N2 = total operand occurrences
- Vocabulary: n = n1 + n2
- Length: N = N1 + N2
- Volume: V = N × log2(n)
- Difficulty: D = (n1/2) × (N2/n2)
- Effort: E = D × V (effort to implement/understand)

--- CORRECTNESS METRICS ---

Defect Density = Total Defects Found / KLOC (thousands of lines of code)
Industry standard: 1-25 defects per KLOC during testing
Goal: < 0.1 defects per KLOC in production

Requirements Traceability = (Requirements with traces / Total requirements) × 100%

--- MAINTAINABILITY METRICS ---

Software Maturity Index (SMI):
SMI = [MT - (Fc + Fa + Fd)] / MT

Where: MT = total modules, Fa = added, Fc = changed, Fd = deleted modules
SMI → 1.0: Stable, mature product
SMI → 0.0: Massive changes (may not be maintainable)

MTTR: Average time to fix a bug. Lower = more maintainable.

--- USABILITY METRICS ---

- Time to learn basic functions (hours)
- Errors per task (fewer = better)
- Time per task (less = better)
- User satisfaction rating (surveys, 1-10 scale)
- Task completion rate (% of users who complete task)

--- ISO 9126 / ISO 25010 QUALITY MODEL ---

ISO 9126 defines 6 quality characteristics:
1. Functionality   — Does it do right things?
2. Reliability     — Does it work reliably?
3. Usability       — Is it easy to use?
4. Efficiency      — Does it use resources well?
5. Maintainability — Easy to maintain?
6. Portability     — Works on different platforms?

Each has sub-characteristics with measurable metrics.

---

### Q61. [6M] Explain Test Strategies for Object-Oriented Software
Appears in: 2017-Sessional

DEFINITION:
OO software has unique characteristics (encapsulation, inheritance, polymorphism)
that require special testing strategies beyond conventional testing.

OO-SPECIFIC CHALLENGES:
1. Encapsulation: Hard to access internal state for testing
2. Inheritance: Subclass may break inherited behavior
3. Polymorphism: Must test all possible runtime types
4. Dynamic Binding: Actual method called not known until runtime

TESTING LEVELS FOR OO:

1. CLASS-LEVEL TESTING (like unit testing):
   - Test each class in isolation
   - Test every method in the class
   - Test valid and invalid states
   - Test state transitions within the object
   
   Example: BankAccount class testing
   - test_deposit_valid_amount()
   - test_deposit_negative_amount() → should raise exception
   - test_withdraw_sufficient_balance()
   - test_withdraw_insufficient_balance() → should raise exception
   - test_get_balance_returns_correct_value()

2. INTEGRATION TESTING FOR OO:
   Thread-Based Testing: Test threads of use cases
   Use-Based Testing: Test independent classes first, then classes that depend on them

3. CLUSTER TESTING:
   Test collaborating classes (clusters) that work together

4. SYSTEM TESTING (Validation):
   Test complete use cases against requirements
   Use black box approach at this level

OO TESTING CONSIDERATIONS:
- Test all inherited methods (don't assume superclass tests cover subclass)
- Test all polymorphic bindings (test all subclasses for polymorphic operations)
- Regression test when hierarchy changes

---

### Q62. [6M] Explain Control Structure Testing
Appears in: 2017-Sessional

DEFINITION:
Control structure testing extends basis path testing to include additional testing
of control flow structures (loops, conditions, decisions).

TYPES OF CONTROL STRUCTURE TESTING:

1. BASIS PATH TESTING:
   Steps:
   a) Draw the control flow graph (CFG) from code
   b) Calculate cyclomatic complexity V(G)
   c) Determine set of independent (basis) paths
   d) Prepare test case for each basis path

   V(G) = number of independent paths to test
   
   Example: V(G) = 4 → must design 4 test cases covering 4 independent paths

2. CONDITION TESTING:
   Exercise each condition in a decision (true AND false outcomes)
   
   Types:
   - Simple conditions: if (x > 0) — test x>0 and x<=0
   - Compound conditions: if (x>0 && y>0) — test all combinations:
     (T,T), (T,F), (F,T), (F,F)
   
   Modified Condition/Decision Coverage (MC/DC):
   - Each condition independently affects the decision outcome
   - Required by FAA for aviation software

3. LOOP TESTING:
   Test loops thoroughly — they are where most bugs hide.
   
   For SIMPLE LOOPS (max n iterations):
   - Skip loop entirely (0 iterations)
   - One pass through loop
   - Two passes through loop
   - m passes (m < max)
   - n-1, n, n+1 passes (test at boundaries)
   
   For NESTED LOOPS:
   - Start with innermost loop
   - Conduct simple loop tests on inner loop
   - Progress outward to next loop
   - Continue until all loops tested

---

### Q63. [7M] Explain Testing for Specialized Environments *** FREQUENT ***
Appears in: 2017-Sessional, 2025-Sessional (Freq=2)

DEFINITION:
Different software environments require specialized testing strategies beyond standard unit
and integration testing.

1. GUI (GRAPHICAL USER INTERFACE) TESTING:
   Challenges: Many input combinations, visual appearance testing
   
   What to test:
   - Individual GUI objects: buttons, checkboxes, menus, text fields
   - Object states (enabled/disabled, visible/hidden)
   - Window management (open, close, resize, minimize)
   - Keyboard shortcuts and mouse interactions
   - Visual layout and color schemes
   - Error messages and dialogs
   
   Tools: Selenium WebDriver, TestComplete, Appium, Playwright

2. CLIENT-SERVER ARCHITECTURE TESTING:
   Must test three separate components:
   
   a) Server-side testing:
      - Performance under concurrent load
      - Database operations (CRUD)
      - API endpoint testing (REST/SOAP)
      - Data integrity across operations
   
   b) Client-side testing:
      - UI functionality
      - Data validation on client
      - Responsiveness and rendering
   
   c) Network testing:
      - Data transmission integrity
      - Latency and timeout handling
      - Connection failure recovery
      - Security (HTTPS, certificates)
   
   Challenge: Asynchronous operations, network variability

3. REAL-TIME SYSTEMS TESTING:
   Challenge: Must respond within strict time deadlines
   
   Testing approaches:
   - Task testing: Test individual tasks in isolation
   - Behavioral testing: Test tasks in concurrent environment
   - Timing analysis: Verify all deadlines can be met
   - Interrupt testing: Test all interrupt types and handlers
   
   Tools: Hardware simulation, timing analyzers, oscilloscopes

4. WEB APPLICATION TESTING:
   Must test multiple dimensions:
   
   a) Content testing: Broken links, missing images, correct text
   b) User interface testing: Cross-browser (Chrome, Firefox, Safari, Edge)
   c) Navigation testing: All links and routes work correctly
   d) Performance testing:
      - Load testing: 100, 1000, 10000 concurrent users
      - Stress testing: Exceed normal capacity to find breaking point
      - Endurance testing: Sustained load over time
   e) Security testing:
      - SQL injection attempts
      - Cross-site scripting (XSS)
      - Cross-site request forgery (CSRF)
      - Authentication bypass attempts
   f) Compatibility testing: Different browsers, OS, screen sizes

5. EMBEDDED SYSTEMS TESTING:
   Challenges: No display, limited memory, hardware dependency
   
   Approaches:
   - Simulation/Emulation: Test on software simulator
   - Hardware-in-the-loop (HIL): Connect software to actual hardware
   - Boundary testing: Test hardware interface boundaries
   - Performance testing: Memory constraints, timing constraints

---

### Q64. [7M] Explain Metrics for Design Model
Appears in: 2025-Sessional

DEFINITION:
Design metrics measure the quality of object-oriented design.
The most widely used suite is Chidamber & Kemerer (CK) Metrics Suite.

CK METRICS SUITE (6 metrics):

1. WMC — Weighted Methods per Class
   WMC = sum of cyclomatic complexity of all methods in a class
   
   Purpose: Measure complexity and development/maintenance effort for a class
   High WMC → Complex class, harder to understand and maintain
   Guideline: Keep WMC < 20

2. DIT — Depth of Inheritance Tree
   DIT = length of maximum path from class to root of inheritance hierarchy
   
   Example: Object -> Animal -> Mammal -> Dog -> Labrador → DIT of Labrador = 4
   
   Low DIT: Simple hierarchy, less reuse
   High DIT: More potential reuse BUT more complex, more methods to test

3. NOC — Number of Children
   NOC = number of immediate subclasses of a class
   
   High NOC → Class is widely reused → Test thoroughly
   High NOC may indicate too much generalization (violation of Single Responsibility)

4. CBO — Coupling Between Objects
   CBO = number of classes that class X is coupled to (depends on or is depended upon)
   
   High CBO → Tight coupling → BAD (hard to reuse, test, maintain)
   Low CBO → Loose coupling → GOOD
   Guideline: Keep CBO < 14

5. RFC — Response for a Class
   RFC = total number of methods that can potentially be executed in response to a message
   RFC = number of local methods + number of methods called by local methods
   
   High RFC → More testing effort needed
   High RFC indicates complex interactions

6. LCOM — Lack of Cohesion in Methods
   LCOM measures how cohesive a class is (how well its methods work together)
   
   LCOM = number of method pairs that don't share instance variables
          MINUS number of method pairs that DO share instance variables
   
   LCOM → 0: High cohesion (GOOD — class has single responsibility)
   LCOM → high: Low cohesion (BAD — class may need to be split)

DESIGN QUALITY GUIDELINES:
+------------+------------------+------------------+
| Metric     | Good Value       | Warning Sign     |
+------------+------------------+------------------+
| WMC        | < 20             | > 50             |
| DIT        | 2-6              | > 8              |
| NOC        | < 10             | > 20             |
| CBO        | < 14             | > 20             |
| RFC        | < 50             | > 100            |
| LCOM       | 0 (high cohesion)| > 0              |
+------------+------------------+------------------+

---

### Q65. [12M] Explain System Testing & Validation Testing
Appears in: 2024-Sem(5039/3), semester(5039/1)

VALIDATION TESTING:
Purpose: Confirm that fully assembled software functions in ways expected by customer.

The Validation Test Process:
[Unit Test] -> [Integration Test] -> [Validation Test] -> [System Test]

Alpha Testing:
- Conducted at developer's site by real users
- Software in a "near-final" state
- Developers observe and record errors
- Controlled environment

Beta Testing:
- Conducted at customer's sites
- Without developer present
- Real users use software in real environment
- Users record problems and report periodically
- Uncontrolled environment

SYSTEM TESTING:
Tests the complete integrated system against specified requirements.

Types of System Testing:

1. RECOVERY TESTING:
   Forces software to fail in various ways, verifies recovery is proper.
   Example: Kill process mid-transaction → verify data integrity maintained

2. SECURITY TESTING:
   Verify protection mechanisms prevent unauthorized access.
   Test: SQL injection, buffer overflow, unauthorized privilege escalation

3. STRESS TESTING:
   Execute system in abnormal quantities, frequency, volume.
   Example: Submit 100 transactions/second when system designed for 10/second

4. PERFORMANCE TESTING:
   Test runtime performance against stated requirements.
   Example: "System shall respond in < 2 seconds under 1000 users"
   Tools: Apache JMeter, LoadRunner, Gatling

5. DEPLOYMENT TESTING (Configuration Testing):
   Test software on all supported platforms and configurations.

TOP-DOWN INTEGRATION TESTING:
- Start with main control module
- Stub subordinate modules
- Replace stubs one by one from top to bottom
- Advantage: Early working skeleton

BOTTOM-UP INTEGRATION TESTING:
- Start with bottom-most modules (no subordinates)
- Test combinations moving upward
- Advantage: No stubs needed

---

# ============================================================
# UNIT V — PROCESS METRICS, RISK & QUALITY MANAGEMENT
# ============================================================

TOPICS: Software measurement | Metrics for quality | Risk management |
        Reactive vs proactive strategies | Risk identification | Risk projection |
        Risk refinement | RMMM | RMMM Plan | Quality concepts | SQA |
        Software reviews | Formal technical reviews | Statistical SQA |
        Software reliability | ISO 9000

---

## [2M] SHORT ANSWER QUESTIONS — UNIT V

---

### Q66. [2M] What are the Characteristics of Risk?
Appears in: 2024-Sem(5039/3) [Already covered as Q19]

Risk Characteristics:
- UNCERTAINTY: May or may not happen (probability < 100%)
- LOSS: Unwanted consequences if it occurs

Types: Project risks, Technical risks, Business risks

---

### Q67. [2M] What is Software Quality Control?
Appears in: 2024-Sem(5039/3) [Already covered as Q20]

---

### Q68. [2M] List Metrics for Software Quality
Appears in: 2025-Sessional [Already covered as Q57]

---

### Q69. [2M] What is RMMM Plan?
Appears in: 2024-Sem(5039/3)

RMMM = Risk Mitigation, Monitoring, and Management Plan

A formal document describing:
- All identified risks
- Their probability and impact
- Mitigation strategies (prevent occurrence)
- Monitoring plans (track risk indicators)
- Management plans (contingency actions if risk occurs)

Structure (for each risk):
1. Risk ID and description
2. Probability (0.0 to 1.0)
3. Impact (1-10 scale)
4. Risk Exposure (P × Impact)
5. Mitigation plan
6. Monitoring trigger conditions
7. Contingency plan
8. Responsible person

---

## [7M / 10M / 12M] LONG ANSWER QUESTIONS — UNIT V

---

### Q70. [12M] Explain Project Management *** FREQUENT ***
Appears in: 2017-Sessional

DEFINITION:
Software Project Management is the application of knowledge, skills, tools, and techniques
to project activities to meet project requirements — on time, within budget, with required quality.

THE 4Ps OF SOFTWARE PROJECT MANAGEMENT:

=== P1: PEOPLE (Most Critical Factor) ===

"The most important ingredient in the recipe for software success is the people who are involved."

Stakeholders:
- Senior Managers: Define business issues, have authority to commit resources
- Project Managers: Plan, motivate, organize, control
- Practitioners (developers): Technical skills to build software
- Customers: Define requirements, judge outcomes
- End-users: Actually use the delivered software

TEAM ORGANIZATION STRUCTURES:
+----------------------+------------------+------------------+--------------------+
| Structure            | Leadership       | Communication    | Best For           |
+----------------------+------------------+------------------+--------------------+
| Democratic           | No permanent     | Horizontal, all  | Long, difficult,   |
| Decentralized (DD)   | leader, consensus| talk to all      | research-level     |
+----------------------+------------------+------------------+--------------------+
| Controlled           | Defined leader,  | Vertical for     | Both simple and    |
| Decentralized (CD)   | decentralized    | decisions, horiz | complex projects   |
|                      | sub-groups       | for work         |                    |
+----------------------+------------------+------------------+--------------------+
| Controlled           | Single senior    | Vertical only    | Simple, short      |
| Centralized (CC)     | engineer leads   | (hierarchical)   | projects           |
+----------------------+------------------+------------------+--------------------+

Effective Team Characteristics:
- Clear sense of purpose and shared goals
- Team members trust each other
- Open, honest communication
- Conflict resolved constructively
- Team members help each other

=== P2: PRODUCT ===

Scope Definition: What will and will NOT be included.
Problem Decomposition: Break product into sub-problems.

Software Scope Definition includes:
- Context: How software fits into larger business context
- Information objectives: What data input/output
- Function and performance objectives: What functions, performance constraints

=== P3: PROCESS ===

Select appropriate process model (Waterfall, Agile, Spiral, etc.)
Framework Activities: Communication, Planning, Modeling, Construction, Deployment

=== P4: PROJECT ===

PROJECT PLANNING:

1. Work Breakdown Structure (WBS):
   Hierarchical decomposition of ALL work required.
   
   Example WBS for Library System:
   Library Management System
   ├── 1. Requirements
   │   ├── 1.1 Stakeholder interviews
   │   ├── 1.2 Requirements documentation
   │   └── 1.3 Requirements review
   ├── 2. Design
   │   ├── 2.1 Architecture design
   │   ├── 2.2 Database design
   │   └── 2.3 UI design
   ├── 3. Implementation
   │   ├── 3.1 Backend development
   │   ├── 3.2 Frontend development
   │   └── 3.3 Database implementation
   ├── 4. Testing
   │   ├── 4.1 Unit testing
   │   ├── 4.2 Integration testing
   │   └── 4.3 User acceptance testing
   └── 5. Deployment
       ├── 5.1 Server setup
       └── 5.2 User training

2. Effort Estimation — COCOMO Model:
   Basic COCOMO: Effort = a × (KLOC)^b person-months
   
   +----------------+------+------+
   | Project Type   |  a   |  b   |
   +----------------+------+------+
   | Organic (small)| 2.4  | 1.05 |
   | Semi-detached  | 3.0  | 1.12 |
   | Embedded(large)| 3.6  | 1.20 |
   +----------------+------+------+
   
   Example: 10 KLOC Organic project:
   Effort = 2.4 × (10)^1.05 = 2.4 × 11.22 = 26.9 person-months
   Duration = 2.5 × (26.9)^0.38 = 8.4 months
   Avg staff = 26.9 / 8.4 = 3.2 people

3. Gantt Chart: Visual timeline of tasks
4. PERT Chart: Network diagram showing task dependencies and critical path
5. Critical Path Method (CPM): Find the critical path through the project network

PROJECT TRACKING:
- Earned Value Analysis (EVA):
  Planned Value (PV = BCWS): Budgeted Cost of Work Scheduled
  Earned Value (EV = BCWP): Budgeted Cost of Work Performed
  Actual Cost (AC = ACWP): Actual Cost of Work Performed
  
  Schedule Variance (SV) = EV - PV (negative = behind schedule)
  Cost Variance (CV) = EV - AC (negative = over budget)

PROJECT MANAGER SKILLS:
- Technical knowledge (but not necessarily a coding expert)
- Leadership and motivation
- Communication (written and verbal)
- Problem-solving
- Risk management
- Negotiation

---

### Q71. [10M / 12M] Explain Risk Management in Detail *** FREQUENT ***
Appears in: 2025-Sessional, 2025-Sem(5039/5), semester(5039/1) (Freq=3)

DEFINITION:
Risk management is the practice of identifying, analyzing, and responding to project risk
factors throughout the life of a project to help ensure the project remains on track to
achieve its goals.

REACTIVE vs PROACTIVE RISK STRATEGIES:

Reactive (Firefighting):
- React to risks AFTER they occur
- "Wait and see" approach
- Crisis management
- Result: High stress, expensive fixes, project often fails

Proactive (Prevention):
- Identify and manage risks BEFORE they occur
- Systematic risk assessment throughout project
- Result: Fewer crises, controlled costs, higher success rate

BEST PRACTICE: Always use PROACTIVE risk management.

TYPES OF SOFTWARE RISKS:

+--------------------+------------------------------------------+---------------------------+
| Risk Category      | Examples                                 | Impact                    |
+--------------------+------------------------------------------+---------------------------+
| Project Risks      | Budget cuts, staff turnover, schedule    | Affects delivery timeline |
|                    | overruns, contract issues                | and cost                  |
+--------------------+------------------------------------------+---------------------------+
| Technical Risks    | Ambiguous requirements, design           | Affects quality of        |
|                    | problems, poor technology, interface     | delivered software        |
|                    | issues, integration challenges           |                           |
+--------------------+------------------------------------------+---------------------------+
| Business Risks     | Market change, competitor releases,      | Affects viability and     |
|                    | customer loss, organizational change,    | profitability             |
|                    | funding withdrawal                       |                           |
+--------------------+------------------------------------------+---------------------------+
| Known Unknowns     | Risks that can be identified in advance  | Can be planned for        |
+--------------------+------------------------------------------+---------------------------+
| Unknown Unknowns   | Risks that cannot be foreseen            | Contingency reserve needed|
+--------------------+------------------------------------------+---------------------------+

THE RISK MANAGEMENT PROCESS (6 Steps):

STEP 1: RISK IDENTIFICATION
Identify all possible risks that could affect the project.

Methods:
- Risk checklist (checklist of common software risks)
- Experience and historical data
- Brainstorming with team
- Expert judgment

Risk Categories (SCOTUM mnemonic):
S - Staff risks (key person leaves, skill gaps)
C - Customer risks (unclear requirements, unavailable customer)
O - Organizational risks (management changes, budget cuts)
T - Technology risks (unproven technology, integration problems)
U - Usage risks (software used in unexpected ways)
M - Market risks (market changes, competitor products)

Example Risk Identification:
- "Key developer Ravi may leave for another company"
- "Customer may not have time for requirements reviews"  
- "Third-party library may not support required feature"
- "Performance requirements may not be achievable with current tech"

STEP 2: RISK ANALYSIS / PROJECTION (Risk Assessment)
Estimate probability and impact of each identified risk.

Risk Exposure (RE) = Probability × Impact

Risk Table:
+------------------------------------------+----------+--------+----------+----------+
| Risk                                     | Category | Prob.  | Impact   | RE Score |
+------------------------------------------+----------+--------+----------+----------+
| Requirements change after baseline       | Project  | 0.70   | High (8) | 5.6      |
| Key developer leaves                     | Project  | 0.20   | High (9) | 1.8      |
| Third-party library incompatible         | Tech     | 0.15   | Med  (7) | 1.05     |
| Customer unavailable for reviews         | Project  | 0.50   | Med  (5) | 2.5      |
| Performance targets unachievable         | Tech     | 0.10   | Very High(10)|1.0   |
+------------------------------------------+----------+--------+----------+----------+

Priority: Sort by RE (highest first). Focus most attention on top 20% risks.
(Pareto Principle: 20% of risks cause 80% of problems)

STEP 3: RISK REFINEMENT
Break high-level risks into more specific sub-risks.

Example: "Requirements change risk"
→ Sub-risk 1: Customer unavailable for review meetings → probability 0.6
→ Sub-risk 2: New business processes discovered during development → probability 0.4
→ Sub-risk 3: Regulatory changes requiring requirement updates → probability 0.2

This allows more targeted mitigation planning.

STEP 4: RISK MITIGATION STRATEGIES

4 Strategy Types:
+-------------------+---------------------------------------------------------+
| Strategy          | Description                                             |
+-------------------+---------------------------------------------------------+
| Risk Avoidance    | Change plan to eliminate the risk entirely              |
| Risk Transfer     | Move risk to another party (insurance, outsourcing)     |
| Risk Reduction    | Take actions to reduce probability and/or impact        |
| Risk Acceptance   | Accept risk; plan contingency actions if it occurs      |
+-------------------+---------------------------------------------------------+

Specific Mitigation Examples:
- Key developer leaves → Cross-train, document all work, knowledge sharing sessions
- Requirements change → Use Agile, frequent customer reviews, change control process
- Technology failure → Prototype early, have fallback technology identified
- Budget cuts → Early ROI demonstration, incremental delivery showing value

STEP 5: RISK MONITORING
Track risks throughout the project lifecycle.

Monitoring Techniques:
- Regular risk review meetings (weekly/bi-weekly)
- Risk dashboard/tracking spreadsheet
- Define trigger conditions (early warning signs):
  "If we reach 50% of timeline with < 30% of tasks complete → requirements risk triggered"

STEP 6: RMMM PLAN (Risk Mitigation, Monitoring, and Management)

The formal documentation of all risk management activities.

RMMM PLAN TEMPLATE (for each risk):
+----------------------------------------+-----------------------------------+
| Risk: Key developer leaves             |                                   |
+----------------------------------------+-----------------------------------+
| Description: Developer X may quit,    |                                   |
|  causing 3-4 week knowledge transfer  |                                   |
|  delay                                |                                   |
+----------------------------------------+-----------------------------------+
| Probability: 0.25 (25%)               | Impact: 8/10 (High)               |
+----------------------------------------+-----------------------------------+
| Risk Exposure: 2.0                    | Priority: 2 (High)                |
+----------------------------------------+-----------------------------------+
| MITIGATION:                           |                                   |
| 1. Knowledge sharing sessions weekly  |                                   |
| 2. Document all design decisions      |                                   |
| 3. Pair programming for critical code |                                   |
| 4. Identify backup developers         |                                   |
+----------------------------------------+-----------------------------------+
| MONITORING:                           |                                   |
| Trigger: Developer shows signs of     |                                   |
| disengagement or receives offer       |                                   |
| Review: Monthly team satisfaction     |                                   |
| surveys                               |                                   |
+----------------------------------------+-----------------------------------+
| MANAGEMENT (Contingency):             |                                   |
| If risk occurs: Activate backup dev,  |                                   |
| schedule 2-week knowledge transfer,   |                                   |
| adjust schedule by 2 weeks            |                                   |
+----------------------------------------+-----------------------------------+
| Responsible Person: Project Manager   |                                   |
+----------------------------------------+-----------------------------------+

RISK MANAGEMENT FLOW:
[Identify] → [Analyze] → [Prioritize] → [Plan Mitigation]
    ↑                                              ↓
[Monitor] ←← [Track] ←←←←←←←←←←←← [Implement Mitigation]

---

### Q72. [7M] Explain Software Quality Assurance (SQA)
Appears in: 2024-Sem(5039/3), 2025-Sem(5039/5)

DEFINITION:
Software Quality Assurance (SQA) is a planned and systematic set of activities that ensures
quality is built into software products and processes.

SQA is PREVENTIVE (prevents defects) vs QC which is DETECTIVE (finds defects).

SQA COMPONENTS:

1. QUALITY CONCEPTS:

McCall Quality Factors: Correctness, Reliability, Efficiency, Integrity, Usability,
Maintainability, Flexibility, Testability, Portability, Reusability, Interoperability

CONFORMANCE TO REQUIREMENTS: Software meets all specified requirements
FITNESS FOR USE: Software is usable and satisfies users' real needs

2. SOFTWARE REVIEWS:

INFORMAL REVIEWS:
- Desk checking: Developer reviews own code
- Pass-around: Colleagues review informally

FORMAL TECHNICAL REVIEWS (FTR):
A structured meeting where technical staff examine software for defects.

FTR Roles:
- Review Leader: Plans, organizes, facilitates meeting
- Recorder: Documents issues found (not the producer)
- Reviewers: 3-5 technical experts who examine the work
- Producer: Person whose work is being reviewed

FTR Checklist (Code Review):
✓ Does the code implement all required functionality?
✓ Are all variables initialized before use?
✓ Are array bounds checked properly?
✓ Are error conditions handled?
✓ Is the code readable and follows standards?
✓ Are there any obvious performance issues?

FTR Guidelines:
- Review the PRODUCT, not the PERSON
- Set agenda and keep meeting focused
- Limit debate during review (note for later)
- 3-7 reviewers maximum
- Each session maximum 2 hours
- Document EVERYTHING found

3. STATISTICAL SQA:

Process:
1. Collect defect information from project
2. Categorize each defect by type and cause
3. Create Pareto chart (80-20 rule)
4. Fix the top 20% of causes that produce 80% of defects
5. Measure improvement

Pareto Principle: 80% of all software defects are traceable to 20% of causes.
Example: If 50% of defects come from "unclear requirements" → fix requirements process first.

4. ISO 9000 QUALITY STANDARDS:

ISO 9001:2015 Requirements for software:
- Customer focus
- Leadership commitment
- Process approach
- Evidence-based decision making
- Continual improvement

ISO 9000 Certification Process:
[Document processes] → [Implement] → [Internal audit] → [External ISO audit] → [Certificate]
                                                                               (valid 3 years)
                                              ↑
                              Annual surveillance audits to maintain

5. SOFTWARE RELIABILITY:

Reliability = Probability of failure-free operation for a specified time in a specified environment.

Reliability Modeling:
- Basic Execution Time Model (Musa): Based on time between failures during testing
- NHPP Models (Non-Homogeneous Poisson Process): Used for reliability growth modeling

Reliability Growth: As testing proceeds and defects are fixed, reliability improves.
[Graph: Failure Rate vs Time shows decreasing curve as bugs are fixed]

---

### Q73. [12M] Explain Types of Quality Costs / Quality Management Complete
Appears in: 2024-Sem(5039/3)

TYPES OF QUALITY COSTS:

Quality costs are costs associated with achieving and not achieving quality.

+----------------------------------+------------------------------------------+
| PREVENTION COSTS                 | APPRAISAL COSTS                          |
| (Costs of preventing defects)    | (Costs of evaluating quality)            |
+----------------------------------+------------------------------------------+
| - Training                       | - Testing (unit, integration, system)    |
| - Process planning               | - Code reviews and inspections           |
| - Requirements reviews           | - Software audits                        |
| - Design reviews                 | - Documentation review                   |
| - Tool procurement               | - Configuration audits                   |
+----------------------------------+------------------------------------------+
| INTERNAL FAILURE COSTS           | EXTERNAL FAILURE COSTS                   |
| (Defects found before delivery)  | (Defects found after delivery)           |
+----------------------------------+------------------------------------------+
| - Rework (fixing bugs)           | - Customer support costs                 |
| - Retesting after fixes          | - Warranty work                          |
| - Scrap (unusable code)          | - Legal liability                        |
| - Failure analysis               | - Lost customers/reputation damage       |
| - Schedule extensions            | - Emergency fixes (hotfixes)             |
+----------------------------------+------------------------------------------+

COST OF QUALITY RELATIONSHIP:
Prevention + Appraisal < Internal + External Failure Costs
(Investing in prevention is always cheaper than fixing problems later)

NASA Study: Cost of fixing defect in production = 100x cost of fixing in requirements phase

TOTAL QUALITY MANAGEMENT (TQM) FOR SOFTWARE:
- Management commitment to quality
- Customer focus
- Continuous process improvement
- Employee involvement
- Fact-based decision making
- Systems approach to management

---

# ============================================================
# MASTER IMPORTANT QUESTIONS TABLE
# ============================================================

FREQUENCY ANALYSIS OF ALL PREVIOUS YEAR QUESTIONS:

*** MUST-STUDY QUESTIONS (Appear 3+ times) ***

1. Black Box + White Box Testing [12M] — Freq=3 — Unit IV
2. Waterfall Model [7M] — Freq=4 — Unit I  
3. Software Myths [7M] — Freq=3 — Unit I
4. SRS Document [7M] — Freq=3 — Unit II
5. CMMI + 5 Levels [7M] — Freq=3 — Unit I
6. Requirements Engineering Process [10M] — Freq=3 — Unit II
7. Architectural Styles and Patterns [10M-12M] — Freq=3 — Unit III
8. Risk Management [10M-12M] — Freq=3 — Unit V
9. Functional & Non-Functional Requirements [6M] — Freq=3 — Unit II

*** IMPORTANT QUESTIONS (Appear 2 times) ***

10. Evolutionary Process Models [10M] — Freq=2 — Unit I
11. Agile Model [7M] — Freq=2 — Unit I
12. Golden Rules for Interface Design [6-7M] — Freq=2 — Unit III
13. System Models / Data Models [10M] — Freq=2 — Unit II
14. Metrics for Software Quality [12M] — Freq=2 — Unit IV-V
15. Testing Specialized Environments [6-7M] — Freq=2 — Unit IV
16. Software Quality Assurance (SQA) [7M] — Freq=2 — Unit V
17. Project Management [12M] — Freq=2 — Unit V
18. RAD Model [7M] — Freq=2 — Unit I

*** DEFINE-TYPE QUESTIONS (Short, appear frequently) ***

Unit I: Software Engineering, Framework, CMMI, TSP, SCM, Incremental Model, Layered Technology
Unit II: Requirements, System Models, Use Case Diagram, Class Diagrams, Model
Unit III: Analysis Modeling, Design Concepts, Process
Unit IV: Unit Testing, Data Modeling, Maintenance Metrics, FP Analysis, Testability
Unit V: Project Metrics, Scheduling, Quality Metrics, Risk Characteristics, RMMM

*** EXAM STRATEGY ***

Paper Pattern (from analysis):
- SHORT ANSWER (PART A): 5-10 questions × 1-2 marks = 10 marks (Answer ALL)
- LONG ANSWER (PART B): Choose 2-5 from 5-10 questions × 7-12 marks = 60-70 marks

UNITS WITH HIGHEST FREQUENCY:
1. Unit I (Introduction)   — Every single paper
2. Unit II (Requirements)  — Every single paper
3. Unit IV (Testing)       — Every exam paper
4. Unit V (Quality/Risk)   — End-sem papers
3. Unit III (Design)       — Most papers

TIME ALLOCATION IN EXAM:
- Short answers: 3-5 min each
- 7-mark answer: 15-18 min
- 10-12-mark answer: 20-25 min

WRITING FORMAT FOR LONG ANSWERS:
1. Definition (2-3 lines)
2. Diagram/Overview
3. Detailed Explanation of each component
4. Advantages and Disadvantages table
5. Example / Real-world application
6. Summary table (if comparison question)

QUICK REVISION MNEMONICS:
- CMMI Levels: "I Must Define Quality Outcomes" (Initial, Managed, Defined, Quantitative, Optimizing)
- Framework Activities: "Can People Make Cool Decisions?" (Communication, Planning, Modeling, Construction, Deployment)
- 8 Golden Rules: "CUFPEPURC" (Consistency, Universal, Feedback, Closure, Prevent, Easy Reversal, User Control, Reduce Memory)
- BB Techniques: "EBDSE" (Equivalence Partitioning, BVA, Decision Table, State Transition, Error Guessing)
- WB Techniques: "SBPC" (Statement, Branch, Path, Cyclomatic Complexity)

QUICK REFERENCE TABLE:
+---------------------+-----------------------------+---------------------------+
| Concept             | Key Formula / Fact          | Memory Aid                |
+---------------------+-----------------------------+---------------------------+
| CMMI Levels         | 1=Initial to 5=Optimizing   | IMDQO                     |
| Brooks' Law         | Add programmers = more delay| More people != faster     |
| FP Formula          | FP=Count×[0.65+0.01×ΣFi]   | 14 complexity factors     |
| Cyclomatic V(G)     | V(G) = E - N + 2P           | Edges-Nodes+2             |
| MTBF                | MTTF + MTTR                 | Between = To + Repair     |
| Availability        | MTTF/(MTTF+MTTR)×100%      | 99.9% = "three nines"     |
| SMI                 | [MT-(Fc+Fa+Fd)]/MT          | Close to 1 = stable       |
| Risk Exposure       | RE = Probability × Impact   | P×I sort high first       |
| COCOMO              | E = a×(KLOC)^b PM           | Organic: a=2.4, b=1.05    |
| Pareto              | 80% defects from 20% causes | Fix vital few first       |
| Defect Density      | Defects / KLOC              | Lower is better           |
+---------------------+-----------------------------+---------------------------+

---
Prepared for: Software Engineering Exam — July 9, 2026
Course Code: PC3203CS | KU College of Engineering & Technology  
Coverage: ALL questions from papers 2017-2026
YOU'VE GOT THIS! ALL THE BEST FOR TOMORROW! 🚀
