# Module 1: The Four Primitives

**Duration: 30 minutes**

---

## The Core Question

> "What is computation, memory, networking, and operating systems at the most basic level?"

---

## Why This Matters

Before we can understand agent reliability, we need to understand computing reliability. Before we can understand computing reliability, we need to understand what computing IS.

Most AI discussions skip this. We don't.

---

## The Feynman Challenge

Richard Feynman said: "If you can't explain it to a freshman, you don't really understand it."

Let's try.

---

## Primitive 1: Compute

### The Simple Version

**Computation is doing math on symbols according to rules.**

You have:
- **Symbols** (0s and 1s, letters, tokens)
- **Rules** (instructions, programs)
- **An applier** (processor, engine)

You apply rules to symbols. That's it.

### The Deeper Truth

Alan Turing proved: Any computation can be done by reading symbols, writing symbols, and following rules. A "Turing machine" is just:
1. A tape with symbols
2. A head that reads/writes
3. Rules for what to do based on current symbol

Everything else—CPUs, GPUs, TPUs—is optimization of this basic idea.

### The Key Metric

**Past**: Clock speed (how fast can we apply rules?)
**Present**: Parallelism (how many rules at once?)
**Future**: Tokens per second (how fast does the AI think?)

### Check Your Understanding

> **Question**: A GPU is faster than a CPU for AI. Why?
>
> **Answer**: Not "faster"—more parallel. A GPU can apply many simple rules at once. A CPU applies complex rules one at a time. AI needs many simple operations (matrix multiplications), so GPUs win.

---

## Primitive 2: Memory

### The Simple Version

**Memory is keeping symbols around so you can use them later.**

Two kinds:
- **Short-term**: Hold the number while you're multiplying
- **Long-term**: Write it down so you can find it tomorrow

### The Deeper Truth

Memory forms a hierarchy:
```
Fastest, smallest ─────────────────────────> Slowest, biggest

CPU registers  →  L1 cache  →  L2/L3 cache  →  RAM  →  SSD  →  Disk
(nanoseconds)     (ns)         (ns)            (ns)    (μs)    (ms)
```

The insight: We pretend there's one memory, but there are many. The system automatically moves data between them.

### The Key Metric

**Past**: Bytes and access time
**Present**: "Fits in memory" (can we keep it all in RAM?)
**Future**: Context window size (how much can the AI hold in mind?)

### Check Your Understanding

> **Question**: Why does ChatGPT "forget" earlier parts of a conversation?
>
> **Answer**: The context window is memory. It has a limit (tokens). When you exceed it, earlier content falls off—like short-term memory overflow.

---

## Primitive 3: Networking

### The Simple Version

**Networking is moving symbols from here to there.**

You:
1. Break the message into pieces
2. Label each piece with where it's going
3. Send the pieces
4. The receiver puts them back together

### The Deeper Truth

The internet is a layered system:
```
Application  (HTTP, API calls)        ← What you see
Transport    (TCP, UDP)               ← Reliability guarantees
Network      (IP, routing)            ← How to find the destination
Link         (Ethernet, WiFi)         ← Physical transmission
```

Each layer only talks to its neighbors. This is why the internet scales.

### The Key Metric

**Past**: Latency and bandwidth (how fast do packets arrive?)
**Present**: API calls per second (how many services can talk?)
**Future**: Tool calls per workflow (how many capabilities can the agent access?)

### Check Your Understanding

> **Question**: An agent calls 5 tools in sequence. The network is fast. Why is it still slow?
>
> **Answer**: Latency compounds. If each call takes 200ms, the sequence takes 1 second. Parallelism helps—call 5 tools at once if they're independent. But if tool 2 needs tool 1's output, you're stuck waiting.

---

## Primitive 4: Operating System

### The Simple Version

**An OS is the referee that decides who gets to compute, remember, and send.**

Multiple programs want to:
- Run (compute)
- Store things (memory)
- Talk to the network

The OS decides who gets what, when.

### The Deeper Truth

The OS provides abstractions:
- **Process**: A running program (with its own memory)
- **Thread**: A unit of execution within a process
- **File**: A persistent chunk of named memory
- **Socket**: A network endpoint

These abstractions let programs ignore hardware details.

### The Key Metric

**Past**: Context switches per second (how efficiently can we share?)
**Present**: Containers scheduled (how many isolated workloads?)
**Future**: Agent workflows orchestrated (how many multi-step processes?)

### Check Your Understanding

> **Question**: Kubernetes manages containers. What will manage agents?
>
> **Answer**: We don't know yet. This is the "OS for agents" problem. LangGraph, CrewAI, and others are experimenting. The primitives are emerging: state management, tool routing, error recovery, observability.

---

## The Synthesis

| Primitive | What It Does | Unit of Past | Unit of Future |
|-----------|--------------|--------------|----------------|
| Compute | Applies rules to symbols | FLOPS | Tokens/second |
| Memory | Keeps symbols accessible | Bytes | Context window |
| Networking | Moves symbols between places | Packets | Tool calls |
| OS | Allocates primitives to workloads | Processes | Agent workflows |

**The thread connecting all eras**: Abstraction rises. Hardware recedes. The unit of work becomes more semantic.

---

## The First Dialogue

**Socrates**: If computation is "applying rules to symbols," what are the symbols in an LLM?

**Feynman**: Tokens. They're chunks of text, roughly 4 characters each. The model predicts which token comes next.

**Socrates**: And the rules?

**Feynman**: The model's weights. Billions of parameters learned from training. But here's the thing—we don't really know what rules those weights encode. It's not like a CPU where we wrote the rules.

**Socrates**: So the "compute" primitive works the same, but the "rules" are opaque?

**Feynman**: Exactly. That's why observability matters. In classical computing, you could read the code. In AI, you can only observe the behavior.

---

## Exercise

Go to [exercises/01-primitives/](../exercises/01-primitives/) and complete:

**Task**: Classify 10 systems by which primitive they primarily optimize. For each, explain why.

Systems: Redis, Kubernetes, TCP/IP, GPU, Vector Database, CDN, Database Index, Load Balancer, Transformer Architecture, Docker.

---

## Key Takeaways

1. **Four primitives**: Compute, Memory, Networking, OS
2. **Evolution pattern**: Units become more semantic over time
3. **Agent relevance**: Each primitive has an agent-era equivalent
4. **The new opacity**: In classical computing, rules are explicit. In AI, rules are learned—and opaque.

---

## Next

**[Module 2: The Temporal Model →](./02-temporal-model.md)**

How did each primitive evolve, and why?
