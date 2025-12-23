# Foundational Texts

---

## Core Reading List

These texts shaped the thinking in this course. They're not about agents specifically—they're about the foundations that make agents possible.

---

## Systems Thinking

### Donella Meadows — "Thinking in Systems" (2008)

**Why it matters**: Meadows provides the framework for understanding leverage points—where small interventions create large changes. The observability thesis directly applies her LP6 (information flows).

**Key concepts**:
- Stock and flow diagrams
- Feedback loops (reinforcing and balancing)
- 12 leverage points for intervention
- "Dancing with systems"

**Quote**: "The behavior of a system cannot be known just by knowing the elements of which the system is made."

**Read for**: Understanding why observability is high-leverage (Module 5)

---

### W. Brian Arthur — "Complexity and the Economy" (2015)

**Why it matters**: Arthur explains how increasing returns and path dependence shape technology adoption. Explains why certain patterns (not necessarily the best ones) become dominant.

**Key concepts**:
- Increasing returns to adoption
- Lock-in and switching costs
- Emergent structure

**Read for**: Understanding era transitions (Module 2)

---

## Computing Foundations

### John von Neumann — "First Draft of a Report on the EDVAC" (1945)

**Why it matters**: The original architecture document. Defines the stored-program concept and the bottleneck that bears von Neumann's name.

**Key concepts**:
- Stored-program architecture
- Memory as constraint
- Sequential execution model

**Read for**: Understanding the Memory primitive (Module 1)

---

### Edsger Dijkstra — "EWD 340: The Humble Programmer" (1972)

**Why it matters**: Dijkstra argues for simplicity and intellectual humility in programming. His warnings about complexity apply directly to agent systems.

**Key concepts**:
- Separation of concerns
- Provable correctness
- The limits of human understanding

**Quote**: "The competent programmer is fully aware of the strictly limited size of his own skull."

**Read for**: Reliability patterns (Module 7)

---

### Leslie Lamport — "Time, Clocks, and the Ordering of Events in a Distributed System" (1978)

**Why it matters**: Foundational paper on distributed systems. The consensus problem for agents echoes the problems Lamport identifies.

**Key concepts**:
- Logical clocks
- Happened-before relation
- Distributed agreement

**Read for**: Understanding the Consensus Gap (Module 6)

---

### Barbara Liskov — "Data Abstraction and Hierarchy" (1988)

**Why it matters**: Defines the Liskov Substitution Principle. Directly relevant to the Substitutability Gap for LLMs.

**Key concepts**:
- Behavioral subtyping
- Contract preservation
- Safe substitution

**Read for**: Understanding the Substitutability Gap (Module 6)

---

## Networking & Protocols

### Vint Cerf & Bob Kahn — "A Protocol for Packet Network Intercommunication" (1974)

**Why it matters**: The TCP paper. Shows how a well-designed protocol can enable explosive growth. The Protocol Gap for agents is the absence of an equivalent.

**Key concepts**:
- Packet switching
- Layered protocols
- Error recovery
- End-to-end principle

**Read for**: Understanding the Protocol Gap (Module 6)

---

### Jim Gray — "The Transaction Concept" (1981)

**Why it matters**: Defines ACID properties for database transactions. The Integrity Gap is the absence of equivalent properties for agents.

**Key concepts**:
- Atomicity
- Consistency
- Isolation
- Durability

**Read for**: Understanding the Integrity Gap (Module 6)

---

### Edgar F. Codd — "A Relational Model of Data for Large Shared Data Banks" (1970)

**Why it matters**: Founded relational databases. His insistence on integrity constraints and data independence foreshadows challenges in agent observability.

**Key concepts**:
- Data independence
- Integrity constraints
- Normal forms

**Read for**: Data observability (Module 5)

---

## AI & Agents

### Stuart Russell & Peter Norvig — "Artificial Intelligence: A Modern Approach" (4th ed, 2020)

**Why it matters**: The textbook. Chapter 2 defines agents formally. The six properties of agents in Module 4 build on their framework.

**Key concepts**:
- Rational agents
- Perception-action loop
- Agent architectures

**Read for**: Agent abstraction (Module 4)

---

### Richard Feynman — "Surely You're Joking, Mr. Feynman!" (1985)

**Why it matters**: Not a CS text, but Feynman's approach—explaining simply, admitting ignorance, questioning assumptions—is the pedagogical model for this course.

**Key quote**: "The first principle is that you must not fool yourself—and you are the easiest person to fool."

**Read for**: Intellectual honesty about open problems (Module 6)

---

## Observability & Operations

### Cindy Sridharan — "Distributed Systems Observability" (2018)

**Why it matters**: Modern treatment of observability in distributed systems. Directly applicable to agent observability.

**Key concepts**:
- Logs, metrics, traces
- Debugging in production
- Observability vs. monitoring

**Read for**: The three observability spaces (Module 5)

---

### Google SRE Book — "Site Reliability Engineering" (2016)

**Why it matters**: Codifies operational practices at scale. Many patterns (error budgets, SLOs, runbooks) apply to agent operations.

**Key concepts**:
- Service Level Objectives
- Error budgets
- Toil elimination

**Read for**: Shipping agents (Module 8)

---

## Reading Order

### If you have 1 week:
1. Meadows, "Thinking in Systems" (systems foundation)
2. Russell & Norvig, Ch. 2 (agent definition)
3. Sridharan, "Distributed Systems Observability" (practical observability)

### If you have 1 month:
Add:
4. Dijkstra, "The Humble Programmer"
5. Lamport, "Time, Clocks, and the Ordering of Events"
6. Cerf & Kahn, TCP paper
7. Gray, "The Transaction Concept"

### If you have 3 months:
Add:
8. von Neumann, EDVAC report
9. Codd, relational model paper
10. Liskov, substitution principle
11. Arthur, "Complexity and the Economy"
12. Full Russell & Norvig

---

## How to Read These

| Text | Read For | Skip |
|------|----------|------|
| Meadows | Chapters 1-3, 6-7 | Mathematical appendix |
| Dijkstra | The full essay | (It's short) |
| Lamport | Sections 1-3 | Correctness proofs |
| Cerf-Kahn | Introduction, protocol description | Implementation details |
| Gray | Motivation, ACID definition | Recovery algorithms |
| Russell-Norvig | Ch. 2, Ch. 26-27 | Domain-specific chapters |

---

## Papers vs. Books

**Papers are better for**:
- Precise definitions (Lamport, Liskov, Codd)
- Historical context (Cerf-Kahn, Gray)
- Specific techniques (Transaction concept)

**Books are better for**:
- Systems thinking (Meadows)
- Comprehensive coverage (Russell-Norvig)
- Operational wisdom (SRE Book)

---

## Warning

These texts are foundations, not answers.

The problems they describe often remain unsolved for agents. Reading them teaches you:
1. How similar problems were approached historically
2. What worked and what didn't
3. The shape of solutions (even if not the agent-specific solution)

**Knowing the history prevents reinventing failures.**
