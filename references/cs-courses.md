# Relevant CS Courses

---

## Overview

This course assumes familiarity with certain CS fundamentals. If you're missing any, these courses fill the gaps.

---

## Tier 1: Essential Prerequisites

These should be completed before or alongside Agents 101.

### Operating Systems

**What you need to know**:
- Process management and scheduling
- Memory hierarchy (cache, RAM, disk)
- File systems and I/O
- Concurrency (threads, locks, synchronization)

**Why it matters for agents**:
- The OS primitive (Module 1)
- Agent orchestration patterns (Module 7)
- Resource management in multi-agent systems

**Recommended courses**:
- MIT 6.S081: Operating System Engineering
- Berkeley CS 162: Operating Systems
- Georgia Tech CS 6200: Graduate Introduction to Operating Systems (OMSCS)

**Self-study**:
- "Operating Systems: Three Easy Pieces" (free online)
- "Operating System Concepts" by Silberschatz

---

### Distributed Systems

**What you need to know**:
- Client-server vs. peer-to-peer
- Consensus algorithms (Paxos, Raft)
- CAP theorem
- Failure modes and recovery

**Why it matters for agents**:
- The Networking primitive (Module 1)
- Protocol Gap (Module 6)
- Consensus Gap (Module 6)
- Multi-agent coordination

**Recommended courses**:
- MIT 6.5840: Distributed Systems (formerly 6.824)
- Princeton COS 418: Distributed Systems
- CMU 15-440: Distributed Systems

**Self-study**:
- "Designing Data-Intensive Applications" by Kleppmann
- Lamport papers (see Foundational Texts)

---

### Databases

**What you need to know**:
- Relational model
- ACID properties
- Transaction isolation levels
- Query optimization basics

**Why it matters for agents**:
- The Memory primitive (Module 1)
- Integrity Gap (Module 6)
- Data observability (Module 5)

**Recommended courses**:
- Berkeley CS 186: Introduction to Database Systems
- CMU 15-445: Introduction to Database Systems
- Stanford CS 245: Principles of Data-Intensive Systems

**Self-study**:
- "Database Internals" by Petrov
- "Readings in Database Systems" (Red Book)

---

## Tier 2: Complementary Knowledge

These deepen understanding but aren't strictly required.

### Computer Architecture

**What you need to know**:
- CPU pipeline and execution
- Memory hierarchy design
- GPU architecture basics
- Performance measurement

**Why it matters for agents**:
- The Compute primitive (Module 1)
- Understanding inference costs
- Hardware-aware optimization

**Recommended courses**:
- Stanford CS 107: Computer Organization & Systems
- Berkeley CS 152: Computer Architecture
- CMU 18-447: Introduction to Computer Architecture

**Self-study**:
- "Computer Architecture: A Quantitative Approach" by Hennessy & Patterson

---

### Networking

**What you need to know**:
- OSI model / TCP/IP stack
- HTTP/HTTPS protocols
- API design (REST, GraphQL)
- Network latency and bandwidth

**Why it matters for agents**:
- Tool calls are network operations
- Understanding API limits
- Protocol design (Module 6)

**Recommended courses**:
- Stanford CS 144: Introduction to Computer Networking
- Georgia Tech CS 6250: Computer Networks (OMSCS)

**Self-study**:
- "Computer Networking: A Top-Down Approach" by Kurose & Ross

---

### Software Engineering

**What you need to know**:
- Design patterns
- Testing strategies
- Version control (Git)
- CI/CD pipelines

**Why it matters for agents**:
- Shipping agents (Module 8)
- Behavioral testing (Module 7)
- Production deployment

**Recommended courses**:
- MIT 6.031: Elements of Software Construction
- Berkeley CS 169: Software Engineering
- Stanford CS 106B: Programming Abstractions

**Self-study**:
- "Clean Code" by Martin
- "Accelerate" by Forsgren et al.

---

## Tier 3: Advanced Topics

For those going deeper.

