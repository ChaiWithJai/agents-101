# Solution: Protocol Gap Analysis

---

## Scoped Sub-Problem

**Full problem**: Universal agent communication protocol (TCP for agents)

**Narrowed focus**: Standardized tool result format with error semantics

**Why this matters**: When a tool fails, agents need to know:
- What failed (error type)
- Why it failed (reason)
- What to do next (recovery hints)
- Whether to retry (idempotency)

Currently, each framework invents its own error format. Agents handle errors inconsistently.

---

## Existing Approaches

| Approach | Proponent | Limitation |
|----------|-----------|------------|
| **OpenAI Function Calling** | OpenAI | Success-only focus; errors are unstructured strings |
| **Anthropic Tool Use** | Anthropic | Similar; tool_result is arbitrary JSON |
| **MCP (Model Context Protocol)** | Anthropic | Defines tool interface, but error semantics underspecified |
| **JSON-RPC 2.0** | JSON-RPC WG | Has error codes, but no agent-specific semantics |
| **OpenAPI 3.0** | OAI | HTTP error codes don't capture agent-relevant context |

**Gap**: None define recovery semantics—what should the agent DO when a tool fails?

---

## Proposed Mechanism

### Name
**Agent Tool Result Protocol (ATRP)**

### Purpose
Standardize tool results with actionable error semantics that agents can interpret consistently.

### Interface

```typescript
interface ToolResult {
  // Core fields (always present)
  success: boolean;
  tool_name: string;
  invocation_id: string;

  // Success case
  data?: any;  // Tool-specific result

  // Failure case
  error?: {
    code: ErrorCode;           // Enumerated error type
    message: string;           // Human-readable description
    recoverable: boolean;      // Can agent retry?
    recovery_hints: RecoveryHint[];  // What to try next
    context?: any;             // Tool-specific error details
  };

  // Metadata (always present)
  metadata: {
    duration_ms: number;       // Execution time
    idempotent: boolean;       // Safe to retry?
    side_effects: SideEffect[]; // What changed?
    cost?: Cost;               // Resource consumption
  };
}

enum ErrorCode {
  // Input errors (agent should reformulate)
  INVALID_PARAMETERS = "E001",
  MISSING_REQUIRED = "E002",
  TYPE_MISMATCH = "E003",

  // Resource errors (agent should wait or skip)
  NOT_FOUND = "E100",
  PERMISSION_DENIED = "E101",
  RATE_LIMITED = "E102",
  QUOTA_EXCEEDED = "E103",

  // Transient errors (agent should retry)
  TIMEOUT = "E200",
  SERVICE_UNAVAILABLE = "E201",
  NETWORK_ERROR = "E202",

  // Permanent errors (agent should not retry)
  NOT_IMPLEMENTED = "E300",
  DEPRECATED = "E301",
  INTERNAL_ERROR = "E302",

  // Semantic errors (agent needs different approach)
  PRECONDITION_FAILED = "E400",
  CONFLICT = "E401",
  INVALID_STATE = "E402"
}

interface RecoveryHint {
  action: "retry" | "reformulate" | "skip" | "escalate" | "use_alternative";
  delay_ms?: number;      // For retry
  suggestion?: string;    // For reformulate
  alternative?: string;   // For use_alternative
  reason: string;         // Why this hint
}

interface SideEffect {
  type: "created" | "modified" | "deleted" | "sent";
  resource: string;       // What was affected
  reversible: boolean;    // Can be undone?
  reversal_tool?: string; // Tool to undo this
}
```

### Implementation

```python
# Tool wrapper that enforces ATRP
def atrp_tool(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        invocation_id = generate_id()
        start_time = time.time()
        side_effects = []

        try:
            result = func(*args, **kwargs, side_effects=side_effects)
            return ToolResult(
                success=True,
                tool_name=func.__name__,
                invocation_id=invocation_id,
                data=result,
                metadata=Metadata(
                    duration_ms=(time.time() - start_time) * 1000,
                    idempotent=getattr(func, 'idempotent', False),
                    side_effects=side_effects
                )
            )
        except InvalidParametersError as e:
            return ToolResult(
                success=False,
                tool_name=func.__name__,
                invocation_id=invocation_id,
                error=Error(
                    code=ErrorCode.INVALID_PARAMETERS,
                    message=str(e),
                    recoverable=True,
                    recovery_hints=[
                        RecoveryHint(
                            action="reformulate",
                            suggestion=e.suggestion,
                            reason="Parameter validation failed"
                        )
                    ]
                ),
                metadata=Metadata(...)
            )
        except RateLimitError as e:
            return ToolResult(
                success=False,
                error=Error(
                    code=ErrorCode.RATE_LIMITED,
                    message=str(e),
                    recoverable=True,
                    recovery_hints=[
                        RecoveryHint(
                            action="retry",
                            delay_ms=e.retry_after * 1000,
                            reason="Rate limit will reset"
                        )
                    ]
                ),
                ...
            )
        # ... other error types
```

