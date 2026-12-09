# Problem Hook Builder

## Chosen path

RouteLogic ("Velocity").

## The strategic crisis

If we do nothing for 12 months, RouteLogic goes from the powerful all-in-one platform to the bloated incumbent that a leaner, routing-only competitor replaces.

- Buyers love the admin reporting (UXR-10), but the people using it every day decide whether it gets adopted.
- Enterprise accounts are already evaluating a leaner competitor (UXR-04).
- Renewal is already flagged at risk (UXR-10).
- Each release adds features and removes none (UXR-11), so the gap widens.

## The moment of misery

The user is currently forced to work around the app, not with it.

- Drivers text the dispatcher to mark stops delivered (UXR-01), screenshot their route each morning (UXR-06) and carry a paper manifest, as five of seven do (UXR-12).
- Dispatchers run a WhatsApp group as "the real system" (UXR-02).
- Root causes: 3 taps across 3 screens for "Mark delivered" (BUG-2055), crashes mid-route (BUG-2031), blank offline route (BUG-2050), 8–15 minute delays on reassignments (BUG-2044).

## Problem hook

> "RouteLogic is losing its renewals to leaner competitors because its drivers, who tap Start Route and Mark Delivered dozens of times a day, are already doing their real work in texts, screenshots and paper."

## Value proposition

| | |
|---|---|
| **FOR (WHO)** | Frontline drivers and dispatchers at 3PL and enterprise fleet accounts |
| **WE WILL (VALUE)** | Make the core actions (Start Route, Mark Delivered, report a failed delivery) one-tap and reliable offline, with changes reaching drivers instantly, by stripping away legacy noise |
| **BECAUSE (WHY NOW)** | Renewal is at risk and a leaner competitor is already being evaluated, while every release currently adds clutter. |

## Stress test / cold read

### Is the business risk high enough?

Yes. A real churn threat, not a polish issue: enterprise accounts evaluating a competitor, a regional manager says renewal is at risk. Weak spot: evidence is 12 interviews and no revenue numbers; quantifying accounts at risk would harden it.

### Is the misery systemic or an edge case?

Systemic. Same pattern across drivers, dispatchers, warehouse leads and managers, in 4 of the 5 Critical and High bugs. All seven focus-group drivers ranked core-action speed above new features. Only GPS drift (BUG-2085) looks like a genuine edge case.

### Does the value proposition remove the obstacle?

Mostly. It fixes speed and clutter, but reliability (crashes, offline, sync lag) must be in scope too, or drivers will keep their paper backups.
