# [App Name] — Product Spec

> **Status**: Draft | **Author**: [author] | **Date**: [YYYY-MM-DD] | **Version**: 1.0

---

## One-Liner

> [One sentence written as a press release opening: what it does, for whom, and the core benefit. E.g. "Habit Tracker helps busy professionals build daily habits by making streaks visible and satisfying."]

---

## Problem

**Who has this problem**: [specific user type]

**The problem**: [Describe the problem from the user's perspective, not the solution. What breaks, fails, or frustrates them today?]

**Why now**: [Why is this worth solving now? What changed?]

**What they do today instead**: [Current workaround and why it falls short]

---

## Users & Personas

### [Persona Name]
- **Who**: [age, role, context — 1–2 sentences]
- **Job to be done**: When [situation], I want to [action], so I can [outcome]
- **Goals**: [bullet list of what they're trying to achieve]
- **Frustrations**: [bullet list of what currently fails them]
- **Tech comfort**: [low / medium / high]

<!-- Add a second persona only if the app genuinely has two distinct user types -->

---

## User Stories

| ID | As a… | I want to… | So that… | Priority |
|----|-------|-----------|----------|----------|
| US-01 | [persona] | [action] | [outcome] | must |
| US-02 | [persona] | [action] | [outcome] | must |
| US-03 | [persona] | [action] | [outcome] | should |
| US-04 | [persona] | [action] | [outcome] | could |

**Priority key**: `must` = launch blocker · `should` = important but shippable without · `could` = nice to have

---

## Success Metrics

Define what good looks like numerically. Set targets before building, not after.

| Metric | Target | Measurement method |
|--------|--------|-------------------|
| [e.g. 7-day retention] | [e.g. ≥ 30%] | [e.g. cohort analysis in analytics] |
| [e.g. core action completion rate] | [e.g. ≥ 60% of new users in first session] | [e.g. funnel event tracking] |
| [e.g. task completion time] | [e.g. ≤ 30s for primary action] | [e.g. session recording sample] |

**North star metric**: [The single number that best represents value delivered to users]

---

## Non-Goals

Things this product explicitly does NOT do in v1. Prevents scope creep.

- [Feature or capability — and briefly why it's excluded]
- [Feature or capability — and briefly why it's excluded]
- [Feature or capability — and briefly why it's excluded]

---

## Assumptions

Explicit assumptions that, if wrong, would change the direction.

- [Assumption 1] → *Risk if wrong*: [consequence]
- [Assumption 2] → *Risk if wrong*: [consequence]

---

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| [e.g. Low engagement after first week] | Medium | High | [e.g. streak notifications, onboarding flow] |
| [e.g. Core action too complex for mobile] | Low | High | [e.g. test prototype with 5 users before full build] |
| [e.g. Auth integration delays] | Low | Medium | [e.g. start with email/password, add social later] |

---

## Dependencies

- [External service, team, or decision this depends on]
- [e.g. "Requires design sign-off on onboarding flow before US-03 can be built"]

---

## Timeline

| Milestone | What's included | Target date |
|-----------|----------------|-------------|
| Alpha | [must-have stories only] | [TBD] |
| Beta | [must + key should stories] | [TBD] |
| v1 Launch | [full scope above] | [TBD] |
