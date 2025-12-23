# Agents 101: Foundations of Agent Reliability

**A first-principles course on building, shipping, and trusting AI agents.**

---

## The Central Question

> "How do I build a mental model that lets me understand agent reliability—grounded in computing fundamentals—so I can navigate the AI transition without getting lost in hype or stuck in the past?"

---

## The CMON Temporal Framework

Computing has four primitives. Each evolves. Value follows scarcity.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    THE CMON TEMPORAL MODEL                          │
│         (Compute • Memory • Networking • OS)                        │
├─────────────┬─────────────────┬─────────────────┬───────────────────┤
│   ERA       │     PAST        │    PRESENT      │    FUTURE (2026+) │
│             │  (1970-2010)    │   (2015-2025)   │                   │
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ COMPUTE     │ Von Neumann     │ GPU/TPU farms   │ Inference-native  │
│             │ single-thread   │ heterogeneous   │ compute fabric    │
│             │ clock scaling   │ parallel        │ (tokens/second)   │
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ MEMORY      │ RAM hierarchy   │ Unified memory  │ Context windows   │
│             │ disk as swap    │ SSDs as tier    │ as memory plane   │
│             │ page faults     │ in-memory DBs   │ (attention spans) │
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ NETWORKING  │ TCP/IP packets  │ HTTP/gRPC APIs  │ Tool-call graphs  │
│             │ LAN-centric     │ cloud-native    │ agent meshes      │
│             │ latency ~ms     │ microservices   │ (semantic routing)│
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ OS          │ Process/thread  │ Containers/K8s  │ Orchestration     │
│             │ syscall ABI     │ serverless      │ runtime for agents│
│             │ POSIX           │ declarative     │ (LangGraph-like)  │
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ SCARCITY    │ Speed           │ Ship time       │ Understanding     │
└─────────────┴─────────────────┴─────────────────┴───────────────────┘
```

**The one-liner:**
> "The past was won by those who computed fastest. The present is won by those who ship fastest. The future will be won by those who understand what their agents are doing."

---

## The Convergence Thesis

Agent observability becomes the most competitive layer of the inference stack.

```
         2024                    2025                    2026
    ┌──────────────┐        ┌──────────────┐        ┌──────────────┐
    │ ENGINEERING  │        │              │        │              │
    │ OBSERVABILITY│───┐    │   PARTIAL    │        │   UNIFIED    │
    │ (traces/logs)│   │    │   OVERLAP    │        │   AGENT      │
    ├──────────────┤   │    │              │        │   OBSERV-    │
    │ SECURITY     │───┼───>│  Tooling     │───────>│   ABILITY    │
    │ OBSERVABILITY│   │    │  Integration │        │              │
    │ (SIEM/XDR)   │   │    │              │        │ "What did    │
    ├──────────────┤   │    │              │        │  the agent   │
    │ DATA         │───┘    │              │        │  do, why,    │
    │ OBSERVABILITY│        │              │        │  and was it  │
    │ (lineage)    │        │              │        │  safe?"      │
    └──────────────┘        └──────────────┘        └──────────────┘
