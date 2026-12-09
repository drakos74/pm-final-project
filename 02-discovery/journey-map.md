# Journey Map: Diego, frontline delivery driver

Scores run from 1 (painful) to 5 (smooth).

```mermaid
journey
    title Diego's delivery day with RouteLogic
    section Morning prep
      Screenshot route as offline backup: 2: Diego
    section Start route
      Find buried Start Route button: 2: Diego
    section Arrive at stop
      Navigate on a possibly closed road: 2: Diego
    section Mark delivered
      3 taps across 3 screens, then text dispatcher: 1: Diego
    section Proof photo
      Retake photo up to 3 times, no confirmation: 1: Diego
    section Disruption/offline
      Crash or no signal, call office or use paper: 1: Diego
    section Day end
      Dispatcher board still shows stale statuses: 2: Diego
```

## Pain points

- **Morning prep:** no reliable offline stop list, so routes are screenshotted (UXR-06, BUG-2050).
- **Start route:** the action used 30 times a day is buried under features (UXR-11, BUG-2079).
- **Arrive at stop:** route optimization ignores closures and loading docks (UXR-05, BUG-2068).
- **Mark delivered:** 3 taps across 3 screens (BUG-2055), so Diego texts the dispatcher (UXR-01).
- **Proof photo:** uploads fail silently with no retry or confirmation (UXR-07, BUG-2061).
- **Disruption/offline:** crashes lose the remaining stops (UXR-03, BUG-2031); five of seven drivers carry paper (UXR-12).
- **Day end:** statuses lag on the dispatcher board (UXR-09, BUG-2072), so the board is not trusted.
