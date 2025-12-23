# Unit 1: Foundations

**Duration: 90 minutes** | **Prerequisite: [SETUP.md](../SETUP.md)**

---

## What You'll Learn

By the end of this unit, you will be able to:
1. Explain the four CMON primitives without jargon
2. Map any system to its dominant primitive
3. Place technologies in the correct era (Hardware/Software/Trust)
4. Define what an agent is, formally
5. Apply the scarcity framework to predict where value concentrates

---

## Part A: The CMON Primitives (25 min)

### The Core Idea

**Computing has four primitives. Everything else is built on them.**

| Primitive | What It Does | Simple Metaphor |
|-----------|--------------|-----------------|
| **Compute** | Transforms data | The chef (follows recipes, produces dishes) |
| **Memory** | Stores state | The pantry (keeps ingredients accessible) |
| **Networking** | Moves data | The delivery service (gets things between kitchens) |
| **OS** | Allocates resources | The restaurant manager (decides who cooks what, when) |

### Compute: Applying Rules to Symbols

**The essence**: Take input, apply rules, produce output.

Turing proved: Any computation is just reading symbols, writing symbols, following rules. CPUs, GPUs, TPUs—all optimizations of this.

**Key metric evolution**:
- Past: Clock speed (FLOPS)
- Present: Parallelism (how many operations at once)
- Future: Tokens/second (how fast does the AI think)

**Agent manifestation**: LLM inference is compute. Token generation is applying learned rules to input tokens.

---

**⏸️ Checkpoint** (30 sec)

> A GPU is "faster" than a CPU for AI. Why is "faster" the wrong word?

<details>
<summary>Answer</summary>
"More parallel" is accurate. GPUs apply many simple rules simultaneously. CPUs apply complex rules sequentially. AI needs many simple operations (matrix multiplications), so GPUs win on throughput, not speed per operation.
</details>

---

### Memory: Keeping Symbols Accessible

**The essence**: Store state so you can use it later.

Memory forms a hierarchy:
```
Fastest ──────────────────────────────────────────────> Slowest
Registers → L1 → L2/L3 → RAM → SSD → Disk → Cloud
(ns)        (ns)  (ns)    (ns)   (μs)  (ms)   (100ms)
```

The system pretends there's one memory but automatically moves data between layers.

**Key metric evolution**:
- Past: Bytes and access time
- Present: "Fits in memory" (can we keep it all in RAM?)
- Future: Context window size (how much can the AI hold in mind)

**Agent manifestation**: Context window IS memory. When you exceed it, earlier content falls off—like short-term memory overflow.

---

**⏸️ Checkpoint** (30 sec)

> Why does ChatGPT "forget" earlier parts of a long conversation?

<details>
<summary>Answer</summary>
The context window has a token limit. When exceeded, earlier tokens are dropped. The model can only "remember" what fits in the window. This is the memory constraint for agents.
</details>

---

### Networking: Moving Symbols Between Places

**The essence**: Break message into pieces, label with destination, send, reassemble.

The internet is layered:
```
Application (HTTP, APIs)     ← What you see
Transport   (TCP, UDP)       ← Reliability
Network     (IP, routing)    ← Finding destination
Link        (Ethernet, WiFi) ← Physical transmission
```

Each layer only talks to neighbors. This is why the internet scales.

**Key metric evolution**:
- Past: Latency and bandwidth
- Present: API calls per second
- Future: Tool calls per workflow

**Agent manifestation**: Tool calls are network operations. An agent calling 5 APIs is making 5 network round-trips. Latency compounds.

---

**⏸️ Checkpoint** (30 sec)

> An agent calls 5 tools sequentially, each taking 200ms. What's the total latency?

