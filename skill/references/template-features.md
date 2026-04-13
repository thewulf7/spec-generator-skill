# [App Name] — Feature & User Spec

> **Status**: Draft | **Author**: [author] | **Date**: [YYYY-MM-DD] | **Version**: 1.0

One section per user story from the product spec. Features are ordered by priority (must → should → could).

---

## US-01 · [Feature Name]

**Job to be done**: When [situation/trigger], I want to [action], so I can [outcome].

**Entry points**: [How does the user reach this feature? e.g. "Home screen → + button", "Deep link", "Onboarding step 2"]

**Exit points**: [Where do they go when done? e.g. "Returns to list view", "Proceeds to next onboarding step"]

### User Flow

**Happy path**:
1. User [does X]
2. System [responds with Y]
3. User sees [Z] and [does next action]

**Error path — [specific error scenario]**:
1. User [does X]
2. System detects [invalid condition]
3. User sees [specific error message] with [recovery action]

**Edge cases**:
- [Scenario]: [Expected behavior]
- [Scenario]: [Expected behavior]

### Acceptance Criteria

- [ ] [Specific, testable criterion — written so a QA engineer can verify it without asking questions]
- [ ] [Specific, testable criterion]
- [ ] [Specific, testable criterion]
- [ ] Error states are handled: [list the error states]
- [ ] Loading state is shown while [async operation]

### Screens & States

**[Screen Name]** (`/route`)

| State | What the user sees |
|-------|--------------------|
| Default | [description] |
| Loading | [e.g. skeleton loader, spinner] |
| Empty | [e.g. "No items yet" with CTA] |
| Error | [e.g. toast with retry button] |
| [Feature-specific state] | [description] |

### Analytics Events

Instrument these events before shipping. Required for measuring success metrics.

| Event name | Trigger | Properties |
|-----------|---------|-----------|
| `[feature]_started` | User enters this flow | `user_id`, `source` |
| `[feature]_completed` | User completes the action | `user_id`, `duration_ms` |
| `[feature]_abandoned` | User exits without completing | `user_id`, `last_step` |
| `[feature]_error` | Error state shown | `user_id`, `error_type` |

### Permissions

| Role | Can access | Can edit | Can delete |
|------|-----------|---------|-----------|
| Owner | ✓ | ✓ | ✓ |
| [Other role if applicable] | ✓ | — | — |

### Accessibility (WCAG 2.1 AA)

- All interactive elements reachable by keyboard tab order
- All images and icons have `alt` text or `aria-label`
- Color is not the only way information is conveyed (also use icon or text)
- Minimum touch target size: 44×44px on mobile
- [Any feature-specific accessibility requirement]

---

<!-- Repeat the section above for each user story -->

---

## US-02 · [Feature Name]

[Same structure as above]

---

## Screens Index

Full list of all screens for reference during implementation.

| Screen | Route | Auth required | Primary user story |
|--------|-------|--------------|-------------------|
| [Name] | /route | yes / no | US-0X |

---

## Definition of Done

A feature is shippable when all of the following are true:

- [ ] All acceptance criteria pass
- [ ] All analytics events fire correctly (verified in test environment)
- [ ] All error states tested manually
- [ ] Accessibility: keyboard navigation works, screen reader labels present
- [ ] No console errors or warnings
- [ ] Code reviewed
- [ ] Tested on mobile viewport (375px) and desktop (1280px)
