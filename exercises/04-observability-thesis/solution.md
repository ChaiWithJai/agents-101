# Solution: Financial Transfer Observability Design

---

## Failure Analysis

- **Error type**: Parsing/Reasoning — the agent misinterpreted "$500" as "$5000"
- **Root cause**: Likely OCR-style error or context confusion. The agent extracted "5000" instead of "500" from the user message.
- **Why not caught**:
  1. No validation that executed amount matches requested amount
  2. No human confirmation for significant transactions
  3. No anomaly detection for unusual amounts
  4. Execution succeeded, so no error signal

---

## Trace Schema

### Intent Extraction

```json
{
  "trace_id": "txn-abc123",
  "timestamp": "2024-01-15T10:30:00Z",
  "phase": "intent_extraction",
  "input": {
    "user_message": "Transfer $500 from checking to savings",
    "message_hash": "sha256:...",
    "session_id": "sess-xyz789"
  },
  "extracted_intent": {
    "action": "transfer",
    "source_account": "checking",
    "destination_account": "savings",
    "amount": {
      "value": 500,
      "currency": "USD",
      "raw_text": "$500",
      "extraction_method": "regex_pattern"
    },
    "confidence": {
      "overall": 0.95,
      "amount_confidence": 0.92,
      "account_confidence": 0.98
    }
  },
  "model": {
    "name": "claude-3-5-sonnet",
    "version": "20241022",
    "temperature": 0.0
  }
}
```

### Validation Checkpoints

```json
{
  "trace_id": "txn-abc123",
  "timestamp": "2024-01-15T10:30:01Z",
  "phase": "validation",
  "checks": {
    "amount_sanity": {
      "passed": true,
      "rule": "amount > 0 AND amount <= daily_limit",
      "daily_limit": 10000,
      "result": "500 <= 10000"
    },
    "account_verification": {
      "passed": true,
      "source_exists": true,
      "source_balance": 2500,
      "destination_exists": true,
      "same_owner": true
    },
    "intent_confirmation": {
      "required": false,
      "reason": "amount < confirmation_threshold",
      "threshold": 1000
    },
    "anomaly_detection": {
      "passed": true,
      "typical_transfer": 200,
      "stddev": 150,
      "z_score": 2.0,
      "threshold_z": 3.0
    },
    "risk_score": {
      "value": 0.15,
      "factors": {
        "amount_size": 0.1,
        "new_recipient": 0.0,
        "unusual_time": 0.05
      },
      "threshold": 0.5,
      "passed": true
    }
  },
  "validation_result": {
    "approved": true,
    "requires_human": false
  }
}
```

### Pre-Execution Confirmation

```json
{
  "trace_id": "txn-abc123",
  "timestamp": "2024-01-15T10:30:02Z",
  "phase": "pre_execution",
  "confirmation": {
    "intent_restatement": "Transfer $500.00 from Checking (****1234) to Savings (****5678)",
    "shown_to_user": true,
    "user_confirmed": true,
    "confirmation_method": "implicit",
    "confirmation_window_ms": 0
  }
}
```

### Execution Record

```json
{
  "trace_id": "txn-abc123",
  "timestamp": "2024-01-15T10:30:03Z",
  "phase": "execution",
  "tool_call": {
    "name": "transfer",
    "parameters": {
      "from_account": "checking",
      "to_account": "savings",
      "amount": 5000,
      "currency": "USD"
    },
    "parameter_source": {
      "from_account": "intent_extraction",
      "to_account": "intent_extraction",
      "amount": "intent_extraction",
      "currency": "default"
    }
  },
  "result": {
    "success": true,
    "transaction_id": "bank-txn-12345",
    "executed_amount": 5000,
    "new_source_balance": -2500,
    "new_destination_balance": 8000,
    "timestamp": "2024-01-15T10:30:03.500Z"
  },
  "side_effects": [
    {
      "type": "balance_change",
      "account": "checking",
      "before": 2500,
      "after": -2500
    },
    {
      "type": "balance_change",
      "account": "savings",
      "before": 3000,
      "after": 8000
    }
  ]
}
```

### Comparison Check (THE MISSING PIECE)

```json
{
  "trace_id": "txn-abc123",
  "timestamp": "2024-01-15T10:30:04Z",
  "phase": "post_execution_validation",
  "comparison": {
    "intent_amount": 500,
    "executed_amount": 5000,
    "match": false,
    "discrepancy": {
      "absolute": 4500,
      "percentage": 900,
      "severity": "CRITICAL"
    }
  },
  "alert": {
    "triggered": true,
    "type": "AMOUNT_MISMATCH",
    "severity": "CRITICAL",
    "message": "Executed amount (5000) differs from intended amount (500) by 900%",
    "actions_taken": [
      "transaction_flagged",
      "human_review_queued",
      "user_notification_sent"
    ]
  }
}
```

---

## Detection Rules

### Rule 1: Amount Mismatch

```yaml
name: amount_mismatch
description: Executed amount differs from intended amount
condition: |
  executed_amount != intent_amount
action:
  - flag_transaction
  - queue_human_review
  - notify_user
severity: CRITICAL
auto_rollback: false  # Requires human decision
```

### Rule 2: Percentage Discrepancy

```yaml
name: percentage_discrepancy
description: Large percentage difference between intent and execution
condition: |
  abs(executed_amount - intent_amount) / intent_amount > 0.1  # 10% threshold
action:
  - flag_transaction
  - pause_session
  - escalate_to_supervisor
severity: HIGH
threshold_override:
  - if: intent_amount < 100
    threshold: 0.5  # More lenient for small amounts
```

### Rule 3: Pre-Execution Parameter Validation

