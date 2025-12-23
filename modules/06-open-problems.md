# Module 6: The Open Problems

**Duration: 45 minutes**

---

## The Core Question

> "What fundamental problems in agent reliability remain unsolved, and why should you care?"

---

## Why Open Problems Matter

These aren't bugs to fix. They're **research frontiers**.

Understanding them:
- Prevents you from over-promising
- Helps you choose where to contribute
- Lets you recognize genuine innovation vs. hype
- Prepares you for the next paradigm shift

---

## Open Problem 1: The Protocol Gap

### The Problem

> "What is the 'TCP for agent communication'?"

TCP/IP standardized how computers communicate. It defined:
- Packet format
- Addressing
- Reliability guarantees
- Error recovery

**We have no equivalent for agents.**

### Current State

Each framework invents its own:
- OpenAI function calling format
- Anthropic tool use format
- LangChain tool spec
- Custom JSON schemas

### Why It Matters

Without a standard protocol:
- Agents can't interoperate
- Tools must be reimplemented per framework
- Testing is framework-specific
- Migration is expensive

### Cerf-Kahn's Insight

When designing TCP/IP, they set four goals:
1. Network connectivity (any network can join)
2. Distributed control (no central authority)
3. Error recovery (failures are handled)
4. Black box design (internals hidden)

**An agent protocol would need analogous principles:**
1. Model connectivity (any model can participate)
2. Distributed orchestration (no central LLM overlord)
3. Action recovery (failed tool calls handled)
4. Intent preservation (meaning survives transformation)

### Research Directions

- **MCP (Model Context Protocol)**: Anthropic's attempt at tool standardization
- **OpenAPI + LLM**: Treating existing API specs as tool definitions
- **Semantic protocols**: Intent-based rather than syntax-based

---

## Open Problem 2: The Integrity Gap

### The Problem

> "What are the ACID properties for agent transactions?"

Database transactions have ACID:
- **Atomicity**: All or nothing
- **Consistency**: Valid state before and after
- **Isolation**: Transactions don't interfere
- **Durability**: Committed changes persist

**Agents have no equivalent.**

### Current State

If an agent calls three tools and the second fails:
- Tool 1 result: exists (maybe mutated state)
- Tool 2 result: error
- Tool 3 result: never executed

What happens to tool 1's side effects? Undefined.

### Why It Matters

Without integrity guarantees:
- Partial failures leave corrupted state
- Rollback is manual or impossible
- Audit trails are incomplete
- Compliance is unverifiable

### Codd's Insight

Codd defined data independence to separate logical from physical. He also insisted on integrity constraints—rules that data must satisfy.

**Agent integrity constraints might include:**
- "An agent cannot execute action B before action A completes"
- "If action A succeeds, actions B and C must be attempted"
- "If any action fails, all previous actions must be compensated"

### Research Directions

- **Saga patterns**: Long-running transactions with compensating actions
- **Event sourcing**: Log all actions, replay to recover state
- **Transactional memory for agents**: Checkpoint/rollback mechanisms

---

## Open Problem 3: The Consensus Gap

### The Problem

> "How do distributed agents achieve consistency?"

