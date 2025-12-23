# Exercise 1: Primitive Decomposition

**Time: 30 minutes**

---

## The Task

Pick a system you use daily. Decompose it into CMON primitives.

---

## Step 1: Choose Your System

Select one:
- A web browser
- A messaging app (Slack, Discord)
- A code editor (VS Code, Cursor)
- Your phone's camera app
- A ride-sharing app (Uber, Lyft)

---

## Step 2: Decompose

For each primitive, identify:

### Compute
- What calculations does the system perform?
- Where does processing happen (client/server/edge)?
- What are the latency requirements?

### Memory
- What state does the system maintain?
- Where is it stored (RAM, disk, cloud)?
- How does state persist across sessions?

### Networking
- What external systems does it communicate with?
- What protocols are used?
- What happens when the network fails?

### OS
- What resources does it need access to?
- What permissions does it require?
- How does it manage concurrent operations?

---

## Step 3: Identify Constraints

For each primitive, answer:
1. What limits this primitive today?
2. What would improve if this primitive got 10x better?
3. What would break if this primitive failed?

---

## Deliverable

Fill out the template:

```markdown
# System: [Your Choice]

## Compute
- Processing: [description]
- Location: [client/server/edge]
- Latency requirement: [ms]
- Current constraint: [what limits it]

## Memory
- State managed: [description]
- Storage location: [RAM/disk/cloud]
- Persistence: [session/permanent]
- Current constraint: [what limits it]

## Networking
- Connections: [what it talks to]
- Protocols: [HTTP/WebSocket/etc]
- Failure mode: [what happens offline]
- Current constraint: [what limits it]

## OS
- Resources needed: [list]
- Permissions: [list]
- Concurrency: [how managed]
- Current constraint: [what limits it]

## Analysis
The most constrained primitive is: [answer]
Because: [reasoning]
```

---

## Socratic Reflection

After completing the decomposition, answer:

**Feynman**: "If you can't explain it simply, you don't understand it well enough."
- Can you explain each primitive's role in one sentence?

**Dijkstra**: "Simplicity is a great virtue but it requires hard work to achieve it."
- Which primitive was hardest to decompose? Why?

**Socrates**: "The only true wisdom is in knowing you know nothing."
- What aspects of this system remain unclear after your analysis?

---

## Solution Guide

See [solution.md](./solution.md) for a worked example using VS Code.
