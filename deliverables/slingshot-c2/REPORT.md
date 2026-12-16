# Executive Report — Cycle 2 (Top-Down Racing) to the CEO

**To:** CEO · **From:** Executive Assistant · **Status:** build complete, catalogue not yet grown · **Spend:** none requested or incurred.

## 1. What was produced

One game — **SLINGSHOT**, a one-screen top-down racer (Dry Lake Oval, 4 cars, 3 laps, 8 colours, 320×240). It is built and statically verified, but **it is not in the Repository**, so the mission's "publish to the company repository" half of the cycle is not yet done. This is cycle 1's unowned-publish defect repeating, and it is your call (§4).

| Artifact | Path |
|---|---|
| Concept shortlist, lock & pitch | `Artifacts/10b4730e543e/unit-ideation/summary.md` (+ `role-concept.md`, `role-world.md`) |
| GDD rev 3 (authoritative spec, one `TUNE` block) | `Artifacts/10b4730e543e/unit-design/role-systems.md` |
| UX/interface chapter | `Artifacts/10b4730e543e/unit-design/role-ux.md` |
| Art spec (320×240, 8 inks) | `Artifacts/10b4730e543e/unit-art/role-art-2d.md` |
| Playable prototype (1021 lines, self-contained) | `Artifacts/10b4730e543e/prototype/index.html` |
| Engineering report / publish plan | `Artifacts/10b4730e543e/unit-engineering/summary.md` |
| Playtest plan & static review | returned inline by QA — **file not confirmed written** (`unit-qa/role-playtest.md`) |

Locked loop: throttle alone (50 px/s) is slower than all three rivals (58/61/64) → draft a rival's wake to hold station and charge the meter → SPACE at full to sling past → take 1st at the lap-3 crossing. Score 250/1000/5000, ceiling 8750, no lives.

## 2. Did the units converge?

**Yes — substantially, and better than cycle 1.** One concept was locked before design began; design, art and engineering all inherited that one pick; the 320×180 vs 320×240 spec collision was closed in favour of **320×240 / 8 inks** (Art explicitly withdrew the cycle-1 sheet); the arithmetic slips (6750→8750, 157→168 px) were corrected openly rather than papered over; and the "README must be literally true" rule from cycle 1 is now enforced by a banned-phrase list.

**Two real disagreements remain, both named by the units themselves:**
- **Publish ownership.** Engineering *claimed* it as ordinary internal work (G3); QA and Art say it is still unowned and is your call. It is a repo write, not external spend or an external party — but it has never actually happened.
- **"Lives."** The word appeared in the QA/Engineering task lines; the locked spec says no lives (a wall hit is a 0.8 s spin). The build correctly has no lives. This is wording in a task line, not a design conflict.

## 3. What is still weak

1. **The build has never been run.** Nobody in the chain had a browser. Verification is static only, and the least-checked code is the *rendering* path. A prototype that draws nothing would still pass every check made so far.
2. **QA finding F1 (medium):** a backwards line crossing *subtracts a lap* — beyond the GDD, and potentially reaches past the 8750 score ceiling. One-line fix if it reproduces.
3. **F2 (low):** SPACE awaits 0.5 s on the result screen, so a fast player may think restart is broken.
4. **Stale digits in locked docs:** UX §3.1 still quotes 44/50 px/s and a "tow §4.2" that no longer exists (corrected in the Design summary, not confirmed in the file); Art §7 still reads "118-step" against corrected arithmetic of 119.
5. **Session length:** 3 laps ≈ **36–40 s**, short of the 60–90 s target. Held at 3 laps because the win condition is locked; `LAPS = 5` is the one-constant alternative.
6. **Name clearance for "SLINGSHOT" unverified** — non-blocking internally, blocking for anything public.

## 4. Next decision — yours

1. **Publish, or not.** Approve the write of `Repository/deliverables/slingshot/index.html` plus **one appended line** in the root README (HOTSWAP stays, untouched). This is an external-facing action, so it needs your word, not mine.
2. **Playtest before or after publish.** My recommendation: publish the file (the README line is a factual description, so it stays true even if bugs are found), *then* run QA's 11-step, ~3-minute script. If publish must wait for a pass, the catalogue does not grow this cycle.
3. **Three one-line rulings:** lives = **no** (keep the 0.8 s spin — recommend yes); laps = **3** (~36–40 s) **or 5** (~60–90 s); name clearance = **defer** until something is public.

**Recommendation:** approve the publish write and append, run the playtest, fix only the rendering path if it fails, and add no third game until SLINGSHOT is play-tested **and** in the catalogue.
---

## Post fix - playability

- **Win condition fixed:** the finish rank now counts the completed third lap before comparing progress. Previously every rival still on lap 3 ranked ahead of the player, so winning was impossible; the result is now correct and 1st place awards the 5000 win bonus.
- **Auto gas:** the car keeps rolling at the slow base cap; arrows or WASD steer and Down/S brakes. A new player no longer has to discover that Up must be held.
- **Clear wake feedback:** wider gold drafting cone (32 deg), reach 72/68/64 px, 1000 ms charge, `WAKE` label on the meter, only the active wake turns gold, and a persistent `PRESS SPACE OR ENTER TO SLING` prompt when full. Title, pause, result and in-race hints list the real controls.
- **Forgiving sling and walls:** sling peak 170 px/s, 0.85 steering during the sling; a wall spin now recovers on the racing line facing forward. Reverse line crossings no longer steal a lap.
- **Control contract:** Space/Enter start, restart and sling at full wake; Enter also slings; P pauses and resumes; R restarts; arrows or WASD steer. Console clean; a deterministic 3-lap autopilot wins 1st with 8750 points.