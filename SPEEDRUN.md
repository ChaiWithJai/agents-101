# Agents 101: Speed Run

**45 minutes to mental model mastery.**

---

## Who This Is For

You already know:
- Basic CS (processes, memory, APIs)
- What LLMs are (tokens, inference, context windows)
- How to ship software

You want:
- The mental models, fast
- No scaffolding, no hand-holding
- Pointers for depth when needed

---

## The 5 Essential Insights

### Insight 1: The CMON Framework (5 min)

**Computing has four primitives. Each evolves. Value follows scarcity.**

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

**Application**: When debugging any system, ask: "Which primitive is constrained—C, M, N, or OS?"

**Go deeper**: [Unit 1: Foundations](./units/01-foundations.md)

---

### Insight 2: The Convergence Thesis (10 min)

**Agent observability becomes the most competitive layer.**

Three observability spaces that were separate are merging:

| Space | Old Question | Agent Question |
|-------|-------------|----------------|
| **Engineering** | Did the code run? | Did the agent execute correctly? |
| **Security** | Was it safe? | Did it access unauthorized resources? |
| **Data** | Where's the data from? | What's the lineage of this output? |

**Why convergence?** Every agent action requires all three simultaneously:

```
Agent: "Transfer $500 from checking to savings"

Engineering: API call succeeded? Latency?
Security:    User authorized? Credentials exposed?
Data:        Where did "$500" come from? Audit trail?
```

**The Meadows insight**: Observability is Leverage Point 6—"the structure of information flows." High leverage. Change what's visible, change the system.

**The competitive dynamics**:

| Layer | Commoditization | Why |
|-------|-----------------|-----|
| Compute (tokens) | High | API pricing wars |
| Models | Medium | Open source catching up |
| Orchestration | Medium | Patterns emerging |
| **Observability** | **Low** | **Requires full-stack understanding** |

**Application**: If you can prove your agents work correctly, you win enterprise deals. Understanding has enterprise value.

**Go deeper**: [Unit 2: Convergence](./units/02-convergence.md)

---

### Insight 3: The Four Open Problems (10 min)

**These aren't bugs—they're research frontiers.**

| Gap | Question | Why Unsolved | Implication |
|-----|----------|--------------|-------------|
| **Protocol** | What's TCP for agents? | Fragmented ecosystem (OpenAI, Anthropic, LangChain formats differ) | Tools must be reimplemented per framework |
| **Integrity** | What's ACID for agents? | No transaction model for multi-tool workflows | Partial failures corrupt state |
| **Consensus** | How do distributed agents agree? | Harder than classic consensus—agents interpret differently | Multi-agent coordination is fragile |
| **Substitutability** | What's preserved when swapping LLMs? | No behavioral contracts | Vendor lock-in, risky fallbacks |

**Your job**: Recognize when you've hit an open problem. Don't over-promise. Design for graceful degradation.

**Application**: When someone says "just use multiple agents," ask: "How do they achieve consensus?"

**Go deeper**: [Unit 2: Convergence](./units/02-convergence.md), [Open Problems Map](./models/open-problems-map.md)

---

### Insight 4: The Six Reliability Patterns (15 min)

**Agents fail. Design for the distribution, not the happy path.**

| Pattern | What | When | Example |
|---------|------|------|---------|
| **Defensive Prompting** | Explicit constraints in prompt (NEVER/ALWAYS) | Always | "NEVER process refunds over $100 without escalation" |
| **Layered Validation** | Multiple checks: input → output → action → execution | Always | Validate format, check PII, gate dangerous actions |
| **Graceful Degradation** | Tiered fallback: full → reduced → static → human | Always | GPT-4 fails → GPT-3.5 → canned response → support queue |
| **Observability-First** | Trace every step from day one | Always | Span per tool call, capture inputs/outputs |
| **Human-in-the-Loop** | Risk-based checkpoints | High-stakes | Low risk = auto, High risk = sync approval |
| **Behavioral Testing** | Property-based tests, not exact-match | For agents | "Output contains acknowledgment" not "output == X" |

**The reliability equation**:
```
If each step is 95% correct:
- 5 steps: 0.95^5 = 77% correct
- 10 steps: 0.95^10 = 60% correct
- 20 steps: 0.95^20 = 36% correct

Errors compound. Plan accordingly.
```

**Application**: Before shipping any agent, implement all six patterns. They're defense-in-depth.

**Go deeper**: [Unit 3: Reliability Lab](./units/03-reliability-lab.md)

---

### Insight 5: Production Readiness (5 min)

**Traditional checklist + agent-specific concerns.**

**The Go-Live Checklist** (all must be checked):

```
□ CODE & CONFIG
  □ Tests pass (unit, integration, behavioral)
  □ Prompts reviewed by second person
  □ Tool permissions are minimal
  □ Secrets in secret manager

□ OBSERVABILITY
  □ Traces flowing
  □ Dashboards show key metrics
  □ Alerts configured and tested

□ SAFETY
  □ Safety filters enabled
  □ PII detection active
  □ Rate limits configured
  □ Cost limits set

□ HUMAN LOOP
  □ Escalation paths documented
  □ Support team trained
  □ After-hours coverage defined

□ FALLBACK
  □ Fallback tiers implemented
  □ Tested under failure conditions
  □ Graceful degradation verified

□ DOCUMENTATION
  □ Runbook complete
  □ Architecture diagram exists
```

**The Maturity Model**:

| Level | State | Risk |
|-------|-------|------|
| 1 | Prototype (works sometimes) | Very high |
| 2 | Demo (works in demos) | High |
| 3 | Pilot (small user group) | Medium |
| 4 | **Production** (full checklist) | **Managed** |
| 5 | Enterprise (multi-agent, compliant) | Low |

**Most agents are Level 2. Level 4 is minimum for production.**

**Application**: Print the checklist. Use it.

**Go deeper**: [Unit 3: Reliability Lab](./units/03-reliability-lab.md)

---

## The Mental Model Summary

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

## Self-Check (2 min)

Can you answer these without scrolling up?

1. What are the four CMON primitives?
2. Why does observability converge for agents?
3. Name two of the four open problems.
4. What's the reliability equation for compounding errors?
5. What maturity level is minimum for production?

If you missed any, re-read that insight.

---

## Where to Go From Here

| If You Want | Go To |
|-------------|-------|
| Deep understanding of primitives | [Unit 1: Foundations](./units/01-foundations.md) |
| Observability thesis details | [Unit 2: Convergence](./units/02-convergence.md) |
| Hands-on pattern implementation | [Unit 3: Reliability Lab](./units/03-reliability-lab.md) |
| Build something | [deep-agent-boilerplate](../deep-agent-boilerplate) |
| Self-assessment | [Mastery Rubric](./assessments/mastery-rubric.md) |

---

## Time Check

You should have spent ~45 minutes. You now have:
- The CMON framework for analyzing any system
- The convergence thesis for understanding where value concentrates
- The four open problems to recognize research frontiers
- Six reliability patterns for building agents that work
- A production checklist for shipping safely

**That's the mental model. The rest is depth and practice.**
