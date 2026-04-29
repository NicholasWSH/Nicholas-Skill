---
name: prd-development
description: Build a structured PRD that connects problem, users, solution, and success criteria. Adapts to project size — from a small backend feature to a major product launch.
type: workflow
---

## Purpose

Guide PMs through structured PRD creation, from problem framing to execution handoff. This is not a waterfall spec — it's a living document that captures strategic context, customer problems, proposed solutions, and success criteria, evolving as you learn.

## PRD Scoping Guide

Not every feature needs a 10-chapter PRD. Pick the tier that matches your project's complexity:

| Tier | Applies to | Sections to Write | Typical Time |
|------|-----------|-------------------|-------------|
| **Lite** | Small features, internal tools, admin config pages (e.g., "add banner management to admin panel") | 1, 2, 5, 7, 8 | 30-60 min |
| **Standard** | User-facing features, medium complexity (e.g., "redesign search results page") | 1-8 | 1-2 hours |
| **Full** | Major initiatives, 0-to-1 products (e.g., "AI-powered recommendation engine") | 1-10 | 2-3 days |

The workflow below labels every phase with its applicable tiers. If you're doing a Lite PRD, skip phases marked "Standard/Full only."

## PRD Structure

```markdown
# [Feature/Product Name] PRD

## 1. Executive Summary          [所有档位]
## 2. Problem Statement           [所有档位]
## 3. Target Users & Personas     [标准/完整]
## 4. Strategic Context           [标准/完整]
## 5. Solution Overview           [所有档位]
## 6. Success Metrics             [标准/完整]
## 7. User Stories & Requirements [所有档位]
## 8. Out of Scope                [所有档位]
## 9. Dependencies & Risks        [完整]
## 10. Open Questions             [完整]
```

---

## Phase 1: Executive Summary

**Applicable to:** Lite / Standard / Full
**Time:** 15-30 min

Write one paragraph that covers: who this is for, what you're building, what problem it solves, and what impact you expect.

```
Format: "We're building [solution] for [persona] to solve [problem], which will result in [impact]."
```

Write this first to force clarity, but refine it last after completing other sections.

---

## Phase 2: Problem Statement

**Applicable to:** Lite / Standard / Full
**Time:** 30-60 min
**Use:** `problem-statement` skill

Frame the customer problem with evidence. This is the most important section — if you get this wrong, everything downstream is at risk.

The `problem-statement` skill will guide you through the four elements: who has the problem, what it is, why it's painful, and what evidence backs it up.

---

## Phase 3: Target Users & Personas

**Applicable to:** Standard / Full
**Time:** 30 min

Define who you're building for. Keep it practical — a persona is just a name, role, goals, pain points, and behaviors. Don't over-design it.

**Persona template (inline):**

```markdown
### [Persona Name]
- **Role:** [Job title, company size, context]
- **Tech level:** [Low / Medium / High]
- **Goals:** [What they're trying to accomplish — not feature requests]
- **Pain points:** [What frustrates them today]
- **Current behavior:** [What they do now to work around the problem]
```

If you only have one persona, that's fine. Don't invent secondary personas to fill the template.

---

## Phase 4: Strategic Context

**Applicable to:** Standard / Full
**Time:** 30-45 min

Answer two questions: why does this matter to the business, and why do it now versus later?

- **Business goal:** Link the feature to a company OKR or strategic priority
- **Why now:** What changed? (churn spike, competitor move, customer demand, regulatory requirement)
- **Competitive context:** (Optional) How do competitors handle this? Is this table stakes or differentiation?

For Full-tier PRDs on 0-to-1 products, you may also include market sizing (TAM/SAM/SOM). This is heavyweight — only do it if you're making an investment case or presenting to executives.

---

## Phase 5: Solution Overview

**Applicable to:** Lite / Standard / Full
**Time:** 30-60 min

Describe what you're building at a high level. 2-3 paragraphs + a simple user flow or numbered steps. Keep it at the "what" and "why" level — let design own the "how exactly it looks."

**Example structure:**
```markdown
**How it works:**
1. User does [trigger action]
2. System responds with [behavior]
3. User sees [outcome]

**Key capabilities:**
- [Capability 1] — [why it matters]
- [Capability 2] — [why it matters]
- [Capability 3] — [why it matters]
```

**Next (optional):** After defining the solution overview, use the `prototype-design` skill to generate page-by-page UI screens for the flow. Especially useful before a UI review session — each screen gets its own frame, no interactions stacked on one canvas.

---

## Phase 6: Success Metrics

**Applicable to:** Standard / Full
**Time:** 30 min

Define how you'll know if this feature worked. Three types of metrics:

