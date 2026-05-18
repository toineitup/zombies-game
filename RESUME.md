# UNDEAD COVENANT — Resume Doc for Fresh Session

This file is the **complete handoff** from a long-running Claude session that built a Portuguese-PT co-op zombies game in a single HTML file. A fresh Claude reading only this doc + the game file can pick up the remaining work without losing context.

---

## Project at a glance

- **File**: `/Users/toine/zombies-game/index.html` — single HTML file, ~10220 lines (after Visual Phase 4 shipped)
- **Tech**: vanilla JS canvas game, no deps, no build step
- **Language**: PT-PT (Portuguese from Portugal) user-facing strings
- **Players**: 2-player co-op same PC, with optional solo
- **Validation command** (run after every edit):
  ```
  node -e "const fs=require('fs');const h=fs.readFileSync('/Users/toine/zombies-game/index.html','utf8');const m=h.match(/<script>([\s\S]*?)<\/script>/);new Function(m[1]);console.log('JS parses OK');"
  ```

## How to use this doc

1. Read this whole file ONCE on a fresh session.
2. Glance at `/Users/toine/zombies-game/index.html` (don't load the full file into context — use `grep`/`Read` with offsets).
3. Use `TaskList` to see remaining tasks.
4. **Fire the next agent in the pipeline**, copying the exact prompt from "Queued agent prompts" below.
5. Wait for notification, mark task complete, fire next.

---

## Constraints (non-negotiable)

- Single file, no new dependencies.
- All user-facing strings in **PT-PT** (Portuguese from Portugal).
- One writer agent at a time — single file + no git = parallel writers race and corrupt each other. Read-only agents (audits) can run in parallel with one writer.
- Validate parse after every edit (command above). If parse fails, fix before continuing.
- Respect existing array caps: BULLETS_CAP 600, EFFECTS_CAP 220, PARTICLE_CAP 400, DAMAGE_NUMBERS_CAP 80, BLOOD_SPLATS_CAP 120, FLASH_MSGS_CAP 6, POWERUPS_CAP 40, PROJECTILES_CAP 80, BULLET_HOLE_CAP 80, SCORCH_CAP 30, DAMAGE_INDICATORS_CAP 16, PETS_CAP 6, BABIES_CAP 4, FALCONS_CAP 4, helis/ac130s/SENTRY_DROPS/predatorMarkers all capped.
- The cap idiom is `capArray(arr, CAP)` (helper exists since Fix-batch A).

---

## What's shipped (don't redo)

| Order | Feature | Notes |
|---|---|---|
| 1 | Hub map restructure | 6 enclosed rooms + Maternidade alcove + central commons + 6 buyable doors |
| 2 | Miguel poop boss | Every 3 rounds, poop bombs + lingering poop cloud DOT, +$1500 kill |
| 3 | Character select | 5 characters: Sobrevivente, Médico, Soldado, Batedor, Engenheiro |
| 4 | Killstreaks | UAV(5)/PACOTE(10)/SENTINELA(15)/PREDATOR(20)/HELI(25)/AC-130(30)/NUCLEAR(50). Keys: P1=`Z`, P2=`,`. Resets on goDown only. |
| 5 | Maternity room | Round 5 gated door. BABY_MAMA NPC, hold-to-impregnate, Baby ally with water gun, end-round random facts + Kiko insults |
| 6 | Alexi the Magi + Pyramid | Round-5 boss with arcane orbs + silly intros; defeat unlocks PIRÂMIDE portal in commons. Pyramid map has PaP + mystery box + Sand Oracle + Scarab Forge + sand traps. |
| 7 | Knife + Twincross + 4-slot loadout | Knife in slot 0 (locked). Twincross is mystery-box only. |
| 8 | Slimey Falkie | Falcon perk from rogue pool — circles parent, dives on zombies, own HP. |
| 9 | Revive mechanics | Allies (pet/baby/falcon) revive parent at 60% rate; last-man kill 1 zombie to self-revive; round-end mercy revive if any teammate survived. |
| 10 | Disco grenade | Rare drop, key `T` (P1) / `'` (P2), 280px radius, zombies dance for 8s. |
| 11 | Character refinement | Per-character mechanics (medic aura, soldado no-flinch + melee KB, batedor dash double-tap, engenheiro sentry repair, survivor pickup bonus) + sprite overlays (cap/coat/helmet/hood/goggles). |
| 12 | Fix-batch A (perf + dead code) | Light culling + pre-baked sprites, grid-query swaps in fireWeapon/projectiles, squared-distance booleans, capArray helper, INTERACT_RANGE + DISCO_RADIUS constants, damageIndicators cap, PETS_CAP enforced, pyromaniac wired, dead state removed, _timelord hoist. |
| 13 | Fix-batch B (localization) | 120 PT-PT translations across ROGUE_PERKS, PERK_MACHINES, menu ticker, accessibility tab, controls tab, game over, HUD canvas, killstreak flashes, banner, fictional weapons. KEEP: 'POOPIN!' Miguel meme, 'JACKPOT!', 'STREAK', brand-name weapons. |
| 14 | Visual Phase 1 — sprites | Outline pass + radial gradient body + limb sway + visible held weapon + idle breathing on all entities. |
| 15 | Motion Polish | Easing helpers (Ease.outQuad/outBack/outElastic/spring), recoil, hit flinch, down/up collapse, attack lunge, hit stagger, zombieFall, grenade tumble, door slide-open, mystery box vibration, perk picker stagger, banner spring, pause backdrop, damage number arc, camera zoom signed-sqrt. |
| 16 | Visual Phase 2 — particles | Bigger directional blood spatters (8-12 droplets, decals on land), shell casings with shadow+glint, smoke trails on projectiles, bullet tracers, layered explosion rewrite (3 gradients + shockwave ring + smoke remnants, cap 2 concurrent), hit-spark particles. |
| 17 | Visual Phase 3 — lighting | Per-room ambient tints (Armouria amber, CâmaraPaP magenta, Enfermaria sterile blue, Quartel green, Oficina teal, Cofre gold, Maternidade pink, pyramid sand-gold), muzzleCone effects, bloom retune (0.70 + second pass at 0.35), subtle hue drift across rounds. ROOM_RECTS + roomOf() helpers. |
| 18 | Menu Visuals 2 | Climbing zombie silhouettes, dust motes, pacing dark shadows, panel ambient pulse, title splatter on JOGAR click + splatBurst particles, mouse parallax on backdrop, custom blood-drip cursor. |
| 19 | Visual Phase 4 — map texturing | 4-color floor tile rotation, crack/scuff decals, recessed-mortar walls, random brick offsets, cracked bricks, per-room decorative props (crates, runes, red cross, lockers, tools, gold piles, pram, hieroglyphs), grass sway with grassTufts[] cap 60. **Report was truncated by rate limit but artifacts confirmed in file.** |

---

## What's queued (in order)

| # | Task | Type |
|---|---|---|
| 28 | Visual Phase 5 — Postprocessing | Writer |
| 29 | Visual Phase 6 — UI polish | Writer |
| 37 | QoL — Ping system | Writer |
| 38 | QoL — Round + PB chips | Writer |
| 39 | QoL — Wall-buy stat compare | Writer |
| 40 | QoL — Partner indicator | Writer |
| 41 | Named perk synergies | Writer |
| 18 | Final reviewer agent | Read-only audit |

Pipeline runs sequentially. Each agent fires after the previous completes notification.

---

## Queued agent prompts (verbatim)

### Agent: Visual Phase 5 — Postprocessing

```
VISUAL PHASE 5 — POSTPROCESSING on /Users/toine/zombies-game/index.html
(~10220 lines, single-file PT-PT co-op zombies). Postprocess pass only —
applied AFTER the light/bloom composite, BEFORE the HUD.

## Context
- Existing vignette pass at end of world render (search the radial-gradient
  vignette fill).
- ACCESS.highContrast and ACCESS.flashingReduced flags must short-circuit
  all postproc effects.
- game._emeraldFlashT and game._nukeFlashT may need to be added if not
  present; use existing flash fields if they exist.
- ROOM_RECTS + roomOf() exists from Phase 3 — use for map color grading.

## Deliver

### 1. Vignette pulse on low HP
- When any alive player.health < 0.4*maxHealth, the existing vignette
  intensifies and shifts toward red.
- Tint: lerp(currentVignette, rgba(120,0,0,0.5), 0.6) with pulse
  sin(game.time*4)*0.2 + 0.8.
- Stronger if the camera-target player is the low-HP one.

### 2. Chromatic aberration on hit
- When any player.hurtFlash > 0, draw the world canvas twice with slight
  horizontal RGB-channel offsets.
- Magnitude: clamp(hurtFlash/200 * 4px, 0, 4).
- Use globalCompositeOperation tricks: redraw red channel offset right,
  blue offset left.
- 120ms duration max. Skip entirely if ACCESS.flashingReduced.

### 3. Blood vignette overlay
- When ANY alive player < 25% HP, overlay a red blood-vignette radial
  gradient on screen edges at 0.6 alpha.
- Lerp into the regular low-HP vignette to avoid double-draw flash at
  the 25%/40% boundary.

### 4. Scanline shimmer
- During: emerald-recently-killed (track game._emeraldFlashT, set to 1.5
  in onZombieKilled when z.type === 'emerald'), nuke (game._nukeFlashT
  set to 2.0 in ksNuke or nuke powerup), and ANY time inside pyramid
  map: draw a faint 1-px scanline overlay at 0.08 alpha.
- Skip if ACCESS.flashingReduced.

### 5. Color grading per map
- Pyramid map: warm sepia LUT — overlay yellow-orange tint
  rgba(255,200,120,0.10) over the world.
- Hub: neutral (no overlay).

## Constraints
- All post effects are LAST in the world render order, AFTER bloom +
  vignette, BEFORE HUD.
- Skip every postproc if ACCESS.highContrast.
- Skip chromatic aberration + scanline if ACCESS.flashingReduced.
- Don't regress slow-mo overlay, banner overlay, pause panel.
- After each block validate:
  node -e "const fs=require('fs');const h=fs.readFileSync('/Users/toine/zombies-game/index.html','utf8');const m=h.match(/<script>([\s\S]*?)<\/script>/);new Function(m[1]);console.log('JS parses OK');"

## Report (under 280 words)
Line ranges, new tracked game flags, parse OK.
```

### Agent: Visual Phase 6 — UI polish

```
VISUAL PHASE 6 — UI POLISH on /Users/toine/zombies-game/index.html
(~10300 lines). UI/HUD/feedback polish only.

## Context
- spawnDamageNumber(x, y, n, color='#fff') exists. Pushes to damageNumbers.
- drawPlayerHUD draws character icon + name, kills, HP bar, money,
  PaP-tier weapon name, ammo, grenades + fart + condom + disco chips,
  killstreak badge with chip row tail, slot index, wall perk chips,
  rogue chips, partner-down message.
- roundStats banner already slides (see Motion Polish's outBack/outCubic).
- p._streakPopT animates the killstreak earn pop (also Motion Polish).
- Boss zombies: bruiser / shaman / reaper / miguel / magi. Each has
  `this.subtype` and `this.health/maxHealth`.

## Deliver

### 1. Damage number rewrite
- Add 1 px black stroke around every number for legibility.
- Slight random rotation (±0.15 rad) at spawn, locked through life
  (store d._rot at creation).
- Size scales with damage: font = clamp(11, 11 + log10(d)*4, 22) px.
- Critical hits (current color '#ff4') get a 4-6 point starburst
  drawn BEHIND the number, fading with life.

### 2. Animated HUD chip pop
- Perk chips + killstreak badges get a 0.7s ease-in pop animation on
  first appearance. Track per-perk first-seen via p._firstSeenT[id].
- Verify existing money tween still works.

### 3. Round-end stats slide-in (refinement)
- Add a header "RONDA N COMPLETA" in PaP magenta above the per-player
  kill icons.
- Per-player kill icons use the character icon next to the kill count.
- Use existing Motion Polish easing.

### 4. Boss healthbars at top
- When any boss zombie (subtype: bruiser/shaman/reaper/miguel/magi) is
  alive, pin a 400 px wide healthbar at top-center showing:
  - Boss icon (small colored circle in the boss's color)
  - Boss name (BRUISER / SHAMAN / REAPER / MIGUEL / ALEXI O MAGO)
  - Current/max HP
- Max 3 bars stacked vertically. If more than 3 bosses alive, the
  lowest-HP boss's bar pulses red instead of getting its own row.

### 5. Killstreak earn celebration (refinement)
- Already animates via p._streakPopT from Motion Polish. Add a brief
  scale-up 1.0 → 1.3 → 1.0 via outBack over 500 ms (motion polish may
  already do this — verify).

## Constraints
- Don't regress: character icon, condom-boy chip, ammo row, partner-down
  text, existing HUD layout.
- Postproc effects (chromatic aberration etc.) draw UNDER the HUD.
- All easing uses Ease.* helpers from Motion Polish.
- After each section validate (parse command above).

## Report (under 320 words)
Line ranges, font sizing curve, parse OK.
```

### Agent: QoL — Ping system

```
ADD A PING SYSTEM to /Users/toine/zombies-game/index.html.

## Spec
- Each player has a new key binding 'ping' (default P1='b', P2='/' — pick
  any free key; verify against existing P1_CONTROLS/P2_CONTROLS).
- Pressing ping places a colored marker (player's character color) at
  the player's current cursor/facing position, visible to BOTH players
  for 5 seconds.
- Marker render: pulsing ring + small triangle pointer at the position,
  on the world canvas.
- Minimap: show the ping as a larger dot in the player's color while
  active.
- If ping is OFF-screen for a viewer, draw a small directional arrow
  at the edge of THAT viewer's region of the screen pointing to the
  ping (split-screen aware if applicable).

## Implementation
- New array: pings = [] cap 4 (FIFO via capArray).
- New struct: {x, y, ownerColor, life, maxLife: 5}
- Effect render in main render loop after entities.
- Minimap render addition.
- Edge arrow render in HUD layer.

## Constraints
- Single file, PT-PT, no deps.
- Validate after each block (parse command).

## Report (under 200 words): line ranges, key chosen, parse OK.
```

### Agent: QoL — Round + PB chips

```
ADD ROUND NUMBER + PERSONAL-BEST HUD CHIPS to
/Users/toine/zombies-game/index.html.

## Spec
- Top-center HUD: pin a chip showing `RONDA N` (large, white) always
  visible above the existing round banner.
- Right next to it: a smaller chip `RECORDE: RN` showing the player's
  personal-best round count (stored in localStorage key 'undeadCovenantPB').
- On game over, if game.round > stored PB, update PB and flash
  `★ NOVO RECORDE: R${game.round} ★`.

## Implementation
- localStorage read on game start (handle SecurityError fallback).
- localStorage write on gameOver().
- HUD render in the existing top area.

## Constraints
- Single file, PT-PT.
- Validate (parse).

## Report (under 150 words): line ranges, parse OK.
```

### Agent: QoL — Wall-buy stat compare

```
ADD WALL-BUY STAT COMPARE to /Users/toine/zombies-game/index.html.

## Spec
- When a player is standing within INTERACT_RANGE of a wall-buy (BUY_STATIONS),
  render a small comparison block beside the buy:
  - "DANO: NEW vs CURRENT (▲/▼)" with color (green up, red down)
  - "CARREGADOR: NEW vs CURRENT"
  - "RESERVA: NEW vs CURRENT"
  - "CADÊNCIA: NEW vs CURRENT" (lower fireRate = better, invert arrow)
- Compare against the player's currentWeapon stats (read from WEAPONS).
- Only show for the CLOSEST player to the buy.

## Implementation
- New helper `drawBuyComparison(buy, player)` called from the BUY_STATIONS
  render block.
- Lightweight: position the block above or beside the buy station.
- Don't render if player.currentWeapon === buy.weapon (same weapon, no
  useful compare).

## Constraints
- Single file, PT-PT, no deps.
- Validate (parse).

## Report (under 200 words): line ranges, layout choice, parse OK.
```

### Agent: QoL — Partner indicator

```
ADD PARTNER LOW-HP / DOWN INDICATOR on /Users/toine/zombies-game/index.html.

## Spec
- Persistent colored arrow on the screen edge pointing toward the partner
  player IF the partner is alive but with hp < 30% OR partner is down.
- Color = partner's character color.
- Pulses faster when partner is down and bleedoutTime < 5 seconds.
- Only shown to the OTHER player (so each player sees an arrow pointing
  to THEIR teammate, not themselves).
- If partner is on-screen, don't draw (no need).

## Implementation
- In the HUD render block, for each player p, find their partner. Check
  conditions. If applicable, project partner position to screen edge in
  the direction from camera center to partner.
- Render as a triangle/arrow at the calculated edge position.
- Pulse intensity = base 1.0, +0.5*sin(time*8) if down+bleeding.

## Constraints
- Single file, PT-PT (no user-facing strings here actually).
- Validate (parse).

## Report (under 180 words): line ranges, screen-edge projection math,
parse OK.
```

### Agent: Named perk synergies

```
IMPLEMENT NAMED PERK SYNERGIES on /Users/toine/zombies-game/index.html.

[FULL SPEC — same as the prompt drafted earlier; see Resume doc Section
"Queued perk synergies prompt" if not duplicated here. Summary:]

- Declare SYNERGIES const with 5 named pairs:
  plagueCloud (lifesteal+chainreact, +50% chain heal),
  hotGlass (glasscannon+bloodlust, +15% fire rate at low HP),
  midasRain (kingmidas+money, +$15 per kill extra),
  frostfire (cold+burn, 2x burn DOT on frozen targets),
  neuroBomb (pyromaniac+necromancer, 10% explosion → ally).
- checkSynergies(p) called after applyRoguePerk.
- Each synergy applies its effect via .apply(p), sets a Set marker,
  flashes "★ SINERGIA: {name} ★", and a small shockwave.
- HUD synergy badge row above the existing rogue chip row.
- Reset on startGame.
- Wire necromancer if not wired (5% kill → charmed ally spawn, additive
  with neuroBomb's chance).

## Constraints
- Synergies are ADDITIVE not replacements (each pair must still work
  in isolation).
- No new globals beyond SYNERGIES + checkSynergies + p.rogueSynergies.
- Validate after each section.

## Report (under 300 words): line ranges, per-synergy wiring summary,
necromancer wiring status, parse OK.
```

### Agent: Final reviewer (read-only)

```
FINAL REVIEWER for the entire UNDEAD COVENANT pipeline. Read-only audit.

## STEP 1 — Parse check
Run the standard parse command. Confirm "JS parses OK". If not, STOP and
report exact parse error with line.

## STEP 2 — File stats
Report line count and grep-locate the major sections:
- "let WALLS", "class Zombie", "class Player", "function update(",
  "function render(", "function startGame", "function drawPlayerHUD",
  "const CHARACTERS", "const KILLSTREAKS", "const MAPS", "class Baby",
  "class Falcon", "MAGI_INTROS", "twincross", "Slimey Falkie",
  "ROOM_RECTS", "SYNERGIES", "pings", "personalBest"

## STEP 3 — Findings (categories A–K)

A. DEAD CODE / DUPLICATES: functions or constants defined twice; globals
   declared but never read.
B. PLAYER CONSTRUCTOR INTEGRITY: every this.* field from every agent
   coexists; no clobbering.
C. HUD OVERFLOW: drawPlayerHUD draws character + kills + HP + money +
   PaP-tier weapon name + ammo + grenades/fart/condom/disco/dash chips +
   killstreak badge + slot + wall perk chips + rogue chips + synergy
   pills + partner-down + pings. Verify y-offsets fit panel height.
D. ROUND TRIGGERS: round 3 → Miguel; round 5 → Alexi + Maternity gate +
   legendary perks; round 5+3 simultaneity = both Miguel+Alexi; every-5
   boss still fires alongside.
E. ARRAY CAPS: every array has FIFO cap or bounded spawn. List
   any missing.
F. NAV / DOOR FLOW: every new door fires navMarkDirty() on open.
   Maternity respects _gatedUntilRound:5. Pyramid portal only after
   _magiDefeated. loadMap save/restore symmetrically handles all
   map-scoped arrays.
G. PORTUGUESE CONSISTENCY: any English-only user-facing string still
   present (search for "PRESS", "READY", "ROUND COMPLETE", "STREAK",
   "DEFEATED"). Skip KEEPS (POOPIN!, JACKPOT, STREAK).
H. CONTRADICTORY DESIGN: killstreak resets only on goDown; 4-slot
   never replaces slot 0 (knife); PaP cap 5; emerald drops $2000 to
   ALL bypassing multipliers.
I. PERFORMANCE: any new per-frame O(N²) without zombieGridQuery; any
   new Map/Array allocation per frame in hot path.
J. SAVE-STATE SYMMETRY: every per-map struct in BOTH save-back and
   restore halves of loadMap.
K. VISUAL LAYERING: documented draw order intact (shadow → outline →
   body → specials → status auras → hit flash → bloom → vignette →
   postproc → HUD).

## REPORT (under 800 words)
Markdown sections A-K. File:line + one-line fix per finding. "Clean."
where a category has no findings.
```

---

## Design decisions made

These were chosen explicitly during the session and should not be revisited:

- **Knife in slot 0 is LOCKED.** Wall-buy and mystery-box replace logic skips slot 0. Cycle key still allows selecting it.
- **Twincross is mystery-box-only** (`cost:0`, added to `MYSTERY_POOL`, not in `RARE_WEAPONS`).
- **Slimey Falkie** is the user's chosen falcon-pet name. An earlier offered name was a slur and was declined; this is the final approved name.
- **Alexi the Magi** (silly wizard, not "Faraó Apodrecido") is the round-5 boss. Pyramid map stays as the unlocked dungeon — explained in-fiction as Alexi's sanctum built atop an older pyramid.
- **Miguel** poop boss spawns every 3 rounds; rounds divisible by both 3 and 5 (e.g. round 15) spawn BOTH Miguel and a standard boss.
- **Disco grenade** is a rare drop (~0.8%), separate from fart bomb; keys T (P1), apostrophe (P2).
- **Maternity room** unlocks at round 5 via $1500 door.
- **Killstreak NUKE routes through `onZombieKilled`** (Fix-batch A) so it correctly fires Miguel's poop cloud + $1500 bonus + perk picker.
- **Round-end mercy revive** already existed in `endRound`; was confirmed working in the audit.
- **PaP cost cap at $15000 (Lv5)**; weapon-name color tiers magenta/cyan/gold/violet/holographic-rainbow.
- **PT-PT keep-list**: `'you know how miguel be!! POOPIN!'` (Miguel voice meme), `'JACKPOT!'`, `'STREAK'`, all brand-name weapons (M1911, AK-47, MP5, L96A1, SPAS-12, Ray Gun, Wunderwaffe, etc.).
- **Pyromaniac perk** was wired in Fix-batch A — `+30%` AOE damage on explosive bullets when player has the perk.

---

## Audit findings still actionable

These came from the perf and dead-code audits. Most were applied in Fix-batch A; what remains:

- Visual Phases 2-6 should NOT introduce new per-frame O(N²) loops; use `zombieGridQuery` always.
- Visual Phase 5 should be conservative on chromatic aberration cost — cap at 4px offset, 120ms duration.
- Final reviewer should verify the `_lightSpriteCache` Map stays at the 96-entry cap (it's LRU-cleared).
- Final reviewer should verify `pets.push` site still has the `capArray(pets, PETS_CAP)` call before push.

---

## Constraints the next session will hit

- **File-state protection**: if you try to Edit and the file has changed since your Read, the Edit fails and you must re-Read. This is correct behavior — don't fight it; just re-read.
- **Single writer at a time**: spawning two writer agents in parallel WILL race. The harness offers `isolation: "worktree"` for true parallel writes, but the project is not a git repo so this requires `git init` first. If parallel writers are desired, init git and use worktrees.
- **Read-only agents (audits, content generators) can run in parallel** with each other AND with a writer.
- **Rate limits**: this session hit a rate limit during Visual Phase 4. The agent's report was truncated to just the rate-limit message, but artifacts shipped before truncation. If a similar truncation happens, verify with grep+parse rather than trusting the empty report.

---

## How to continue in this fresh session

1. Read this whole file once.
2. Run the parse command above to confirm file is healthy.
3. Run `TaskList` to see remaining tasks (#28, #29, #37, #38, #39, #40, #41, #18).
4. Mark task #28 (Visual Phase 5) as in_progress.
5. Spawn Agent for Visual Phase 5 using the verbatim prompt in this doc.
6. When notified, mark complete and proceed to Visual Phase 6.
7. Repeat through #18 (final reviewer).
8. When the reviewer reports, share its findings with the user.

After the pipeline finishes, all major features are shipped. The user can playtest.

---

*Generated at the end of a long session that landed: full map restructure + 19 feature/polish phases. Total work shipped: ~6000 added lines, ~20 agent runs, ~120 PT-PT translations, ~150 perf+correctness fixes. File integrity: JS parses clean as of doc creation.*
