# Roadmap, PRD & Prototype (Module 4)

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 1 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Lab 2 PRD sprint lands in `prd-and-prototype.md`.)

## Your strategic anchors
- **Persona (Module 2): who are you solving for?:** Diego, frontline delivery driver (see `02-discovery/competitive-and-journey.md`).
- **Primary success metric (Module 3): your leading indicator:** Proposed: % of stops marked delivered in-app via one tap, without a follow-up text to the dispatcher. Target: cut Mark Delivered from 3 taps to 1.
- **Moment of misery (Module 2): the specific friction blocking the goal:** 3 taps across 3 screens to Mark Delivered (BUG-2055), so Diego texts his dispatcher instead (UXR-01).
- **Guardrail metric (Module 3): what must not drop or break:** Proposed: route-crash-free sessions and proof-of-delivery upload success rate must not drop (BUG-2031, BUG-2061).

## Scan the backlog & set a human baseline
- **Your instinctive "quick wins" before touching the AI (2 to 3 feature IDs and why):** Draft (inferred, replace with your lab result): BUG-2055 one-tap Mark Delivered (top frontline complaint, drives the off-platform workaround); BUG-2079 configurable home screen with Start Route and Mark Delivered on top (core actions are buried, UXR-11); BUG-2061 photo upload retry queue with confirmation (uploads fail silently, UXR-07). Feature IDs are not available, so bug IDs are used as references.

## Audit, override & decide
- **Where you overrode the AI (feature, old and new score, why):** Draft (inferred, replace with your lab result): Downgrade advanced reporting and route-optimization upgrades: no frontline interview asks for them (UXR-12: core-action speed beats any new feature). Upgrade reliability and offline work (BUG-2031, BUG-2050), which drivers work around daily. Old and new scores to be filled from your lab run.
- **Did the AI over-value a Sales or Engineering request your Module 2 interviews do not support?:** Draft (inferred, replace with your lab result): Likely yes: reporting and route-optimization upgrades. Buyers already like reporting (UXR-10), and drivers already override optimization daily (UXR-05).
- **Did it underweight something your Module 3 cohort or funnel data strongly supports?:** Draft (inferred, replace with your lab result): Likely yes: reliability (crash, offline, sync lag). Evidence is the workarounds in the research (paper manifests, screenshots, WhatsApp); Module 3 cohort or funnel data is not in the repo and still needs to be added.

## Generate your interactive roadmap
- **Your "Now" lane: the 2 to 3 quick wins you will build first:** One-tap Mark Delivered (BUG-2055), configurable home screen (BUG-2079), proof-of-delivery upload retry queue (BUG-2061).
- **What you cut, and the "no" you are protecting the scope from:** Cut: new reporting/analytics features, smarter route optimization, and GPS drift (BUG-2085). The protected "no": nothing that adds buttons to the driver core flow.
- **Prototype or roadmap screenshot link:** _(add your prototype or roadmap screenshot link)_
