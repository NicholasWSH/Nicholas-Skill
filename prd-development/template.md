# PRD Templates

Pick the template that matches your project tier. See `SKILL.md` for the full tier selection guide.

---

## Lite Template (small features, internal tools, admin config)

```markdown
# [Feature Name] PRD

## 1. Executive Summary
- One paragraph: what, for whom, why, expected impact

## 2. Problem Statement
- Who has this problem?
- What is the problem? (not the solution)
- Why is it painful? (user impact + business impact)
- Evidence (data, support tickets, customer feedback)

## 5. Solution Overview
- High-level description (2-3 paragraphs)
- How it works (numbered steps or simple flow)
- Key capabilities

## 7. User Stories & Requirements
- 1-3 user stories with acceptance criteria
- Key edge cases

## 8. Out of Scope
- What we're explicitly NOT building (and why)
```

---

## Standard Template (user-facing features, medium complexity)

```markdown
# [Feature Name] PRD

## 1. Executive Summary
- One-paragraph overview (problem + solution + impact)

## 2. Problem Statement
- Who has this problem?
- What is the problem?
- Why is it painful?
- Evidence (customer quotes, data, research)

## 3. Target Users & Personas
- Primary persona (name, role, goals, pain points, current behavior)
- Secondary persona (if applicable)

## 4. Strategic Context
- Business goals (linked to OKRs)
- Why now? (what changed)
- Competitive context (optional)

## 5. Solution Overview
- High-level description (2-3 paragraphs)
- User flow or numbered steps
- Key features

## 6. Success Metrics
- Primary metric (current → target, timeline)
- Secondary metrics
- Guardrail metrics (what must not regress)

## 7. User Stories & Requirements
- Epic hypothesis
- 3-8 user stories with acceptance criteria
- Edge cases and constraints

## 8. Out of Scope
- What we're NOT building (and why)
```

---

## Full Template (major initiatives, 0-to-1 products)

```markdown
# [Product/Feature Name] PRD

## 1. Executive Summary
- One-paragraph overview (problem + solution + impact)

## 2. Problem Statement
- Who has this problem?
- What is the problem?
- Why is it painful?
- Evidence (customer quotes, data, research)

## 3. Target Users & Personas
- Primary persona(s)
- Secondary persona(s)
- Jobs-to-be-done

## 4. Strategic Context
- Business goals (OKRs)
- Market opportunity (TAM/SAM/SOM — optional, for investment case)
- Competitive landscape
- Why now?

## 5. Solution Overview
- High-level description
- User flows or wireframes
- Key features
- Story map (optional, for multi-release features)

## 6. Success Metrics
- Primary metric (what we're optimizing for)
- Secondary metrics
- Guardrail metrics
- Targets (current → goal) with timeline

## 7. User Stories & Requirements
- Epic hypothesis
- User stories with acceptance criteria
- Edge cases, constraints
- Technical considerations

## 8. Out of Scope
- What we're NOT building (and why)
- Future considerations

## 9. Dependencies & Risks
- Technical dependencies
- External dependencies (integrations, partnerships)
- Risks and mitigations

## 10. Open Questions
- Unresolved decisions
- Areas requiring further discovery
```

---

## After the PRD (Standard & Full tiers)

Don't stop at the document. Use Phase 9 from `SKILL.md` to:
1. Break user stories into dev tickets with estimates and priorities
2. Create a design handoff checklist
3. Flag items that need a technical design doc
4. Collect stakeholder sign-off

A PRD without an execution plan is half-finished.
