# Stage 01 — Process Discovery

## Purpose

Identify and qualify processes that are strong candidates for AI agent automation. Not every process should be automated — this stage establishes a structured qualification lens to prioritize high-value, low-risk opportunities before investing in design or build.

## Key Activities

1. **Process inventory** — Map existing processes within the target business unit or function
2. **Candidate qualification** — Evaluate each process against the qualification criteria below
3. **Opportunity sizing** — Estimate potential time savings, error reduction, and business impact
4. **Prioritization** — Rank qualified candidates by value vs. complexity
5. **Stakeholder alignment** — Confirm that business owners agree on the priority candidate before proceeding

## Qualification Criteria

A process qualifies as an agent candidate if it meets 3 or more of the following criteria:

| Criterion | Description |
|---|---|
| **Repetitive** | The process follows a consistent, recurring pattern |
| **Rule-based** | The process has clear decision logic that can be defined |
| **Data available** | The required data inputs exist and are accessible |
| **High volume** | The process occurs frequently enough to justify automation |
| **Time-intensive** | The manual process consumes significant human time |
| **Error-prone** | The manual process has a measurable error or inconsistency rate |
| **Low risk tolerance** | Errors have limited business, legal, or safety consequences OR strong fallback mechanisms exist |

## Disqualifying Signals

A process is NOT a strong agent candidate if:

- It requires highly subjective human judgment with no clear criteria
- The data it depends on is unavailable, unreliable, or restricted
- Regulatory requirements prohibit automated decision-making for this process
- The volume is too low to justify the investment
- A simpler automation (RPA, workflow tool) would solve the problem more effectively

## Output

**Discovery Canvas** — A completed qualification assessment for each candidate process, including opportunity sizing and priority ranking.

→ See template: [`/templates/discovery-canvas.md`](../templates/discovery-canvas.md)

## Decision Gate

> **Is this process a viable agent candidate?**

| Outcome | Condition | Next Step |
|---|---|---|
| ✅ Pass | Meets 3+ qualification criteria, no disqualifying signals | Proceed to Stage 02 — Requirements |
| ⏸ Defer | Promising but missing data or unclear scope | Revisit in next planning cycle |
| ❌ No | Fails qualification or has disqualifying signals | Remove from backlog or redirect to simpler automation |
