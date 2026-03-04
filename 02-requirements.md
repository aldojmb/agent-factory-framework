# Stage 02 — Requirements

## Purpose

Define precisely what the agent must do, what data and integrations it needs, how it should behave when things go wrong, and how success will be measured. Requirements are the foundation for everything that follows — ambiguous requirements produce unreliable agents.

## Key Activities

1. **User and stakeholder interviews** — Understand the process from the perspective of the people who perform it today
2. **Workflow mapping** — Document the current-state process step by step, including decision points and exceptions
3. **Agent behavior definition** — Specify what the agent does at each step, including fallback and escalation logic
4. **Integration mapping** — Identify all data sources, APIs, and systems the agent needs to access
5. **Success metric definition** — Set target values for the three core metrics: Time-to-First-Value, Accuracy Rate, and Time Saved per Task
6. **Requirements review** — Confirm completeness and alignment with business owners and engineering leads

## Requirements Sections

A complete requirements spec covers the following:

### 1. Agent Scope
- What is the agent's primary job to be done?
- What is explicitly out of scope?
- Who are the primary users?

### 2. Input / Output Definition
- What inputs does the agent receive? (user prompts, system data, documents, etc.)
- What outputs does the agent produce? (responses, actions, decisions, reports, etc.)
- What format are inputs and outputs expected in?

### 3. Workflow and Decision Logic
- Step-by-step agent workflow
- Decision points and branching logic
- Edge cases and exception handling

### 4. Fallback and Escalation
- Under what conditions does the agent escalate to a human?
- What does the agent say or do when it cannot complete a task?
- How are escalations tracked and routed?

### 5. Data and Integration Requirements
- What data sources does the agent need access to?
- What APIs or systems does it integrate with?
- Are there data sensitivity or access control requirements?

### 6. Success Metrics and Targets

| Metric | Definition | Target |
|---|---|---|
| Time-to-First-Value | Time from user onboarding to first successful agent interaction | Define per use case |
| Accuracy Rate | % of agent outputs correct or accepted without revision | ≥ 85% recommended baseline |
| Time Saved per Task | Average time reduction vs. manual process | Define per use case |

### 7. Constraints
- Technical constraints (platforms, APIs, latency requirements)
- Compliance constraints (data residency, model restrictions, logging requirements)
- Budget and timeline constraints

## Output

**Requirements Spec** — A complete, agreed-upon document covering all sections above.

→ See template: [`/templates/requirements-spec.md`](../templates/requirements-spec.md)

## Decision Gate

> **Are requirements complete, agreed upon, and measurable?**

| Outcome | Condition | Next Step |
|---|---|---|
| ✅ Pass | All sections complete, metrics defined, stakeholders aligned | Proceed to Stage 03 — Compliance Review |
| 🔄 Revise | Gaps identified in scope, metrics, or integration requirements | Return to requirements with specific gaps addressed |
| ❌ Stop | Fundamental disagreement on scope or infeasible requirements | Escalate or remove from backlog |
