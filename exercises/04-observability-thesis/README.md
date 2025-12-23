# Exercise 4: Observability Design

**Time: 45 minutes**

---

## The Task

Design an observability system for an agent failure scenario. Create the trace format that would have caught the error.

---

## The Scenario

```
User: "Transfer $500 from checking to savings"
Agent: Called get_accounts() -> [checking, savings, investment]
Agent: Called transfer(from=checking, to=savings, amount=5000)  # ERROR: $5000, not $500
Result: Transfer succeeded for wrong amount
User discovers error 3 days later
```

**The failure**: Agent misread "$500" as "$5000" — a 10x error.

---

## Step 1: Analyze the Failure

Answer these questions:

### What went wrong?
- At what step did the error occur?
- Was it input parsing, reasoning, or execution?
- Why wasn't it caught?

### What information was missing?
- What would an operator need to see?
- What would enable automatic detection?
- What would support rollback?

### What compliance requirements exist?
- Financial transaction logging
- User consent verification
- Audit trail completeness

---

## Step 2: Design the Trace Format

Create a trace schema that captures:

### 1. Intent Extraction
What the agent understood the user wanted:
```json
{
  "extracted_intent": {
    "action": "transfer",
    "source": "???",
    "destination": "???",
    "amount": "???",
    "currency": "???",
    "confidence": "???"
  }
}
```

### 2. Validation Checkpoints
What should be verified before execution:
```json
{
  "validation": {
    "amount_confirmed": "???",
    "accounts_verified": "???",
    "user_consent": "???",
    "risk_score": "???"
  }
}
```

### 3. Execution Record
What actually happened:
```json
{
  "execution": {
    "tool_called": "???",
    "parameters": "???",
    "result": "???",
    "side_effects": "???"
  }
}
```

### 4. Comparison Check
Does execution match intent:
```json
{
  "comparison": {
    "intent_amount": "???",
    "executed_amount": "???",
    "match": "???",
    "discrepancy": "???"
  }
}
```

---

## Step 3: Design Detection Rules

Create rules that would have caught this error:

### Rule 1: Amount Discrepancy
```
IF executed_amount != intent_amount THEN ???
```

### Rule 2: High-Risk Transaction
```
IF amount > ??? OR discrepancy > ???% THEN ???
```

### Rule 3: Confidence Threshold
```
IF intent_confidence < ??? AND action = "financial" THEN ???
```

---

## Step 4: Design Recovery Mechanism

If this error is detected:

### Immediate Response
- What should happen automatically?
- Who should be notified?
- What should be paused?

### Rollback Procedure
- Is the transaction reversible?
- What's the rollback mechanism?
- What's the time window?

### Audit Trail
- What needs to be logged for compliance?
- Who can access the logs?
- What's the retention policy?

---

## Deliverable

```markdown
# Observability Design: Financial Transfer Agent

## Failure Analysis
- Error type: [parsing/reasoning/execution]
- Root cause: [description]
- Why not caught: [explanation]

## Trace Schema

### Intent Extraction
[Your JSON schema]

### Validation Checkpoints
[Your JSON schema]

### Execution Record
[Your JSON schema]

### Comparison Check
[Your JSON schema]

## Detection Rules

### Rule 1: [Name]
- Condition: [logic]
- Action: [response]
- Severity: [level]

### Rule 2: [Name]
[...]

## Recovery Mechanism

### Automatic Response
[What happens immediately]

### Rollback Procedure
[Steps to reverse]

### Audit Requirements
[Compliance needs]

## Implementation Notes
- Required infrastructure: [list]
- Integration points: [list]
- Estimated complexity: [assessment]
```

---

## Socratic Dialogue

**Codd**: "Data integrity constraints are not optional. They are the foundation of reliability."
- What integrity constraints would have prevented this error?

**Lampson**: "Make it fast, rather than general or powerful."
- What's the minimum observability that would catch this class of error?

**Feynman**: "The first principle is that you must not fool yourself—and you are the easiest person to fool."
- How might this observability system itself fail or be fooled?

---

## Bonus Challenge

Extend your design to handle:
1. **Partial failures**: Transfer half-completed
2. **Delayed failures**: Transfer fails after 1 hour
3. **Cascading failures**: Transfer triggers other transactions

---

## Solution Guide

See [solution.md](./solution.md) for a comprehensive observability design.
