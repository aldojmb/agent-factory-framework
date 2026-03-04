# Use Case Patterns

> This file documents common agent use case patterns that tend to qualify well under the Agent Factory Framework. Each pattern includes the core problem, why it works well for agents, and key design considerations.

---

## Pattern 01 — Document Processing Agent

**Core problem:** High-volume intake, review, or extraction of structured information from documents — contracts, forms, reports, invoices.

**Why it works for agents:** Repetitive, rule-based, data-rich. Humans spend significant time on tasks that follow consistent patterns across large volumes of documents.

**Typical metrics impact:**
- Time saved per task: High (document review often takes 15-60 min manually)
- Accuracy rate: High when documents are structured; lower with unstructured or handwritten input
- Time-to-first-value: Fast (users see value on first document processed)

**Key design considerations:**
- Define confidence thresholds — below X% confidence, escalate to human review
- Handle edge cases explicitly: missing fields, ambiguous language, damaged documents
- Audit trail is critical for regulated industries

**Common industries:** Financial services, legal, healthcare, insurance, logistics

---

## Pattern 02 — Customer or Employee Query Agent

**Core problem:** High volume of repetitive, predictable inquiries that consume human support capacity — FAQs, status checks, policy lookups, process guidance.

**Why it works for agents:** Consistent inputs, well-defined answers, large volume. The manual process (human answering the same questions repeatedly) is inefficient and error-prone.

**Typical metrics impact:**
- Time saved per task: Medium (each query is fast, but volume is high)
- Accuracy rate: High for well-scoped domains; degrades with domain drift
- Time-to-first-value: Very fast (users get answers immediately vs. waiting for human)

**Key design considerations:**
- Scope the domain tightly — out-of-scope queries must escalate cleanly
- Define escalation triggers: sensitive topics, complex cases, explicit human requests
- Monitor for domain drift — user questions evolve and the agent must keep up

**Common industries:** Any — customer service, HR, IT helpdesk, financial services

---

## Pattern 03 — Workflow Orchestration Agent

**Core problem:** Complex multi-step processes that require coordinating across systems, data sources, and teams — onboarding, approvals, fulfillment, reporting.

**Why it works for agents:** High coordination cost, many handoffs, frequent delays caused by waiting for human action. Agents can orchestrate steps, trigger actions, and track status autonomously.

**Typical metrics impact:**
- Time saved per task: Very high (multi-hour or multi-day processes compressed significantly)
- Accuracy rate: High for well-defined workflows; requires careful edge case handling
- Time-to-first-value: Moderate (setup is more complex; payoff is large)

**Key design considerations:**
- Map the full workflow before designing the agent — undocumented steps cause failures
- Human-in-the-loop gates are essential for high-stakes decisions within the workflow
- Failure recovery logic is critical — what happens when one step in the chain fails?

**Common industries:** Operations, finance, HR, supply chain, healthcare

---

## Pattern 04 — Research and Synthesis Agent

**Core problem:** Knowledge workers spend significant time gathering, reading, and synthesizing information from multiple sources — competitive research, market analysis, policy review, due diligence.

**Why it works for agents:** Information retrieval and synthesis is time-intensive, repetitive in structure, and well-suited to RAG-based architectures.

**Typical metrics impact:**
- Time saved per task: High (research tasks that take hours can be reduced to minutes)
- Accuracy rate: Moderate — depends heavily on source quality and retrieval design
- Time-to-first-value: Fast for well-scoped queries

**Key design considerations:**
- Source quality and currency matter enormously — garbage in, garbage out
- Hallucination risk is higher for open-ended synthesis tasks — guardrails and citation requirements are essential
- Users must be able to verify sources easily

**Common industries:** Consulting, legal, financial services, pharma, media

---

## Pattern 05 — Data Entry and Enrichment Agent

**Core problem:** Manual data entry, validation, or enrichment tasks that are repetitive, time-consuming, and error-prone.

**Why it works for agents:** Highly repetitive, rule-based, and measurable. Error reduction is often as valuable as time savings.

**Typical metrics impact:**
- Time saved per task: High
- Accuracy rate: Very high for structured inputs
- Time-to-first-value: Fast

**Key design considerations:**
- Define validation rules explicitly — the agent needs clear criteria for what constitutes correct data
- Edge case handling for incomplete or ambiguous inputs
- Integration with source and destination systems must be robust

**Common industries:** Finance, operations, healthcare, retail, logistics

---

## Anti-Patterns — Processes That Tend Not to Qualify

| Anti-pattern | Why it fails |
|---|---|
| Creative judgment tasks | No clear criteria for correct output |
| High-stakes single decisions | Risk too high for autonomous execution without deep human oversight |
| Processes with no data | Agents need data — if it doesn't exist, the agent can't work |
| Low-volume, one-off tasks | Automation overhead exceeds the savings |
| Highly regulated decisions requiring human accountability | Legal or regulatory requirements mandate human decision-maker |
