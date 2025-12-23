# Open Problems Map

---

## Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     OPEN PROBLEMS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│         ┌───────────────────────────────────────┐               │
│         │         PROTOCOL GAP                  │               │
│         │    "TCP for agent communication"      │               │
│         └───────────────┬───────────────────────┘               │
│                         │                                       │
│    ┌────────────────────┼────────────────────┐                  │
│    │                    │                    │                  │
│    ▼                    ▼                    ▼                  │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐             │
│ │ INTEGRITY    │ │  CONSENSUS   │ │SUBSTITUT-    │             │
│ │ GAP          │ │  GAP         │ │ABILITY GAP   │             │
│ │              │ │              │ │              │             │
│ │ "ACID for    │ │ "Distributed │ │ "Liskov for  │             │
│ │  agents"     │ │  agreement"  │ │  LLMs"       │             │
│ └──────────────┘ └──────────────┘ └──────────────┘             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Problem 1: Protocol Gap

> "What is the TCP for agent communication?"

### The Problem

TCP/IP standardized computer communication (1974). Before it:
- Every network had its own protocol
- Computers couldn't interoperate
- Growth was limited to isolated islands

**Agents face the same situation today.**

### Current Fragmentation

| Framework | Tool Format | Message Format | Error Handling |
|-----------|------------|----------------|----------------|
| OpenAI | Function calling JSON | Chat messages | String errors |
| Anthropic | Tool use JSON | Messages | Result objects |
| LangChain | Tool spec | Messages + memory | Custom exceptions |
| Custom | Varies | Varies | Varies |

### Sub-Problems

1. **Tool definition**: No standard schema for "what can this tool do?"
2. **Message format**: No standard for agent-to-agent messages
3. **Error semantics**: No standard for "what went wrong and what to do"
4. **Capability negotiation**: No standard for "what can you do?"

### Research Directions

| Direction | Status | Proponent |
|-----------|--------|-----------|
| MCP (Model Context Protocol) | Active | Anthropic |
| OpenAPI for LLMs | Partial | Various |
| Semantic protocols | Research | Academia |

### Cerf-Kahn's Design Principles Applied

Cerf-Kahn's TCP/IP goals:
1. Network connectivity (any network joins)
2. Distributed control (no central authority)
3. Error recovery (failures handled)
4. Black box design (internals hidden)

**Agent protocol equivalent**:
1. Model connectivity (any model participates)
2. Distributed orchestration (no central LLM)
3. Action recovery (failed tools handled)
4. Intent preservation (meaning survives)

---

## Problem 2: Integrity Gap

> "What are the ACID properties for agent transactions?"

### The Problem

Database transactions have ACID (Codd era, 1970s):
- **Atomicity**: All or nothing
- **Consistency**: Valid states only
- **Isolation**: No interference
- **Durability**: Changes persist

**Agent workflows have no equivalent.**

### Current State

```
Agent workflow: [Tool A] → [Tool B] → [Tool C]

If Tool B fails:
- Tool A side effects: ??? (already happened)
- Tool B side effects: ??? (partial?)
- Tool C side effects: ??? (never executed)
- Overall state: ??? (undefined)
```

### Sub-Problems

1. **Atomicity**: Multi-tool workflows are not atomic
2. **Compensation**: No standard rollback mechanism
3. **State tracking**: Agent state is implicit, not explicit
4. **Audit**: No guaranteed complete audit trail

### Research Directions

| Direction | Approach | Limitation |
|-----------|----------|------------|
| Saga pattern | Compensating transactions | Requires reversible tools |
| Event sourcing | Log-and-replay | Doesn't handle external state |
| Checkpoint/rollback | State snapshots | Memory overhead |

### Codd's Insight Applied

Codd insisted on integrity constraints—rules data must satisfy.

**Agent integrity constraints might include**:
- "Tool B cannot execute until Tool A succeeds"
- "If Tool A succeeds, Tools B and C must be attempted"
- "If any tool fails, all previous tools must be compensated"

---

## Problem 3: Consensus Gap

> "How do distributed agents achieve consistency?"

### The Problem

Distributed systems solved consensus:
- Paxos (1989)
- Raft (2014)
- Byzantine fault tolerance

**Multi-agent systems face harder versions of these problems.**

### Why Harder

| Classic Distributed | Multi-Agent |
|--------------------|-------------|
| Nodes have same code | Agents may have different models |
| Messages are bit-identical | Interpretations may vary |
| Failures are crash/byzantine | Failures include "wrong but confident" |
| Goals are aligned | Goals may conflict |

