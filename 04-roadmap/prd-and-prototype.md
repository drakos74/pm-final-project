# PRD & Prototype Sprint (Module 4)

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 2 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It deepens the top feature from your `roadmap-prd-prototype.md`.

## Pick & scope with MoSCoW
- **The "Now" feature you are scoping (name and one-line core description):** B4-lite, One-Tap Mark Delivered: Start Route and Mark Delivered one tap from a configurable home screen, cutting 3 taps/3 screens to 1 (BUG-2055, BUG-2079).
- **Your finalized Must-Haves (after overriding the AI):** Single-tap Mark Delivered from the stop card; instant confirmation state; offline-safe completion queued and synced (guardrail). See the full [PRD](prd.md).
- **What you demoted from Must to Should or Won't, and why:** Should: undo of delivered (misfire protection; removing it still allows a one-tap delivery), Start Route pinned on the home screen, Mark Delivered shortcut pinned on the home screen (they address BUG-2079, not the moment of misery). Could: configurable home order beyond a fixed pin order. Won't: B6 push alerts (a separate Now item), photo capture in the one-tap flow (upload retry queue stays separate), analytics, ETA and reports, which no frontline interview supports.

## Generate your Simplified PRD
- **One thing your PRD makes explicit that a vague brief would have missed:** What "delivered" does offline or on weak signal: an optimistic local completion, a sync queue and a visible status. It also defines one-tap misfire protection (undo), which a vague brief would miss.

## Prompt-to-prototype sprint
- **Where the prototype revealed a gap in your PRD logic (what you updated):** Draft (inferred, replace with your lab result): _(add what your prototype revealed)_ Example: an accidental one-tap needs an undo toast.
- **Your prototype, as a link or a screenshot:** _(add your prototype or screenshot link)_
