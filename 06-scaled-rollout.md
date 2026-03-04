# Stage 06 — Scaled Rollout

## Purpose

Deploy the agent at production scale with governance, monitoring, and continuous improvement built in. Scaled rollout is not just deployment — it is the transition from a validated pilot to a sustained operating model where the agent becomes part of how work gets done.

## Key Activities

1. **Rollout planning** — Define phasing, target user groups, and timeline for full deployment
2. **Change management** — Prepare the organization for the transition from manual process to agent-assisted workflow
3. **User enablement** — Train all users, create documentation, and establish support channels
4. **Production deployment** — Deploy the agent to the full user population in phases
5. **Monitoring setup** — Establish dashboards, alerts, and review cadences for ongoing performance tracking
6. **Feedback loop activation** — Create structured mechanisms to capture user feedback and route it to product improvement
7. **Post-launch review** — Conduct a 30-day post-launch review to assess production performance vs. pilot results

## Rollout Phasing

Phased rollout reduces risk and allows the team to address issues before they affect the full user population.

| Phase | Scope | Duration | Success Condition |
|---|---|---|---|
| **Phase 1 — Early adopters** | 10-20% of target users | 1-2 weeks | Metrics stable, no critical issues |
| **Phase 2 — Broad rollout** | 50-80% of target users | 2-3 weeks | Metrics sustained from Phase 1 |
| **Phase 3 — Full deployment** | 100% of target users | Ongoing | Production metrics meet pilot thresholds |

## Change Management Principles

Agents that deliver strong pilot results often fail at scale due to poor change management. Key principles:

- **Communicate early and often** — users should understand why the agent is being introduced and what changes for them
- **Identify champions** — power users from the pilot become internal advocates during rollout
- **Address resistance directly** — acknowledge concerns about job impact, trust, and accuracy openly
- **Provide easy escalation paths** — users must feel confident they can override or escalate the agent at any time

## Monitoring and Governance

Production monitoring covers three layers:

### Performance Monitoring
- Track the three core metrics continuously: Time-to-First-Value, Accuracy Rate, Time Saved per Task
- Set alerting thresholds for degradation (e.g., accuracy drops below 80%)
- Review metrics monthly and after any model or integration update

### Operational Monitoring
- Monitor escalation rate — a spike signals the agent is encountering cases it cannot handle
- Monitor error rate and latency
- Track usage adoption rate — are users actually using the agent or reverting to manual?

### Governance and Compliance
- Review compliance conditions from Stage 03 to confirm they are being met in production
- Conduct quarterly responsible AI review
- Maintain audit log of agent decisions and escalations per compliance requirements

## Continuous Improvement Loop

Scaled rollout is not the end of the process — it is the beginning of the improvement cycle.

```
Production Monitoring → User Feedback → Issue Triage → Prioritized Improvements → Updated Agent → Re-validation
```

Improvement decisions should be driven by:
1. Metric degradation signals from monitoring
2. Structured user feedback (surveys, support tickets, usage patterns)
3. New use cases identified by users that extend the agent's value

## Output

**Rollout Plan** — Phasing schedule, change management plan, monitoring setup, and 30-day post-launch review report.

## Decision Gate

> **Is production performance sustained?**

This is an ongoing gate reviewed monthly.

| Signal | Response |
|---|---|
| All metrics green | Continue and identify expansion opportunities |
| One metric yellow | Investigate root cause within 2 weeks |
| One metric red | Trigger improvement sprint immediately |
| Critical failure | Escalate, consider temporary rollback, engage compliance if required |
