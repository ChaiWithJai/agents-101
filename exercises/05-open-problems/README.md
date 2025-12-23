# Exercise 5: Open Problem Analysis

**Time: 60 minutes**

---

## The Task

Pick one open problem. Propose a partial solution. Be honest about what it doesn't solve.

---

## The Four Open Problems

### 1. Protocol Gap
> "What is the TCP for agent communication?"

**Context**: TCP/IP standardized computer communication. Agents have no equivalent.

**Sub-problems**:
- Tool definition format varies by framework
- Message format varies by model
- Error handling is ad-hoc
- Interoperability is framework-specific

### 2. Integrity Gap
> "What are the ACID properties for agent transactions?"

**Context**: Databases guarantee atomicity, consistency, isolation, durability. Agent workflows have no equivalent.

**Sub-problems**:
- Partial failures leave corrupt state
- Rollback is manual or impossible
- Concurrent agent access is uncoordinated
- State persistence is inconsistent

### 3. Consensus Gap
> "How do distributed agents achieve consistency?"

**Context**: Distributed systems solved consensus (Paxos, Raft). Multi-agent systems haven't.

**Sub-problems**:
- Agents may have different knowledge
- Agents may interpret prompts differently
- Conflict resolution is undefined
- Byzantine (malicious) agents possible

### 4. Substitutability Gap
> "What is preserved when swapping LLMs?"

**Context**: Liskov Substitution Principle defines safe swapping. Models have no equivalent.

**Sub-problems**:
- Response format varies
- Tool calling syntax differs
- Behavioral patterns diverge
- Failure modes are model-specific

---

## Step 1: Choose Your Problem

Select one open problem to analyze deeply.

---

## Step 2: Narrow the Scope

Open problems are too big to solve. Identify a specific sub-problem:

**Example for Protocol Gap**:
- Full problem: Universal agent communication protocol
- Narrowed: Standardized tool definition format for function calling

**Your narrowed scope**:
```
Full problem: [problem name]
Narrowed focus: [specific sub-problem]
Why this matters: [impact of solving it]
```

---

## Step 3: Research Existing Approaches

What's already been tried?

| Approach | Proponent | Limitation |
|----------|-----------|------------|
| [approach 1] | [who] | [why incomplete] |
| [approach 2] | [who] | [why incomplete] |
| [approach 3] | [who] | [why incomplete] |

---

## Step 4: Propose Your Mechanism

Design a mechanism that addresses your narrowed sub-problem.

### The Mechanism

```
Name: [descriptive name]

Purpose: [what it does in one sentence]

Interface:
[how it's used]

Implementation sketch:
[high-level approach]

Example:
[concrete use case]
```

---

## Step 5: Honest Limitations

What does your mechanism NOT solve?

| Limitation | Why It Exists | Possible Future Solution |
|------------|---------------|-------------------------|
| [limit 1] | [reason] | [speculation] |
| [limit 2] | [reason] | [speculation] |
| [limit 3] | [reason] | [speculation] |

---

## Step 6: Evaluation Criteria

How would you know if your mechanism works?

### Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| [metric 1] | [target] | [how to measure] |
| [metric 2] | [target] | [how to measure] |

### Test Cases

1. **Happy path**: [scenario where it works]
2. **Edge case**: [scenario that tests boundaries]
3. **Failure case**: [scenario where it should fail gracefully]

---

## Deliverable

```markdown
# Open Problem Analysis: [Problem Name]

## Scoped Sub-Problem
[Your narrowed focus]

## Why This Matters
[Impact of solving it]

## Existing Approaches

| Approach | Proponent | Limitation |
|----------|-----------|------------|
| [a1] | [who] | [limit] |

## Proposed Mechanism

### Name
[descriptive name]

### Purpose
[one sentence]

### Interface
[how it's used]

### Implementation
[high-level approach]

### Example
[concrete use case]

## Limitations

| Limitation | Reason | Future Direction |
|------------|--------|------------------|
| [l1] | [why] | [maybe] |

## Evaluation

### Metrics
[how to measure success]

### Test Cases
1. Happy path: [scenario]
2. Edge case: [scenario]
3. Failure case: [scenario]

## Conclusion
This mechanism addresses [X%] of the problem.
The remaining [Y%] requires: [what's needed]
```

---

## Socratic Dialogue

**Lamport**: "A distributed system is one where I can't get my work done because a computer I've never heard of has crashed."
- How does your mechanism handle failures in components you don't control?

**Dijkstra**: "Program testing can be used to show the presence of bugs, but never to show their absence."
- How confident are you that your mechanism works? What can't be tested?

**Liskov**: "Subtyping should preserve behavioral contracts."
- What behavioral contract does your mechanism define? How would violations be detected?

---

## Bonus: Connect to CMON

Which CMON primitive does your mechanism primarily affect?

| Primitive | Impact |
|-----------|--------|
| Compute | [how it affects processing] |
| Memory | [how it affects state] |
| Networking | [how it affects communication] |
| OS | [how it affects orchestration] |

---

## Solution Guide

See [solution.md](./solution.md) for an example analysis of the Protocol Gap.
