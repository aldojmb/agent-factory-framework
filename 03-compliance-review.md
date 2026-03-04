# Stage 03 — Compliance Review

## Purpose

Validate that the agent can be deployed responsibly, legally, and securely before any build begins. Compliance review is a pre-build gate — not a post-build audit. Discovering compliance blockers after the agent is built is expensive and demoralizing. Discovering them here is cheap.

## Key Activities

1. **Legal review** — Engage legal counsel to assess regulatory, liability, and contractual implications
2. **Data privacy assessment** — Identify what data the agent processes and validate handling against applicable regulations
3. **Security review** — Assess integration security, access controls, and data exposure risks
4. **Stakeholder sign-off** — Obtain formal approval from required stakeholders before build begins
5. **Guardrail definition** — Define what the agent must never do, say, or expose
6. **Compliance documentation** — Record all decisions, approvals, and conditions for audit purposes

## Compliance Checklist Areas

### Legal and Regulatory
- [ ] Legal counsel has reviewed the agent's intended use case
- [ ] Applicable regulations have been identified (industry-specific, regional, etc.)
- [ ] Automated decision-making restrictions have been assessed
- [ ] Liability ownership for agent outputs has been defined

### Data Privacy
- [ ] All data inputs have been classified (public, internal, confidential, restricted)
- [ ] Data residency requirements have been confirmed
- [ ] User consent requirements have been assessed
- [ ] Data retention and deletion policies have been defined

### Security
- [ ] Authentication and access control requirements have been defined
- [ ] API and integration security has been reviewed
- [ ] Logging and audit trail requirements have been specified
- [ ] Sensitive data exposure risks have been assessed and mitigated

### Responsible AI
- [ ] Guardrails have been defined (what the agent must never do or say)
- [ ] Hallucination risk has been assessed for the use case
- [ ] Human escalation paths have been defined and validated
- [ ] Bias and fairness considerations have been reviewed

### Stakeholder Sign-off
- [ ] Business owner has approved scope and risk posture
- [ ] Legal has granted clearance (or conditional clearance with documented conditions)
- [ ] Security / IT has approved integration approach
- [ ] Any additional required approvers have signed off

## Compliance Outcomes

| Outcome | Definition |
|---|---|
| **Full clearance** | All checklist items passed, no conditions |
| **Conditional clearance** | Approved with specific conditions that must be met during build |
| **Blocked** | One or more blockers identified that must be resolved before proceeding |

## Output

**Compliance Checklist** — Completed checklist with documented decisions, approvals, and conditions.

→ See template: [`/templates/compliance-checklist.md`](../templates/compliance-checklist.md)

## Decision Gate

> **Has the agent received compliance clearance and stakeholder approval?**

| Outcome | Condition | Next Step |
|---|---|---|
| ✅ Full clearance | All items passed, all stakeholders signed off | Proceed to Stage 04 — MVP |
| ⚠️ Conditional | Approved with documented conditions | Proceed to Stage 04 with conditions tracked as build requirements |
| ❌ Blocked | One or more blockers unresolved | Resolve blockers before proceeding — do not start build |
