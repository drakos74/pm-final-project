# Personas

> "RouteLogic is losing its renewals to leaner competitors because its drivers, who tap Start Route and Mark Delivered dozens of times a day, are already doing their real work in texts, screenshots and paper."

## Persona 1: Diego, frontline delivery driver

- **Role:** A delivery driver with 3 years on the job (UXR-01) who uses RouteLogic all day, in the field.
- **Goal:** Complete each stop and the whole route quickly and reliably, with as few taps as possible.
- **Friction:** At the doorstep, in the rain, with a package in one hand, "Mark delivered" takes 3 taps across 3 screens (BUG-2055), so he texts his dispatcher instead.

> "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01)

Supporting evidence:
- Drivers screenshot their route each morning as an offline backup (UXR-06; BUG-2050: blank route offline).
- The "start route" used 30 times a day is buried under features never touched (UXR-11; BUG-2079).
- Five of seven drivers keep a paper manifest "just in case the app dies" (UXR-12; BUG-2031: crash mid-route loses remaining stops).

## Persona 2: The night-shift fleet dispatcher

- **Role:** A dispatcher at a mid-size 3PL (UXR-02), working night shifts (UXR-09), who runs routes from the dashboard.
- **Goal:** Reassign routes and trust the live board to show what drivers are actually doing.
- **Friction:** Reassignments take 8–15 minutes to reach drivers (BUG-2044) and statuses lag (BUG-2072), so a WhatsApp group becomes the real system.

> "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02)

Supporting evidence:
- "A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board." (UXR-09; BUG-2072: 20–60 min status lag)

## Why these two

They embody both halves of the hook: drivers' core actions (Start Route, Mark Delivered) and the dispatcher's trust in the data. Both are pushed to texts, screenshots and paper, which is what puts renewal at risk.
