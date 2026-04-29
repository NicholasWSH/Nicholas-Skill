---
name: user-story
description: Write user stories with clear acceptance criteria. Use when defining requirements in a PRD or breaking down epics.
type: component
---

## Purpose

Standardize user story writing so every story is clear, testable, and scoped appropriately. A well-written story removes ambiguity for both design and engineering.

## Format

```markdown
**Story: [One-line summary]**

As a **[specific persona]**,
I want to **[specific action]**,
so that **[meaningful outcome]**.

**Acceptance Criteria:**
- [ ] [Condition that must be met — specific, testable]
- [ ] [Another condition]
- [ ] [Edge case]

**Notes:** [Optional — design references, technical hints, open questions]
```

## What Makes a Good Story

**Good persona:** "New user on their first login" (specific, contextual)
**Bad persona:** "User" (too vague)

**Good action:** "See a guided checklist of 3 setup steps" (concrete)
**Bad action:** "Have better onboarding" (ambiguous, unmeasurable)

**Good outcome:** "So I know what to do first and don't leave confused" (real motivation)
**Bad outcome:** "So the product is better" (empty)

## Acceptance Criteria Checklist

Each criterion should be:
- **Specific:** Not "works well" but "checklist shows 3 steps: A, B, C"
- **Testable:** Someone else can verify it without asking you
- **Includes edge cases:** What if the user skips a step? What if they log out mid-flow?

## Example

```markdown
**Story: Display onboarding checklist on first login**

As a new user signing up for the first time,
I want to see a guided setup checklist when I log in,
so that I know exactly what to do to get started.

**Acceptance Criteria:**
- [ ] Checklist modal appears immediately after first login
- [ ] Shows 3 steps: "Create project", "Invite teammate", "Complete task"
- [ ] Each step has a brief description (one line)
- [ ] Modal is dismissible via close button or clicking outside
- [ ] If dismissed, checklist does not reappear on subsequent logins
- [ ] If user logs out mid-checklist and logs back in, progress is preserved
```

## Common Mistakes

- **Too big:** "Build onboarding system" — one story shouldn't span multiple sprints
- **Too technical:** "Create API endpoint for checklist state" — stories describe user value, not implementation
- **No acceptance criteria:** "Add checklist" — how does anyone know when it's done?
- **Criteria that can't be tested:** "Checklist is intuitive" — subjective, not verifiable