- **Primary metric:** The ONE number this feature must move. "Activation rate: 40% → 60%"
- **Secondary metrics:** Other things you'll watch but won't directly optimize for
- **Guardrail metrics:** What should NOT get worse (e.g., "signup conversion rate must not drop")

Include current baseline and target for each metric, plus a timeline (e.g., "measure 30 days after launch").

---

## Phase 7: User Stories & Requirements

**Applicable to:** Lite / Standard / Full
**Time:** 60-120 min

### 7.1 Epic Hypothesis (inline)

Before writing stories, state the bet you're making:

```
"We believe that [doing this] for [these users] will [achieve this outcome]
because [reason based on evidence]. We'll know we're right when [measurable signal]."
```

### 7.2 Break Down the Epic

**Use:** `epic-breakdown-advisor` skill

For anything beyond a single-story feature, use the breakdown advisor to split the epic by workflow steps, business rules, user roles, or whichever pattern fits. It walks through 9 splitting patterns and helps you pick the right one.

### 7.3 Write Individual Stories

**Use:** `user-story` skill

Each story follows the standard format: As a [persona], I want [action], so that [outcome]. Include acceptance criteria that are specific and testable. The `user-story` skill provides the template and quality checklist.

**Lite-tier note:** For very small features, 1-3 stories may be enough. Don't pad to hit a number.

---

## Phase 8: Out of Scope

**Applicable to:** Lite / Standard / Full
**Time:** 15 min

Explicitly list what you're NOT building in this release. This is the cheapest way to prevent scope creep.

For each out-of-scope item, add a one-line reason: "Saving for v2," "Validate core concept first," or "Solved by a different team."

---

## Phase 9: From PRD to Execution

**Applicable to:** Standard / Full
**Time:** 30 min

A PRD is not the finish line — it's the starting block. This phase bridges the gap between "what we want to build" and "how the team builds it."

### 9.1 Task Breakdown

Convert user stories into actionable dev tickets:

| Story | Tickets | Est. | Priority |
|-------|---------|------|----------|
| Story 1: Display checklist | (a) Modal UI component, (b) Checklist data model, (c) First-login trigger logic | 3pt | P0 |
| Story 2: Track progress | (a) Step completion API, (b) Progress bar component, (c) Cross-session persistence | 3pt | P0 |

Identify blocking dependencies: "Ticket 2a depends on 1b (data model must exist first)."

### 9.2 Design Handoff

List what design needs to produce, in priority order:

- [ ] [Page/Component name] — [Which story it maps to] — [Priority: P0/P1/P2]
- [ ] [Page/Component name] — [Which story it maps to] — [Priority: P0/P1/P2]

The solution overview in Phase 5 serves as the design brief. Flag any complex interactions that need extra design attention.

### 9.3 Technical Design Trigger

Flag items that need a separate technical design doc before implementation starts:

- New data models or schema changes
- New service / API endpoint
- Third-party integration
- Performance-sensitive paths (high throughput, low latency requirements)
- Security or compliance concerns

### 9.4 Stakeholder Sign-off Checklist

- [ ] Product lead reviewed
- [ ] Design lead aligned on scope
- [ ] Engineering lead confirmed feasibility + rough sizing
- [ ] (If applicable) Legal / Security / Compliance sign-off
- [ ] (If applicable) Dependent team notified (e.g., platform team, data team)

---

## Common Pitfalls

**Writing in isolation.** Don't write the PRD alone and present it as a finished document. Collaborate with design and engineering on Phase 7 (user stories) at minimum.

**No evidence in the problem statement.** "We believe users have this problem" without data or quotes undermines the entire document. Use the `problem-statement` skill — it forces you to attach evidence.

**Solution too prescriptive.** If your PRD specifies pixel dimensions or button colors, you're writing a spec, not a PRD. Phase 5 stays high-level.

**No success metrics.** If you can't say how you'll measure success, the feature shouldn't be built yet. Phase 6 is non-negotiable for Standard and Full tier.

**Out of scope not documented.** Unwritten boundaries don't exist. Phase 8 takes 15 minutes and saves weeks of scope creep.

**Skipping Phase 9.** A PRD without an execution plan is half-finished. Task breakdown and design handoff ensure the PRD actually ships.

---

## References

### Sub-skills (bundled with this workflow)
- `problem-statement` — Structured problem framing with evidence
- `user-story` — User stories with acceptance criteria
- `epic-breakdown-advisor` — Epic splitting using 9 patterns
- `prototype-design` — Page-by-page UI screen generation (Pencil + HTML)

### Optional extensions (not yet built — available as future add-ons)
- `tam-sam-som-calculator` — Market sizing for 0-to-1 product PRDs
- `user-story-mapping-workshop` — Full story mapping for multi-release features
- `customer-journey-mapping-workshop` — Journey mapping for service design