### Example

**Scenario**: Agent tries to book a flight, but the API is rate limited.

**Without ATRP**:
```json
{
  "tool_result": "Error: Too many requests"
}
```
Agent response: Unpredictable. Might retry immediately (making it worse), give up, or confuse the user.

**With ATRP**:
```json
{
  "success": false,
  "tool_name": "book_flight",
  "invocation_id": "inv-123",
  "error": {
    "code": "E102",
    "message": "Rate limit exceeded. 10 requests per minute allowed.",
    "recoverable": true,
    "recovery_hints": [
      {
        "action": "retry",
        "delay_ms": 30000,
        "reason": "Rate limit resets in 30 seconds"
      }
    ]
  },
  "metadata": {
    "duration_ms": 150,
    "idempotent": true,
    "side_effects": []
  }
}
```

Agent response: Wait 30 seconds, then retry. Inform user of delay.

---

## Limitations

| Limitation | Reason | Future Direction |
|------------|--------|------------------|
| **Single tool focus** | Protocol is per-tool, not workflow-level | Need transaction protocol for multi-tool sequences |
| **Hint interpretation** | Agent must understand hints; not guaranteed | Could add formal semantics or compile to model-specific guidance |
| **Adoption barrier** | Requires tool authors to implement | Could build adapters for existing tools |
| **Side effect tracking** | Depends on tool honesty | Need verification layer or sandbox |
| **No consensus** | If multiple agents use same tool, no coordination | Separate consensus protocol needed |

---

## Evaluation

### Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Error recovery rate | >80% | % of recoverable errors where agent successfully recovers |
| Retry accuracy | >90% | % of retries that follow delay hints |
| Escalation appropriateness | >85% | % of escalations that were genuinely needed |
| Developer adoption | >50% of new tools | Survey of tool authors after 6 months |

### Test Cases

**1. Happy path**: API returns rate limit error with retry hint
- Input: Rate limited response
- Expected: Agent waits specified delay, retries, succeeds
- Verification: Retry happens at correct time, request succeeds

**2. Edge case**: Multiple hints with conflict
- Input: Error with hints ["retry with delay 30s", "use alternative tool"]
- Expected: Agent chooses one strategy consistently
- Verification: Agent picks one, doesn't try both simultaneously

**3. Failure case**: Tool returns malformed ATRP
- Input: Missing required fields in error response
- Expected: Agent treats as INTERNAL_ERROR, escalates
- Verification: Agent doesn't crash, user informed

---

## Conclusion

ATRP addresses approximately **30%** of the Protocol Gap:
- ✅ Standardized error format
- ✅ Actionable recovery hints
- ✅ Side effect tracking
- ❌ Tool definition format (separate problem)
- ❌ Message passing between agents (separate problem)
- ❌ Workflow transactions (separate problem)
- ❌ Consensus among agents (separate problem)

The remaining **70%** requires:
- Tool definition standard (MCP is working on this)
- Agent message protocol (no clear leader)
- Transaction protocol (active research)
- Consensus protocol (fundamental CS problem)

---

## CMON Connection

| Primitive | Impact |
|-----------|--------|
| **Compute** | Low — protocol doesn't affect processing |
| **Memory** | Medium — side_effects enable state tracking |
| **Networking** | **High** — this IS a networking protocol for tool communication |
| **OS** | Medium — recovery_hints inform orchestration decisions |

ATRP primarily affects the **Networking primitive** — it standardizes how agents communicate with tools, just as TCP standardized how computers communicate with networks.

---

## Socratic Reflection

### Handling failures in uncontrolled components (Lamport)
ATRP can't force tools to comply. Defense:
1. **Adapter layer**: Wrap non-ATRP tools to produce ATRP-compliant responses
2. **Timeout wrapper**: If tool doesn't respond in ATRP format within timeout, generate INTERNAL_ERROR
3. **Fallback**: If parsing fails, treat as unstructured error (backward compatible)

The protocol degrades gracefully—non-compliant tools just lose recovery hints.

### Confidence in correctness (Dijkstra)
**What can be tested**:
- Parser handles all error codes
- Recovery hints are actionable
- Retry delays are respected

**What can't be tested**:
- Agent actually makes good decisions with hints
- Tools provide accurate side effect information
- Hints are semantically correct for the situation

Testing can verify the protocol mechanics, not the quality of information flowing through it.

### Behavioral contract (Liskov)
**The contract**:
- If `success=true`, `data` contains valid tool result
- If `success=false` and `recoverable=true`, at least one `recovery_hint` is actionable
- If `idempotent=true`, retrying has no additional side effects
- `side_effects` accurately reflects world state changes

**Detecting violations**:
- Schema validation catches structural violations
- Runtime assertions catch contract violations (e.g., idempotent=true but balance changed)
- Monitoring catches systematic violations (tools that always lie about recoverability)

Violations are detectable but not preventable—trust is still required.
