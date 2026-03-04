# Stage 04 — MVP

## Purpose

Build the minimum viable agent and validate core behavior against defined acceptance criteria. The MVP is not a prototype or a demo — it is a functional agent scoped to the highest-priority use case, tested in a controlled environment, and evaluated against measurable criteria before it touches real users.

## Key Activities

1. **Scope confirmation** — Confirm MVP scope is the minimum required to validate core agent behavior
2. **Agent build** — Engineering builds the agent using the agreed architecture, integrations, and guardrails from the requirements and compliance stages
3. **Internal testing** — QA and product team test agent behavior against all acceptance criteria
4. **Iteration** — Address gaps identified during testing before proceeding
5. **Acceptance review** — Product owner and key stakeholders review results against acceptance criteria and make a go/no-go decision for piloting

## MVP Scoping Principles

A well-scoped MVP:

- Covers the single most important user workflow end-to-end
- Includes all required guardrails and escalation paths from day one
- Excludes nice-to-have features, edge cases, and secondary workflows
- Is testable against the acceptance criteria defined in the Requirements stage
- Can be built and validated within a fixed, short timeframe (2-4 weeks recommended)

## Acceptance Criteria Structure

Each acceptance criterion follows this format:

> **Given** [context or precondition]  
> **When** [user action or trigger]  
> **Then** [expected agent behavior or output]  
> **And** [any additional conditions]

Example:
> **Given** a user submits a request within the agent's defined scope  
> **When** the agent processes the request  
> **Then** the agent returns a correct, complete response within the defined latency threshold  
> **And** no sensitive data is exposed in the response

## Testing Approach

| Test Type | Purpose |
|---|---|
| **Happy path testing** | Validate expected behavior for standard inputs |
| **Edge case testing** | Validate behavior for unusual but valid inputs |
| **Adversarial testing** | Validate guardrails against inputs designed to bypass them |
| **Integration testing** | Validate that all data sources and APIs respond correctly |
| **Escalation testing** | Validate that fallback and escalation logic triggers correctly |

## Output

**Accepted MVP** — An agent that has passed all acceptance criteria, with test results documented.

→ See template: [`/templates/mvp-acceptance-criteria.md`](../templates/mvp-acceptance-criteria.md)

## Decision Gate

> **Does the MVP meet all acceptance criteria?**

| Outcome | Condition | Next Step |
|---|---|---|
| ✅ Pass | All acceptance criteria met | Proceed to Stage 05 — Piloting |
| 🔄 Iterate | Most criteria met, specific gaps identified | Fix gaps and re-test before proceeding |
| 📉 Descope | Core behavior unvalidated due to scope or technical blockers | Return to requirements to rescope |
| ❌ Stop | Fundamental technical or compliance blocker discovered | Escalate and reassess viability |
