# Problem Hook & Value Proposition (Module 1)

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md`, part of your submission.
> Do the lab in the **Module 1 · Lab 2 Guide** (linked from the Module 1 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Lab 1 discovery map lands in `strategic-map.md`.)
> If we do nothing for 12 months, the company will…
> The user is currently forced to…
> We must solve [business risk] by addressing [user pain]…
> For **[who]**, we will **[value]** because **[urgent why]**.

## Responses
- **Chosen path (StreamLine, RouteLogic or your own):** RouteLogic ("Velocity").
- **Strategic crisis: if the company does nothing for 12 months, what happens to its market position?:** RouteLogic goes from the powerful all-in-one platform to the bloated incumbent that a leaner, routing-only competitor replaces. Enterprise accounts are already evaluating a leaner competitor (UXR-04), renewal is already flagged at risk (UXR-10), and each release adds features and removes none (UXR-11), so the gap widens. Buyers love the admin reporting (UXR-10), but the people using it every day decide whether it gets adopted.
- **Moment of misery: what is the user doing outside the product because it is not serving them?:** The user is forced to work around the app, not with it. Drivers text the dispatcher to mark stops delivered (UXR-01), screenshot their route each morning (UXR-06) and carry a paper manifest, as five of seven do (UXR-12). Dispatchers run a WhatsApp group as "the real system" (UXR-02). Root causes: 3 taps across 3 screens for "Mark delivered" (BUG-2055), crashes mid-route (BUG-2031), blank offline route (BUG-2050), 8–15 minute delays on reassignments (BUG-2044).
- **Problem hook: the business risk and user pain in one urgent sentence:** "RouteLogic is losing its renewals to leaner competitors because its drivers, who tap Start Route and Mark Delivered dozens of times a day, are already doing their real work in texts, screenshots and paper."
- **Value proposition: the new value of your initiative, and why it is urgent to launch now:** **FOR** frontline drivers and dispatchers at 3PL and enterprise fleet accounts, **WE WILL** make the core actions (Start Route, Mark Delivered, report a failed delivery) one-tap and reliable offline, with changes reaching drivers instantly, by stripping away legacy noise, **BECAUSE** renewal is at risk and a leaner competitor is already being evaluated, while every release currently adds clutter.

## Cold-read your own hook
- **Is the business risk high enough to justify a new initiative?:** Yes. A real churn threat, not a polish issue: enterprise accounts are evaluating a competitor (UXR-04) and a regional manager says renewal is at risk (UXR-10). Weak spot: evidence is 12 interviews and no revenue numbers; quantifying accounts at risk would harden it.
- **Is the moment of misery a systemic problem or an edge case?:** Systemic. Same pattern across drivers, dispatchers, warehouse leads and managers, in 4 of the 5 Critical and High bugs. All seven focus-group drivers ranked core-action speed above new features. Only GPS drift (BUG-2085) looks like a genuine edge case.
- **Does the value proposition remove the obstacle you identified?:** Mostly. It fixes speed and clutter, but reliability (crashes, offline, sync lag) must be in scope too, or drivers will keep their paper backups.
