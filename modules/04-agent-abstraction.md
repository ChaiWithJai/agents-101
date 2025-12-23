# Module 4: The Agent Abstraction

**Duration: 45 minutes**

---

## The Core Question

> "What IS an agent, formally? How does it relate to the four primitives?"

---

## The Problem with "Agent"

Everyone uses the word. Few define it.

Is a thermostat an agent? A spam filter? ChatGPT? An autonomous vehicle?

**We need a formal definition to reason clearly.**

---

## The Minimal Definition

An **agent** is a system that:
1. **Perceives** its environment (input)
2. **Decides** what action to take (reasoning)
3. **Acts** on that decision (output)
4. **Observes** the result (feedback)
5. **Repeats** (loop)

```
        ┌─────────────────────────────────────┐
        │                                     │
        ▼                                     │
   ┌─────────┐    ┌─────────┐    ┌─────────┐  │
   │ PERCEIVE│───▶│ DECIDE  │───▶│   ACT   │──┘
   └─────────┘    └─────────┘    └─────────┘
        ▲                             │
        │         ENVIRONMENT         │
        └─────────────────────────────┘
```

This loop is called the **perception-action loop** or **sense-plan-act cycle**.

---

## What Makes LLM Agents Different

### Classical Agents (Pre-LLM)

- **Perception**: Structured data (sensor readings, API responses)
- **Decision**: Explicit rules or trained models
- **Action**: Predefined action space

### LLM Agents

- **Perception**: Natural language + structured data
- **Decision**: Emergent reasoning in context window
- **Action**: Tool calls with natural language planning

**The key difference**: LLM agents reason in natural language. Their "decision" process is legible (to humans) but opaque (to formal analysis).

---

## Mapping to CMON Primitives

| Agent Component | CMON Primitive | Trust Era Implementation |
|-----------------|----------------|--------------------------|
| Perceive | Memory | Context window loading |
| Decide | Compute | Token generation (inference) |
| Act | Networking | Tool calls |
| Loop | OS | Orchestration runtime |

**The agent abstraction sits atop all four primitives.**

---

## The Formal Model

### State

An agent has **state**:
- Internal state (context window, working memory)
- External state (world state, database)

### Transitions

State changes via:
- **Observations**: New information enters
- **Actions**: Agent changes external state
- **Inference**: Agent updates internal state

### The Agent as State Machine

```
┌──────────────────────────────────────────────────────────┐
│                      AGENT STATE                         │
├──────────────────────────────────────────────────────────┤
│  Context Window                                          │
│  ├── System prompt                                       │
│  ├── Conversation history                                │
│  ├── Tool results                                        │
│  └── Working memory                                      │
├──────────────────────────────────────────────────────────┤
│  External References                                     │
│  ├── Knowledge base                                      │
│  ├── Database connections                                │
│  └── Tool capabilities                                   │
└──────────────────────────────────────────────────────────┘
            │
            ▼
┌──────────────────────────────────────────────────────────┐
│                    TRANSITIONS                           │
├──────────────────────────────────────────────────────────┤
│  on_message(user_input):                                 │
│      context.append(user_input)                          │
│      response = model.generate(context)                  │
│      if response.has_tool_call:                          │
│          result = execute_tool(response.tool_call)       │
│          context.append(result)                          │
│          return self.on_message(synthesize_prompt)       │
│      else:                                               │
│          return response                                 │
└──────────────────────────────────────────────────────────┘
```

---

## The Six Properties of Agents

Building on Russell & Norvig's AI textbook, we can characterize agents by:

| Property | Question | Range |
|----------|----------|-------|
| **Autonomy** | How much human oversight? | None ↔ Full supervision |
| **Reactivity** | How quickly does it respond? | Real-time ↔ Batch |
| **Proactivity** | Does it initiate actions? | Reactive only ↔ Goal-seeking |
| **Social** | Does it interact with other agents? | Isolated ↔ Multi-agent |
| **Temporal** | Does it reason about time? | Stateless ↔ Temporal |
| **Learning** | Does it improve over time? | Static ↔ Continuously learning |

