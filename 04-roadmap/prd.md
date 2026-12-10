# PRD: One-Tap Mark Delivered (B4-lite)

> Feature: **One-Tap Mark Delivered (B4-lite)**. Start Route and Mark Delivered one tap from a configurable home screen, cutting 3 taps / 3 screens to 1 (BUG-2055, BUG-2079).
> Status: draft. Dates are proposed. Items marked **(assumption)** are not backed by the research and need validation.
> Related: [roadmap-prd-prototype.md](roadmap-prd-prototype.md), [prd-and-prototype.md](prd-and-prototype.md), [problem-hook.md](../01-product-thinking/problem-hook.md), [personas.md](../02-discovery/personas.md).

## 1. MoSCoW scoping (core of this PRD)

Test applied to every item: *if this is removed, can Diego still complete a delivery in one tap?* If yes, it is not a Must. Every Must must directly address the moment of misery (3 taps across 3 screens, BUG-2055).

### MUST HAVE (needed for the feature to function in the first sprint)

| # | Requirement | Why it is a Must (fails the test if removed) |
|---|-------------|-----------------------------------------------|
| M1 | **Single-tap Mark Delivered from the stop card.** One tap completes the stop; no extra screens or confirmation dialogs. | This is the feature. Without it Diego is back to 3 taps (BUG-2055, UXR-01). |
| M2 | **Instant, visible confirmation state.** The stop changes to "Delivered" immediately on tap. | Without it Diego cannot tell the one tap worked and will tap again or text the dispatcher, the very workaround we are removing (UXR-07 shows the same retry behaviour on photos). |
| M3 | **Offline-safe completion: optimistic local complete, queued and synced, with a visible pending/synced status.** | On weak or no signal the one tap would fail, so Diego cannot complete a delivery in one tap (UXR-06, BUG-2050). It is also our guardrail. |

### SHOULD HAVE (valuable if capacity allows)

| # | Requirement | Rationale |
|---|-------------|-----------|
| S1 | **Undo of a delivered stop** (short undo toast). | One tap makes misfires cheaper to make, so undo is strongly recommended. But removing it still lets Diego complete a delivery in one tap, so it is not a Must. Build first among the Shoulds. |
| S2 | **Start Route pinned on the home screen.** | Addresses the buried core action (UXR-11, BUG-2079), but does not touch the Mark Delivered moment of misery. |
| S3 | **Mark Delivered shortcut pinned on the home screen** for the next stop. | Same reason as S2. |

### COULD HAVE (polish / V2)

| # | Requirement | Rationale |
|---|-------------|-----------|
| C1 | User-configurable home screen order beyond a fixed pin order. | Full configurability (BUG-2079) is polish once the pins exist. |
| C2 | Haptic/sound feedback on completion. **(assumption)** | Helpful one-handed in the rain (UXR-01), but not evidenced as a need. |

### WON'T HAVE (NOW), explicit exclusions

| # | Exclusion | Reason |
|---|-----------|--------|
| W1 | Photo capture inside the one-tap flow; upload retry queue (BUG-2061). | Separate backlog item. Keeps the one tap truly one tap. |
| W2 | B6 push alerts (BUG-2044). | Separate Now item, not part of this feature's PRD. |
| W3 | Analytics, ETA and reporting changes (B2, B7, B8). | No frontline interview supports them (UXR-12). |
| W4 | Smarter route optimization, GPS drift fixes (BUG-2068, BUG-2085). | Different problem, not the moment of misery. |
| W5 | Any new buttons on the driver core flow beyond those above. | The protected "no" from the roadmap. |

## 2. Problem & context

> "RouteLogic is losing its renewals to leaner competitors because its drivers, who tap Start Route and Mark Delivered dozens of times a day, are already doing their real work in texts, screenshots and paper."

Drivers work around the app (texting the dispatcher, screenshots, paper manifests) and every release adds buttons (UXR-01, 06, 11, 12). Renewal is at risk and a leaner competitor is being evaluated (UXR-04, UXR-10). See `01-product-thinking/problem-hook.md`.

## 3. Persona

**Diego, frontline delivery driver**, 3 years on the job, dozens of stops a day, often in rain and one-handed with a package (UXR-01). Goal: complete each stop and the whole route quickly and reliably with as few taps as possible, without needing a backup system.

## 4. Moment of misery

Marking a stop delivered takes 3 taps across 3 screens (BUG-2055), at a doorstep, in the rain, with a package in one hand. Diego texts his dispatcher instead (UXR-01).

## 5. Goals & success metrics

