# Nicholas-Skill

A set of AI-powered skills for product managers, built for Claude Code. Covering the full PRD workflow — from problem framing to execution handoff.

## What's Included

| Skill | Type | Description |
|-------|------|-------------|
| `prd-development` | Workflow | Full PRD workflow with 3 tiers (Lite/Standard/Full), 9 phases from problem statement to dev task breakdown |
| `problem-statement` | Component | Structured problem framing with evidence (who, what, pain, proof) |
| `user-story` | Component | Standardized user story + acceptance criteria format with quality checklist |
| `epic-breakdown-advisor` | Interactive | Epic splitting using Richard Lawrence's 9 patterns |

## Key Features

- **Flexible scoping** — 3 tiers adapt to any project size: small internal tools (5 chapters, 30 min) to major product launches (10 chapters, 2-3 days)
- **Self-contained** — All sub-skills are bundled; no broken references
- **Execution handoff** — Phase 9 bridges PRD to dev tickets, design specs, and technical design docs
- **Practical examples** — Includes good/bad comparisons and a complete Lite-tier sample PRD

## Installation

Copy each skill folder into your Claude Code skills directory:

```
~/.claude/skills/
```

After copying, the skills will be available as slash commands:
- `/prd-development` — Full PRD workflow
- `/problem-statement` — Problem framing
- `/user-story` — User story writing
- `/epic-breakdown-advisor` — Epic breakdown

## Directory Structure

```
Nicholas-Skill/
├── prd-development/
│   ├── SKILL.md              # Main PRD workflow (257 lines)
│   ├── template.md           # Three-tier PRD templates
│   └── examples/
│       └── sample.md         # Good/bad PRD examples + Lite-tier sample
├── problem-statement/
│   └── SKILL.md              # Problem framing with evidence
├── user-story/
│   └── SKILL.md              # User story format + acceptance criteria
├── epic-breakdown-advisor/
│   └── SKILL.md              # 9 patterns for splitting epics
└── README.md
```

## License

MIT
