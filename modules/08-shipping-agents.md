# Module 8: Shipping Agents

**Duration: 45 minutes**

---

## The Core Question

> "What does production-readiness mean for agents, and how do you achieve it?"

---

## Production Readiness: The Checklist

### Traditional Software

Production-ready means:
- Tests pass
- Deployment automated
- Monitoring in place
- Runbook documented
- Rollback possible

### Agent Systems

All the above, plus:
- **Behavioral boundaries** defined
- **Human escalation** paths clear
- **Cost controls** enforced
- **Audit trails** complete
- **Fallback tiers** tested

---

## The Production Readiness Checklist

### 1. Behavioral Boundaries

| Boundary | Question | Evidence |
|----------|----------|----------|
| **Scope** | What can the agent do? | Explicit tool list, action whitelist |
| **Limits** | What can't it do? | NEVER statements, denylists |
| **Thresholds** | When does it escalate? | $ amounts, risk scores |
| **Timeouts** | How long before failure? | Per-action and total |

### 2. Human Escalation

| Trigger | Path | SLA |
|---------|------|-----|
| Low confidence | Async review queue | 24 hours |
| High-risk action | Sync approval | < 5 minutes |
| Repeated failures | Alert + disable | Immediate |
| Unknown domain | Polite refusal | Instant |

### 3. Cost Controls

| Control | Mechanism |
|---------|-----------|
| Token limits | Per-request cap |
| Rate limits | Requests per minute |
| Budget alerts | Daily/monthly thresholds |
| Expensive model gates | Approval for GPT-4 when GPT-3.5 suffices |

### 4. Audit Trails

| What to Log | Why |
|-------------|-----|
| Full prompt | Reproduce behavior |
| Model + params | Version tracking |
| Tool calls + results | Action audit |
| Human approvals | Compliance |
| Final output | User experience |

### 5. Fallback Tiers

| Tier | Trigger | Response |
|------|---------|----------|
| Primary (full capability) | Default | Full agent response |
| Secondary (reduced) | Primary timeout/failure | Simpler model, fewer tools |
| Tertiary (static) | All agents fail | Canned responses |
| Quaternary (human) | Nothing matches | Escalate to support |

---

## The Deployment Pipeline

```
Development → Staging → Canary → Production
                          ↓
                   [10% traffic]
                          ↓
               [Monitor for 24h]
                          ↓
                 [If metrics OK]
                          ↓
                   Full rollout
```

### What to Monitor in Canary

| Metric | Threshold | Action if Exceeded |
|--------|-----------|-------------------|
| Error rate | > 5% | Rollback |
| Latency p99 | > 10s | Investigate |
| Token cost | > 120% baseline | Alert |
| Human escalations | > 15% | Pause rollout |
| User satisfaction | < 4.0/5 | Investigate |

---

## The Runbook

Every production agent needs a runbook:

```markdown
# Agent: Customer Service Bot

## Overview
- Purpose: Handle order inquiries and simple refunds
- Scope: Orders, shipping, refunds < $100
- Traffic: ~1000 requests/day

## Architecture
- Model: GPT-4-turbo (primary), GPT-3.5-turbo (fallback)
- Tools: order_lookup, tracking_status, refund_initiate
- Orchestration: LangGraph
- Observability: LangSmith + Datadog

## Normal Operation
- Latency: p50 = 2s, p99 = 8s
- Success rate: > 95%
- Human escalation: < 10%

## Alerts

### High Error Rate
- Threshold: > 5% errors in 5 minutes
- Action: Check model API status, check tool availability

### High Latency
- Threshold: p99 > 15s
- Action: Check model queue depth, consider fallback

### Cost Spike
- Threshold: > 150% daily budget
- Action: Enable cheaper model tier, investigate cause

## Incident Response

### Agent Producing Wrong Outputs
1. Enable human review for all outputs
2. Check recent prompt changes
3. Check model version
4. Roll back if needed

### Agent Refusing Valid Requests
1. Check rate limits
2. Check safety filter false positives
3. Adjust sensitivity if appropriate

### Complete Agent Failure
1. Enable static fallback responses
2. Activate human support queue
3. Investigate root cause
4. Post-mortem required
```

---

## The Go-Live Checklist

**Before shipping to production:**

### Code & Config
- [ ] All tests pass (unit, integration, behavioral)
- [ ] Prompts reviewed by second person
- [ ] Tool permissions are minimal (principle of least privilege)
- [ ] Secrets are in secret manager (not in code)