### Sub-Problems

1. **Epistemic divergence**: Agents may "know" different things
2. **Interpretation variance**: Same prompt, different meanings
3. **Goal misalignment**: Competing objectives
4. **Byzantine agents**: Intentionally adversarial agents

### Research Directions

| Direction | Approach | Status |
|-----------|----------|--------|
| Agent voting | Majority rules | Simple but lossy |
| Verifiable coordination | Cryptographic proofs | Research stage |
| Hierarchical orchestration | Central authority | Scales poorly |
| Reputation systems | Trust scores | Cold start problem |

### Lamport's CAP Theorem Applied

Classic CAP: Consistency, Availability, Partition tolerance—pick two.

**Agent version**:
- **Consistency**: All agents agree on world state
- **Availability**: Any agent can act anytime
- **Partition tolerance**: Agents work despite communication failures

Which two do you choose?

---

## Problem 4: Substitutability Gap

> "What is preserved when swapping LLMs?"

### The Problem

Liskov Substitution Principle (1987): If S is a subtype of T, S can replace T without breaking behavior.

**For LLMs**: If I swap GPT-4 for Claude, what breaks?

### Current State

Models differ in:
- Response format (markdown vs plain, JSON structure)
- Tool calling syntax (function_call vs tool_use)
- Reasoning patterns (chain-of-thought style)
- Failure modes (refusals, hallucinations)
- Context handling (attention patterns)

**No standard defines what's preserved.**

### Sub-Problems

1. **Behavioral contracts**: What must any model do?
2. **Format normalization**: How to standardize outputs?
3. **Capability detection**: How to know what a model can do?
4. **Failure mode mapping**: How do failures translate?

### Research Directions

| Direction | Approach | Status |
|-----------|----------|--------|
| Behavioral test suites | Model-agnostic tests | Emerging (evals) |
| Adapter layers | Normalize differences | Per-framework |
| Capability probing | Detect model abilities | Research |
| Contract specifications | Define requirements | None standard |

### Liskov's Behavioral Subtyping Applied

Liskov defined: substitution is safe if observable behavior is preserved.

**Agent behavioral contracts might specify**:
- "Given X input, output contains Y elements"
- "Tool calls use schema Z"
- "Errors have format E"
- "Latency under L milliseconds"

---

## The Interconnections

```
┌─────────────────────────────────────────────────────────────────┐
│                     PROBLEM DEPENDENCIES                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   PROTOCOL ──────────────────────────────────────►              │
│      │         Defines message format for                       │
│      │                                                          │
│      │                                    ┌─► SUBSTITUTABILITY  │
│      │                                    │   (Format contracts)│
│      │                                    │                     │
│      ▼                                    │                     │
│   CONSENSUS ◄────────────────────────────►│                     │
│      │         Requires standard                                │
│      │         communication                                    │
│      │                                                          │
│      ▼                                                          │
│   INTEGRITY                                                     │
│      (Needs consensus on state)                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Solving one helps the others**:
- Protocol standard → enables substitutability testing
- Consensus protocols → define integrity requirements
- Behavioral contracts → inform protocol semantics

---

## Your Role

You're not expected to solve these. You're expected to:

| Action | Description |
|--------|-------------|
| **Recognize** | Know when you've hit an open problem |
| **Work around** | Design systems that degrade gracefully |
| **Contribute** | Small pieces help (test suites, specs) |
| **Stay informed** | Research evolves; track progress |

---

## Tracking Progress

### Indicators of Progress

| Problem | Progress Indicator |
|---------|-------------------|
| Protocol | Major framework adopts common standard |
| Integrity | Tool provides automatic compensation |
| Consensus | Multi-agent system demonstrates Byzantine tolerance |
| Substitutability | Model swap without code changes |

### Current Assessment (2025)

| Problem | Progress | Estimated Timeline |
|---------|----------|-------------------|
| Protocol | 30% (MCP emerging) | 2-3 years |
| Integrity | 10% (saga patterns) | 3-5 years |
| Consensus | 5% (mostly avoided) | 5+ years |
| Substitutability | 20% (eval suites) | 2-3 years |

---

## Key Insight

**These are research problems, not engineering problems.**

Engineering problems: We know the solution, just need to build it.
Research problems: We don't know if a solution exists, or what form it takes.

**Honesty about this distinction is the foundation of real progress.**
