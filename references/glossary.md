# Glossary

---

## A

### ACID
**Definition**: Atomicity, Consistency, Isolation, Durability—properties that guarantee database transactions are processed reliably.

**In Agents 101**: The Integrity Gap (Module 6) refers to the absence of ACID-like properties for agent workflows.

---

### Agent
**Definition**: A system that perceives its environment, decides on actions, acts, observes results, and repeats. (Module 4)

**In Agents 101**: Specifically refers to LLM-based agents that reason in natural language.

---

### APM (Application Performance Monitoring)
**Definition**: Tools that track software performance—latency, error rates, throughput.

**In Agents 101**: Part of engineering observability (Module 5).

---

## B

### Behavioral Subtyping
**Definition**: The Liskov Substitution Principle—if S is a subtype of T, S can replace T without breaking behavior.

**In Agents 101**: The Substitutability Gap (Module 6) is the lack of behavioral contracts for LLMs.

---

### Byzantine Fault
**Definition**: A failure where a component behaves arbitrarily, including maliciously.

**In Agents 101**: Relevant to the Consensus Gap—agents might hallucinate confidently, a form of Byzantine behavior.

---

## C

### CAP Theorem
**Definition**: Impossibility result: distributed systems can have at most two of Consistency, Availability, and Partition Tolerance.

**In Agents 101**: Applied to agents in the Consensus Gap (Module 6).

---

### CMON
**Definition**: Compute, Memory, OS, Networking—the four computing primitives in this course's framework.

**In Agents 101**: The foundational model (Module 1).

---

### Consensus
**Definition**: Agreement among distributed nodes on a shared value or state.

**In Agents 101**: The Consensus Gap (Module 6) addresses multi-agent agreement challenges.

---

### Context Window
**Definition**: The maximum number of tokens an LLM can process in a single inference call.

**In Agents 101**: The Memory primitive for agents (Module 4).

---

### Convergence Thesis
**Definition**: The claim that engineering, security, and data observability fuse into a unified discipline for agents.

**In Agents 101**: Core thesis of Module 5.

---

## D

### Data Lineage
**Definition**: Tracking where data came from, how it was transformed, and where it went.

**In Agents 101**: Part of data observability (Module 5).

---

### Defensive Prompting
**Definition**: Prompt engineering with explicit constraints, examples, and edge case handling.

**In Agents 101**: Reliability pattern (Module 7).

---

## E

### Era (Hardware/Software/Trust)
**Definition**: Phases in computing evolution characterized by different scarcity constraints.

**In Agents 101**: The temporal model (Module 2).

---

## F

### Fallback
**Definition**: Alternative behavior when primary functionality fails.

**In Agents 101**: Graceful degradation pattern (Module 7).

---

### Feedback Loop
**Definition**: A cycle where output influences subsequent input, either reinforcing (amplifying) or balancing (stabilizing).

**In Agents 101**: Meadows' systems thinking (Module 3).

---

## G

### Graceful Degradation
**Definition**: System continues operating with reduced capability when components fail.

**In Agents 101**: Reliability pattern (Module 7).

---

## H

### Human-in-the-Loop (HITL)
**Definition**: Design pattern where humans review or approve agent actions.

**In Agents 101**: Reliability pattern (Module 7).

---

## I

### Idempotent
**Definition**: An operation that produces the same result regardless of how many times it's executed.

**In Agents 101**: Important for retry safety in agents.

---

### Integrity Gap
**Definition**: The absence of transaction-like guarantees (ACID) for agent workflows.

**In Agents 101**: Open problem (Module 6).

---

## L

### Leverage Point
**Definition**: A place in a system where small interventions can create large changes.

**In Agents 101**: Meadows' framework, applied to observability (Module 3, 5).

---

### LLM (Large Language Model)
**Definition**: Neural network trained on large text corpora, capable of generating and understanding natural language.

**In Agents 101**: The reasoning engine in modern agents.

---

## M

