# Mastery Rubric

---

## Purpose

This rubric helps you assess your understanding of the material. It's designed for honest self-evaluation, not credentialing.

---

## How to Use

1. Complete all 8 modules
2. Attempt all 5 exercises
3. Rate yourself on each dimension below
4. Identify gaps and revisit relevant modules

---

## Dimension 1: Primitive Understanding

**Can you explain the four CMON primitives and their agent manifestations?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can name the four primitives |
| **2 - Familiar** | Can define each primitive with examples |
| **3 - Competent** | Can map any system to CMON primitives |
| **4 - Proficient** | Can identify which primitive is constrained in a given system |
| **5 - Expert** | Can predict how changing one primitive affects the others |

**Self-Assessment Questions**:
- [ ] Can you explain Compute without using the word "processing"?
- [ ] Can you explain why Memory, not Compute, is often the bottleneck?
- [ ] Can you decompose VS Code into CMON primitives? (Exercise 1)

---

## Dimension 2: Temporal Model

**Can you place systems and technologies in the correct era and explain era transitions?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can name the three eras |
| **2 - Familiar** | Can describe characteristics of each era |
| **3 - Competent** | Can place technologies in correct eras |
| **4 - Proficient** | Can explain why eras transition |
| **5 - Expert** | Can predict what drives the next transition |

**Self-Assessment Questions**:
- [ ] Can you explain why Google beat AltaVista using era analysis?
- [ ] Can you identify what's scarce in the Trust Era?
- [ ] Can you map search engine evolution through all three eras? (Exercise 2)

---

## Dimension 3: Value & Scarcity

**Can you identify where value concentrates and why?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Knows value follows scarcity |
| **2 - Familiar** | Can identify what's scarce in a given market |
| **3 - Competent** | Can analyze a value stack for an agent system |
| **4 - Proficient** | Can identify leverage points (Meadows) in the stack |
| **5 - Expert** | Can predict competitive dynamics based on scarcity analysis |

**Self-Assessment Questions**:
- [ ] Can you explain why observability is high-leverage using Meadows' framework?
- [ ] Can you identify the strongest moat for Claude Code? (Exercise 3)
- [ ] Can you predict which layer will be most competitive in 2 years?

---

## Dimension 4: Agent Abstraction

**Can you formally define agents and analyze their properties?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can state the perception-action loop |
| **2 - Familiar** | Can identify loop components in a real system |
| **3 - Competent** | Can rate an agent on the six properties |
| **4 - Proficient** | Can explain why reliability is hard for agents |
| **5 - Expert** | Can design agent architectures with reliability in mind |

**Self-Assessment Questions**:
- [ ] Can you draw the perception-action loop without looking?
- [ ] Can you explain why LLM agents differ from classical agents?
- [ ] Can you calculate compounding error probability for a 10-step workflow?

---

## Dimension 5: Observability Thesis

**Can you explain why observability converges and design observability systems?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can name the three observability spaces |
| **2 - Familiar** | Can explain why they converge for agents |
| **3 - Competent** | Can identify gaps in current observability tools |
| **4 - Proficient** | Can design a trace schema for agent failures |
| **5 - Expert** | Can design detection rules and recovery mechanisms |

**Self-Assessment Questions**:
- [ ] Can you explain the trust equation?
- [ ] Can you design a trace that would catch the $500/$5000 error? (Exercise 4)
- [ ] Can you identify what's missing in LangSmith, Helicone, etc.?

---

## Dimension 6: Open Problems

**Can you articulate the four open problems and their implications?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can name the four gaps |
| **2 - Familiar** | Can explain each gap with examples |
| **3 - Competent** | Can identify which gap a given challenge belongs to |
| **4 - Proficient** | Can propose partial solutions with honest limitations |
| **5 - Expert** | Can evaluate research directions and their likelihood of success |

**Self-Assessment Questions**:
- [ ] Can you explain why there's no TCP for agents?
- [ ] Can you explain why multi-agent consensus is hard?
- [ ] Can you propose a mechanism for one sub-problem? (Exercise 5)

---

## Dimension 7: Reliability Patterns

**Can you apply the six reliability patterns in practice?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can name the six patterns |
| **2 - Familiar** | Can explain when each pattern applies |
| **3 - Competent** | Can implement basic versions of each pattern |
| **4 - Proficient** | Can combine patterns for defense in depth |
| **5 - Expert** | Can design novel patterns for new failure modes |

**Self-Assessment Questions**:
- [ ] Can you write a defensive prompt for a financial agent?
- [ ] Can you design a tiered fallback strategy?
- [ ] Can you write a property-based test for agent behavior?

