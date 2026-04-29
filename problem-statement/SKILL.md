---
name: problem-statement
description: Write a structured problem statement with evidence. Use when framing a customer problem before jumping to solutions.
type: component
---

## Purpose

Guide PMs to write a clear, evidence-backed problem statement. This is the foundation of any PRD, pitch, or feature brief — before thinking about solutions, you need to nail the problem.

## Template

```markdown
## Problem Statement

### Who has this problem?
[Specific persona or user segment — not "all users"]

### What is the problem?
[One paragraph describing the situation, not the solution]

### Why is it painful?
- **User impact:** [What happens to the user because of this problem]
- **Business impact:** [What happens to the business — churn, support cost, lost revenue]

### Evidence
- **Data:** [Analytics, metrics that quantify the problem]
- **Qualitative:** [Customer quotes, interview findings, support tickets]
- **Source & date:** [Where the evidence came from and when]
```

## Example

```markdown
### Who has this problem?
Non-technical small business owners who sign up for our SaaS product.

### What is the problem?
60% of new users abandon the product within 24 hours of signup. They land on an empty dashboard, don't know what to do first, get overwhelmed, and leave before experiencing any value.

### Why is it painful?
- **User impact:** Wastes 30-60 min trying to figure out the product, never reaches "aha moment"
- **Business impact:** 60% activation failure → high churn, low LTV, poor word-of-mouth

### Evidence
- **Data:** 60% of signups complete 0 actions within 24 hours (Mixpanel, Jan 2026)
- **Qualitative:** 8/10 churned users said "I didn't know what to do first" (discovery interviews, Feb 2026)
- **Support:** "How do I get started?" is the #1 support question (350 tickets/month)
```

## Common Mistakes

- **Solution disguised as problem:** "We don't have an onboarding checklist" → should be "users drop off because they don't know what to do first"
- **Too vague:** "Users are unhappy" → needs specifics: which users, unhappy about what, how do we know
- **No evidence:** "We believe users have this problem" → back it up with data or quotes, or flag it as an assumption to validate
