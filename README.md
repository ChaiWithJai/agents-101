# Agents 101: Foundations of Agent Reliability

**A first-principles course on building, shipping, and trusting AI agents.**

---

## Two Ways to Learn

| Path | Time | Best For |
|------|------|----------|
| **[Speed Run](./SPEEDRUN.md)** | 45 min | Experienced practitioners who want mental models fast |
| **[Full Course](#course-structure)** | 4 hours | Deep understanding with hands-on labs |

---

## The Central Question

> "How do I build a mental model that lets me understand agent reliability—grounded in computing fundamentals—so I can navigate the AI transition without getting lost in hype or stuck in the past?"

---

## The Core Model

```
┌─────────────────────────────────────────────────────────────────┐
│                     AGENTS 101 CORE MODEL                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PRIMITIVES (CMON)        SCARCITY SHIFT                        │
│  ├── Compute              Speed → Ship time → Understanding     │
│  ├── Memory                                                     │
│  ├── Networking           CONVERGENCE                           │
│  └── OS                   Engineering + Security + Data         │
│                           → Unified Agent Observability         │
│  AGENT = Perceive →                                             │
│          Decide →         OPEN PROBLEMS                         │
│          Act →            Protocol | Integrity | Consensus |    │
│          Observe →        Substitutability                      │
│          Repeat                                                 │
│                           RELIABILITY                           │
│                           6 patterns, defense-in-depth          │
│                           Level 4 minimum for production        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Course Structure

| Unit | Duration | What You Learn |
|------|----------|----------------|
| **[1. Foundations](./units/01-foundations.md)** | 90 min | CMON primitives, temporal model, agent definition, scarcity analysis |
| **[2. Convergence](./units/02-convergence.md)** | 75 min | Observability thesis, Meadows leverage points, four open problems |
| **[3. Reliability Lab](./units/03-reliability-lab.md)** | 90 min | Six patterns (hands-on), production checklist, maturity model |

**Total: ~4 hours** (with integrated labs)

### Format

Each unit combines:
- **Concepts** — The mental model
- **Checkpoints** — Spaced retrieval practice every 5-10 minutes
- **Labs** — Hands-on implementation (Unit 3 especially)
- **Self-checks** — Verify understanding before moving on

---

## The CMON Temporal Framework

Computing has four primitives. Each evolves. Value follows scarcity.

```
┌─────────────┬─────────────────┬─────────────────┬───────────────────┐
│   ERA       │     PAST        │    PRESENT      │    FUTURE         │
│             │  (1970-2010)    │   (2015-2025)   │    (2026+)        │
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ COMPUTE     │ Clock speed     │ GPU parallelism │ Tokens/second     │
│ MEMORY      │ RAM hierarchy   │ In-memory DBs   │ Context windows   │
│ NETWORKING  │ TCP/IP packets  │ HTTP/gRPC APIs  │ Tool-call graphs  │
│ OS          │ Process/thread  │ Containers/K8s  │ Agent orchestration│
├─────────────┼─────────────────┼─────────────────┼───────────────────┤
│ SCARCITY    │ Speed           │ Ship time       │ Understanding     │
└─────────────┴─────────────────┴─────────────────┴───────────────────┘
```

**The one-liner**: Past was won by computing fastest. Present by shipping fastest. Future by understanding what agents do.

---

## The Four Open Problems

These aren't bugs—they're research frontiers.

| Gap | Question | Implication |
|-----|----------|-------------|
| **Protocol** | What's TCP for agents? | Tools must be reimplemented per framework |
| **Integrity** | What's ACID for agents? | Partial failures corrupt state |
| **Consensus** | How do distributed agents agree? | Multi-agent coordination is fragile |
| **Substitutability** | What's preserved when swapping LLMs? | Vendor lock-in, risky fallbacks |

---

## The Six Reliability Patterns

From Unit 3 (hands-on lab):

| Pattern | What | When |
|---------|------|------|
| **Defensive Prompting** | Explicit constraints (NEVER/ALWAYS) | Always |
| **Layered Validation** | Input → Output → Action → Execution | Always |
| **Graceful Degradation** | Full → Reduced → Static → Human | Always |
| **Observability-First** | Trace every step from day one | Always |
| **Human-in-the-Loop** | Risk-based checkpoints | High-stakes |
| **Behavioral Testing** | Property-based, not exact-match | For agents |

---

## Who This Is For

**Ideal Learner:**
- Engineers building with LLMs who want first-principles grounding
- Technical leaders making build/buy decisions on agent infrastructure
- Practitioners who want to understand the "why" behind agent architecture

**Prerequisites:**
- Basic programming experience
- Familiarity with APIs and distributed systems concepts
- Curiosity about where computing is going

---

## Repository Structure

```
agents-101/
├── README.md                      # You are here
├── SETUP.md                       # Mental model prerequisites
├── SPEEDRUN.md                    # 45-min fast track
│
├── units/                         # Main course content
│   ├── 01-foundations.md          # CMON, temporal model, agents
│   ├── 02-convergence.md          # Observability thesis, open problems
│   └── 03-reliability-lab.md      # 6 patterns, hands-on labs
│
├── exercises/                     # Practice (integrated into units)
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

## Outcomes

By the end of this course, you will be able to:

1. **Identify** which primitive (C/M/N/OS) is bottlenecking a given agent system
2. **Map** any agent technology to the temporal framework (past/present/future)
3. **Diagnose** where scarcity lies (speed → ship time → understanding)
4. **Design** observability that addresses all three spaces (engineering, security, data)
5. **Articulate** the open problems and why they matter
6. **Apply** the six reliability patterns to real agent systems
7. **Ship** agents with appropriate safeguards (Level 4 minimum)

---

## Connection to deep-agent-boilerplate

This course provides the conceptual foundation for the [deep-agent-boilerplate](../deep-agent-boilerplate) project:

| agents-101 Concept | Boilerplate Implementation |
|--------------------|---------------------------|
| CMON Framework | Architecture decisions |
| Observability Thesis | Tracing and monitoring setup |
| Six Reliability Patterns | Error handling, validation, fallbacks |
| Open Problems | Design decision documentation |

**Learn the theory here. Apply it there.**

---

## Start Now

**Fast Track (45 min)**:
→ **[SPEEDRUN.md](./SPEEDRUN.md)** — Mental models, no scaffolding

**Full Course (4 hours)**:
1. **[Complete Prerequisites](./SETUP.md)** — Mental models you need first
2. **[Begin Unit 1: Foundations](./units/01-foundations.md)** — CMON primitives
3. **[Complete Unit 2: Convergence](./units/02-convergence.md)** — Observability thesis
4. **[Complete Unit 3: Reliability Lab](./units/03-reliability-lab.md)** — Hands-on patterns
5. **[Self-Assessment](./assessments/mastery-rubric.md)** — Verify mastery

---

*"The model isn't done. But it's teachable, validated, and honest about its gaps. That's how we learn."*