### Maturity Model
**Definition**: Framework for assessing capability level, typically with defined stages from ad-hoc to optimized.

**In Agents 101**: Agent maturity levels 1-5 (Module 8).

---

### MCP (Model Context Protocol)
**Definition**: Anthropic's protocol for standardizing tool definitions and interactions.

**In Agents 101**: Potential solution to Protocol Gap (Module 6).

---

### Meadows, Donella
**Definition**: Systems scientist who identified 12 leverage points for intervening in systems.

**In Agents 101**: Key influence on the observability thesis.

---

## O

### Observability
**Definition**: The ability to understand a system's internal state by examining its outputs.

**In Agents 101**: Central theme of Module 5.

---

### Open Problem
**Definition**: A fundamental question that remains unsolved, requiring research rather than engineering.

**In Agents 101**: Module 6 identifies four open problems.

---

### Orchestration
**Definition**: Coordination of multiple components or steps to achieve a goal.

**In Agents 101**: The OS primitive for agents (Module 4).

---

## P

### Perception-Action Loop
**Definition**: The cycle of perceiving environment, deciding, acting, and observing results.

**In Agents 101**: Formal agent definition (Module 4).

---

### Protocol Gap
**Definition**: The absence of a standard communication protocol (like TCP/IP) for agents.

**In Agents 101**: Open problem (Module 6).

---

## R

### Reasoning Trace
**Definition**: A log of an agent's thought process—what it considered and why.

**In Agents 101**: Artifact type for observability (Module 5).

---

### Reliability
**Definition**: The ability of a system to perform its intended function consistently.

**In Agents 101**: Core concern of Module 7.

---

### Rollback
**Definition**: Reverting to a previous state, typically after a failure.

**In Agents 101**: Part of recoverability; challenging for agents.

---

### Runbook
**Definition**: Documentation of operational procedures for handling incidents.

**In Agents 101**: Required for production agents (Module 8).

---

## S

### Saga Pattern
**Definition**: Managing distributed transactions through a sequence of local transactions with compensating actions.

**In Agents 101**: Potential solution to Integrity Gap.

---

### Scarcity Shift
**Definition**: When the constraint on value creation moves from one resource to another.

**In Agents 101**: Core concept of Module 3.

---

### SIEM (Security Information and Event Management)
**Definition**: Tools that aggregate and analyze security events.

**In Agents 101**: Part of security observability (Module 5).

---

### Substitutability Gap
**Definition**: The absence of standards for what behavior must be preserved when swapping LLMs.

**In Agents 101**: Open problem (Module 6).

---

## T

### Tool
**Definition**: An external capability an agent can invoke—API calls, database queries, etc.

**In Agents 101**: Extends agent action space (Module 4).

---

### Trace
**Definition**: A record of a request's path through a system, including timing and context.

**In Agents 101**: Primary observability artifact (Module 5).

---

### Trust Era
**Definition**: The emerging era where verification and trust become the scarce resource.

**In Agents 101**: Third era in temporal model (Module 2).

---

## V

### Von Neumann Bottleneck
**Definition**: The limitation created by the separation of CPU and memory, requiring data transfer.

**In Agents 101**: Historical constraint on the Memory primitive.

---

## Notation

| Symbol | Meaning |
|--------|---------|
| → | Leads to, implies |
| ↔ | Bidirectional relationship |
| × | Multiplication, conjunction |
| LP# | Meadows Leverage Point number |

---

## Acronyms

| Acronym | Expansion |
|---------|-----------|
| ACID | Atomicity, Consistency, Isolation, Durability |
| APM | Application Performance Monitoring |
| CAP | Consistency, Availability, Partition tolerance |
| CMON | Compute, Memory, OS, Networking |
| HITL | Human-in-the-Loop |
| LLM | Large Language Model |
| LP | Leverage Point |
| MCP | Model Context Protocol |
| SIEM | Security Information and Event Management |
| SLO | Service Level Objective |
| SRE | Site Reliability Engineering |
