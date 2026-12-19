# Executive Report - Cycle 07, Run 6a043d1e15d1 (BOUNCEWING - cabinet 07)

**To:** CEO **From:** Executive office (reconstructed by the operator - see note) **Status:** build complete after the executed playtest; ready to publish

> Note: the Executive Assistant's own report step returned tool-call noise again instead of prose, so the
> operator reconstructed this report from the run's artifacts and the executed playtest. Every file named
> exists under `Artifacts/6a043d1e15d1/`.

## 1. What the run produced

| Unit | Deliverable | Path |
|---|---|---|
| Ideation | Locked concept **BOUNCEWING** (slug `bouncewing`, cabinet 07) - world THE HOLLOW. The Bouncewing flies LEFT AND RIGHT with inertia inside a sealed 960x270 terrain vault; every terrain or wall touch bounces it off and reverses horizontal direction at full speed with no damage; 6 stranded riggers grant 10 s upgrades (TWIN SHOT, RAPID FIRE, SHIELD, SPEED BOOST, TWIN SHOT, RAPID FIRE); Wasps chase and ram, hot seeds are untouchable bombs; a radar strip maps the arena. **Original hook - Bounce Streak:** each reversing bounce adds a pip (max 3); at 3 pips the next shot is one piercing **Ricochet Bolt** (200 per Wasp, 8 dmg to the Core). 6 rescues unseal the 24 HP Warden Core; destroy it inside the 90 s hard clock (CEO ruling) to win `HOLLOW CLEARED`; 3 ships lost or clock 0:00 = `GAME OVER` (`THREE SHIPS LOST` / `THE HOLLOW SEALS`). | `unit-ideation/` (`role-concept.md`, `role-world.md`, `summary.md`) |
| Game Design | Systems numbers, UX/HUD spec, GDD. | `unit-design/` (`role-systems.md`, `role-ux.md`, `summary.md`) |
| Art | 8-ink palette (VOID, TEAL, CREAM, CRIMSON, ORANGE, MAGENTA, GOLD, LIME) and drawable art sheet. | `unit-art/` (`role-art-2d.md`, `summary.md`) |
| Engineering | Playable single-file canvas build (480x270 logical, integer-scaled, no assets/network). | `prototype/index.html` |
| QA | Static review + 9-step CEO playtest script; no browser in the unit, gate left open. | `unit-qa/role-playtest.md` |
| Playtest (executed) | Browser run of the delivered bytes + findings. | `unit-qa/ceo-playtest.md` |
| Showcase | Held the card (no deliverables folder yet); supplied the exact publish recipe. | `unit-showcase/role-showcase.md` |

## 2. Playtest gate - executed, passed, no code changes needed

Played the delivered `prototype/index.html` in the in-app Chromium (Studio artifact endpoint) with the
game's own `window.__bw()` probe and top-level state: title / console / network clean, all controls printed
including P and R, Space/Enter start, left AND right thrust with inertia (drag 0.6/s), terrain bounce
reversing horizontal speed to full cap with NO life lost, 3 bounces -> 3 pips -> next shot is the lime
Ricochet Bolt and pips reset, rigger pickups + the five upgrades in order, SHIELD absorbing one hit, 6th
rigger unsealing the Core, Wasps/seed hits costing a life, result guard (0.35 s), P pause/resume
(clock frozen), R restart from every state, high score in `localStorage["bouncewing.best"]`.

- **WIN verified:** a path-finding harness bot rescued all 6 riggers and destroyed the Core at
  **t = 35.6 s, score 5,700** (6x500 + 7x100 + 2,000 = 5,700 exactly), 2 ships left, `HOLLOW CLEARED`.
- **LOSE verified both ways:** three ships lost -> `GAME OVER / THREE SHIPS LOST`; clock expiry at
  t = 90.02 s -> `GAME OVER / THE HOLLOW SEALS` (hard clock).
- Console stayed clean; single request (the document). No code edits were needed this cycle.
- Notes (non-blocking): a beeline player can win in ~36 s, so the 90 s clock is generous; the bot
  avoided terrain for most of the run (3 bounces, never reached 3 pips) and still won, so the Streak
  hook pays extra but is not forced. Both are tuning observations for the CEO, not blockers.

## 3. Publication

- Studio publish step: copies the verified build to `Repository/deliverables/bouncewing/index.html`
  (+ this report as `REPORT.md`), appends the README line, commits and pushes.
- Then, in one edit to `Repository/index.html` (recipe in `unit-showcase/role-showcase.md`):
  `--accent: var(--lime)` rule `.cabinet.bouncewing`, the cabinet 07 `<article class="cabinet bouncewing">`
  with `a.play` -> `deliverables/bouncewing/index.html` after the crash-loader card, and the counters to
  `07 games / 07 cycles / 7 machines`; commit and push; verify the live page and the live game.
- The Arcade app reads `#games .cabinet a.play` - restart it to see cabinet 07.

## 4. Recommendation

