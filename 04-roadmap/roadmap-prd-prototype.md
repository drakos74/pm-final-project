# Roadmap, PRD & Prototype (Module 4)

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 1 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Lab 2 PRD sprint lands in `prd-and-prototype.md`.)

## Your strategic anchors
- **Persona (Module 2): who are you solving for?:** Diego, frontline delivery driver (see `02-discovery/competitive-and-journey.md`).
- **Primary success metric (Module 3): your leading indicator:** % of stops marked delivered in-app with one tap, without a follow-up text to the dispatcher. Target: cut Mark Delivered from 3 taps to 1.
- **Moment of misery (Module 2): the specific friction blocking the goal:** 3 taps across 3 screens to Mark Delivered (BUG-2055), so Diego texts his dispatcher instead (UXR-01).
- **Guardrail metric (Module 3): what must not drop or break:** Crash-free route sessions and proof-of-delivery upload success rate must not drop (BUG-2031, BUG-2061).

Constraints: 2 engineers + 1 designer + 1 CS lead, 4-week pilot, 3 accounts. Quadrant rule: high value = 4-5, low effort = 1-3.

## Scan the backlog & set a human baseline
- **Your instinctive "quick wins" before touching the AI (2 to 3 feature IDs and why):** B6 Driver Alert Notifications (fixes the 8-15 min reassignment lag, BUG-2044); B4-lite, one-tap Mark Delivered + Start Route on a configurable home (BUG-2055, BUG-2079); B10 In-App Coordinator Training as a quick intuition (UXR-08, BUG-2090).

## Audit, override & decide
Effort vs Value scoring of the Velocity backlog (AI, Senior PM prompt):

| ID | Feature | Value | Effort | Quadrant | Rationale |
|----|---------|-------|--------|----------|-----------|
| B1 | One-Click Compliance Checklist | 3 | 3 | Fill-In | Compliance step is not in driver research; helps only if it lands on the core flow. |
| B2 | Smart Daily Report Auto-Fill | 2 | 4 | Time Sinker | AI feature, no interview asks for it, adds a screen rather than removing one. |
| B3 | Shift Handoff Wizard | 2 | 3 | Fill-In | Dispatcher-side convenience, no link to Mark Delivered. |
| B4 | Mobile-First Coordinator Dashboard | 5 | 4 | Major Project | Directly attacks buried core actions (BUG-2079/2055) but too big for 4 weeks as written. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | Adds UI to a flow we want to shorten. |
| B6 | Driver Alert Notifications | 5 | 2 | Quick Win | Fixes 8-15 min reassignment lag (BUG-2044, Critical) and stale routes; push is mostly plumbing. |
| B7 | Contextual AI ETA Display | 1 | 3 | Time Sinker | 11% adoption, drivers already override optimization (UXR-05); more clutter. |
| B8 | Fleet Analytics Manager View | 1 | 4 | Time Sinker | Reporting is already loved (UXR-10), not the churn driver; Sales-style request. |
| B9 | Compliance Audit Trail Export | 1 | 2 | Fill-In | Regulatory nice-to-have, zero frontline pull. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | Real need (UXR-08, BUG-2090), but onboarding does not fix daily speed. |

- **Where you overrode the AI (feature, old and new score, why):** B4 moved from Major Project (value 5, effort 4) to Quick Win by descoping to "B4-lite": one-tap Mark Delivered + Start Route on a configurable home (effort 3), which fits the 4-week pilot. B10 stays at value 3 and is not a Now item. Draft (inferred, replace with your lab result): these overrides are derived from the scoring above; add your own lab-run scores if they differ.
- **Did the AI over-value a Sales or Engineering request your Module 2 interviews do not support?:** Yes: B8 (Fleet Analytics), B7 (AI ETA) and B2 (Report Auto-Fill) are not supported by the interviews. Reporting is already loved (UXR-10), drivers override optimization (UXR-05), and no one asked for auto-filled reports.
- **Did it underweight something your Module 3 cohort or funnel data strongly supports?:** Backlog gap: reliability, offline and photo-upload retry (BUG-2050, BUG-2061) are not in this backlog at all, though drivers work around them daily (UXR-06, UXR-07, UXR-12). Recommend adding them. To-do: Module 3 cohort/funnel data is not in the repo; add it to confirm.

## Generate your interactive roadmap
- **Your "Now" lane: the 2 to 3 quick wins you will build first:** B6 Driver Alert Notifications and B4-lite (one-tap Mark Delivered + Start Route on a configurable home); B1 only if capacity allows.
- **What you cut, and the "no" you are protecting the scope from:** Cut: B2, B7, B8, B9. The protected "no": any new buttons on the core driver flow.
- **Prototype or roadmap screenshot link:** _(add your prototype or roadmap screenshot link)_
