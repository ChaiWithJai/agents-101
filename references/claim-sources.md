# Claim Sources

---

## Purpose

This course makes claims. This document provides sources and evidence for key claims, enabling you to verify, critique, and extend the arguments.

---

## Module 1: The Primitives

### Claim: "Every computing system rests on four primitives: Compute, Memory, OS, Networking"

**Source**: This is a pedagogical framing, not a formal theorem. It synthesizes from:
- Von Neumann architecture (compute + memory)
- Dijkstra's THE multiprogramming system (OS as abstraction)
- Cerf-Kahn TCP/IP (networking as primitive)

**Critique**: One could argue for different primitives (e.g., storage separate from memory, security as primitive). The CMON framing is useful but not canonical.

**Evidence**: All major CS curricula teach these four as foundational courses (OS, Architecture, Networking, Databases/Memory).

---

### Claim: "The von Neumann bottleneck is the memory wall"

**Source**:
- Backus, J. (1978). "Can Programming Be Liberated from the von Neumann Style?" (Turing Award lecture)
- Wulf, W. & McKee, S. (1995). "Hitting the Memory Wall: Implications of the Obvious"

**Evidence**: Memory latency has improved ~10x since 1980; CPU speed has improved ~10,000x. The gap continues to widen.

---

## Module 2: The Temporal Model

### Claim: "Hardware Era → Software Era → Trust Era"

**Source**: Original framing for this course, synthesizing:
- Carlota Perez's technological revolutions framework
- Marc Andreessen's "Software is Eating the World" (2011)
- Anthropic safety research on AI trust

**Critique**: Era boundaries are fuzzy. Different industries transition at different rates. "Trust Era" is speculative.

**Evidence**:
- Hardware era: Compute costs dominated (mainframe economics)
- Software era: Developer time dominated (cloud economics)
- Trust era: Verification costs emerging (LLM reliability economics)

---

### Claim: "Eras shift when constraints commoditize"

**Source**:
- Christensen, C. "The Innovator's Dilemma" (disruption theory)
- Arthur, W.B. "Complexity and the Economy" (increasing returns)

**Evidence**:
- Hardware commoditized → AWS emerged (2006)
- Cloud commoditized → Serverless emerged (2014)
- Models commoditizing → Orchestration/observability emerging (2024)

---

## Module 3: The Scarcity Shift

### Claim: "Value follows scarcity"

**Source**: Basic economic principle. Applied to computing:
- Denning, P. "The Locality Principle" (why caching works)
- Shapiro, C. & Varian, H. "Information Rules" (economics of attention)

**Evidence**:
- Speed was scarce → Intel dominated
- Ship time was scarce → AWS dominated
- Understanding is becoming scarce → Observability tools valued

---

### Claim: "Observability becomes the competitive layer"

**Source**: Original thesis, based on:
- Sridharan, C. "Distributed Systems Observability" (2018)
- Honeycomb, Datadog, LangSmith business growth
- Meadows, D. leverage point analysis (LP6 = information flows)

**Evidence**:
- LangSmith raised $25M (2024)
- Datadog market cap >$30B
- Observability in LLM ops is fastest-growing category

**Critique**: Observability may also commoditize. The thesis assumes agents remain sufficiently complex to require sophisticated observability.

---

## Module 4: The Agent Abstraction

### Claim: "An agent is: Perceive → Decide → Act → Observe → Repeat"

**Source**:
- Russell, S. & Norvig, P. "Artificial Intelligence: A Modern Approach" (4th ed), Ch. 2
- Brooks, R. "Intelligence Without Representation" (1991)

**Evidence**: This definition is standard in AI textbooks and robotics literature.

---

### Claim: "LLM agents differ because reasoning is in natural language"

**Source**:
- Wei, J. et al. "Chain-of-Thought Prompting" (2022)
- Anthropic research on interpretability

**Evidence**: Classical agents use formal representations (logic, planning languages). LLM agents use natural language, which is legible but not formally verifiable.

---

### Claim: "Compounding errors: 95%^10 = 60%"

**Source**: Basic probability. If each step succeeds with probability p, n independent steps succeed with probability p^n.