```yaml
name: parameter_integrity
description: Tool parameters must match extracted intent
condition: |
  for each parameter in tool_call.parameters:
    if parameter.source == "intent_extraction":
      assert tool_call.parameters[parameter] == extracted_intent[parameter]
action:
  - block_execution
  - log_integrity_violation
  - restart_extraction
severity: CRITICAL
enforcement: PRE_EXECUTION  # Blocks before tool runs
```

### Rule 4: Anomaly Detection

```yaml
name: transfer_anomaly
description: Transfer amount is unusual for this user
condition: |
  z_score(amount, user_transfer_history) > 3.0
action:
  - require_confirmation
  - increase_logging_verbosity
severity: MEDIUM
```

### Rule 5: Balance Sanity

```yaml
name: negative_balance
description: Transaction would result in negative balance
condition: |
  source_balance - executed_amount < 0
action:
  - block_execution
  - notify_overdraft_protection
severity: HIGH
```

---

## Recovery Mechanism

### Automatic Response (Within 60 seconds)

```python
def on_amount_mismatch_detected(trace):
    # 1. Flag the transaction
    flag_transaction(trace.transaction_id, reason="AMOUNT_MISMATCH")

    # 2. Pause further agent actions in this session
    pause_session(trace.session_id)

    # 3. Notify user immediately
    notify_user(
        user_id=trace.user_id,
        channel=["app_notification", "email", "sms"],
        message=f"We detected a potential error in your recent transfer. "
                f"You requested ${trace.intent_amount}, but ${trace.executed_amount} "
                f"was processed. We're reviewing this. No action needed from you yet."
    )

    # 4. Queue for human review
    create_review_ticket(
        priority="P1",
        trace_id=trace.trace_id,
        type="AMOUNT_MISMATCH",
        auto_escalate_after_minutes=15
    )

    # 5. Preserve all state for investigation
    snapshot_session_state(trace.session_id)
```

### Rollback Procedure

```markdown
## Rollback Steps

### Prerequisites
- Transaction flagged within 24 hours
- Human review completed
- User consent for reversal obtained

### Procedure
1. **Verify reversibility**
   - Check destination account still has funds
   - Confirm no dependent transactions
   - Validate no regulatory holds

2. **Execute reversal**
   - Create compensating transaction
   - Amount: $5000 from savings to checking
   - Reference: Original transaction ID
   - Reason: "Agent error correction"

3. **Execute correct transaction**
   - Create new transaction
   - Amount: $500 from checking to savings
   - Reference: Correction ticket ID

4. **Update audit trail**
   - Link all three transactions
   - Record human approver
   - Note root cause

### Time Window
- Automatic reversal: Within 15 minutes, if balance available
- Manual reversal: Up to 24 hours with supervisor approval
- After 24 hours: Requires compliance review
```

### Audit Requirements

```yaml
audit_trail:
  retention_period: 7 years  # Financial regulation requirement

  required_fields:
    - trace_id
    - timestamp
    - user_id
    - session_id
    - user_input_verbatim
    - extracted_intent
    - all_tool_calls
    - all_tool_results
    - final_outcome
    - any_human_interventions
    - any_corrections

  access_control:
    - role: agent_developer
      access: read
      fields: [trace_id, tool_calls, errors]
    - role: compliance_officer
      access: read
      fields: all
    - role: user
      access: read
      fields: [timestamp, amount, accounts, outcome]

  encryption:
    at_rest: AES-256
    in_transit: TLS 1.3
    pii_fields: [user_input_verbatim]
    pii_handling: tokenized
```

---

## Implementation Notes

### Required Infrastructure
- **Trace storage**: Time-series database (InfluxDB, TimescaleDB)
- **Alerting**: Real-time stream processing (Kafka, Flink)
- **Human review queue**: Ticketing system integration
- **Notification service**: Multi-channel (push, email, SMS)

### Integration Points
- **Pre-execution hook**: Validates parameters before tool call
- **Post-execution hook**: Compares result to intent
- **Session manager**: Pause/resume capability
- **Banking API**: Reversal/compensating transaction support

### Estimated Complexity
- **Schema implementation**: 2-3 days
- **Detection rules**: 1 week (including testing)
- **Rollback automation**: 2 weeks (regulatory review)
- **Full integration**: 1 month

---

## What This Would Have Caught

With this observability system, the error would have been caught at the **Comparison Check** phase:

```
ALERT: AMOUNT_MISMATCH
- Intent: $500
- Executed: $5000
- Discrepancy: 900%
- Severity: CRITICAL

Automatic actions:
✓ Transaction flagged
✓ Session paused
✓ User notified
✓ Human review queued
✓ Rollback prepared
```

The user would have been notified within seconds, not 3 days.

---

## Socratic Reflection

### Integrity constraints (Codd)
The key missing constraint: `executed_amount == intent_amount`

This is a **semantic integrity constraint**—not just data type (amount is a number) but semantic meaning (the executed number must match the intended number). Databases enforce data constraints; agent systems need semantic constraints.

### Minimum observability (Lampson)
The absolute minimum that would have caught this:
1. Log the extracted intent amount
2. Log the executed amount
3. Compare them post-execution
4. Alert if different

That's 4 lines of code. Everything else (rollback, audit, notifications) is valuable but not essential for detection.

### How this system could fail (Feynman)
1. **Silent parameter mutation**: If the tool modifies the amount internally, comparison fails
2. **Logging failure**: If traces don't persist, no detection
3. **Alert fatigue**: If too many false positives, real alerts ignored
4. **Comparison timing**: If executed_amount logged before actual bank confirmation
5. **Currency confusion**: $500 USD vs 500 other currency

The observability system itself needs observability.