### An LLM Agent Profile

Most current LLM agents are:
- **Semi-autonomous**: Human-in-the-loop for approvals
- **Reactive**: Respond to user requests
- **Somewhat proactive**: Can plan multi-step tasks
- **Mostly isolated**: Single-agent (multi-agent is emerging)
- **Session-stateful**: Remember within conversation
- **Non-learning**: Weights frozen (in-context learning only)

---

## The Tool-Use Pattern

What distinguishes an LLM agent from an LLM chatbot is **tool use**:

```python
# Chatbot: responds with text only
response = model.generate(prompt)
return response.text

# Agent: can call tools
response = model.generate(prompt)
while response.has_tool_call:
    tool_name = response.tool_call.name
    tool_args = response.tool_call.arguments
    result = tools[tool_name].execute(**tool_args)
    response = model.generate(prompt + result)
return response.text
```

**Tools extend the action space.** An agent with access to more tools can do more things.

---

## The Reliability Problem

Why is agent reliability hard?

### 1. Non-Determinism

Same input → different output. LLMs are probabilistic. Temperature > 0 means randomness.

### 2. Emergent Behavior

Complex behaviors emerge from simple prompts. Hard to predict all edge cases.

### 3. Compounding Errors

Multi-step workflows compound errors. If each step is 95% correct, a 10-step workflow is 60% correct (0.95^10).

### 4. Context Sensitivity

Small changes in context → large changes in output. The model is sensitive to phrasing.

### 5. Tool Failure Cascade

If one tool fails, the agent must recover. How? This isn't well-defined.

---

## The Turing Test for Agents

Alan Turing asked: "Can machines think?"

The equivalent for agents: "Can we trust agents?"

**Trust requires**:
1. **Predictability**: Behavior matches expectations
2. **Transparency**: We can see what it did
3. **Recoverability**: When it fails, we can recover
4. **Accountability**: Someone is responsible

---

## Exercise: Agent Decomposition

Go to [exercises/04-observability-thesis/](../exercises/04-observability-thesis/) (note: shared exercise):

**Task**: Pick an agent system (Claude Code, AutoGPT, a custom agent you've built). Decompose it:
1. Identify the perception-action loop
2. Map each component to CMON primitives
3. Rate it on the six properties
4. Identify the biggest reliability risk

---

## Key Takeaways

1. **Formal definition**: Perceive → Decide → Act → Observe → Repeat
2. **LLM difference**: Reasoning is natural language, opaque to formal analysis
3. **CMON mapping**: Agent abstraction sits atop all four primitives
4. **Six properties**: Autonomy, Reactivity, Proactivity, Social, Temporal, Learning
5. **Reliability is hard**: Non-determinism, emergence, compounding, sensitivity, cascade

---

## Dialogue: What Is an Agent?

**Turing**: I proposed the imitation game. Can a machine fool a human? But agents aren't trying to fool—they're trying to act correctly in the world.

**Dijkstra**: The question isn't "can it think?" but "can we verify it acts correctly?" I spent my career arguing for provable correctness. Agents make that nearly impossible.

**Socrates**: Why impossible?

**Dijkstra**: Because the specification is implicit. When you tell an agent "book me a flight," what exactly should it do? The specification is in natural language, which is ambiguous. How do I write a proof when I can't write a spec?

**Liskov**: That's why we need behavioral contracts. Not proofs, but tests. Does the agent's behavior satisfy observable properties? That's testable.

**Feynman**: I'd add: does the agent's behavior match our intuition? The Feynman test for agents: can we predict what it will do? If not, we don't understand it well enough to trust it.

---

## Next

**[Module 5: The Observability Thesis →](./05-observability-thesis.md)**

Why does visibility become the competitive layer?
