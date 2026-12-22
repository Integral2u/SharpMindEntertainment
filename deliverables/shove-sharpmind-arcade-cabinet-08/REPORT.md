# KNUCKLE HEAT — SharpMind Arcade cabinet 08

Single-file, self-contained HTML canvas arcade game from the SharpMind Company workflow.

- **Published game:** `deliverables/shove-sharpmind-arcade-cabinet-08/index.html`
- **Hero:** Jansen
- **Goal:** fight through three levels to rescue his girlfriend Renee
- **Style:** retro side-scrolling one-button brawler

## The loop

Jansen walks the belt and shoves (Space). A shoved thug flies backwards and knocks down
any grunts lined up behind him, so a good angle chains hits into a combo. Bosses cannot
be shoved directly; knock a grunt into them instead (later bosses need a chained grunt
to break through).

- **Levels:** RIVETS STREET → MARKET BACKLOT → THE LOCK
- **Bosses:** BRASSNECK / TWO-COAT / THE KEEPER
- **Win:** defeat the Level 3 boss to drop the gate and rescue Renee (`RENEE IS SAFE`)
- **Lose:** health reaches zero (`GAME OVER`); best score is kept in `localStorage["shove.best"]`

## Controls

| Input | Action |
|---|---|
| Arrows / WASD | Move and change lane |
| Space | Shove / start |
| Enter | Start / restart |
| P | Pause / resume |
| R | Replay |

Gamepad baseline: A shove, B enter, Y pause, X replay.

## Publication notes

- Added to the Retro Arcade showcase as cabinet **08** — **Knuckle Heat**.
- README and showcase link use the published folder path above.
- Post update renamed the game from its original working title **SHOVE** to **KNUCKLE HEAT**
  and named the hero **Jansen** and the rescued character **Renee**. The localStorage key
  `shove.best` was intentionally left unchanged so existing best scores survive the rename.

## Gameplay fixes

- Chained shoves now bowl grunts **only in the same lane as the launched grunt**; grunts in the
  other lane are no longer knocked down regardless of height.
- The boss stays at his right-side anchor (x >= 780 on L1/L2, x >= 800 on L3) instead of chasing
  all the way to the left edge.
- Boss collision is now a compact contact box with **no push-back** — Jansen can pass through
  BRASSNECK (taking at most one 2-pip contact hit thanks to the 0.6 s grace) instead of being
  walled off by an invisible box.
- The boss is a bottom-lane (front lane) fighter: on the top/back lane Jansen can walk **behind
  him without contact or attack damage**. Boss contact and swing hits only resolve on the
  bottom lane, while launched grunts still damage the boss from either lane.
- **Horizontal scroller:** the city, reflections and lane guides now scroll with Jansen as he
  advances right through the waves (camera follows him up to a two-screen belt). When the boss
  arrives the camera locks for the boss arena, the street stops scrolling, and boss-phase grunts
  walk on screen from the right edge instead of popping in front of the boss.
- **Layered draw order:** grunts are drawn first, then Jansen, then the boss. Both grunts and
  the player are always behind the boss silhouette when overlapping.
- **Active bosses:** bosses switch between the low and high lanes every 3–5.5 seconds with a
  smooth 420 ms eased hop (no jump), throw a projectile every 4–7 seconds (dodge by changing
  lane), and have a wider horizontal chase range (`BOSS_X_MIN` 600/600/620, max 860) with a
  little more speed. Contact and swing damage follow the boss's current lane.
- **50/50 passer grunts:** half of all spawned grunts are passers that keep walking in their
  entry direction straight past the boss and player, ignoring attack stops and grunt spacing,
  and leave the far side of the screen. The other half stop, telegraph and attack as before.
- The skyline is now **opaque** blue buildings in three solid blue shades (`#15364D`, `#1E4B70`,
  `#2A5F8F`) with opaque amber windows (`#C0923B`) and rooftop antennae, replacing the old
  translucent dark maroon blocks that blended into Jansen's cap.