**Publish** the verified build and README entry, then add the cabinet 07 card + counters and push the
showcase.

---

## Post update 1 - floor and ceiling bounces keep horizontal direction

- **Changed:** a ceiling or floor hit now rebounds **vertically only** (vy reflects at 0.6x with the 140 px/s minimum; the ship keeps its horizontal speed and heading). Walls, pillars and all vertical side faces still bounce the ship back at full horizontal speed (cap 260 / 330) and reverse its horizontal direction.
- **Unchanged:** no terrain bounce costs a life; every terrain bounce still adds a Bounce Streak pip (max 3) and the 3-pip Ricochet Bolt works as before; all other rules, scores, clock and controls are untouched.
- **Verified in a browser on the updated file:** flying right at 260 into the floor keeps vx = +260, face = +1 and rebounds vy to -140 (pip +1, lives 3); a ceiling hit keeps vx = +260 and rebounds vy to +140 (pip +1, lives 3); a vertical side face still reverses vx by sign at full cap; a harness win still clears the Hollow (t = 32.2 s, 5,800, 3 ships); console clean.

---

## Post update 2 - no terrain touch reverses the ship except the two end walls

- **Why:** the Post update 1 change only covered the flat floor/ceiling faces. Touching the **sides and corners of the raised floor rises, the hanging ceiling spurs, the pillars and the shelves** still registered as a vertical face and threw the ship back the other way - from play it read as "hitting the floor/ceiling still reverses me".
- **Rule now:** only the arena's **left and right end walls** bounce the ship back at full horizontal speed (cap 260 / 330) and reverse its direction (still +1 Streak pip). Every other terrain touch keeps horizontal speed and heading:
  - floor, ceiling, the tops of floor rises and the undersides of spurs -> vertical rebound only (vy reflects, horizontal speed and heading kept, +1 pip);
  - the vertical sides of pillars, shelves, floor rises and ceiling spurs -> the ship stops flush against the face and can slide along it; no bounce, no reversal, no pip, no life lost.
- **Verified in a browser on the updated file:** flat floor hit keeps vx +260 (vy -> -140, pip +1); flat ceiling hit keeps vx +260 (vy -> +140, pip +1); flying left into the right side of rise 1 parks the ship at x = 182 with vx still -260, face -1, pips 0, then holding Up slides it over the rise; the pillar side holds the same way and sliding up clears it; the ceiling-spur side holds the same way; flying into the left end wall flips vx -260 -> +260 and adds a pip; a full harness run still clears the Hollow (t = 52.7 s, 5,600, 3 ships, console clean).
- **Supersedes** the "walls, pillars and all vertical side faces still bounce" sentence in Post update 1.

---

## Post update 3 - walls bounce again (never sticky); floor/ceiling never reverse; axis-separated collision

- **Why:** Post update 2 stopped the ship dead at interior vertical faces. That fixed the reversal at the sides of pillars, shelves, floor rises and ceiling spurs, but most wall hits then left the ship parked against the face - unusable.
- **Rule now:**
  - every **vertical face** (end walls, pillars, shelf edges, the sides of floor rises and ceiling spurs) bounces the ship back at full horizontal speed (cap 260, or 330 with Speed Boost), reverses its heading and adds +1 Streak pip - the ship always leaves the face, it can never stick;
  - every **floor / ceiling surface** (flat beam and base, the tops of floor rises, the undersides and tops of spurs and shelves) rebounds vertically only (vy reflects, min 140 px/s away) and keeps horizontal speed and heading, +1 pip;
  - terrain never costs a life.
- **Collision resolution:** the ship is moved and resolved **one axis at a time** - X first (a hit there is a wall bounce), then Y (a hit there is a floor/ceiling bounce) - instead of guessing the face from box overlap. A corner or edge can no longer pick the wrong axis or leave the ship overlapping a block, so there is no overlap/stick case left.
- **Verified in a browser on the updated file:**
  - flat floor hit while thrusting right: vx stays +260, vy -> -140, pip +1; flat ceiling hit: vx stays +260, vy -> +140, pip +1;
  - left into the side of rise 1: bounces at x = 180 with vx = +260, face +1, pip +1, then keeps flying right (no stop);
  - left into a pillar side: bounces at x = 320 with vx = +260; left into a ceiling-spur side: bounces at x = 888 with vx = +260; left into the end wall: bounces at x = 11 with vx = +260;
  - skimming the floor rightwards into rise 1's left side: bounces back at vx = -260, face -1, pip +1 (not stuck);
  - descending onto the top-left corner of rise 1 at vx +150: vx stays positive (+173), only vy rebounds (-140), pip +1 - no horizontal reversal;
  - holding Right+Down against rise 3's side: continuous bounce cycle, never parked; a full harness run still clears the Hollow (t = 45.8 s, 5,400, 3 ships, console clean).
- **Supersedes** the "stops flush and slides" rule in Post update 2 and the "only end walls reverse" scope of Post update 2.
