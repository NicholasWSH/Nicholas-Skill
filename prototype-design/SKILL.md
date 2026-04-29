---
name: prototype-design
description: Generate page-by-page UI screens from a user flow. Each page = one frame, each state = one screen. Output to Pencil (.pen) or HTML/CSS. Use alongside PRD Phase 5 or standalone.
type: workflow
---

## Purpose

Transform a user flow description into a set of static UI screens — one frame per page, one screen per state. Designed for UI review sessions where the team walks through product logic page by page, similar to reviewing static Figma screens.

**Core rule: one page, one frame. One state, one screen. Never stack interactions on a single canvas.**

## Output Mode Selection

Two modes, pick based on your scenario:

| Mode | Best for | Requires |
|------|----------|----------|
| **Pencil** | Formal UI reviews, design handoff, exporting PNGs for Figma | Pencil desktop app running |
| **HTML** | Quick previews, simple flows, no Pencil installed | Nothing — opens in browser |

Ask the user which mode they prefer before generating. If they don't know, recommend:
- Pencil for: multi-screen flows (6+ screens), formal reviews, design system reuse
- HTML for: quick validation (3-5 screens), sharing via a single file, no desktop tools

---

## Step 1: Parse the User Flow

**Input:** A user flow description — either from PRD Phase 5 (Solution Overview) or standalone input from the user.

Parse the description into a structured page list. For each distinct page/state combination, identify:

- **Page name:** What screen is this? (e.g., "Login page", "Home screen", "Payment success")
- **Function:** Which feature does it belong to? (e.g., "User registration", "Checkout flow")
- **State:** What state is shown? Options: default, filled, loading, error, success, empty, edge case
- **Key elements:** What's on this screen? (title, inputs, CTAs, content, nav, empty state illustration)

Output the page list as a decision table before generating anything:

```
Parsed flow: [Feature/Flow Name]

1. [Page-状态] — [When does this screen appear?]
2. [Page-状态] — [When does this screen appear?]
...

Total: N screens across M functions.
```

---

## Step 2: Confirm the Screen List (Interactive)

Present the full screen list organized by function and ask the user to confirm before generating:

```
Will generate N screens for [flow name]:

Function: [功能A]
├── 1. [页面-状态]
├── 2. [页面-状态]
└── 3. [页面-状态]

Function: [功能B]
├── 4. [页面-状态]
└── 5. [页面-状态]

Add, remove, or adjust any screen? Or confirm to proceed.
```

This is the most important check — catching a missing state now saves regenerating later. Common additions users make here:
- Edge cases (network error, permission denied, expired session)
- Permission variants (admin view vs. regular user view)
- Transitional states (skeleton loading, confirmation dialogs)

---

## Step 3: Generate Screens

### Pencil Mode

Use the Pencil MCP tools to create one Frame per screen.

**Frame specification:**
- Size: 390 x 844 (iPhone 14 proportions)
- Spacing: 40px between frames
- Grouping: frames for the same function stay together; add 80px gap between function groups
- Naming: `[Function]-[Page]-[State]` (e.g., `注册-填写中`, `首页-空态`)

**Per-frame content structure:**
```
Frame[name="注册-填写中"]
├── Status bar (top 44px) — time, battery, signal
├── Navigation bar (44px) — back arrow, page title, optional action
├── Content area (fills remaining space) — page-specific content
└── Bottom nav / home indicator (if applicable, bottom 34px)
```

**Efficiency rules:**
- Keep each batch_design call to max 20 operations (leave headroom under the 25 limit)
- Create reusable components for repeated elements (nav bars, buttons, list items) — use `reusable: true` on the component definition, then insert with `type: "ref"` 
- Generate screens function by function. Complete all screens for Function A, then move to Function B
- If the flow has more than 8 screens total, split into multiple batches: structural frames first (one call), then fill content per function (subsequent calls)

**Component reuse strategy:**
- Before generating content, create shared components:
  - `status-bar` — standard iOS status bar
  - `nav-bar-default` — navigation bar with back + title
  - `nav-bar-action` — navigation bar with back + title + right action button
  - `bottom-nav` — tab bar (if the app has one)
  - `btn-primary`, `btn-secondary` — standard button styles
  - `input-field`, `input-error` — form input states
- Insert these as reusable nodes, then reference them in each frame

### HTML Mode

Generate a single self-contained HTML file. No external dependencies.

**Structure:**
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Flow Name] — UI Screens</title>
  <style>
    /* All CSS inline */
  </style>
</head>
<body>
  <header class="flow-header">
    <h1>[Flow Name]</h1>
    <p>N screens · [Feature list]</p>
  </header>
  <main class="screens-container">
    <section class="screen-group" data-function="[Function]">
      <h2 class="function-label">[Function]</h2>
      <div class="screen-card" id="[screen-id]">
        <div class="phone-frame">
          <!-- Status bar, content, etc. -->
        </div>
        <p class="screen-label">[Page] — [State]</p>
      </div>
      <!-- More screen cards... -->
    </section>
  </main>
</body>
</html>
```

**CSS guidelines:**
- Each `.screen-card` is a phone-sized container (375 x 812 CSS pixels) with a thin border and shadow, resembling a device frame
- Cards are laid out in a horizontal scrolling row within each function group
- Function groups stack vertically with clear section headers
- Use CSS custom properties for consistent spacing and colors
- Typography: use system fonts (`-apple-system, BlinkMacSystemFont, ...`) — no external font imports
- Include a subtle page indicator (screen number / total) on each card

**Content fidelity:**
- HTML mode is for quick validation — show real content (not lorem ipsum), use approximate layout (not pixel-perfect), and focus on flow clarity over visual polish

---

## Step 4: Export (Pencil Mode Only)

After all screens are generated, ask the user if they want to export.

**PNG export (recommended for reviews):**
- Call `export_nodes` with all frame node IDs
- Format: PNG, scale: 2x
- Output to a user-specified directory (default: Desktop/[flow-name]-screens/)
- File naming: `[NN]-[Function]-[Page]-[State].png` (zero-padded number for sort order)

**PDF export (optional, for combined review):**
- Same node IDs, format: PDF
- All frames combined into a single multi-page PDF
- Useful for printing or sharing as one file

---

## Integration with PRD Skill

This skill is designed to slot into the PRD workflow at Phase 5 (Solution Overview):

1. User completes Phase 5 — solution is described with a user flow
2. PRD skill asks: "Ready to generate page-by-page UI screens for this flow?"
3. If yes → invoke `prototype-design`
4. After prototype-design completes → return to PRD Phase 6 (Success Metrics)

Can also be invoked standalone via `/prototype-design` with any user flow description.

---

## Common Mistakes

**Stacking all states on one phone frame.** This is the #1 anti-pattern. Each state gets its own frame. "Registration page — initial", "Registration page — error", and "Registration page — success" are three separate frames side by side.

**Skipping empty and error states.** The happy path alone is not enough for a review. Always include: empty state (first-time user), error state (what if the API fails?), and loading state (what does the user see while waiting?).

**Too many screens in one batch.** Keep batch_design calls under 20 operations. If the flow needs 10+ screens, split across multiple calls organized by function.

**Generating without confirming the screen list.** Always show Step 2's screen list and get explicit confirmation before generating. Fixing a wrong screen list is cheap; regenerating screens is expensive.

**HTML mode with pixel-perfect expectations.** HTML mode is for flow clarity, not visual polish. Set the expectation: "This is a quick preview to validate the flow. For visual review, use Pencil mode."

**Forgetting to export in Pencil mode.** After generating, always ask about export. Screens stuck in a .pen file can't be shared with the team that doesn't have Pencil.
