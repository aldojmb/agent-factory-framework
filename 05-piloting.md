# Stage 05 — Piloting

## Purpose

Measure real-world agent performance with real users before committing to scaled rollout. The pilot answers one question: does this agent deliver measurable value in production conditions? Results are captured in a Pilot Scorecard and evaluated against defined rollout thresholds.

## Key Activities

1. **Pilot design** — Define the pilot user group, timeframe, and measurement plan
2. **User onboarding** — Enable pilot users with training, documentation, and support
3. **Baseline measurement** — Capture pre-pilot metrics for the manual process being replaced
4. **Agent monitoring** — Track performance metrics continuously throughout the pilot
5. **User feedback collection** — Gather qualitative feedback from pilot users at mid-point and end
6. **Scorecard completion** — Compile all metrics and feedback into the Pilot Scorecard
7. **Rollout decision** — Evaluate scorecard results against thresholds and make go/no-go decision

## Pilot Design Parameters

| Parameter | Recommendation |
|---|---|
| **User group size** | Minimum 10 users for meaningful signal; larger for high-volume processes |
| **Pilot duration** | 2-4 weeks minimum; long enough to capture real usage patterns |
| **Support model** | Dedicated point of contact for pilot users during the pilot period |
| **Feedback cadence** | Mid-pilot check-in + end-of-pilot survey |

## Core Pilot Metrics

The pilot is evaluated against three core metrics:

### 1. Time-to-First-Value (TTFV)
- **Definition:** Time from user onboarding to first successful agent interaction
- **Why it matters:** Measures adoption friction and deployment effectiveness
- **How to measure:** Track timestamp of onboarding completion vs. first successful task completion per user
- **Rollout threshold:** Define target during Requirements stage based on use case

### 2. Accuracy Rate
- **Definition:** Percentage of agent outputs that are correct or accepted by the user without revision
- **Why it matters:** Measures agent reliability and trustworthiness
- **How to measure:** Sample or log agent outputs and track acceptance vs. revision rate
- **Rollout threshold:** ≥ 85% recommended as minimum baseline

### 3. Time Saved per Task
- **Definition:** Average time reduction per task compared to the manual process baseline
- **Why it matters:** Measures operational impact and return on investment
- **How to measure:** Compare average task completion time (agent) vs. baseline (manual)
- **Rollout threshold:** Define target during Requirements stage based on business case

## Rollout Thresholds

Rollout thresholds must be defined before the pilot begins — not after results come in. Defining thresholds post-hoc introduces bias and undermines the integrity of the decision.

| Metric | Pre-defined Threshold | Pilot Result | Pass / Fail |
|---|---|---|---|
| Time-to-First-Value | [Define before pilot] | [Record result] | |
| Accuracy Rate | [Define before pilot] | [Record result] | |
| Time Saved per Task | [Define before pilot] | [Record result] | |

## Output

**Pilot Scorecard** — Completed measurement of all three core metrics, qualitative feedback summary, and rollout recommendation.

→ See template: [`/templates/pilot-scorecard.md`](../templates/pilot-scorecard.md)

## Decision Gate

> **Did the pilot meet rollout thresholds on all three metrics?**

| Outcome | Condition | Next Step |
|---|---|---|
| ✅ Pass | All three metrics met or exceeded thresholds | Proceed to Stage 06 — Scaled Rollout |
| ⏳ Extend | Two of three metrics met; one metric close to threshold | Extend pilot by 2 weeks with targeted improvement |
| 🔄 Redesign | One or more metrics significantly below threshold | Return to MVP stage with specific improvements |
| ❌ Stop | Agent does not deliver measurable value | Reassess use case viability |