```

**Why convergence?** Agents require all three simultaneously:
- **Engineering**: Did the code execute correctly?
- **Security**: Did anything dangerous happen?
- **Data**: Where did the information come from?

---

## The Evaluation Panel

This framework was stress-tested by a mixture of experts:

| Expert | Domain | Score | Key Insight |
|--------|--------|-------|-------------|
| **Donella Meadows** | Systems Dynamics | 7.5/10 | "Observability targets LP6 (information flows)—a high leverage point" |
| **Cerf & Kahn** | Network Architecture | 7.0/10 | "Missing: a protocol specification for agent communication" |
| **Edgar Codd** | Relational Theory | 7.25/10 | "Missing: integrity constraints. No ACID for agents." |
| **Richard Feynman** | Teaching | 8.0/10 | "Can explain to a freshman. Good sign." |

**Composite Score: 7.42/10 (B+)**
*Verdict: Promising but incomplete*

---

## The Four Open Problems

The model identifies gaps that remain unsolved:

| Problem | Description | Why It Matters |
|---------|-------------|----------------|
| **Protocol Gap** | What's the "TCP for agent communication"? | No standard for agent-to-agent interaction |
| **Integrity Gap** | What are the ACID properties for agent transactions? | Partial failures corrupt state |
| **Consensus Gap** | How do distributed agents achieve consistency? | Multi-agent coordination is unsolved |
| **Substitutability Gap** | What's preserved when swapping LLMs? | No Liskov principle for models |

These aren't bugs—they're research frontiers.

---

## Course Structure

| # | Module | Duration | Core Question |
|---|--------|----------|---------------|
| 1 | The Four Primitives | 30 min | What is compute, memory, networking, OS at bedrock? |
| 2 | The Temporal Model | 45 min | How did each primitive evolve, and why? |
| 3 | The Scarcity Shift | 30 min | Where does value concentrate in each era? |
| 4 | The Agent Abstraction | 45 min | What IS an agent, formally? |
| 5 | The Observability Thesis | 45 min | Why does visibility become the competitive layer? |
| 6 | The Open Problems | 45 min | What remains unsolved, and why should you care? |
| 7 | Building Reliable Agents | 60 min | How do you apply this to real systems? |
| 8 | Shipping Agents | 45 min | What does production-readiness mean for agents? |

**Total: ~6 hours** (self-paced)

---

## The Teaching Method

### Socratic Dialogues

Each module includes a dialogue featuring:
- **Socrates** — Asks the fundamental questions
- **Richard Feynman** — Demands simplicity ("Can we explain this to a child?")
- **The Computational Philosophers** — Turing, von Neumann, Shannon, Dijkstra, Lamport, Liskov, Lampson

### Claim Verification

Every assertion is traceable:
- Meadows' leverage points → donellameadows.org
- TCP/IP design principles → IEEE Computer Timeline
- Codd's data independence → Two Bit History
- Industry data → LangChain State of Agent Engineering

### Recursive Decomposition

Complex questions are broken down into atomic sub-questions, answered bottom-up, then bubbled back up with feedback and refinement.

---

## Who This Is For

**Ideal Learner:**
- Engineers building with LLMs who want first-principles grounding
- Technical leaders making build/buy decisions on agent infrastructure
- CS students preparing for AI-native careers
- Practitioners who want to understand the "why" behind agent architecture

**Prerequisites:**
- Basic programming experience
- Familiarity with one of: Compute, Memory, Networking, or OS concepts
- Curiosity about where computing is going

---

## Exercises

| # | Exercise | What You Build |
|---|----------|----------------|
| 1 | Primitive Identification | Classify 10 systems by which primitive they optimize |
| 2 | Temporal Mapping | Map a technology's evolution across the three eras |
| 3 | Scarcity Analysis | Identify what's scarce in your current project |
| 4 | Observability Design | Design a trace format for an agent failure transcript |
| 5 | Open Problem Proposal | Pick one gap and propose a partial solution |

---

## Repository Structure

```
agents-101/
├── README.md                      # You are here
├── SETUP.md                       # Mental model prerequisites
│
├── modules/                       # Course content
│   ├── 01-primitives.md
│   ├── 02-temporal-model.md
│   ├── 03-scarcity-shift.md
│   ├── 04-agent-abstraction.md
│   ├── 05-observability-thesis.md
│   ├── 06-open-problems.md
│   ├── 07-building-reliable.md
│   └── 08-shipping-agents.md
│
├── dialogues/                     # Socratic dialogues
│   ├── primitives-dialogue.md
│   ├── observability-dialogue.md
│   └── reliability-dialogue.md
│
├── exercises/                     # Hands-on practice
│   ├── 01-primitives/
│   ├── 02-temporal-model/
│   ├── 03-scarcity-shift/
│   ├── 04-observability-thesis/
│   └── 05-open-problems/
│
├── models/                        # Frameworks and diagrams
│   ├── cmon-framework.md
│   ├── convergence-thesis.md
│   ├── evaluation-matrix.md
│   └── open-problems-map.md
│
├── references/                    # Quick reference guides
│   ├── foundational-texts.md
│   ├── cs-courses.md
│   ├── claim-sources.md
│   └── glossary.md
│
└── assessments/
    └── mastery-rubric.md
```

---

## The Meta-Lesson

This course demonstrates its own methodology:

| Technique | Source | Application |
|-----------|--------|-------------|
| **Feynman Technique** | Richard Feynman | Every concept must be explainable simply |
| **Leverage Points** | Donella Meadows | Identify where small changes produce big effects |
| **Data Independence** | Edgar Codd | Separate logical model from implementation |
| **Layered Architecture** | Cerf & Kahn | Keep layers independent and composable |
| **Asymptotes Included** | Jai's principle | Explicitly name what's missing |

---

## Outcomes

By the end of this course, you will be able to:

1. **Identify** which primitive (C/M/N/OS) is bottlenecking a given agent system
2. **Map** any agent technology to the temporal framework (past/present/future)
3. **Diagnose** where scarcity lies in a system (speed, ship time, understanding)
4. **Design** observability that addresses all three spaces (engineering, security, data)
5. **Articulate** the open problems and why they matter
6. **Apply** reliability patterns to real agent systems
7. **Ship** agents with appropriate safeguards and monitoring

---

## Connection to deep-agent-boilerplate

This course provides the conceptual foundation for the [deep-agent-boilerplate](../deep-agent-boilerplate) project:

| agents-101 Concept | Boilerplate Implementation |
|--------------------|---------------------------|
| CMON Framework | Architecture decisions |
| Observability Thesis | Tracing and monitoring setup |
| Integrity Constraints | Error handling patterns |
| Open Problems | Design decision documentation |

**Learn the theory here. Apply it there.**

---

## Start Now

1. **[Complete Prerequisites](./SETUP.md)** — Mental models you need first
2. **[Begin Module 1](./modules/01-primitives.md)** — The four primitives
3. **Complete all 5 exercises** — Build understanding through practice

Questions? [jai@pm-ai-lab.com](mailto:jai@pm-ai-lab.com)

---

*"The model isn't done. But it's teachable, validated, and honest about its gaps. That's how we learn."*