<details>
<summary>Answer</summary>
1 second (5 × 200ms). If tools are independent, parallelize to ~200ms. If dependent (tool 2 needs tool 1's output), you're stuck waiting. Latency compounds for sequential workflows.
</details>

---

### Operating System: The Resource Referee

**The essence**: Decide who gets to compute, remember, and communicate, when.

Key abstractions:
- **Process**: Running program with own memory
- **Thread**: Unit of execution within a process
- **File**: Persistent named memory
- **Socket**: Network endpoint

**Key metric evolution**:
- Past: Context switches per second
- Present: Containers scheduled (K8s)
- Future: Agent workflows orchestrated

**Agent manifestation**: What manages agents? We don't know yet. LangGraph, CrewAI, AutoGen are experimenting. The "OS for agents" is emerging.

---

**⏸️ Checkpoint** (30 sec)

> Kubernetes manages containers. What will manage agents?

<details>
<summary>Answer</summary>
Open question. Current experiments: LangGraph (state machines), CrewAI (role-based), orchestration runtimes. The primitives are emerging: state management, tool routing, error recovery, human-in-loop checkpoints.
</details>

---

### Synthesis: The CMON Table

| Primitive | What | Past Unit | Future Unit |
|-----------|------|-----------|-------------|
| **C**ompute | Apply rules | FLOPS | Tokens/sec |
| **M**emory | Keep state | Bytes | Context window |
| **N**etworking | Move data | Packets | Tool calls |
| **O**S | Allocate resources | Processes | Agent workflows |

**The pattern**: Abstraction rises. Hardware recedes. Units become more semantic.

---

## Part B: The Temporal Model (20 min)

### Three Eras of Computing

Each era has a different scarcity, different value capture.

#### Hardware Era (1970-2010)

**Scarcity**: Clock cycles, memory bytes, bandwidth

**Winners**: Hardware manufacturers (Intel, IBM, Cisco, EMC)

**Why**: If you made hardware 10% faster, every customer benefited. Hardware improvements had multiplicative impact.

**Ended when**: Hardware became commodity. Cloud computing made hardware someone else's problem.

#### Software Era (2010-2025)

**Scarcity**: Developer time, time-to-market, operational expertise

**Winners**: Platforms that accelerate development (AWS, Stripe, Twilio, GitHub)

**Why**: If you could ship 10% faster, you won market share. Developer productivity had compounding returns.

**Ending when**: Software patterns are commoditizing. The hard part is no longer "can we build it?" but "does it work correctly?"

#### Trust Era (2025+)

**Scarcity**: Understanding, verification, accountability, auditability

**Winners**: Observability and verification tooling (emerging)

**Why**: If you can prove your agents work correctly, you win enterprise deals. Understanding has enterprise value.

---

**⏸️ Checkpoint** (30 sec)

> What's scarce in the Trust Era that wasn't scarce before?

<details>
<summary>Answer</summary>
Understanding. In the Hardware and Software eras, you could read the code to understand the system. With agents, behavior emerges from learned weights—it's opaque. Verification and auditability become the constraint.
</details>

---

### Era Transitions

**Why do eras shift?** Commoditization.

When something becomes abundant, it can no longer be a differentiator. Value moves to the next scarce resource.

```
Hardware abundant → Ship time becomes scarce → Software era
Software abundant → Understanding becomes scarce → Trust era
```

**Application**: Look at what's commoditizing in your domain. Value will move to what's still scarce.

---

## Part C: The Agent Abstraction (20 min)

### What Is an Agent?

**Formal definition**: A system that perceives, decides, acts, observes, and repeats.

```
        ┌─────────────────────────────────────┐
        │                                     │
        ▼                                     │
   ┌─────────┐    ┌─────────┐    ┌─────────┐  │
   │ PERCEIVE│───▶│ DECIDE  │───▶│   ACT   │──┘
   └─────────┘    └─────────┘    └─────────┘
        ▲                             │
        │         ENVIRONMENT         │
        └─────────────────────────────┘
```

This is the **perception-action loop**. Everything from thermostats to autonomous vehicles to ChatGPT follows this pattern.

### What Makes LLM Agents Different

| Aspect | Classical Agents | LLM Agents |
|--------|------------------|------------|
| Perception | Structured data (sensors) | Natural language + structured |
| Decision | Explicit rules or trained models | Emergent reasoning in context |
| Action | Predefined action space | Tool calls with NL planning |
| Legibility | Opaque (ML) or explicit (rules) | Legible (NL) but not verifiable |

**Key difference**: LLM agents reason in natural language. You can read their "thoughts" but can't formally verify correctness.

### The Six Agent Properties

| Property | Range | Typical LLM Agent |
|----------|-------|-------------------|
| **Autonomy** | None ↔ Full | Semi (human approvals) |
| **Reactivity** | Real-time ↔ Batch | Reactive (responds to requests) |
| **Proactivity** | Passive ↔ Goal-seeking | Somewhat proactive (multi-step plans) |
| **Social** | Isolated ↔ Multi-agent | Mostly isolated (multi-agent emerging) |
| **Temporal** | Stateless ↔ Temporal | Session-stateful |
| **Learning** | Static ↔ Continuous | Non-learning (weights frozen) |

### Why Reliability Is Hard

1. **Non-determinism**: Same input → different outputs (temperature > 0)
2. **Emergent behavior**: Complex behaviors from simple prompts
3. **Compounding errors**: 95%^10 = 60% (10-step workflow)
4. **Context sensitivity**: Small phrasing changes → large behavior changes
5. **Tool failure cascade**: One tool fails, recovery is undefined

---

**⏸️ Checkpoint** (30 sec)

> An agent has 95% accuracy per step. It executes 10 steps. What's the workflow accuracy?

<details>
<summary>Answer</summary>
0.95^10 ≈ 60%. Errors compound. This is why layered validation and fallbacks are essential—you can't rely on the happy path.
</details>

---

## Part D: Scarcity Analysis (15 min)

### The Economic Principle

**Value accrues where scarcity exists.**

Abundant = commodity. Scarce = premium.

### The Paradox of Abundance

| What's Becoming Abundant | What's Becoming Scarce |
|-------------------------|------------------------|
| Compute (API calls) | Understanding what compute did |
| Memory (context windows) | Understanding what's remembered |
| Networking (tool calls) | Understanding what was accessed |
| Orchestration (workflows) | Understanding decision paths |

**The more powerful agents become, the more valuable understanding becomes.**

### Where Value Concentrates (Trust Era Stack)

```
┌──────────────────────────┐
│    Agent Actions         │  ← Commoditizing
├──────────────────────────┤
│    Model Inference       │  ← Commoditizing
├──────────────────────────┤
│    Orchestration         │  ← Competitive
├──────────────────────────┤
│    Observability         │  ← HIGH VALUE
└──────────────────────────┘
```

### Application Framework

For any system, ask:
1. What's abundant (cheap, commoditized)?
2. What's scarce (expensive, differentiated)?
3. What's currently scarce that will become abundant?
4. What's currently abundant that will become scarce?

The answers predict where value will concentrate next.

---

**⏸️ Checkpoint** (30 sec)

> In the Trust Era, why is observability high-value?

<details>
<summary>Answer</summary>
Because understanding is scarce. Everyone can make API calls (abundant compute), but few can prove their agents work correctly. Understanding = verification = enterprise trust = value capture.
</details>

---

## Foundation Exercise (30 min)

### Task: System Analysis

Choose a system you use daily (IDE, messaging app, browser, or your own project).

**Part 1: CMON Decomposition (10 min)**

For each primitive:
- What does this system do with it?
- Where is this primitive constrained?
- How would 10x improvement change the system?

**Part 2: Temporal Placement (5 min)**

- Which era does this system belong to?
- What would shift it to the next era?

**Part 3: Scarcity Analysis (10 min)**

- What's abundant for this system?
- What's scarce?
- Where does value concentrate?

**Part 4: Agent Properties (5 min)**

If this system had an "agent mode":
- Rate it on the six properties
- What's the biggest reliability risk?

### Deliverable Template

```markdown
# System Analysis: [Name]

## CMON Decomposition
| Primitive | Usage | Constraint | 10x Impact |
|-----------|-------|------------|------------|
| Compute   |       |            |            |
| Memory    |       |            |            |
| Networking|       |            |            |
| OS        |       |            |            |

## Temporal Placement
- Current era: [Hardware/Software/Trust]
- Shift trigger: [What would move it]

## Scarcity Analysis
- Abundant: [What's cheap]
- Scarce: [What's expensive]
- Value concentration: [Where]

## Agent Properties
| Property | Rating (1-5) | Notes |
|----------|--------------|-------|
| Autonomy |              |       |
| Reactivity |            |       |
| Proactivity |           |       |
| Social |                |       |
| Temporal |              |       |
| Learning |              |       |

## Biggest Reliability Risk
[Your analysis]
```

---

## Key Takeaways

1. **CMON primitives**: Compute, Memory, Networking, OS—everything is built on these
2. **Abstraction rises**: Units become more semantic over time (bytes → context windows)
3. **Three eras**: Hardware → Software → Trust, driven by commoditization
4. **Agent definition**: Perceive → Decide → Act → Observe → Repeat
5. **Scarcity predicts value**: Understanding is the scarce resource of the Trust Era

---

## Next

**[Unit 2: Convergence →](./02-convergence.md)**

Why does observability become the competitive layer? What problems remain unsolved?
