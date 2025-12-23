# Exercise 3: Value Stack Analysis

**Time: 30 minutes**

---

## The Task

Analyze where value concentrates in an agent system. Identify the leverage points.

---

## The Agent Value Stack

```
┌─────────────────────────────────────────┐
│           USER INTERFACE                │  ← Commoditizing
├─────────────────────────────────────────┤
│          ORCHESTRATION                  │  ← Competitive
├─────────────────────────────────────────┤
│          OBSERVABILITY                  │  ← High leverage
├─────────────────────────────────────────┤
│           LLM MODELS                    │  ← Commoditizing
├─────────────────────────────────────────┤
│       COMPUTE INFRASTRUCTURE            │  ← Commodity
└─────────────────────────────────────────┘
```

---

## Step 1: Choose an Agent System

Select one to analyze:
- **Customer service bot** (handles support tickets)
- **Code assistant** (Claude Code, GitHub Copilot, Cursor)
- **Research agent** (Perplexity, Elicit)
- **Workflow automation** (Zapier AI, n8n with LLMs)
- **Personal assistant** (Siri, Alexa, Gemini)

---

## Step 2: Map the Value Stack

For each layer, answer:

### Compute Infrastructure
- What compute does this agent use?
- Is it a differentiator? Why/why not?
- What would change if compute was 10x cheaper?

### LLM Models
- What model(s) power this agent?
- Could the model be swapped? At what cost?
- What's model-specific vs. model-agnostic?

### Observability
- What can operators see about agent behavior?
- What would they want to see but can't?
- How does visibility create competitive advantage?

### Orchestration
- How does the agent decide what to do?
- What's the tool/action space?
- How is the workflow defined and maintained?

### User Interface
- How do users interact with the agent?
- Is the interface a differentiator?
- What's the onboarding/learning curve?

---

## Step 3: Apply Meadows' Leverage Points

Rank each layer by leverage (ability to change system behavior with small interventions):

| Layer | Leverage | Reasoning |
|-------|----------|-----------|
| Compute | [1-5] | [why] |
| Models | [1-5] | [why] |
| Observability | [1-5] | [why] |
| Orchestration | [1-5] | [why] |
| Interface | [1-5] | [why] |

**Meadows' insight**: "The higher the leverage, the less obvious the intervention."

---

## Step 4: Identify Moats

For your agent system, what creates defensibility?

| Moat Type | Present? | Description |
|-----------|----------|-------------|
| **Data network effects** | Y/N | More users → better agent |
| **Integration depth** | Y/N | Hard to rip out |
| **Observability insights** | Y/N | Proprietary understanding of behavior |
| **Workflow lock-in** | Y/N | Processes built around agent |
| **Trust/brand** | Y/N | Users believe in quality |

---

## Deliverable

```markdown
# Agent System: [Your Choice]

## Value Stack Analysis

### Layer 1: Compute
- Provider: [who/what]
- Differentiator: [Y/N, why]
- 10x cheaper impact: [what changes]

### Layer 2: Models
- Model(s): [which]
- Swappable: [Y/N, cost]
- Model-specific features: [list]

### Layer 3: Observability
- Current visibility: [what operators see]
- Missing visibility: [what they want]
- Competitive advantage: [how it helps]

### Layer 4: Orchestration
- Decision mechanism: [how agent chooses]
- Tool/action space: [what agent can do]
- Workflow definition: [how it's maintained]

### Layer 5: Interface
- Interaction mode: [chat/GUI/API/etc]
- Differentiator: [Y/N, why]
- Onboarding: [learning curve]

## Leverage Ranking
| Layer | Score | Reasoning |
|-------|-------|-----------|
| [layer] | [1-5] | [why] |

## Moat Analysis
The strongest moat is: [layer/type]
Because: [reasoning]

## Prediction
The most competitive layer in 2 years will be: [answer]
Because: [reasoning]
```

---

## Socratic Dialogue

**Meadows**: "Places to intervene in a system are not intuitive. The most powerful leverage points are often the least obvious."
- Where is the highest leverage in your agent system? Was it obvious?

**Porter**: (Michael Porter, competitive strategy) "The essence of strategy is choosing what not to do."
- What is your agent system choosing NOT to compete on?

**Christensen**: (Clayton Christensen, disruption) "Disruptive innovations are not breakthrough technologies. They are business model innovations."
- How might your agent system be disrupted from below?

---

## Solution Guide

See [solution.md](./solution.md) for a worked example using Claude Code.
