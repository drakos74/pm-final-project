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
- **Prototype or roadmap screenshot link:** [Roadmap screenshot](roadmap-screenshot.png) (source: [roadmap.html](roadmap.html))

  ![Roadmap screenshot](roadmap-screenshot.png)

## Roadmap
All dates are proposed. 4-week pilot starting Mon 2026-12-14 with 3 accounts. Team: 2 engineers, 1 designer, 1 CS lead.

### Pilot timeline

```mermaid
gantt
    title Velocity 4-week pilot (proposed dates)
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Week 1
    Design B4-lite and B6 (designer)        :w1d, 2026-12-14, 5d
    Build starts (engineers)                :w1b, 2026-12-14, 5d
    section Week 2
    Build B4-lite and B6                    :w2b, 2026-12-21, 3d
    Internal test and CS pilot prep         :w2t, 2026-12-21, 3d
    Build complete                          :milestone, m1, 2026-12-23, 0d
    section Week 3
    Rollout account 1                       :w3a, 2026-12-28, 2d
    Rollout account 2                       :w3b, 2026-12-30, 2d
    Rollout account 3                       :w3c, 2027-01-04, 1d
    Pilot live on all 3 accounts            :milestone, m2, 2027-01-04, 0d
    section Week 4
    Measure and readout                     :w4m, 2027-01-04, 5d
    Scale, pivot or kill decision           :milestone, m3, 2027-01-08, 0d
```

| Milestone | Proposed date |
|-----------|---------------|
| Kickoff, design and build start | Mon 2026-12-14 |
| Build complete, internal test done | Wed 2026-12-23 |
| Pilot live on all 3 accounts | Mon 2027-01-04 |
| Readout and scale / pivot / kill decision | Fri 2027-01-08 |

### Now / Next / Later

| Lane | Feature | ID | Owner role | Target delivery (proposed) | Linked metric |
|------|---------|----|------------|----------------------------|---------------|
| Now | Driver Alert Notifications | B6 | Engineers | 2026-12-23 | Reassignment lag (BUG-2044); guardrail: crash-free sessions |
| Now | One-Tap Mark Delivered (B4-lite) | B4-lite | Designer + engineers | 2026-12-23 | % of stops marked delivered in-app with one tap |
| Next | One-Click Compliance Checklist | B1 | Engineers | After pilot readout | Only if it sits on the core flow |
| Next | In-App Coordinator Training | B10 | CS lead | After pilot readout | Onboarding time (UXR-08, BUG-2090) |
| Next | Offline cache, crash fix, photo upload retry queue (backlog gap, to be added) | BUG-2050, BUG-2031, BUG-2061 | Engineers | After pilot readout | Guardrail: crash-free sessions, upload success rate |
| Later / Cut | Smart Daily Report Auto-Fill | B2 | n/a | n/a | No interview asks for it; adds a screen |
| Later / Cut | Shift Handoff Wizard | B3 | n/a | n/a | Dispatcher convenience, no link to Mark Delivered |
| Later / Cut | Step Progress Indicator | B5 | n/a | n/a | Adds UI to a flow we want to shorten |
| Later / Cut | Contextual AI ETA Display | B7 | n/a | n/a | 11% adoption; drivers override optimization |
| Later / Cut | Fleet Analytics Manager View | B8 | n/a | n/a | Reporting already loved, not the churn driver |
| Later / Cut | Compliance Audit Trail Export | B9 | n/a | n/a | Zero frontline pull |

### Priority quadrant

```mermaid
quadrantChart
    title Value vs Effort (AI scores)
    x-axis Low effort --> High effort
    y-axis Low value --> High value
    quadrant-1 Major Projects
    quadrant-2 Quick Wins
    quadrant-3 Fill-Ins
    quadrant-4 Time Sinkers
    B6: [0.30, 0.90]
    B4-lite: [0.50, 0.90]
    B4: [0.80, 0.90]
    B10: [0.30, 0.50]
    B1: [0.50, 0.50]
    B9: [0.30, 0.10]
    B5: [0.10, 0.30]
    B3: [0.50, 0.30]
    B2: [0.80, 0.30]
    B7: [0.50, 0.10]
    B8: [0.80, 0.10]
```