| Type | Metric | Target |
|------|--------|--------|
| Primary | % of stops marked delivered in-app with one tap, without a follow-up text to the dispatcher | Taps per delivery from 3 to 1. Numeric adoption target to be set after a pilot baseline **(assumption)** |
| Guardrail | Crash-free route sessions | Must not drop (BUG-2031) |
| Guardrail | Proof-of-delivery upload success rate | Must not drop (BUG-2061) |

## 6. Constraints

- Team: 2 engineers + 1 designer + 1 CS lead.
- 4-week pilot, 3 accounts. Proposed dates: kickoff Mon 2026-12-14, build complete Wed 2026-12-23, pilot live on all 3 accounts Mon 2027-01-04, readout and scale / pivot / kill decision Fri 2027-01-08.
- Quadrant rule from backlog scoring: B4-lite is effort 3 (descoped from B4, effort 4).

## 7. User stories and acceptance criteria (Must-haves)

**M1. As Diego, I want to mark a stop delivered with one tap from the stop card, so that I do not need to text my dispatcher.**
- Given a stop is active, when I tap Mark Delivered on the stop card, then the stop is completed with no further screens or dialogs.
- The flow takes exactly 1 tap (down from 3 taps across 3 screens).

**M2. As Diego, I want instant confirmation, so that I know it worked and do not tap again.**
- The stop shows a "Delivered" state immediately after the tap, without waiting for the network.
- The next stop becomes the active stop.

**M3. As Diego, I want delivery to work with weak or no signal, so that I can complete stops on rural routes.**
- With no connectivity, the tap completes the stop locally and shows a "pending sync" status.
- Queued completions sync automatically in order when the connection returns, and the status changes to "synced".
- No completion is lost if the app is closed or crashes before sync **(assumption: local persistence is feasible in the pilot window)**.

## 8. Edge cases

- **Offline / weak signal:** optimistic local complete, sync queue, visible status (M3).
- **Misfire:** a wrong one-tap needs undo (S1). Until S1 ships, the dispatcher can correct the status **(assumption)**.
- **Duplicate taps:** a second tap on an already delivered stop must not create a duplicate completion or a second sync event.
- **Long stop lists:** behaviour must hold with 40+ stops, where the app currently crashes (BUG-2031); the feature must not make this worse.
- **Sync conflict:** a stop reassigned by the dispatcher while Diego is offline **(assumption: needs a defined rule, see open questions)**.

### Gaps found while prototyping (added to the PRD)

Prototype: [prototype/index.html](prototype/index.html).

- **Pinned Mark Delivered needs a defined state before the route starts.** It is disabled until Start Route is tapped, and once the route is started the pinned Start Route is spent. Decision: Start Route is swapped for the route progress after starting **(assumption)**.
- **Undo must behave differently by sync state.** Undoing a queued (offline) delivery just cancels it in the queue. Undoing an already synced delivery needs a reversal to the server and a dispatcher-visible correction. Decision: the undo window is 5 seconds, and syncing waits until it closes **(assumption)**.
- **A duplicate tap must never skip a stop.** A fast double tap should complete only the current stop; the second tap acts on the next stop only if it is a separate deliberate tap, so the undo toast must make the last completed stop obvious.
- **The undo toast must not cover the next stop card.** It overlaps the bottom of the list on small phones.

## 9. Out of scope

See Won't Have (W1-W5). In particular: photo capture and upload retry (BUG-2061), push alerts (B6), analytics/ETA/reports, route optimization and GPS drift.

## 10. Open questions and risks

- Is one tap too easy to misfire without S1 undo? Pilot with S1 if capacity allows.
- What should happen when an offline completion conflicts with a dispatcher reassignment (BUG-2044)?
- What is the baseline one-tap rate, so the target can be set? **(assumption)**
- Risk: the 3-tap flow may be tied to required fields or proof-of-delivery steps; the research does not say. Confirm with the CS lead before build.
- Risk: queued sync may increase load on the weak-signal path that already causes photo upload failures (BUG-2061).

## 11. Rollout (pilot plan)

| Week | Dates (proposed) | Activity |
|------|------------------|----------|
| 1 | 14-18 Dec 2026 | Design and build start (designer, engineers) |
| 2 | 21-23 Dec 2026 | Build and internal test; CS lead preps pilot; build complete Wed 23 Dec |
| 3 | 28 Dec - 4 Jan | Staggered rollout to accounts 1-3; pilot live on all 3 accounts Mon 4 Jan |
| 4 | 4-8 Jan 2027 | Measure primary metric and guardrails; readout and scale / pivot / kill decision Fri 8 Jan |
