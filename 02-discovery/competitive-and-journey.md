# Competitive Analysis & Journey Map (Module 2)

> **Module 2 · Lab 2, ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md`, part of your submission.
> Do the lab in the **Module 2 · Lab 2 Guide** (linked from the Module 2 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses
- **Role: who are you solving for?:** Diego, a frontline delivery driver doing dozens of stops a day, often in rain and one-handed with a package.
- **Goal: what is this user ultimately trying to achieve?:** Complete each stop and the whole route quickly and reliably with as few taps as possible, without needing a backup system.
- **Friction: the main barrier (moment of misery) stopping them:** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055), so Diego texts his dispatcher instead; with crashes and blank offline routes, drivers keep paper manifests (UXR-01, UXR-12).
- **External tools the user is forced to use:** SMS/texting the dispatcher, phone calls to the office, a WhatsApp group, daily screenshots of the route, a paper manifest, and retaking proof-of-delivery photos.
- **The process: the 3 to 5 manual steps they take:** 1) Screenshot or print the route each morning as a backup (UXR-06, UXR-12). 2) On arrival, complete the delivery, then text or call the dispatcher instead of the 3-tap Mark Delivered (UXR-01). 3) Retake the proof-of-delivery photo up to three times because uploads fail silently (UXR-07, BUG-2061). 4) If the app crashes or goes offline, call the office to have stops read out, or use the paper manifest (UXR-03, BUG-2031, BUG-2050). 5) The dispatcher relays reassignments via WhatsApp (UXR-02).
- **Core frustration: where the process feels most "broken":** The 3-tap, 3-screen Mark Delivered (BUG-2055) at the doorstep pushes the whole workflow off-platform. Every workaround is duplicate effort and costs minutes per stop (20 minutes lost in UXR-03), the dispatcher board becomes untrusted (UXR-09), and the data lives outside the product so it cannot be analysed. This erodes adoption, puts renewal at risk and invites a leaner competitor (UXR-04, UXR-10).
- **The evidence: a quote or behavior from the research:** "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01). Five of seven drivers keep a paper manifest "just in case the app dies" (UXR-12).
- **Your journey map: a shareable link or the map file you committed:** [02-discovery/journey-map.md](journey-map.md)
