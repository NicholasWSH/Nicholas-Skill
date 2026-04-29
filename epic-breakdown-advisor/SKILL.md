---
name: epic-breakdown-advisor
description: Break down an epic into manageable user stories using 9 proven patterns. Use when an epic feels too large to estimate or implement in one sprint.
type: interactive
---

## Purpose

Help PMs split a large epic into a set of small, independently valuable user stories. Uses Richard Lawrence's 9 patterns for splitting stories — each pattern works for a different kind of complexity.

## The 9 Patterns

When faced with an epic, work through these patterns in order. The first one that applies is usually the right one.

### 1. By Workflow Steps
Split by the sequence of actions a user takes.
- **When:** The epic describes a linear or branching flow
- **Example:** "User onboarding" → (a) Welcome screen, (b) Profile setup, (c) First project creation, (d) Invite teammate
- **Each story delivers:** One step the user can complete independently

### 2. By Business Rules
Split by different logic branches or conditional behavior.
- **When:** The feature behaves differently based on user type, plan, permissions, or context
- **Example:** "Discount pricing" → (a) Basic tier: fixed 10% discount, (b) Pro tier: volume-based discount, (c) Enterprise: custom negotiated pricing
- **Each story delivers:** Support for one rule or condition

### 3. By Data Variations
Split by different types of data the feature handles.
- **When:** The feature needs to support multiple content types, formats, or data sources
- **Example:** "File upload" → (a) Upload images, (b) Upload PDFs, (c) Upload video files
- **Each story delivers:** Support for one data type

### 4. By Effort (Simple → Complex)
Start with the simplest possible version, then enhance.
- **When:** The core value is clear but the "full" version is bloated
- **Example:** "Search" → (a) Simple keyword search, (b) Filters + facets, (c) Advanced boolean queries, (d) AI-powered semantic search
- **Each story delivers:** A working, shippable increment

### 5. By Interface / Platform
Split by where the feature surfaces.
- **When:** The feature spans web, mobile, API, or admin
- **Example:** "Notifications" → (a) In-app notification center (web), (b) Push notifications (mobile), (c) Email digests
- **Each story delivers:** Complete UX for one platform

### 6. By User Role / Persona
Split by who needs the feature.
- **When:** Different user types have meaningfully different needs for the same capability
- **Example:** "Dashboard" → (a) Agent view: my tickets + my metrics, (b) Manager view: team overview + escalations, (c) Admin view: system health + config
- **Each story delivers:** One persona's complete experience

### 7. By Operational Constraint
Split by performance, scale, or reliability needs.
- **When:** "It works for 1 user" and "it works for 10,000 users" are fundamentally different
- **Example:** "Report generation" → (a) Generate report synchronously (up to 100 rows), (b) Async generation for large reports, (c) Scheduled recurring reports
- **Each story delivers:** A working version under defined constraints

### 8. By CRUD Operations
Split by Create, Read, Update, Delete — but only when each operation has independent value.
- **When:** A resource management feature where each operation has different complexity
- **Example:** "User management" → (a) View user list + profiles, (b) Create + invite users, (c) Edit user roles, (d) Deactivate/delete users
- **Each story delivers:** One or two operations that make sense together

### 9. By Spike / Research
When something is too uncertain to estimate, split off a timeboxed investigation.
- **When:** The team can't estimate a story because of technical unknowns, third-party API uncertainty, or unclear user behavior
- **Example:** "AI recommendation engine" → (a) Spike: evaluate recommendation algorithm accuracy with sample data (2 days), (b) Build MVP recommendations, (c) Tune and personalize
- **Each story delivers:** Knowledge that unlocks the next story

## How to Use This

1. **Write down the epic** in one sentence: "We need [capability] for [persona] so that [outcome]."
2. **Ask:** "What makes this epic large?" — is it the workflow? The variations? The platforms?
3. **Pick a pattern** that matches the source of complexity. Don't overthink it — the first pattern that fits is usually right.
4. **List candidate stories.** Aim for 3-8 stories. Each should be: small enough to estimate, independently valuable, and testable.
5. **Reality check:** Can you deliver story #1 in a sprint? Does it deliver value by itself? If not, split further.

## Example

**Epic:** "Guided onboarding checklist for new users"

**Complexity source:** Workflow steps + data variations

**Breakdown (Pattern 1 — Workflow Steps):**
1. Display checklist on first login (skeleton UI + steps loaded from config)
2. Track completion of individual steps (checkmarks + progress bar)
3. Celebration + next-steps screen on full completion
4. Skip/dismiss behavior (persist preference, don't re-show)

**Each story is:** shippable in one sprint, valuable on its own (story #1 alone already improves the empty-dashboard problem).

## Common Mistakes

- **Mixing patterns in one breakdown:** Pick one primary pattern, use others only for sub-splits if needed
- **Stories that aren't independently valuable:** "Build the database schema" — that's a task, not a user story
- **Too many stories:** If you have 15+ stories, some are probably tasks. Merge back up.
- **Analysis paralysis:** If you can't decide between two patterns, pick either one and start. You can re-split later.
