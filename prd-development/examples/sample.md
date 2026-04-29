# PRD Examples

## Good PRD (Guided Onboarding Checklist)

See the main `SKILL.md` for this example used throughout the workflow.

**Why this works:**
- Clear problem statement with evidence (analytics, interviews, support tickets)
- Persona grounded in research (Solo Entrepreneur Sam)
- Solution described at the right level — not prescribing exact UI
- Success metrics with current → target baselines
- User stories with testable acceptance criteria
- Out of scope documented explicitly

---

## Bad PRD (Feature List)

```markdown
Problem: "Users want better onboarding."
Solution: "Add onboarding."
Requirements:
  1. Onboarding flow
  2. Tooltips
  3. Help docs
```

**Why this fails:**
- No evidence — who wants this? how do we know?
- No persona — who is "users"?
- No success metrics — what does "better" mean?
- No acceptance criteria — what counts as done?
- No strategic context — why this, why now?

---

## Lite PRD Example: Admin Banner Management

Shows how Lite-tier trims the template down to the essentials.

```markdown
# Admin Banner Management PRD

## 1. Executive Summary
Add a banner management page to the admin panel so operations staff can
create, schedule, and remove in-app announcement banners without engineering
support. Expected impact: reduce "can we add a banner?" requests by 90% (currently
~20 requests/month, each taking 1-2 eng hours).

## 2. Problem Statement
### Who?
Operations team (5 people) who manage in-app announcements.

### What?
Every banner change requires an engineering ticket. Ops drafts the copy in a
spreadsheet, files a ticket, and waits 2-5 days for an engineer to hardcode it.
No ability to schedule, preview, or A/B test banners.

### Why painful?
- Ops: 2-5 day turnaround for a 5-minute content change
- Eng: ~20 hours/month on banner tickets (low-engineering-value work)
- Business: Can't react to time-sensitive promotions quickly

### Evidence
- 243 banner-related eng tickets in the last 12 months (internal ticketing system)
- Average resolution time: 3.2 days (ticketing system SLA data, most recent quarter)
- Ops team survey (most recent quarter): "Banner changes" ranked #1 pain point

## 5. Solution Overview
A CRUD page inside the existing admin panel (/admin/banners).

**How it works:**
1. Ops navigates to Admin > Banners
2. Sees a table of existing banners (title, status, dates, actions)
3. "New Banner" opens a form: title, body text, type (info/warning/promo),
   target pages, start/end datetime
4. Preview renders the banner as it will appear in-app
5. Save → banner goes live at the scheduled start time

**Key capabilities:**
- Create, edit, delete banners
- Schedule start/end times
- Three banner types: info, warning, promotional
- Preview before publishing
- (Out of scope: A/B testing, audience segmentation, analytics)

## 7. User Stories & Requirements

**Story 1: View and filter banners list**
As an ops team member, I want to see all banners with their status and dates,
so I know what's currently live and what's scheduled.

Acceptance Criteria:
- [ ] Table shows: title, type, status (draft/live/ended), start date, end date
- [ ] Default sort: start date descending
- [ ] Filter by status (All / Draft / Live / Ended)
- [ ] Pagination if more than 20 banners
- [ ] Search by title

**Story 2: Create and schedule a banner**
As an ops team member, I want to create a new banner with a scheduled time window,
so it goes live automatically without an engineer.

Acceptance Criteria:
- [ ] Form fields: title (required), body text (required, max 500 chars),
  type (info/warning/promo), target pages (multi-select), start/end datetime
- [ ] Body text supports basic formatting (bold, italic, link)
- [ ] Preview renders in real-time as fields are filled
- [ ] Validation: start < end, title not empty, at least one target page selected
- [ ] On save with future start date: status = "Scheduled"
- [ ] On save with start date <= now: status = "Live"

**Story 3: Edit and retire banners**
As an ops team member, I want to edit a live banner or end it early,
so I can fix typos or pull a banner if something changes.

Acceptance Criteria:
- [ ] Edit any field on a draft or scheduled banner
- [ ] For live banners: edit body text and end date only (title/type locked)
- [ ] "End now" button sets end date to current time + banner status changes to "Ended"
- [ ] Delete available for draft banners only (soft delete)
- [ ] Ended banners are read-only

## 8. Out of Scope
- **A/B testing** — Validate basic scheduling first; measure adoption before adding complexity
- **Audience segmentation** — Requires user segmentation infrastructure not yet built
- **Analytics dashboard** — Ops is fine pulling data from existing analytics tools for now
- **Rich media in banners** (images, video) — Text-only for v1
```

**Why the Lite template works for this:**
- It's an internal tool with one persona (ops team) → skip persona section
- Business value is obvious (save eng hours) → skip strategic context
- Success is binary (do tickets go down?) → skip formal metrics section
- Only 3 user stories, all straightforward CRUD → no epic breakdown needed
- 5 sections instead of 10, ~30 minutes to write, and engineering has everything they need