---

## Dimension 8: Production Readiness

**Can you assess and achieve production readiness for agents?**

| Level | Criteria |
|-------|----------|
| **1 - Novice** | Can list production readiness criteria |
| **2 - Familiar** | Can assess an agent's maturity level |
| **3 - Competent** | Can create a go-live checklist |
| **4 - Proficient** | Can design canary deployment and rollback |
| **5 - Expert** | Can write runbooks and post-launch monitoring plans |

**Self-Assessment Questions**:
- [ ] Can you rate an agent system on the maturity model?
- [ ] Can you identify the five common pitfalls without looking?
- [ ] Can you write a runbook for an agent you've built?

---

## Composite Assessment

### Scoring

For each dimension, assign your level (1-5). Calculate:

```
Composite = (D1 + D2 + D3 + D4 + D5 + D6 + D7 + D8) / 8
```

### Interpretation

| Composite | Assessment | Recommendation |
|-----------|------------|----------------|
| 4.5 - 5.0 | **Mastery** | Teach others, contribute to research |
| 3.5 - 4.4 | **Proficiency** | Apply in production, continue learning |
| 2.5 - 3.4 | **Competence** | Build personal projects, review weak areas |
| 1.5 - 2.4 | **Familiarity** | Re-read modules, complete all exercises |
| 1.0 - 1.4 | **Novice** | Start from beginning, take notes |

---

## Scoring Template

```markdown
# My Agents 101 Assessment

Date: [YYYY-MM-DD]

## Dimension Scores

| Dimension | Score | Evidence |
|-----------|-------|----------|
| 1. Primitives | /5 | [what I can do] |
| 2. Temporal Model | /5 | [what I can do] |
| 3. Value & Scarcity | /5 | [what I can do] |
| 4. Agent Abstraction | /5 | [what I can do] |
| 5. Observability | /5 | [what I can do] |
| 6. Open Problems | /5 | [what I can do] |
| 7. Reliability | /5 | [what I can do] |
| 8. Production | /5 | [what I can do] |

## Composite: [X.X] / 5.0

## Strongest Areas
1. [dimension]
2. [dimension]

## Growth Areas
1. [dimension] — Plan: [what I'll do]
2. [dimension] — Plan: [what I'll do]

## Next Steps
- [ ] [specific action]
- [ ] [specific action]
- [ ] [specific action]
```

---

## Exercise Completion Checklist

| Exercise | Completed | Score | Notes |
|----------|-----------|-------|-------|
| 1. Primitive Decomposition | [ ] | /10 | |
| 2. Era Mapping | [ ] | /10 | |
| 3. Value Stack Analysis | [ ] | /10 | |
| 4. Observability Design | [ ] | /10 | |
| 5. Open Problem Analysis | [ ] | /10 | |

**Exercise Scoring**:
- 9-10: Solution matches or exceeds provided solution
- 7-8: Solution addresses core requirements with minor gaps
- 5-6: Solution partially addresses requirements
- 3-4: Attempt made but significant gaps
- 1-2: Minimal engagement

---

## Feynman Test

Richard Feynman said: "If you can't explain it simply, you don't understand it well enough."

**Can you explain the following to someone with no CS background?**

1. [ ] Why agents are unreliable (in 2 sentences)
2. [ ] Why observability matters for agents (in 3 sentences)
3. [ ] What the four open problems are (in 4 sentences)

If you can do this clearly, you've achieved understanding.

---

## Honest Self-Assessment

The purpose of this rubric is growth, not validation.

**Questions to ask yourself**:
- Am I rating myself based on what I can actually do, or what I think I should be able to do?
- Have I tested my understanding by building something?
- Can I explain these concepts to others without looking at the material?
- Do I know where my knowledge stops?

**The most important skill**: Knowing what you don't know.

---

## What Comes Next

### If Composite < 3.0
1. Review modules with lowest scores
2. Complete all exercises
3. Re-assess in 2 weeks

### If Composite 3.0 - 4.0
1. Build an agent using the patterns
2. Document your experience
3. Identify one open problem to track

### If Composite > 4.0
1. Apply to real systems
2. Contribute to open source observability tools
3. Teach others what you've learned
4. Consider contributing to open problem research

---

## Connection to deep-agent-boilerplate

When you're ready to build, start with [deep-agent-boilerplate](../../deep-agent-boilerplate):

- **Before building**: Complete Agents 101 (this course)
- **During building**: Reference modules for patterns
- **After building**: Use rubric to assess your agent's production readiness

The boilerplate implements the patterns. This course explains why they work.