In distributed systems, consensus is hard. Multiple nodes must agree on state. Classic problems:
- Byzantine failures (nodes lie)
- Network partitions (nodes can't communicate)
- Timing (no global clock)

**Multi-agent systems face all these + new problems:**
- Agents may have different models (epistemic divergence)
- Agents may interpret prompts differently
- Agents may have conflicting goals

### Current State

Most "multi-agent" systems are:
- Centrally orchestrated (one controller)
- Sequential (agents take turns)
- Non-adversarial (agents cooperate by design)

True distributed consensus among autonomous agents? Unsolved.

### Why It Matters

Without consensus:
- Multi-agent coordination is fragile
- Conflicts are resolved arbitrarily
- Scale is limited
- Adversarial agents are impossible to detect

### Lamport's Insight

Leslie Lamport's work on distributed systems showed: you can't have consistency, availability, and partition tolerance (CAP theorem).

**Agent analogy:**
- **Consistency**: All agents agree on world state
- **Availability**: Any agent can act anytime
- **Partition tolerance**: Agents work despite communication failures

Pick two. Which two do you choose?

### Research Directions

- **Agent consensus protocols**: Adapt Raft/Paxos for agents
- **Intention alignment**: Ensure agents share goals
- **Verifiable agent coordination**: Cryptographic proofs of correct behavior

---

## Open Problem 4: The Substitutability Gap

### The Problem

> "What is preserved when swapping LLMs?"

The Liskov Substitution Principle says: if S is a subtype of T, you should be able to use S anywhere T is expected.

**For agents**: If I swap GPT-4 for Claude, what breaks?

### Current State

Models differ in:
- Response format (markdown, JSON, etc.)
- Tool call syntax
- Reasoning patterns
- Failure modes
- Context handling

**No standard defines what's preserved across models.**

### Why It Matters

Without substitutability:
- Vendor lock-in is high
- A/B testing across models is unreliable
- Fallback strategies are risky
- Cost optimization (cheaper models) is dangerous

### Liskov's Insight

Liskov defined behavioral subtyping: substitution is safe if the observable behavior is preserved.

**Agent behavioral contracts might specify:**
- "Given this input, output must contain these elements"
- "Tool calls must use this schema"
- "Error responses must have this format"
- "Latency must be under X milliseconds"

### Research Directions

- **Behavioral test suites**: Model-agnostic tests for agent capabilities
- **Interface standards**: Define what a "function-calling model" must do
- **Adaptation layers**: Middleware that normalizes model differences

---

## The Synthesis

| Problem | Domain | Why Unsolved | Path Forward |
|---------|--------|--------------|--------------|
| Protocol | Networking | Fragmented ecosystem | Standards body convergence |
| Integrity | Data | No enforcement mechanism | Runtime verification |
| Consensus | Distributed Systems | Fundamental complexity | New theoretical models |
| Substitutability | Software Engineering | No behavioral specs | Contract testing |

**These aren't independent.** Solving one helps the others:
- A protocol standard enables substitutability testing
- Integrity constraints inform consensus requirements
- Behavioral contracts define protocol semantics

---

## Your Role

You're not expected to solve these. You're expected to:

1. **Recognize them**: When you hit one, you'll know
2. **Work around them**: Design systems that degrade gracefully
3. **Contribute**: Small pieces help (test suites, specs, experiments)
4. **Stay informed**: Research evolves; track progress

---

## Exercise: Open Problem Analysis

Go to [exercises/05-open-problems/](../exercises/05-open-problems/) and complete:

**Task**: Pick one open problem. Propose a partial solution:

1. State the specific sub-problem you're addressing
2. Propose a mechanism (protocol, pattern, tool)
3. Identify what it would NOT solve
4. Sketch an evaluation (how would we know it works?)

---

## Key Takeaways

1. **Four open problems**: Protocol, Integrity, Consensus, Substitutability
2. **They're connected**: Progress on one enables progress on others
3. **They're not bugs**: They're fundamental research questions
4. **Your job**: Recognize, work around, contribute, stay informed

---

## Dialogue: The Boundaries of Knowledge

**Socrates**: If these problems are open, how do we build reliable agents today?

**Lamport**: The same way we built reliable distributed systems before we solved consensus—carefully. You accept limitations. You design for known failure modes. You test extensively.

**Dijkstra**: I spent my career arguing: don't build what you can't verify. Perhaps we should build smaller, simpler agents until we understand the foundations.

**Feynman**: I disagree. Physics advanced by building accelerators we didn't fully understand. Sometimes you learn by doing. The key is: don't pretend you understand more than you do.

**Liskov**: Both are right. Build, but build with contracts. Define what you expect. Test against expectations. When violations occur, you've learned something about the gap.

**Socrates**: And the purpose of this course?

**Feynman**: To teach people where the edges are. Not to pretend there are no edges. Honesty about gaps is the foundation of real progress.

---

## Next

**[Module 7: Building Reliable Agents →](./07-building-reliable.md)**

How do you apply this to real systems?