**Evidence**: 0.95^10 ≈ 0.599. Widely cited in reliability engineering.

**Critique**: Steps may not be independent. Some errors may be correlated (making it worse) or recoverable (making it better).

---

## Module 5: The Observability Thesis

### Claim: "Engineering, security, and data observability converge for agents"

**Source**: Original thesis, based on:
- Practical experience with agent debugging
- Observability vendor roadmaps (all expanding scope)
- Regulatory requirements (AI Act, etc.)

**Evidence**:
- LangSmith traces include security-relevant data
- Datadog adding LLM-specific features
- Data lineage required for AI compliance

---

### Claim: "Trust = f(Predictability × Transparency × Recoverability × Accountability)"

**Source**: Synthesized from:
- Trust literature (Mayer et al., "An Integrative Model of Organizational Trust")
- SRE practices (error budgets, SLOs)
- AI safety research (interpretability, accountability)

**Critique**: Trust is multidimensional; this formula simplifies. Other factors (competence, benevolence) may matter.

---

## Module 6: Open Problems

### Claim: "Protocol Gap—no TCP for agents"

**Source**: Observation of current ecosystem:
- OpenAI, Anthropic, LangChain use different tool formats
- MCP is emerging but not universal
- No RFC or standard body for agent protocols

**Evidence**: Compare tool calling formats across frameworks—they're incompatible.

---

### Claim: "Integrity Gap—no ACID for agents"

**Source**:
- Gray, J. "The Transaction Concept" (1981)
- Observation that agent workflows lack transaction guarantees

**Evidence**: If an agent calls three tools and the second fails, there's no automatic rollback of the first. Each framework handles this differently.

---

### Claim: "Consensus Gap—distributed agents can't achieve consistency"

**Source**:
- Lamport, L. "The Part-Time Parliament" (Paxos)
- Fischer, Lynch, Paterson impossibility result
- Observation that multi-agent systems avoid true distribution

**Evidence**: Most "multi-agent" systems use central orchestration, avoiding the consensus problem.

---

### Claim: "Substitutability Gap—no Liskov for LLMs"

**Source**:
- Liskov, B. "Data Abstraction and Hierarchy" (1988)
- Observation of model-switching costs

**Evidence**: Replacing GPT-4 with Claude requires prompt rewriting, format adjustments, and behavioral testing. No standard defines what must be preserved.

---

## Module 7: Building Reliable Agents

### Claim: "Six reliability patterns are sufficient for most cases"

**Source**: Synthesis from:
- SRE practices
- Distributed systems patterns
- Practical agent development experience

**Critique**: These patterns address common failure modes but don't guarantee reliability. New failure modes may emerge.

---

### Claim: "Property-based testing works for probabilistic systems"

**Source**:
- Hughes, J. "QuickCheck" (property-based testing)
- Application to ML systems (metamorphic testing)

**Evidence**: Used in ML testing frameworks (Great Expectations, etc.). Behavioral properties (output contains X) are testable even when exact outputs vary.

---

## Module 8: Shipping Agents

### Claim: "Most agents are at maturity level 2; level 4 is minimum for production"

**Source**: Original assessment framework, based on:
- CMM (Capability Maturity Model) levels
- Observation of agent deployments in industry

**Critique**: Assessment is qualitative. Different domains may have different thresholds.

---

### Claim: "Canary deployments reduce agent deployment risk"

**Source**:
- Standard DevOps practice (Google SRE, etc.)
- Netflix deployment practices

**Evidence**: Canary deployments are industry standard for risk mitigation. Applies to agents as to other software.

---

## How to Use This Document

### For Verification
- Check the primary source
- Evaluate the evidence quality
- Consider the critiques

### For Extension
- Find gaps in the sources
- Propose better evidence
- Suggest alternative frameworks

### For Critique
- Challenge weak claims
- Propose counter-examples
- Test predictions against reality

---

## Epistemic Status

| Claim Type | Confidence |
|------------|------------|
| Historical facts | High (sourced) |
| Standard CS concepts | High (textbook) |
| Original frameworks | Medium (synthesized) |
| Predictions | Low (speculative) |

**Intellectual honesty requires acknowledging uncertainty.**