### Machine Learning Systems

**What you need to know**:
- ML pipeline components
- Model serving and inference
- Monitoring ML systems
- MLOps practices

**Why it matters for agents**:
- Understanding LLM infrastructure
- Observability for ML (Module 5)
- Cost optimization

**Recommended courses**:
- Stanford CS 329S: Machine Learning Systems Design
- Berkeley CS 294: Machine Learning Systems
- CMU 10-714: Deep Learning Systems

**Self-study**:
- "Designing Machine Learning Systems" by Huyen
- Full Stack Deep Learning course (free)

---

### Security

**What you need to know**:
- Threat modeling
- Authentication/authorization
- Input validation
- Audit logging

**Why it matters for agents**:
- Security observability (Module 5)
- Safe agent deployment (Module 8)
- Trust in agent systems

**Recommended courses**:
- Stanford CS 155: Computer and Network Security
- MIT 6.858: Computer Systems Security
- Berkeley CS 161: Computer Security

**Self-study**:
- "Security Engineering" by Anderson
- OWASP resources

---

### Systems Thinking (Non-CS)

**What you need to know**:
- Feedback loops
- Leverage points
- Mental models
- System dynamics

**Why it matters for agents**:
- Core framework of this course
- Understanding why agents behave as they do
- Identifying high-leverage interventions

**Recommended courses**:
- MIT 15.988: System Dynamics Self Study
- Santa Fe Institute: Complexity Explorer (free)

**Self-study**:
- "Thinking in Systems" by Meadows
- "The Fifth Discipline" by Senge

---

## Learning Paths

### Path A: Backend Engineer → Agent Developer

```
1. Distributed Systems (you probably have this)
2. Machine Learning Systems (fill ML gap)
3. Systems Thinking (new mental models)
```

### Path B: ML Engineer → Agent Developer

```
1. Distributed Systems (fill systems gap)
2. Software Engineering (production practices)
3. Systems Thinking (new mental models)
```

### Path C: Frontend Engineer → Agent Developer

```
1. Operating Systems (foundational)
2. Databases (data management)
3. Distributed Systems (architecture)
4. Systems Thinking (new mental models)
```

### Path D: CS Student → Agent Developer

```
1. Complete core CS curriculum
2. Take ML Systems elective
3. Take Distributed Systems elective
4. Systems Thinking (likely not in curriculum)
```

---

## Online Resources

### Free Courses

| Course | Platform | Quality |
|--------|----------|---------|
| OMSCS (Georgia Tech) | edX/Coursera | Excellent, rigorous |
| MIT OpenCourseWare | MIT OCW | Excellent, self-paced |
| Full Stack Deep Learning | FSDL | Good, practical |
| Complexity Explorer | Santa Fe | Good, unique |

### Paid but Worth It

| Course | Platform | Why |
|--------|----------|-----|
| Designing Data-Intensive Applications | Book | Best distributed systems resource |
| System Design Interview | Course | Practical patterns |

---

## Time Investment

| Tier | Courses | Time |
|------|---------|------|
| Essential (Tier 1) | 3 courses | 6-12 months part-time |
| Complementary (Tier 2) | 3 courses | 6-12 months additional |
| Advanced (Tier 3) | 3 courses | 6-12 months additional |

**Minimum viable preparation**: OS + Distributed Systems + "Thinking in Systems" book

**Comprehensive preparation**: Full Tier 1 + selected Tier 2 based on gaps

---

## Self-Assessment

Before Agents 101, you should be able to:

| Topic | Test Question |
|-------|---------------|
| OS | "Explain why a thread context switch is faster than a process context switch" |
| Distributed | "Explain why you can't have consistency, availability, and partition tolerance" |
| Databases | "Explain what happens if a transaction reads uncommitted data" |
| Networking | "Explain why HTTP is built on TCP, not UDP" |
| Systems Thinking | "Draw a feedback loop for a system you know well" |

If any of these are unfamiliar, prioritize that area.
