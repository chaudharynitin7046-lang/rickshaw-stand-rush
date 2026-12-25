# Rickshaw Stand Rush 3D 🛺

Original 3D auto-rickshaw driving game (Three.js, bundled inline — single `index.html`, no external assets except the Poki SDK). Built for Nitin; fully original name, mechanics, code and code-drawn 3D models.

Drive a detailed green/yellow Bajaj-RE-style auto-rickshaw (shield cowl, round headlamp, big windshield, ribbed black soft-top canopy, driver, bench, number plates) through a realistic 3D Indian city — textured asphalt roads with worn markings, zebra crossings, kerbs/footpaths, speed breakers; buildings with painted facades, balconies, AC units, Hindi sign boards, awnings and shop interiors; trees, lamps, chai stall, rickshaw stand, bus stop, birds and clouds. Traffic drives on the left, turns at junctions with indicators, brakes and horns; the fleet includes city bus, hatchback, sedan, SUV, tempo and scooter. Passengers are varied people (men/women/old man, saree/kurta/shirt, bags/phone) who wave, walk to the rickshaw, sit inside and celebrate at drop-off. Follow the HUD compass to the glowing drop ring + pin; fare + fast-drop tip + clean-streak combo + bonus seconds. Crashes cause damage and sluggish handling; 100% damage or time-out fails. Close chase camera (rickshaw big in frame), shadows, synthesized WebAudio (engine, horn, cash, crash).

## Controls
- **WASD / Arrow keys** — drive & steer
- **Space** — horn · **P / Esc** — pause · **R** — restart · **M** — mute
- **Mobile** — on-screen ◀ ▶ steer + GO! / BRAKE touch buttons; responsive, portrait-friendly

## 50 levels — hardness + psychology
Distance-calibrated difficulty with rhythm (full table: `agents/difficulty-table.md`): L1–5 onboarding (L1: 90s, 2 passengers, 0 obstacles, damage ×0.60), mechanics introduced one at a time (cones L2, parked L6, barriers L8, traffic L10), milestone spikes L10/20/30/40, breather levels L11/21/31/41, L50 final exam (10 passengers, 227s, 16 cones, 8 parked, 5 barriers, 5 traffic). Beatability harness: skilled margin L1 2.76× → L50 1.17× (tight but fair).
Psychology (no dark patterns): timer warnings, fare breakdown with explained tip, clean-drop combo streak, star-chase end screen with near-miss line, fail encouragement + specific tip, milestone teasers, stars /150, per-level best fare, daily goal + day streak — all local, additive `rsr3d_progress` fields (old saves compatible).

Collision uses oriented-rectangle hitboxes matched to visuals (rickshaw hitbox slightly smaller than model): damage only on real contact at speed, gentle touches slide, 1s post-crash cooldown.

## Files
- `game/index.html` — the game (single file, ~937 KB; Three.js r128 inlined)
- `rickshaw-stand-rush-poki.zip` — Poki pack (`index.html` at zip top level)
- `thumbnail-628.png` — 628×628 thumbnail from a real rendered frame
- `agents/` — specialist modules + notes + previews (rickshaw, buildings, roads, traffic, vehicles, bugs, UI, customers, difficulty) and `integrate.py` that assembles them
- `backup-pre-upgrade/` — pre-upgrade game backup

## Poki submission notes
- Poki is **curated**: developer application (playable link/video + 3 screenshots) + playtest/review before any listing. Not instant publish, acceptance not guaranteed.
- Poki SDK integrated with guards (`gameLoadingStart/Finished`, balanced `gameplayStart/Stop`, `commercialBreak` on level complete); runs standalone if SDK absent.
- Submit with Nitin's own Poki developer account. Not submitted yet — human playtest on a real phone/laptop first (headless tests only so far).