### Observability
- [ ] Traces are flowing to observability platform
- [ ] Dashboards show key metrics
- [ ] Alerts are configured and tested
- [ ] Log retention meets compliance requirements

### Safety
- [ ] Safety filters are enabled and tested
- [ ] PII detection is active
- [ ] Rate limits are configured
- [ ] Cost limits are set

### Human Loop
- [ ] Escalation paths are documented
- [ ] Support team is trained
- [ ] Escalation queue is monitored
- [ ] After-hours coverage is defined

### Fallback
- [ ] Fallback tiers are implemented
- [ ] Fallback has been tested under failure
- [ ] Static responses are appropriate
- [ ] Graceful degradation is verified

### Documentation
- [ ] Runbook is complete
- [ ] Architecture diagram exists
- [ ] On-call knows who to contact
- [ ] User documentation is ready

---

## The Post-Launch Discipline

### Week 1: Intensive Monitoring

- Check dashboards 3x daily
- Review all escalations
- Look for pattern in failures
- Adjust thresholds as needed

### Week 2-4: Stabilization

- Reduce monitoring to 1x daily
- Address recurring issues
- Tune prompts based on real data
- Expand scope if stable

### Month 2+: Steady State

- Weekly metric reviews
- Monthly prompt audits
- Quarterly cost analysis
- Annual architecture review

---

## Common Pitfalls

### 1. Shipping Without Fallback

**Problem**: Primary agent fails, nothing catches it.

**Solution**: Always have at least static responses.

### 2. Trusting Agent Output

**Problem**: Directly returning agent output to users.

**Solution**: Always validate format, check for PII, gate actions.

### 3. Ignoring Cost

**Problem**: Agent works great, costs $10,000/day.

**Solution**: Cost monitoring from day one. Budget alerts.

### 4. No Rollback Plan

**Problem**: New version has issues, can't revert.

**Solution**: Version prompts. Keep previous deployment available.

### 5. Under-Specifying Scope

**Problem**: Agent handles things it shouldn't.

**Solution**: Explicit scope definition. Test with out-of-scope requests.

---

## The Maturity Model

| Level | Characteristics | Risk |
|-------|-----------------|------|
| **1. Prototype** | Works sometimes, no monitoring | Very high |
| **2. Demo** | Works reliably in demos, basic logging | High |
| **3. Pilot** | Small user group, manual monitoring | Medium |
| **4. Production** | Full checklist, automated monitoring | Managed |
| **5. Enterprise** | Multi-agent, compliance, audit-ready | Low |

**Most agents are at Level 2. Level 4 is the minimum for production.**

---

## Key Takeaways

1. **Production readiness = traditional + agent-specific concerns**
2. **Behavioral boundaries**: Define scope, limits, thresholds
3. **Fallback is required**: Not optional
4. **Monitoring is continuous**: Especially early
5. **Runbooks save lives**: When 3am incidents happen

---

## Course Conclusion

You've completed Agents 101.

**What you now understand:**
1. The four primitives and their evolution
2. Where scarcity (and value) concentrates
3. What an agent is, formally
4. Why observability is the competitive layer
5. What open problems remain
6. How to build reliable agents
7. How to ship agents safely

**What comes next:**
- Apply these patterns to real systems
- Contribute to solving open problems
- Stay current as the field evolves
- Teach others what you've learned

---

## Final Dialogue

**Socrates**: We've covered much ground. What's the one thing to remember?

**Feynman**: That we don't fully understand agents yet. Honesty about that is the beginning of real progress.

**Meadows**: That observability is leverage. Change what information flows, and you change the system.

**Codd**: That we need constraints. Without integrity guarantees, we're building on sand.

**Lamport**: That distribution is hard. Multi-agent systems will be harder.

**Liskov**: That substitutability matters. Build for change.

**Dijkstra**: That simplicity is virtue. When in doubt, simplify.

**Socrates**: And you, reader?

**You**: That agents are powerful but imperfect. My job is to build systems that work reliably despite imperfection—and to know where the edges are.

**Socrates**: Then you are ready.

---

## Next Steps

1. **[Complete the Assessment](../assessments/mastery-rubric.md)** — Verify your understanding
2. **[Apply to deep-agent-boilerplate](../../deep-agent-boilerplate)** — Build something real
3. **Share what you've learned** — Teaching deepens understanding

---

*"The model isn't done. But it's teachable, validated, and honest about its gaps. That's how we learn."*
