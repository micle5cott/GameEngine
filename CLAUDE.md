# Shooter Game — Master Development Guide

> Extraction shooter in the style of Escape from Tarkov, built in Roblox Studio.
> Development proceeds **chronologically from player login to logout**, one section at a time.
> Each section must be **>80% complete** before moving to the next.

---

## Current status & next steps (snapshot 2026-11-27, latest commit `2be71bd`)

> One-screen summary for the next session. The details live in the sections below; keep this block current, and replace it (don't append) when the status changes.

**Where the game is:** every phase of the player journey is built, from loading screen to logout (Phases 1–9). Each is tested in Studio offline. What's still untested needs the live game or a second player (see NEEDS MIKE).
- **Menus and stash:** loading screen, main menu (3D forest scene), stash with item pictures, pockets / rig / backpack grids, overflow, gun modding, traders (2), level / XP.
- **Raid flow:** map select → raid prep (insurance) → matchmaking → raid → results screen. Save v5 is idempotent: a raid result applied twice doesn't duplicate items.
- **Raid gameplay:**
  - six guns with real meshes (AK-74, AKM, MP5, Mosin, PM, Glock 17) plus attachments
  - server-checked hits with lag compensation, limb health, fall damage
  - Scavs: patrol, gradual detection, squad callouts, sidesteps, seeded outfits
  - loot crates and loose loot with built models, bodies you can loot
  - Feel P1–P5: movement, sway, stamina, weight, lean, stances, head bob, ADS delay, wall pushback, F8 tuning panel
- **Maps:** Greywater County is the main map (Scavs-only PvE): code-built enterable buildings, banked roads, 1 173 mesh trees, rocks, bushes, client grass. Industrial Zone is a gray-box. Feel test range.
- **Visual quality pass** (top priority, section below): items 1–5 done (item pictures, UI look, loot models, Scav outfits, Greywater trees / rocks / bushes / grass). Items 6 (little details) and 7 (real arms) not started.
- **Not built yet:** audio (design written in `docs/AUDIO_LIGHTING_ARCHITECTURE.md`, waiting for the user's approval); real first-person arms (hands are placeholder blocks); shotgun; trader loyalty / stock; skills; a credits screen for the CC BY models; the separate raid place (`RAID_PLACE_ID`). Publishing stays blocked (Open Cloud key returns 401, `.env` is off-limits).

**Next steps (in this order):**
1. **Visual pass item 6 — little details, visuals first:** muzzle flash + light, bullet impacts by material (dust / sparks / decal, pooled), shell ejection, hit markers, a smoother HUD (health figure, ammo, stamina). Every look value goes in a LOOK table / `Config/LookConfig` with F8 sliders. **No sound code until the user approves the audio design**; gun / footstep / reload sounds wait for that.
2. **Visual pass item 7 — real first-person arms** (gloved hands on every gun, the hip pose from "Look target — map, weapon pose, FOV"). Measure and report the current pose / FOV first; the user tunes the final numbers.
3. **Leftovers of the pass:**
   - map-select cards still have empty preview images
   - the day raid look / haze is a proposal waiting for the user (NEEDS MIKE #12b)
   - an in-game credits screen before advertising
4. **Then back to raising phases toward 100%**, as the gaps listed in each phase allow. Anything needing the live game, a second player or a design call goes to NEEDS MIKE.

**Waiting on the user (most important first; full list in NEEDS MIKE):**
- look at the real gun models and the ADS eye positions (#00)
- the gun modding Studio checks (#0)
- feel playtests: P4 and P5 (#0a, #0b), movement / feel batch (#11)
- the 2-player PvP test (#1)
- Scav difficulty (#2)
- live DataStore / teleport (#5)
- approve the audio design
- accept or reject the day look values (#12b)
- save the place in Studio so `ServerStorage.MapArt.Greywater` is kept (#12)

---

## ⚠⚠ TOP PRIORITY NOW — VISUAL QUALITY PASS (set by the user 2026-11-27)

> **The overall visible quality of everything is the #1 goal right now.** The game has to *look* good enough to advertise. Gameplay systems are far enough along; what players see in screenshots, trailers and their first minute is what's holding it back. Target: an **80 % solution for every item below, not 100 % for a few**. Every new feature from here on must also look finished, not placeholder. The guns (real meshes) are the quality bar the rest has to reach.
> Night-raid brightness is the user's own job (F8 `world.*`); don't touch it.

**Survey (2026-11-27, before the pass):**
- Main menu is a bare black screen with text buttons
- Stash items are flat coloured boxes with text, no pictures; equipped slots show text only
- Loot containers are single plain blocks, and loose loot is a small block
- Scavs are default grey Roblox avatars carrying a real gun
- Greywater: crude spiky low-poly trees, a flat dark ground with sparse grass cards, and a dim blue daytime look
- Hands are placeholder blocks
- No impact effects, few sounds

**Game plan (in this order; each item done = it looks right in a screenshot):**
1. **Item pictures everywhere (stash, rig / pockets / backpack, loadout slots, loot panels, traders, raid prep, results, modding).** `ItemVisuals` (ReplicatedStorage) builds a small 3D model per item id: guns and attachments via `GunModel`, everything else from parts (bandage roll, pill bottle, syringe, water bottle, ration box, ammo box, helmet, headset, balaclava, vest, rig, backpack, tape, bolts, wire). `ItemIcon` renders it in a ViewportFrame fitted to the item's grid footprint (rotated items too), on a darker Tarkov-style tile with a thin category tint. Names become short labels in the tile corner, stack counts in the other corner. No asset uploads needed.
2. **UI look (all screens):** `UITheme` gets a condensed military font, panel gradients and edges, corner brackets, hover / press states, and click / hover sounds. Main menu: a full-bleed 3D background (ViewportFrame scene: gun on a crate, slow camera drift, vignette and haze) instead of black, a bigger title block, and a version tag. Then stash, raid prep, map select, traders, results and the HUD in the same style.
3. **Loot in the world:** each container type gets a built model (wooden ration crate, white / red med case, red toolbox, long green weapon crate with handles, grey loose items use `ItemVisuals`). Visual-only parts stay non-collide and non-query (rule from Phase 6).
4. **Scavs:** procedural outfits from parts and colours, varied per Scav (tracksuit / camo / work-jacket colours, beanie / cap / helmet, balaclava or face, chest rig or vest, backpack sometimes), picked by a seed so each Scav looks different.
5. **Greywater ground and trees:** better trees (tall, thin spruce / pine, bare lower trunks, layered crowns), denser grass and ground variation (`MaterialVariant`s on the ground mesh or Terrain grass if it fits), rocks, and haze toward the "Look target" below. Daytime lighting presets proposed as F8 values for the user to accept (old values listed in NEEDS MIKE).
6. **Little details:** muzzle flash and light, bullet impacts (dust / sparks / decal by material), shell ejection, gun / footstep / reload / UI sounds (Roblox's own free audio), hit markers, smoother HUD (health figure, ammo, stamina).
7. **Hands:** real arms in first person (needed for the weapon pose in the Look target). Biggest single item; after 1–6.

**Rules for the pass:** placeholder-free where it's seen; every look value tunable in one place (UITheme / a `Config/LookConfig`); performance checked (instance count, ViewportFrames only for visible tiles); screenshot before / after each item; commit per item; the reviewer only for server-side changes (loot boxes, Scavs).

**Progress:** (update as items land)
- **1 Item pictures ✅** `214055a` (stash, rig / pockets / pack, loadout slots) + `13b2089` (traders, raid prep, loot, results, modding)
- **2 UI look ✅** `54c8a05`: UITheme Oswald title font, `UITheme.LOOK` (panel gradient / edge / brackets / hover / press / sounds), `UITheme.decorate(frame, opts)` on every screen's panels; main menu = ViewportFrame scene (AKM on a crate, camera drift, vignette, haze), title block, version tag. Left: map-select cards still have empty preview images (`MapCatalog previewImage` = 0)
- **2b Reference-style UI** (user's Tarkov screenshots, `docs/reference/ui/`): `5a6097f` main menu = hazy forest clearing + centred plain-text list; `39eae62` stash: slanted tab plates (`UITheme.plate`), hatched empty slots (`UITheme.hatch`) with a pale ghost of the item type, dark filled slots with a category wash (`LOOK.slotTint`), right-click menu with drawn icons (`UITheme.icon`, `LOOK.ctxMenu`, DISCARD red), stats row under the weapons (weight kg coloured at `weight.light` / `heavy`, loadout value ₽, insured n / slots; `LOOK.stats`). `14fd1c5` MapSelection, RaidPrep, Traders and PostRaid in the same style (plates, icons, hatched slots)
- **3 Loot in the world ✅** `ad54830`: `LootVisuals` (ReplicatedStorage, colours in its `LOOK` table) builds a wooden ration crate, white med case with red crosses, red toolbox, long green weapon crate with end handles and a jacket; loose items reuse `ItemVisuals`, laid on their thinnest side with a seeded random yaw. `LootService` keeps the original loot part as the invisible prompt / reach / LOS anchor and parents the model to it (removed on take / teardown); every visual part is anchored, non-collide, non-query, no shadow. Checked in a Greywater raid: 25 / 25 spots dressed, 0 colliding or queryable visual parts. Bodies unchanged
- **4 Scavs ✅** `aa324c2`: `Util/ScavOutfit` (server, colours / weights / sizes in its `LOOK` table) dresses each Scav from a per-spawn seed (clothes style + stripes / camo patches / work bands, headgear, face cover, rig / vest, pack sometimes); parts in `model.Outfit`, welded, massless, non-collide / non-query / no touch / no shadow. Greywater raid: 17 Scavs, 407 parts (6–33 each), 0 colliding / queryable. Screenshot not taken (Studio viewport rendered blank). Next: item 5 (Greywater ground and trees)
- **5 Greywater ground and trees — trees / rocks / bushes ✅** `d0e8a33`: Blender-built meshes (`tools/blender/gw_vegetation.py` → `assets/weapons/upload/greywater_vegetation.glb`, asset `112708250491909`) planted by `Greywater.lua` step 5b at the 1151 tree spots baked from the art forest (`Maps/GreywaterTrees`, bake script `tools/studio/bake_greywater_trees.lua`), plus meadow lone trees, rocks and bushes around trees; the art forest meshes are dropped. Spruce = bare trunk + layered crown (two tints), pine = tall bare trunk + flat top canopy, broadleaf = birch-coloured trunk + clustered crowns, a few snags. Every look value in the `VEG` table (seed 2711). Greywater raid: 1173 trees, 210 rocks, 338 bushes, 3479 parts; 0 soft parts colliding / queryable; whole map build 3.8 s. **Grass ✅** `edbab50`: `GrassController` (client) draws pooled tuft meshes (asset `124934982246681`, SmoothPlastic, colours in its `LOOK` table) on a fixed 1.1 m world grid within 42 m of the camera, only on ground tagged `GrassGround` (ponds `GrassWater` stay bare); noise patches set bare ground, density and dry / green; all numbers FeelConfig `grass.*` (F8). Greywater raid: ~2.9k tufts, frame 6.1 ms avg / 8.1 ms p95. Haze / day look stays a proposal (NEEDS MIKE #12b). Next: item 6 (little details)

---

## ⚠ EXTENDED DIRECTIVE — keep going until the user wakes (set 2026-11-25, 02:29)

> Extends the overnight directive below. Work through everything you can; do not wait for the user. Anything only the user can judge or do goes in **NEEDS MIKE** (bottom of this section) — flag it and move on. Phases 7–9 are now in scope; publishing and `.env` are still off-limits.

**Order of work:**
1. **Fix what you already flagged that doesn't need the user:** Scav animation (check whether they slide; make them walk/run), hip-fire climbing over the target at 10 m (check the cause; fix it if it's a bug, flag it if it's tuning), convert `Maps/Industrial` loot spots / Scav zones and `Maps/FeelRange` to meters via `Units`. Do **not** retune Scav difficulty or other feel numbers — that's the user's call; list current values in NEEDS MIKE.
2. **Phase 7 — Post-raid:** design it Tarkov-style (survived = keep raid inventory + equipped gear; killed/MIA = lose equipped + raid inventory except insured items, which return after a delay; ammo brought in is consumed). Results screen with kills, XP placeholder and items gained/lost. This changes the stash save: add a `version` field and a migration in `sanitize()`, keep old saves loading, apply every raid result **server-side in one UpdateAsync**, and make it idempotent (a raid result applied twice must not duplicate items). Add body loot (players and Scavs) since it feeds this.
3. **Gun menu / weapon modding:** an attachment system (slots per weapon, e.g. muzzle, sight, foregrip, stock, magazine), stats changed by attachments (FeelConfig-driven), a modding screen reachable from the stash (right-click → MODIFY), server-validated like every inventory op.
4. **Phase 8 — Traders (basic):** 2 placeholder traders, buy/sell via server-validated inventory ops, prices from ItemModule; unlock the TRADERS button.
5. **Phase 9 — Progression (basic):** player level + XP from raid results (kill, survive, loot value), saved with the stash; show level in the menu.
6. **Then raise the >80% phases toward 100%:** overflow-items UI (Phase 3 known gap), POCKETS as a real container, rig/backpack containers, anything else listed as a gap. Items that need the live game (DataStore with API access, teleport to the raid place, 2-player PvP) go in NEEDS MIKE with exact steps.

**Rules:** same as the overnight directive (targeted CLAUDE.md edits only, git commit per working step, `roblox-code-reviewer` per the Review Workflow below (not before every commit), server-authoritative everything, meters via `Units`). Designs for Phases 7–9 are **drafts for the user to review** — note the key design choices in the Decisions Log. If a step would break existing saves or can't be done safely, skip it and flag it.

**NEEDS MIKE** (things the user must personally check, do or decide — keep this list current, most important first):
00. **Real AK-74, AKM, MP5, Mosin, PM and Glock 17 models are in — look at them** (2026-11-26, commit `6b6334c`; AKM asset `74182096324665`, same author, wood furniture, same mounts minus the 45-round mag; MP5 asset `109550668629219`, same author, 2026-11-27 — aimed, its front post sits centred in the rear drum, but with `weapons.mp5.ads.z` −0.30 the eye is 0.35 m behind the drum and the butt plate shows at the bottom of the view; about −0.08 puts the eye at the stock, your F8 call; Mosin asset `81279220620598`, TastyTony, CC BY 4.0, 2026-11-27 — wood stock, bolt on the right; aimed, the front post sits just above the rear sight leaf; the 4x scope hides the leaf; firing not re-checked by hand: simulated clicks didn't fire any gun in this test, the fire path is unchanged; PM asset `96613167439462`, notcplkerry, 2026-11-27 — aimed, the front post sits at screen centre; the placeholder hand blocks are big next to it; Glock asset `78571179212861`, 5Nikitos5, 2026-11-27 — aimed, the front post sits at screen centre above the hand block; the source slide was thin, widened ×1.4): the Low-Poly AK-74M (notcplkerry, CC BY 4.0, `CREDITS.md`) is uploaded as asset `139123139444374` and used by `GunModel` for the viewmodel, third person and Scavs (placeholder blocks while the meshes load or if they fail). Check in the range (F8 RANGE): how it sits in first person, the iron sights at ADS (rear sight on the mesh at z −0.188 m; the eye position is your F8 call), and every attachment on it (suppressor / brake on the muzzle, polymer stock and 45-round mag got their own mesh mounts). Hands are still the placeholder blocks. Next: real optic meshes (sources in `assets/weapons/source/`), then real hands. **CC BY needs credits:** an in-game credits screen + the credits in the experience description before advertising (`CREDITS.md` lists them)
0. **Gun modding: Studio checks** (committed `1c37b20`):
   - Stash → right-click AK-74 → MODIFY → attach each part; check the 3D preview, the stat preview colours, DETACH puts the part back in the grid, swapping sights returns the old one to the grid
   - Equip the modded AK as PRIMARY → F8 RANGE: 45-round mag shows 45 (no longer in the starter kit: buy it from QUARTERMASTER first), reload slower, 4x scope zooms (ADS FOV 18°), suppressor/brake visible, recoil lower with stock + grip
   - Raid: suppressed shots shouldn't pull Scavs from farther than ~21 m (hear range 60 m × 0.35); die with the AK insured but the scope uninsured → results LOST shows the scope, INSURED shows the AK; the body holds the scope
   - Raid Prep: a partly insured AK shows only the uninsured parts' cost
0a. **Feel P5 playtest** (ADS delay, head bob, wall pushback — commit `a986ebc`; `Feel/AimGate`, `Feel/HeadBob` + `HeadBobController`, `Feel/WallPushback`; F8 sliders `adsDelayIn/Out`, `bob`, `weapons.<id>.wall`). Checks all PASS: ADS starts 0.067 s after the press, fully aimed 0.433 s, a 0.03 s tap never aims, release 0.050 s; bob walk 2.00 steps/s, camera ±0.020 m, roll 0.20° (sprint 3.65 steps/s, ±0.050 m, 0.50°; none standing / in the air; × 0.25 aimed); wall: walking into a wall stops the eye 0.34 m from it; AK slides back 0.25 m then tilts toward 85° up / 25° side / −20° roll only as far as needed (0.70 m → 41 %, 0.50 m → 71 %, 0.34 m → 91 %, muzzle clear down to 0.30 m), no fire / ADS at ≥ 50 % tilt; PM 0.15 m / 70° / 20° / −15°; spring 98 % in 0.25 s. Your calls: bob size, wall pose angles, the delays and spring times. Not live-checked yet: firing blocked against the wall, the tilt seen in first person
0b. **Feel P4 playtest** (stamina, weight, walk steps, lean — commit `56cb28d`; numbers in Phase 6b → Feel P4): in the range and a raid, sprint until empty (HUD bar), aim the AK until the arms run out (breathing sway grows), wheel through the 6 walk speeds, hold Q / E around a corner. Your calls: **hold vs toggle** for lean (built as hold), the lean angle / offset (14°, 0.25 m), stamina times (sprint 12 s, refill 10 s, aim 20 s), weight limits (25 / 55 / 75 kg), HUD size and place. In a 2-player test, check the other player sees the lean. Also watch walk / run animations while leaned: the server edits the Waist RigAttachment (Roblox's docs advise against it); measured walking backwards leaned right, the body roll wobbles −10.7…−17.9° (target −14°). If it looks wrong, the fallback is a replicated lean attribute applied to `Transform` on every peer
1. **2-player PvP test** (only you can run it): Studio → Test → Clients and Servers, 2 players → both deploy to Industrial (same time slot) → shoot each other. Expect: damage only between players in the same raid, a kill gives outcome KILLED IN ACTION.
2. **Scav difficulty** (your tuning call): `src/ReplicatedStorage/Config/ScavConfig.lua`. 2026-11-25 (you: "too deadly with their detection"): detection is now gradual. Each Scav fills an awareness meter per player it can see; at 1 it engages, above `suspicious` it stops and turns to look. Being hit or shot at still alarms it at once. Playtest it. Current values:
   - detection: **noticeNear 0.4 s** (0 m) → **noticeFar 3.0 s** (at 50 m), × peripheralMul 2.5 at the cone edge, × behindMul 3.0 behind, × **stillMul 1.6** standing still, × sprintMul 0.6 sprinting, × alertMul 0.5 when already alert; forgetRate 0.35/s out of sight (not for its current combat target); suspicious 0.4. Raise noticeNear/noticeFar or stillMul to make them slower to spot you
   - sense: viewRange 50 m, viewFov 120°, closeRange 6 m, hearRange 60 m, nearMiss 4 m, **reaction 0.6 s**, loseTime 4 s, searchTime 15 s, **spawnGrace 10 s**
   - shoot: burst 2–5, pause 0.35–0.9 s, **spread 1.6°** (settled; 1.6° ≈ 1.4 m at 50 m), **spreadStart 5.0°**, **settleTime 2.0 s**, moveSpread 1.0°/(m/s), headChance 0.12, maxRange 120 m
   - move: patrol 1.4 m/s, search 3.0 m/s, **spawnClear 30 m**
   - Easiest knobs to make them weaker: raise `spread` (e.g. 3°), `reaction` (e.g. 1.0 s), `settleTime`.
3. **Hip-fire climb at 10 m is tuning, not a bug** (your call): AK-74 full auto, the camera pitch per shot (measured with the real Spring/Recoil code) is 0, 1.43, 2.33, 2.61, 2.79, 3.18, 3.53, 3.61, 3.53° — max 3.61° = **0.63 m above the aim point at 10 m** (30 shots: max 4.14° = 0.72 m). Semi at 4 shots/s: max 0.71° = 0.12 m. Knobs in `FeelConfig` `weapons.ak74`: `camUp` 1.4, `camUpRandom` 0.3, `burstGrowth` 0.10, `burstCap` 6, `camStiffness` 180, `camDamping` 1.0, `hipSpread` 2.0°. Lowering `camUp` or `burstGrowth`, or raising `camStiffness`, keeps auto fire on target.
4. **Scav animation — look at it** (fixed, eyes needed): Scavs now play idle/walk/run/fall (`Util/NpcAnimator`). Check in a raid that the walk cycle matches their speed and doesn't look like skating.
5. **Live DataStore + teleport** (needs Studio API access / the raid place): unchanged from Phase 4/5 notes. Add for Phase 7: with API access on, die in a raid with insured gear → stop/start play → the stash must show the lost gear gone and the insured items back after 60 s (Studio delay, also with API access on; 600 s on live servers) (save v2 round-trip).
6. **Phase 7 / 9 placeholder numbers** (your call): insurance return delay `ItemModule.INSURANCE_RETURN_SECONDS` = 600 s live, `INSURANCE_RETURN_SECONDS_STUDIO` = 60 s in Studio (Tarkov is hours; an offline Studio stash is thrown away when play stops, so 10 min looked like lost gear); body search 4 s (`LootConfig.BODY`); XP in `Config/ProgressionConfig` `XP` = Scav kill 100, PMC kill 300, survived 300, +1 XP per 100 ₽ found; level curve `STEP` 1000 (L2 at 1 000, L3 at 3 000, L10 at 45 000), `MAX_LEVEL` 50. The level is derived from xp, so changing the curve is safe for saves.
7. **Trader numbers + live trading** (your call / needs API access): `Config/TraderConfig` markups 1.10 / 1.20, sell rates 0.60 / 0.50, offer lists — all placeholders. With Studio API access on (or a published test): buy and sell, rejoin, the stash and balance must match. Outside Studio an offline stash refuses trades (TRADING UNAVAILABLE).
8. **Publishing save v2/v3/v4/v5 (when you publish):** v5 (2026-11-26) only marks the new guns / calibers: a v4 server would delete them as unknown items, so it refuses a v5 save instead. Every new item id needs a version bump until `clean()` keeps unknown items instead of dropping them (reviewer's suggestion, later). shut down / migrate all old servers at the same time — an old (v1) server loading a newer save writes it back without `insuranceReturns`/`appliedRaids`/`xp` (pending insured items lost) and drops attachment items. v2 servers refuse v3 saves and v3 servers refuse v4 saves (offline session); v1 servers don't check versions. Also test a server shutdown with a player in a raid: the outcome must be "aborted" (stash unchanged). If it shows "left" (gear lost), PlayerRemoving fired before BindToClose — tell me and I'll defer the decision a frame.
9. **Pockets / rig / backpack containers — built on your request (2026-11-25), check in Studio:** the stash's left panel now shows the loadout plus POCKETS (4×1, 1×1 items only) and, when equipped, the CHEST RIG (4×2) and ASSAULT PACK (5×5) grids; the stash grid is on the right. Pack them before the raid (save v4); in raid you carry exactly those grids, pickup fills rig → pockets → backpack. Check: drag items into pockets / rig / pack, unequip a full rig (it keeps its contents), deploy → the raid loot panel shows the same items, extract → they come back; die → they're lost (insured rig returns **empty**). Known limits / your calls:
   - **Old (v3) saves migrate with empty pockets and empty containers**: the starter ammo sits in the stash, so pack ammo into the rig/pockets before deploying or you start with an empty magazine reserve
   - **Looted weapons go into an empty PRIMARY / SECONDARY / HOLSTER slot** (built on your request): check in a raid with nothing equipped → take a Scav's AK → "+ AK-74 → PRIMARY", you're armed (mag starts empty, R to reload from picked-up ammo); extract → it's equipped in the stash (uninsured); die → it's on your body / LOST. With all three weapon slots full a looted gun still can't be taken (`full`)
   - **Weapon switching, keys 1 / 2 / 3** (PRIMARY / SECONDARY / HOLSTER, built on your request): each gun keeps its own magazine while stowed; a newly drawn gun loads from the raid ammo; no shot or reload for `drawTime` 0.8 s (placeholder, FeelConfig `weapons.ak74.stats.drawTime`), HUD shows "SECONDARY · DRAWING". Tested in Studio: PRIMARY 25 / SECONDARY 27 rounds kept across switches, shots during the draw refused, extract → both magazines back in the pockets (60 + 28 picked up − 8 fired = 80). Check by hand: the viewmodel rises after a switch, 1/2/3 while a loot panel is open do nothing
   - **PM pistol is armed now (slot 3, HOLSTER)** — semi only (B does nothing), 8 rounds 9×18, reload 1.9 s, draw 0.5 s, damage 38, range 150 m, all placeholders in FeelConfig `weapons.pistol_pm`. Tested in Studio range: 3 single shots + a held trigger = 4 shots, R reloads to 8, 1 ↔ 3 switches AK "PRIMARY · AUTO" ↔ PM "HOLSTER · SEMI". **Your eyes needed:** the placeholder viewmodel (blocky hands, grip angle), the pistol's recoil / ADS feel (F8 sliders), and a raid with only a PM equipped (it should arm on landing)
   - **Rigs / backpacks can be taken from bodies and loot into an empty TACTICAL RIG / BACKPACK slot** (2026-11-25): it opens a new, empty raid grid ("+ Chest Rig → TACTICAL RIG"); extract → equipped in the stash with what you packed into it (fresh id, uninsured; stashed if the slot was filled meanwhile); die → lost with its contents. Tested in Studio: rig taken → CHEST RIG 4×2 grid, extracted → stash `equipment.tactical_rig` = chest_rig, new id. With the slot already filled (equipped at deploy) a rig still can't be taken (`full`; no in-raid gear swap). Check by hand: take a rig from a Scav/player body, loot into it, extract
   - Items inside an unequipped rig/backpack stay inside it but can't be reached until it's equipped again; a container with contents can't be discarded or sold
9a. **New guns + Scav behaviour (2026-11-26, commits `77091ef` / `fdde96a`), all PLACEHOLDER numbers — your call:**
   - Gun stats in FeelConfig `weapons.<id>.stats`: AKM 600 rpm / 30 / dmg 58 / 500 m / reload 2.7 s; MP5 800 rpm / 30 / dmg 34 / 200 m / 2.3 s; Mosin bolt 40 rpm (1.5 s cycle) / 5 / dmg 95 / 900 m / 3.4 s, semi only; Glock 17 semi / 17 / dmg 36 / 150 m / 1.8 s. Prices / weights in ItemModule (AKM 27 000 ₽ 3.3 kg, MP5 19 000 ₽ 2.5 kg, Mosin 24 000 ₽ 4.0 kg, Glock 12 500 ₽ 0.7 kg)
   - Scav guns `ScavConfig.WEAPONS` weights AK-74 4 / AKM 2 / MP5 2 / Mosin 1 (the body drops that gun + its ammo)
   - `ScavConfig.group`: callout 30 m, cooldown 5 s, awareBoost 0.5; `ScavConfig.combat`: strafe chance 0.6, 1.5–3.5 m at 2 m/s, single-shot pause 0.6 s (Mosin)
   - Check in a raid: each gun fires / reloads / ADS in the range (F8 RANGE with it equipped), placeholder models look OK, the Mosin feels like a bolt gun, Scavs sidestep between bursts and come running when another Scav starts shooting
   - Not built: a shotgun (needs multi-pellet hits on the server)
   - Reviewer suggestion, not applied (your tuning call): a Scav that is sidestepping still shoots with fully settled spread; adding its own speed to `moveSpread` would make strafing Scavs less accurate
10. **PMC-kill XP can be farmed** (your call, later): a PMC kill gives 300 XP in any outcome, so two colluding accounts can trade kills. Options when it matters: cap PMC-kill XP per raid / per victim per day, or only award it on survival.
11. **Movement / feel batch (2026-11-26, commits `65204b7` … `3c93381`), all PLACEHOLDER numbers, F8 sliders — your call / your eyes:**
   - **Stances** (C crouch / X prone toggles; FeelConfig `stance`): crouch eye −0.28 m (this rig allows ~0.29 m max), prone hips −0.49 m, speed × 0.60 / × 0.25, spread × 0.80 / × 0.60, recoil × 0.85 / × 0.70, 0.30 s / 0.80 s. No real crouch / prone animations (the server bends the legs / lays the body) — check how it looks to others
   - **Fall damage** (server, `FallDamageService`, FeelConfig `fall`): safe 2.5 m, deadly 8 m = 65 HP per leg (keeps rising past it). Measured from landing speed, so ladders / ramps do nothing. The character's physics are client-owned, so a cheating client could fake a soft landing
   - **Weight inertia** `weight.inertiaMul` 1.5: accel / decel / turn times × 1.5 at 55 kg (× 1 at 25 kg)
   - **Obstacles** (F8 CHECKS / FeelCmd `obstacles`, all PASS): steps 0.14 / 0.28 m walk up, 0.42 / 0.56 blocked; boxes 0.28 walk, 0.56 / 0.84 m jump (the 0.84 m jump is effectively a mantle — your call if that's too high), 1.12+ blocked; 1.12 m doorway passes; ramps 10–40° climb. `movement.stepDown` 0.42 m. Fixed: legs no longer drain sprinting into a wall; no air push into walls (no more hanging on / creeping up tall boxes)
   - **From the Tarkov mechanics video** (`3c93381`, F8 `moves` check all PASS):
     - **Direction speed:** `movement.sideMul` 0.85 / `backMul` 0.70 — **this changes the current feel** (sideways 1.19 m/s, backwards 0.98 m/s); set both to 1 to switch it off. The backward walk also reaches its lower top speed sooner (ramp rate = walk / accelTime)
     - **Strafe spam:** `movement.strafeSpam` A/D reversals within 0.5 s cost 20 % each, down to 50 %, 1 level forgotten per 0.8 s (flip every 0.2 s for 3 s → 50 %, back to 100 % after 2.4 s still)
     - **Moving aim:** `aimMove` hip spread +0.6°, ADS +0.25° per m/s of movement (sideways × 1.5, × weight inertia); aimed wobble 0.12° per m/s in step with the footsteps
     - **Landing dip:** `bob.landDip` 0.04 m over 0.3 s, × fall speed (up to × 2)
     - **Own legs visible** in first person (`layers.body`)
     - Tap distances (info, judge the smallest step): 0.05 s → 0.010 m, 0.10 s → 0.034 m, 0.20 s → 0.143 m
     - Not possible yet: a camera tied to the body animation (no real animations); inertia-driven animation blending
12a. **Raid smoke test (2026-11-27)** — your eyes needed:
   - **Night raids are nearly black** (Greywater slot at 21:30): a fresh player can't see anything. Your call on F8 `world.*` night values (ambient / exposure) or a night-vision item later
   - **A Scav 20 m away killed a standing player in about 2 s** (test setup: the Scav was moved onto the player while it stood still). Real play will differ, but first raids may feel harsh; knobs in NEEDS MIKE #2
   - **The starter kit is now equipped** (see Phase 4). Dying loses it all (Tarkov rule), so a new player who dies on raid 1 restarts with 250 000 ₽ and the traders. Your call whether a first-raid safety net is wanted
   - Simulated mouse clicks can't fire guns in automated tests (the Input Action System ignores them); `player.WeaponContext.Fire:Fire(true/false)` does, with the cursor locked and no panel open (3 shots acked in the range)
12b. **Proposed daytime raid look (visual pass item 5, 2026-11-27) — your call, nothing changed yet:** the day raid reads dim and blue (dark crowns, dark ground). Suggested F8 `world.*` day values, current → proposed: `brightness` 2.2 → 3.0, `exposure` −0.15 → 0.10, `outdoorAmbient` 0.42 → 0.50, `saturation` −0.25 → −0.15, `contrast` 0.10 → 0.08, `density` 0.34 → 0.30, `haze` 1.8 → 2.2, `sunRays` 0.05 → 0.12. Night values untouched. Try them on F8 in a day raid; EXPORT if you like them
12. **Greywater (2026-11-26, commit `758dbe6`) — your save / your eyes:**
   - **Save the place in Studio (Ctrl+S):** the imported art lives in `ServerStorage.MapArt.Greywater` in the place file only (Rojo doesn't sync it). Without a save, raids fall back to the old procedural blockout
   - Look at the roads and rail on the slopes (banked, with verges where they stand above the ground) and the raid atmosphere at dawn / day / night (F8 `world.*`)
   - Deep fills: a road can stand up to ~8 m above a dip on a verge; say if you'd rather it dip with the ground
   - Buildings are now built in code (2026-11-27, see Phase 6a): walk into each one, check the doorways / steps / windows and that the loot inside feels right. Hairline cracks in the landscape collision (tile v2_030) are covered by `CollisionFill` but are best fixed in the source

---

## ⚠ CURRENT DIRECTIVE — overnight autonomous run (set by the user 2026-11-25, 01:08)

> The user is asleep. This directive overrides "stop after each feel phase for playtest" (feel-spec) and "prompt the user before moving to the next phase" (Notes) **for this run only**. Every other rule still applies (reviews, docs lookups, hooks, server authority).

**Goal 1 — one working gun, basic level.** Any single weapon (use the AK-74 already in ItemModule). Done when, in the FeelRange and in a raid:
- it can be held in first person (simple viewmodel, placeholder model OK), aimed down sights (RMB), and you can walk/sprint with it (no firing while sprinting)
- it fires (LMB, semi + full auto), uses ammo, reloads (R), with basic two-part recoil (camera + gun kick) driven by FeelConfig
- **hits are decided by the server** (server-side raycast validation: fire rate, ammo, distance, line of sight); damage is applied to a placeholder target dummy in FeelRange
- all new tunables live in FeelConfig, in meters (see Units & Realism)

Keep it basic — sway, bob, lean, stamina, weight, wall pushback (Feel P4/P5) are **skipped for now**, not deleted from the plan.

**Goal 2 — then continue Phase 6 (in this order):**
1. Health system with limb damage (so the gun has something to hurt; dummies + players)
2. Player vs player damage in raids (server-authoritative)
3. Loot spawning (containers/loose loot in Industrial, picked up into a raid inventory)
4. AI Scavs (basic patrol + shoot, PathfindingService)

**Rules for the run:**
- Commit to git after each working step with a clear message; never commit `.env`
- Run the `roblox-code-reviewer` subagent at the end of each goal/step and fix its blockers
- Do NOT touch Phase 7+ (post-raid, traders, progression), the stash save format, or publishing
- If blocked on something only the user can do (Studio settings, assets, a design decision), note it below and move to the next item instead of stopping
- Edit this file with targeted edits only (never rewrite it from an old copy) — a stale full rewrite on 2026-11-25 wiped the Feel P1 notes
- When finished or stuck, write a short **Morning report** at the end of this section: what works, check numbers, what to playtest, open questions

**Morning report (2026-11-25, updated after the continued run):**
- **Done, commit `18689bf`:**
  - Goal 1, the AK-74, works in FeelRange and in a raid:
    - viewmodel, ADS on RMB, semi/auto (B), reload on R
    - no firing while sprinting
    - two-part recoil from FeelConfig
    - server-checked hits: rate, ammo, range, LOS, zone
    - 10/25/50 m dummies in the range
  - Limb health (`HealthService`) with a body-status HUD (`HealthHudController`). Health resets to full on raid spawn.
- **What was tested:**
  - Range: 9-shot burst at the 10 m dummy, all 9 accepted. Head 35 → 0 (dead), stomach 70 → 20.
  - Reload took ~2.6 s. ADS FOV is 55. No shots while sprinting.
  - Raid: AK-74 equipped, 60 rounds in the stash gave 30 in the mag + 30 reserve. 10 shots + R left 30 / 20.
- **Checks PASS:**
  - walk accel 0.335 s, decel 0.244 s
  - sprint accel 0.479 s, decel 0.400 s
  - turn90 walk 0.162 s, sprint 0.238 s
  - jump apex 0.44 m, airtime 0.580 s
  - ADS 0.367 s
  - recoil recovery 0.022° at 0.6 s
  - camera kick overshoot 0 %, settles 0.517 s
  - gun kick overshoot 2.1 %
- **Done after that (each reviewed by `roblox-code-reviewer`, findings fixed):**
  - `50b5b5a` review fixes for the gun: the server resolves the limb itself, no self-hits, tighter origin slack, tracers only to the same zone, FeelSync clamped to slider ranges
  - `fa6dc37` loot: containers (SEARCH, server-timed) and loose items (TAKE) in Industrial, in-memory raid inventory grid, picked-up 5.45 feeds the reserve; `UIFocus` frees the mouse while a loot panel is open
  - `94e22ae` AI Scavs: 8 per Industrial raid in 5 zones; patrol → combat → search; PathfindingService; sight, hearing, near-miss alarm; burst fire through the same server hit path as players. Also fixed: you now spawn facing into the map (the camera kept its old heading)
- **What was tested (Studio, offline):**
  - Loot: a ration crate search finished and the items could be taken; ammo pickup capped at 30 in the mag + reserve as expected
  - Scavs: 8 spawn (440 HP each, same limb health as players), all patrol 4–30 studs per 10 s and stay grounded, no two overlap
  - Scav vs you: one placed 11 m ahead reacted in 0.21 s, first hit at 0.9 s, killed you in 3.3 s
  - You vs Scav: 6 server-checked AK shots (ammo 30 → 24) killed one; the body falls in one piece
  - Hearing: 20 shots at spawn → Scavs within 60 m walked toward the noise during the burst; two engaged from ~47–50 m
  - Spawn safety: survived 20 s idle at spawn B (Scavs keep 30 m from spawns, ignore you for 10 s after spawning)
- **Not done / needs you:**
  - PvP is coded (same-zone damage) but untested: needs Test → Clients and Servers with 2 players
  - Feel P2–P5 polish (sway, bob, lean, stamina, weight) skipped as the directive said
- **Playtest:**
  - Scav lethality: they are deadly at 40–50 m (`ScavConfig.shoot` spread / `sense.reaction`)
  - `spawnGrace` 10 s and `spawnClear` 30 m on a ~112 m map
  - ~~Do Scavs animate or slide?~~ They slid (the Animate LocalScript never runs for a server NPC); fixed in the extended run (`Util/NpcAnimator`)
  - hip-fire feel: at 10 m most shots climb over the target (measured: tuning, not a bug — see NEEDS MIKE)
  - dummy HP billboard visibility, health HUD size, loot panel layout
- **Open questions (Phase 7 and later):**
  - ~~Stash ammo is counted, not consumed; raid inventory dropped at raid end~~ Done in Phase 7 (extended run): raid results applied to the stash
  - ~~No body loot~~ Done in Phase 7; the raid grid is still pockets only until rigs/backpacks get containers
  - ~~No lag compensation yet~~ Done: `Services/LagCompensation` (see Architecture)
  - ~~Loot spot and Scav zone coordinates in `Maps/Industrial` are still studs~~ All MapKit map modules are in meters now (extended run, geometry unchanged; `TargetDummy` keeps R15 stud sizes as an engine-boundary rig)

---

## Visual Identity

| Element | Style |
|---|---|
| Genre | Dark, gritty extraction shooter |
| Font | Military stencil (Tarkov-style) — all-caps, bold, blocky |
| Color palette | Desaturated, dark, militaristic |
| Art direction | Dark + cinematic — full-bleed cover art, atmospheric overlays |
| Assets | Placeholder-first; all swappable via clearly tagged asset IDs |

---

### Look target — map, weapon pose, FOV (user, 2026-11-27; future update, not started)

> Reference screenshots (third-party, local only, git-ignored): `docs/reference/look/` — `01_meadow_hip`, `02_overcast_hip`, `03_forest_sunrays_scope`, `04_overlook_scope`. Match the **style**, don't copy another game's map layout or assets.

- **Map look (Greywater):** dense boreal forest — tall, thin spruce / pine (bare lower trunks, crowns high up), with gaps and meadows between them. Waist-high grass with dry yellow patches, low bushes, dirt tracks and bare soil, grey rocks and boulders, small ponds. Rolling hills with a rocky slope or quarry face. Man-made props in the woods: power-line pylons with cables, a radio mast, wreckage. Distant tree lines fade into blue-grey haze (strong aerial perspective).
- **Light / colour:** natural, slightly desaturated greens and browns. Daytime is bright and hazy with soft shadows; low sun gives sun rays and bloom through the trunks; there is also an overcast variant (flat grey sky, softer contrast). Tie it into `Feel/RaidAtmosphere` and the F8 `world.*` sliders.
- **Weapon pose (hip):** the gun sits low in the bottom-right quarter of the screen, angled in so the barrel and front sight point toward the centre, just below it. The handguard and receiver are large in the foreground, the stock runs off the bottom-right edge, and both gloved hands are visible (support hand on the handguard). The pose is relaxed, not a straight-ahead "toy" pose. With an optic, the optic body takes up the right side of the view at the hip.
- **FOV:** wide, close to Tarkov's high-end setting (about 70–75° vertical). Every pose / FOV number is a FeelConfig value with an F8 slider. Measure the current values first and report them; the user tunes the final numbers.
- Needs real arms (the placeholder hand blocks don't fit this look).

### Look target — UI (user, 2026-11-27)

> Reference screenshots (third-party, local only, git-ignored): `docs/reference/ui/` — `01_main_menu`, `02_gear_stash`, `03_trader`, `04_body_loot`, `05_empty_slots`, `06_interior_light`. Match the **style**, don't copy layouts, art or icons 1:1.

- **Main menu:** a real 3D scene with a sharp foreground and an out-of-focus background (depth of field), big logo at the top centre, a centred list of plain text entries (no boxes; hover = bright text), version tag at the bottom left, a bottom bar on every menu screen
- **Gear / stash:** three columns — loadout slots around a dark character silhouette, then the carried containers (rig, pockets, backpack), then the stash. Slot headers are small tab plates with a slanted end; an empty slot has diagonal hatching and a faint ghost of the item type it takes
- **Item tiles:** short name top right, stack count bottom right, tile tinted by category; context menu rows with a small icon, destructive rows (DISCARD) in red
- **Tabs:** slanted tab plates along the top, the active one light with dark text
- **Stats:** big numbers with small coloured icons (weight kg, health HP) at the bottom left of the gear screen
- **Traders:** trader card with portrait and level, price on each offer tile, a large CONFIRM button
- **Body loot:** the same gear layout for the body, with an "UNSEARCHED" overlay until searched
- **Interiors (map, later):** dark rooms lit by harsh work lights

### Audio & Lighting architecture (design only, not built; waiting for the user's approval, 2026-11-27)

> Full design: `docs/AUDIO_LIGHTING_ARCHITECTURE.md` (repo findings, contracts, module layout, headset DSP tables, gunshot layers, footstep map, pool caps, lighting presets, NVG tiers, replication matrix, roadmap M1–M4). **No audio / lighting feature code until the user approves it.** Check every AudioAPI / Lighting property name with `roblox-doc-reader` before use.

- **Audio:** AudioAPI graph. Category faders (Gunfire / Foley / Ambient / Voice) go through a headset DSP chain (EQ → compressor → low-pass), then Master, then `AudioDeviceOutput`. UI and Music skip the chain. Headset profile comes from the item's `audioProfile`: `bare_ear` / `helmet_muffle` / `gssh_01` / `comtac_iv`. Gunshots have 3 layers: close report + supersonic crack, an indoor / outdoor body chosen by an enclosure probe at the shooter, and a distant tail delayed by d / 343 s (cap 1.2 s), scaled by `WeaponStats.loudness`. Footsteps fire from the HeadBob step clock, pick the surface by tag first (BrokenGlass, MetalGrate, Gravel, Puddle) and then by material, and scale with stance × speed × kg. Every voice comes from a pool (`AudioPool`).
- **Lighting:** `Feel/RaidAtmosphere` stays the **only writer** of `Lighting.*`. Presets (`RaidWeather`), 12 Hz exposure adaptation and NVG pass in offsets. **The user's F8 night values are never overwritten.**
- **Contracts (the server sets them; the core only reads them):** player `HeadsetId` / `HelmetId` / `NvgTier` / `NvgOn` / `TacticalMode`; character `Stance` (exists) / `CarryKg`; lamp `LightBroken` (tag `ShootableLight`); raid `RaidWeather`; `ShotFired` payload + `weaponId, flags`; unreliable `FoleyCue`.
- **Guardrails:**
  1. No legacy `Sound` for new gameplay audio (UITheme's UI sounds and `MasterSoundGroup` migrate in M1).
  2. No `Instance.new` in fire, footstep or impact loops; use pools.
  3. No per-frame RenderStepped raycasts where 10–20 Hz Heartbeat works.
  4. No uncapped `Shadows = true` (`ShadowBudget`: at most 4 within 40 m); `CastShadow = false` on parts under 1.12 m.
  5. No double reverb with acoustic simulation on.
  6. Visual / audio-only parts are non-collide / non-query / `AudioCanCollide = false`.
  7. The server decides anything others see or hear; clients only render.
  8. Every value goes in `Config/AudioConfig` / `Config/LookConfig` with an F8 range.

## Units & Realism

> Realism and attention to detail are core goals. Use real-world sizes, speeds, weights and timings wherever practical, then tune by playtest.

- **Baseline unit: meters.** Distances in m, speeds in m/s, acceleration in m/s², mass in kg, time in s.
- **Smaller units: feet and inches** when meters are awkward (e.g. step height `8 in`, wall thickness `6 in`, ledge `3 ft`). Store them converted to meters in code; write the ft/in value in a comment.
- **Studs only at the engine boundary.** Roblox works in studs: **1 stud = 0.28 m** (Roblox's official scale), so 1 m ≈ 3.571 studs. All conversion goes through one shared module, `ReplicatedStorage/Units` (`Units.STUD_M = 0.28`, `Units.m(x)` → studs, `Units.toM(studs)`, `Units.ft(x)`, `Units.inch(x)`). No raw stud numbers in FeelConfig, ItemModule, MapCatalog or map modules.
- **Gravity:** set `Workspace.Gravity = 9.81 / 0.28 ≈ 35.04` studs/s². Roblox's default 196.2 studs/s² is ≈ 55 m/s² (about 5.6 g) and breaks realistic jumps, falls and bullet drop. Set it once, before movement tuning; jump height is configured in meters and the jump velocity is derived from it.
- **Character scale (decided 2026-11-25): standard Roblox size.** Characters stay default R15 (~5 studs ≈ 1.4 m at 0.28 m/stud); keep 1 stud = 0.28 m. Physics values (speeds, gravity, jump, ballistics) stay real-world in meters. **World geometry is sized to the character, not to real-world meters**: doors, stairs, cover, rooms and props are built so they look right next to a standard character (rule of thumb: a real size × ~0.8). Example: a real 2.0 m door → ~1.6 m (≈5.7 studs) tall; a real 7 in stair step → ~5.5 in.
- **Starting reference values** (real-world ballparks, not targets; the user tunes feel): walk ≈ 1.4 m/s, sprint ≈ 5–6 m/s, jump ≈ 0.4–0.5 m, door ≈ 0.9 m × 2.0 m, stair step ≈ 7 in.
- **Player-facing text** uses metric: distances in m, weight in kg. Calibers keep their real names (5.45×39 mm, 9×18 mm).
- **Automated checks** report measured values in meters (with studs in brackets) so numbers can be compared with real-world values.

---

## Development Order (Chronological Player Journey)

> Each entry below is a phase. Work top to bottom. Do not start a phase until the previous is >80% done.

### Phase 1 — Loading Screen ✅ COMPLETE
- Full-bleed placeholder cover art (swappable ImageLabel)
- Slow cinematic pan (TweenService)
- Dark semi-transparent overlay
- Military stencil game title (swappable TextLabel)
- Progress bar driven by `ContentProvider:PreloadAsync()`
- Server ready handshake via `RemoteEvent` ("ServerReady")
- Fade-to-black → fade-in transition to main menu
- **Implementation:** `LocalScript` in `ReplicatedFirst`; removes Roblox default loading screen

### Phase 2 — Main Menu ✅ COMPLETE
- Full-screen dark background with cinematic overlay
- Military stencil title + amber accent lines
- 5 buttons: PLAY RAID → MapSelection, STASH → Stash, SETTINGS modal, EXIT dialog, TRADERS (locked)
- Settings modal: MasterSoundGroup volume slider (0–100 → SoundGroup.Volume 0–1)
- Exit dialog: confirmation → `Players.LocalPlayer:Kick()`
- ScreenRouter + TransitionUtil (fade-to-black transitions between screens)
- MapSelectionController: 3 map cards (1 selectable), BACK/CONFIRM flow

### Phase 3 — Stash / Inventory ✅ COMPLETE
- Tarkov-style split: 42% loadout panel (left) / 58% stash grid (right)
- ItemModule: item template catalog (medical, food, weapons, ammo, misc)
- InventoryService (server): DataStore persistence per player; all inventory remotes are RemoteFunctions (see Architecture); server-side type + placement validation via the shared InventoryOps
- Saves: UpdateAsync with session lock `{jobId, time}` (3-min timeout, refreshed by 60s autosave; waits ~30s if another server holds it); per-player serialized saves, 3 retries with backoff; leave/shutdown saves release the lock; BindToClose waits on a global `pending` counter (covers saves PlayerRemoving started)
- Unpublished place (fresh clone opened in a new place): `GetDataStore` throws, so InventoryService runs with no store and every session is offline (before 2026-11-25 the whole inventory / matchmaking / loot chain failed to start)
- Offline mode: failed load / lock held elsewhere / lock lost → temp starter kit, nothing written, client shows red "STASH OFFLINE · CHANGES WILL NOT SAVE" banner (expected in Studio with API access off)
- Remotes rate-limited (Util/RateLimiter): token bucket 20/s (burst 30) shared by all inventory ops; GetInventory 1s cooldown, one in flight
- `sanitize()` on load: drops unknown items, fixes duplicate/missing ids, clamps quantity to maxStack, relocates overlapping/out-of-bounds items; items with no room go to `overflow` (kept in save, not deleted)
- Client controllers live in StarterPlayerScripts (survive respawn); stash refetches from server on every open
- StashController: 10×24 grid; hover tooltip (name, size, weight×qty, value×qty, stack); drag-and-drop with ghost + green/red placement highlight; R rotates while dragging; right-click menu (ROTATE, DISCARD with 2-click confirm); drop ammo on same ammo to stack (maxStack); header shows slots used + total RUB value; controls hint bar
- Overflow (closed gap, extended run): `sanitize()` re-places overflow items into the grid on load when there's room. The stash shows an amber "OVERFLOW · N ITEMS DIDN'T FIT" bar → panel with PLACE (`InventoryOps.retrieve`, first free spot, else `noroom`) and two-click DISCARD (`discardOverflow`) per item. Remotes `RetrieveOverflow` / `DiscardOverflow`; refused while the stash is locked. Tested in Studio (offline, seeded overflow): PLACE moved an AK into the grid (server matched), DISCARD removed a bandage, the bar hid when empty

### Phase 4 — Raid Preparation (Loadout / Insurance) ✅ >80% (live DataStore test pending)
- **Equip slots** (`ItemModule.SLOTS`): headwear, earpiece, face_cover, body_armor, tactical_rig, backpack, primary, secondary, holster. Personal grids (2026-11-25, save v4): POCKETS = `data.pockets` (`ItemModule.POCKETS` 4×1, 1×1 items only); an equipped item with `container = {cols, rows}` (chest rig 4×2, assault pack 5×5, `ItemModule.CONTAINER_SLOTS`) holds its own grid in `inst.contents` (no nesting; it stays inside when unequipped). `InventoryOps.GRIDS` / `gridOf(data, key)` / `locate` / `accepts`; every grid op (move, stack, equip, detach…) takes a grid key. The stash shows them in the left panel under the loadout
- Templates list the slots they fit (`slots = {...}`); AK-74 → primary/secondary, PM → holster. Placeholder gear (category `equipment`): helmet, headset, balaclava, soft armor, chest rig, backpack — added to the starter kit. Since 2026-11-27 the starter kit comes **equipped** (AK-74 PRIMARY, PM HOLSTER, all six gear slots) with 2 × 30 5.45 in POCKETS and 30 9×18 + a bandage in the CHEST RIG, so a new player's first DEPLOY is armed; meds / food / barter / attachments stay in the stash grid
- Save record gains `equipment = {[slotKey] = item}` (no x/y) and `rubles` (STARTING_RUBLES 250 000 if missing); `sanitize()` drops wrong-slot/unknown equipment back into the grid (or overflow)
- Server remotes (RemoteFunctions, return the full state `{items, equipment, rubles, offline}`; nil when throttled): `EquipItem(instanceId, slot)` (swaps an occupied slot: old item goes to the new item's spot, else first free spot, else rejected), `UnequipItem(slot, x, y, rotated)`, `InsureItems({slots})`
- Insurance: per item, cost = ceil(value × `ItemModule.INSURANCE_RATE` 0.10), charged once, sets `insured = true`; only equipped items can be insured; no refunds. Flag is consumed by the raid result (Phase 7)
- Stash: drag stash item onto a loadout slot (green/red slot outline) to equip; drag a slot item onto the grid to unequip; right-click EQUIP / UNEQUIP; balance shown in the tab bar; tooltip shows fitting slots + INSURED
- Client state: every optimistic change bumps a sequence number; a server reply (fetch or invoke) is only applied if nothing changed locally since it was sent, otherwise a resync fetch is queued
- **Raid Prep screen** (`RaidPrepController`, router dest `RaidPrep`): MapSelection CONFIRM → RaidPrep (map passed as `ScreenRouter.go(dest, data)`); lists the 9 slots with value + insurance cost/status, checkboxes, SELECT ALL, INSURE SELECTED, balance; EDIT LOADOUT opens Stash (CLOSE returns to RaidPrep); BACK → MapSelection; DEPLOY starts matchmaking (Phase 5)
- Playtested in Studio (offline mode): drag-equip AK-74 → PRIMARY and PM → HOLSTER, Raid Prep values/costs, SELECT ALL → INSURE (250 000 → 247 000, server state matches), right-click UNEQUIP keeps the insured flag. Live DataStore path still untested (needs Studio API access or a published test)

### Phase 5 — Map Selection & Matchmaking ✅ >80% (teleport path untested)
- **Map selection** (`MapSelectionController`): `MapCatalog` cards (INDUSTRIAL ZONE playable; 2 locked), info panel, TIME OF DAY = Tarkov's two slots: current in-game time or +12h. In-game clock = `(serverTime × TIME_FACTOR 7 + offset) mod 86400`, shared by client + server (`MapCatalog.raidClock`). CONFIRM → RaidPrep with `{mapId, timeSlot}`
- **Flow:** RaidPrep DEPLOY → `RequestDeploy(mapId, timeSlot)` → server queue per `map:slot` → state `searching` (BACK cancels) → match when the map is full or after `SEARCH_SECONDS` 5 → `matched` with `deployAt` (server time) countdown `COUNTDOWN_SECONDS` 5, no cancel → `deploying` → launcher → `inraid` or `failed` (RaidPrep shows the reason in red)
- **Status:** server pushes snapshots `{seq, state, mapId, timeSlot, clock, raidId, players, deployAt, reason}` on `MatchmakingStatus`; RemoteFunction replies carry one too; `MatchmakingClient` keeps the newest seq. `MatchmakingController` owns status → navigation (Matchmaking / Raid / RaidPrep)
- **Stash lock:** `InventoryService.setLocked(player, reason)` from queue entry until the raid ends / cancel / failure; locked sessions reject every inventory op (`result = "locked"`), client shows it via `InventoryClient.locked`
- **Launchers** (`Services/RaidLaunchers/*`, interface `launch(match, report)` + `leave(player)`): `LocalLauncher` (Studio or `RAID_PLACE_ID = 0`: sets player attribute `RaidId`, raid runs in this server) and `TeleportLauncher` (writes a MemoryStore `RaidManifests` entry, `releaseForTeleport` = final save + lock release, `TeleportAsync` with `ReservedServerId = raidId` GUID, retries on `TeleportInitFailed` (3×), on final failure `reacquire` the stash or kick)
- Offline sessions can't deploy (except in Studio, `ALLOW_OFFLINE_IN_STUDIO`)
- `RaidController` is a placeholder screen (dest `Raid`) with LEAVE RAID (DEV) → `LeaveRaid` stub; Phase 6 replaces it
- Playtested in Studio: search 4 s → countdown → Raid; LEAVE RAID → MainMenu; BACK while searching cancels and unlocks; stash ops return `locked` while queued
- **User TODO for live raids:** create the raid place in the universe and set `RAID_PLACE_ID` in `MatchmakingService`; the raid server must read the manifest and wait for the stash lock (Phase 6/7)
- Future: cross-server matchmaking via MemoryStoreQueue (swap `formMatches`)
- Traps from the Phase 4 review: block DEPLOY (and later trading) when the session is `offline`; save + release the stash lock before teleporting (the raid server waits at most ~30s for it); Studio can't teleport, so keep a local in-server raid backend next to the teleport backend; teleport with `TeleportAsync` + `TeleportOptions.ReservedServerId = GenerateGUID` (ReserveServer is deprecated); the raid place must be created by the user (no Open Cloud endpoint)

### Phase 6 — In-Raid (Core Gameplay Loop)
**6a — Raid loop ✅ (playtested in Studio)**
- `RaidService` (server) runs local raids: each raid builds its own copy of the map (`Maps/<worldModule>.build(kit)` via `MapKit`) at origin x = 3000 + (slot−1)×1000 under `workspace.Raids`, destroyed 5s after the last player leaves
- Spawns: map spawn points carry a side (A/B); the side decides the extract list. Each eligible extract rolls its `chance` once per raid; if none roll, the most reliable one is kept (Tarkov rules)
- Server checks extraction every 0.2s (oriented box test on HumanoidRootPart); standing in a zone for `duration` → `survived`; leaving the zone cancels
- Outcomes: `survived` / `killed` (Died or a new character) / `mia` (raid timer ran out) / `left` (F10×2 or leaving the game). `RaidService.PlayerFinished(player, outcome, raidId)` → MatchmakingService drops the entry (stash unlock) and pushes idle. Outcomes don't touch the stash yet (Phase 7)
- Client: `RaidClient` (seq-ordered `RaidState` pushes); `RaidController` HUD: first-person, in-raid time of day on `Lighting.ClockTime` (client-side, works), O = exfil panel (raid time, local time, EXFIL list), green "EXTRACTION IN" countdown, result overlay (EXTRACTED / KILLED IN ACTION / MISSING IN ACTION / LEFT THE ACTION) → MainMenu after 4s. Input via Input Action System (`RaidHudContext`)
- INDUSTRIAL ZONE (`Maps/Industrial`): 400×400 gray-box yard, 5 buildings, container yard, cover, 2 towers, 8 spawns, 5 extracts
- GREYWATER COUNTY (`Maps/Greywater`, 672×672 m, the map being perfected for single-player PvE, Scavs only): `build(kit)` clones the imported Blender art from `ServerStorage.MapArt.Greywater` (saved in the place file, not Rojo; falls back to the old procedural blockout `buildProcedural` with a warning if missing) into each raid copy. `CollisionFill` = invisible slabs on a 1 m grid (min of neighbouring heights) under gaps in the landscape mesh. Roads / rail = banked triangle strips of WedgeParts that follow the ground across their width (max bank: highway 5°, track / gravel 7°, rail 1.5°) with verges at a fixed ~34° where the road stands above the ground (measured: 0 places where the ground pokes through a road). Seven POIs. **Buildings (2026-11-27) are built in code** (`Greywater.lua` step 2b, `BUILDINGS` list; the art's building meshes are dropped): 13 enterable buildings (concrete or wood style), each with its floor just above the highest ground under it (`FloorM` attribute), a plinth down to the lowest ground, a door on the north side (and south when ≥ 18 m long), freight openings with bollards on the halls, glazed windows every 3.5 m (a second high row on walls ≥ 5 m), steps (0.2 m rise) wherever the floor stands above the ground outside, flat or pitched roofs and lamps. Art walls / watch towers / hoppers get a concrete skirt down to the ground. Checked: 0 intrusions of terrain / art into any floor (raycast grid), every loot spot is inside a building. **Loot is only inside buildings** (26 spots: per-building lists in `BUILDINGS`; add a `kit:lootSpot` outside a POI deliberately only), 7 Scav zones (17 Scavs), 8 spawns, 7 extracts (north_creek_culvert, logging_road, highway_west, south_rail_line, highway_east, forest_road_south, quarry_road). Raid look: client `Feel/RaidAtmosphere` (haze, colour grade, bloom, sun rays, day / night blend), F8 `world.*` sliders with descriptions. Studio raid test (2026-11-26, offline): map builds, all 17 Scavs spawn on the ground and patrol (6.8–28.1 m in 20 s), extracts sit on the ground, no script errors

**6b — Feel P1: movement ✅ built, checks PASS — user playtest/tuning pending** (spec: `docs/feel-spec.md`)
- `Config/FeelConfig` holds every movement value **in meters** (speeds m/s, jumpHeight/stepHeight m, times s, angles °). Start values: walk 1.4 m/s (accel 0.35 s / decel 0.25 s), sprint 5.5 m/s (0.5 / 0.4), turnRate 540°/s, reverseKeep 0.25, sprintMaxAngle 50°, climb 2 m/s, stepHeight 0.3 m (≈12 in), maxSlope 45°, jump 0.45 m, jumpCooldown 0.6 s, airControl 0.15, landSlow 0.6 over 0.35 s. `Config/FeelSchema` = F8 slider ranges (same units)
- **Saving a tuning:** F8 panel → EXPORT prints the full `FeelConfig.values` table to the output → paste it over the VALUES block in `FeelConfig.lua`. RESET restores file values. Every value is read each frame, so slider changes apply live
- `Feel/MovementController` (client, attached to every character by `MovementBoot`): ControllerManager + GroundController / AirController / ClimbController. It is the meters→studs boundary (`Units.m()`); internal state is studs
  - Inertia is scripted: native `AccelerationTime/DecelerationTime` = 0, the module ramps speed linearly and swings direction at turnRate (native accel ignored Friction: a 90° turn was still 33° off after 0.55 s; scripted turn aligns in 0.155 s)
  - Ground sensor is `UpdateType = Manual`: `senseGround()` casts 5 rays (centre + corners) and only accepts floor ≤ stepHeight above the feet and within MaxSlopeAngle. Reach below the feet: 0.42 m on the ground (stay planted going down steps), 0.05 m + this frame's fall in the air (else a 0.45 m jump "landed" at its apex: airtime 0.36 s → now 0.58 s; physics 0.61 s)
  - `GroundOffset` = HipHeight (ground → **bottom** of root; the old HipHeight + root/2 left the feet 0.9 studs in the air and made the step limit ~0.9 studs too high)
  - `LegCollider`: invisible massless welded part from feet + stepHeight up to the root (R15 legs don't collide, so tall boxes were cleared by the torso with legs passing through). Re-fit when stepHeight changes
  - Climb: ClimbController wants MovingDirection = *into the surface* (a world-Y vector does nothing). Top-out hop (1 m) when the ladder ends under you, 0.5 s regrab lock
  - Sprint = Shift via Input Action System (`MovementContext`); `EnableMouseLockOption` off so Shift isn't shift-lock
- `Feel/FeelChecks` + F8 CHECKS: automated measurements, reported in m with studs in brackets. Latest (2026-11-25, g = 9.81 m/s², after review fixes): walk accel t95 0.334 s PASS, decel 0.243 s PASS; sprint accel t95 0.478 s PASS, decel 0.400 s PASS; turn90 walk 0.158 s / sprint 0.242 s (min 2.31 m/s); reverse → 0.43 m/s; jump apex 0.44 m, airtime 0.579 s
- `FeelDebugController` (F8): sliders for every value, layer toggles (gun layers for P2+), EXPORT / CHECKS / RANGE / RESET. Test hook: player attribute `FeelCmd = "range" | "lobby" | "checks"`, results in `FeelCheckResult`
- Test range: `Maps/FeelRange` built by `Services/FeelRangeService` at x = −3000. Arms the first equipped gun (primary → secondary → holster, else a bare AK-74) with infinite ammo; 1/2/3 switch between equipped guns there (`WeaponService.isInRange`, devs only) (`TravelToRange(go)` remote, refused while queued/in raid; router dest `Range`). Lane 56 m (line every 2.8 m), steps 0.14/0.28/0.42/0.56 m, boxes 0.28–1.4 m, ramps 10–40° (1.68 m high), 5.6 m truss. In meters via MapKit (converted in the extended run; same geometry as the old stud values)
- Obstacle results measured before the meters/GroundOffset fix (stale): ramps 10–40° climbable (min horizontal speed 98%→77% of walk), truss climb + top-out OK, boxes 4–5 blocked. Steps not re-measured since the fix

**Movement & collision plan (manual session with the user, next):**
1. Re-measure steps/boxes with stepHeight 0.3 m now that the feet sit on the floor (expect 0.5/1-stud steps walkable, 1.5/2 blocked); decide the real step height (stair ≈ 7 in)
2. Character scale decided: standard Roblox size (see "Units & Realism"). Size step heights, obstacles and FeelRange to the character (real size × ~0.8)
3. Collisions to look at: LegCollider width (0.39 m) vs doorways/narrow gaps; sliding along walls at speed; landing on ledge edges (only 5 probe rays); falling off a ledge (no "step down" snap limit yet); ramps > MaxSlopeAngle
4. Not built yet (spec Feel P2–P5): crouch/prone + stance heights, lean, stamina, weight/overweight speed penalties, inertia from weight, fall damage — gun view layers (base/ADS/sway/bob/recoil/lean/wall pushback) start in Feel P2
   - **Feel P2 sway ✅ built (2026-11-25), user playtest pending:** FeelConfig `weapons.<id>.sway` (per gun; F8 sliders, layer toggle `layers.sway`). Turn sway = the gun lags a camera turn by `turnLag` °/(°/s) (cap `turnMax`), shifted `turnShift` m per °, on its own spring (`stiffness` / `damping`), × `adsMul` aimed. Breathing = hip: the gun drifts `breathHip`°; aimed: the **aim** (camera) drifts `breathAds`° so the sights stay centred and shots go where they point; × `breathTired` at empty arm stamina (placeholder 1 = rested until Feel P4). Checks (F8 CHECKS / `FeelChecks.runGun`): AK turn-sway spring overshoot 4.1 %, settles 0.467 s PASS; PM 4.0 % / 0.400 s PASS; ADS 0.367 / 0.233 s PASS. Measured in the range: steady 180 °/s turn → AK lags 1.8–1.9°, back to rest ~0.25 s after the stop with ≈0.1° overshoot
   - **Feel P3 recoil:** already built with the gun (two-part kick, `Weapons/Recoil`)
   - **Feel P4 ✅ built (2026-11-25, commit `56cb28d`), user playtest pending:** stamina, carry weight, walk-speed steps, lean. All placeholder numbers in FeelConfig `stamina` / `weight` / `lean` / `movement.walkSteps`, F8 sliders
     - `Feel/Stamina` (client, 0…1): legs drain while sprinting (`sprintTime` 12 s at ≤ `weight.light`, × up to `drainMul` 1.6 at `heavy`) and per jump (0.08), refill after `regenDelay` 1.5 s over `regenTime` 10 s (× `standMul` 1.6 standing); after running empty no sprint until `resprint` 0.25. Arms drain while aiming (`aimTime` 20 s for a `refKg` 3.5 kg gun, scales with gun + attachment kg), refill lowered (0.8 s delay, 6 s); breathing sway × `breathTired` at empty
     - `Feel/CarryWeight` (client): kg of equipped gear + attachments + container contents + pockets (in raid: the raid inventory). Top speed × 1 up to `light` 25 kg → 0.8 at `heavy` 55 kg (no sprint above) → 0.4 at `max` 75 kg
     - Walk-speed steps: mouse wheel, `walkSteps` 6 between `walkMin` 0.35 × walk and full walk (`MovementController.setWalkStep`)
     - Lean: hold Q / E (`LeanController`, camera roll `angle` 14°, `offset` 0.25 m sideways clipped by walls, `drop` 0.04 m, `time` 0.2 s; no sprint while leaning). Server: `Lean(dir)` remote → `LeanService` rolls the Waist joint so others see it and the hitbox moves (avatar-joint rigs: Waist is an `AnimationConstraint`, so it tweens `Attachment0.CFrame`; Motor6D rigs: C0). The server only takes a direction, the angle is its own file value
     - `StaminaHudController`: legs / arms bars + kg in raids and the range
     - Checks (F8 CHECKS / `FeelChecks.runP4`, all PASS): 40 kg walk 1.26 m/s (×0.900) / sprint 4.95 m/s; 65 kg walk 0.84 m/s (×0.600), Shift held → still 0.84 (no sprint > 55 kg); legs from 15 % ran empty after 1.826 s sprint (expected 1.80), sprint allowed again after 3.69 s walking (expected 4.0 − 0.3 wait); AK 3.20 kg aimed: arms 50 % at 10.95 s, empty 21.88 s; breathing ×1.00 → 2.00 → 3.00. Server lean in Studio: upper body right −14.9°, left +13.3°, upright −0.8° (idle pose) on the client. P1 gait unchanged (walk 0.338 / 0.242 s, sprint 0.483 / 0.400 s, jump 0.44 m / 0.578 s)
     - Review fixes (`0f7a51b`, fixes for the reviewer's findings; not re-reviewed): shot-origin slack in `WeaponService` is 0.3 m around the server head upright (measured: camera 0.16 m from it; side offsets 0 / 0.1 / 0.2 m fire, 0.3 m refused) and 0.5 m only while `LeanService.leaning` (+0.5 s grace; leaned camera 0.33 m from the head fires, camera + 0.4 m refused); a rate-limited Lean is kept and applied 0.15 s later (Q/E spam ending upright → body upright, −0.8°); the client resends its direction every 1 s in raids / the range (held E: body roll steady −14.9°)
     - Gaps closed 2026-11-26 (`2903bb7`): rigs / backpacks picked up in raid count in carry weight (the RaidInventory push lists container slots too); magazine rounds weigh their ammo (server attribute `MagKg`, every magazine in hand + stowed); devs' F8 `lean.angle` / `lean.time` reach the server through FeelSync (server-wide, clamped to the slider ranges)
     - Known gap: legs drain sprinting into a wall (fixed 2026-11-26, `13255d5`)
     - **Stances / fall damage / weight inertia / obstacle checks / Tarkov-video movement** (2026-11-26): see NEEDS MIKE #11 for the numbers; F8 CHECKS runs gait + gun + P4 + P5 + obstacles + moves (70 lines, all PASS)
5. Convert `Maps/FeelRange` and other maps' sizes to meters via `Units`
6. Ask before each feel phase; the user judges feel — report numbers only

**Then:** gun feel (Feel P2–P5), then:
- Loot spawning — ✅ basic (overnight run): containers + loose loot, server-timed search, in-memory raid inventory
- Combat / gunplay — ✅ basic AK-74 (overnight run): viewmodel, ADS, semi/auto, reload, recoil, server-checked hits
- AI enemies (Scavs) — ✅ basic (overnight run): patrol / combat / search, PathfindingService, server-owned
- Player vs Player — code done (same-zone damage), 2-player test pending
- Health system (limb damage) — ✅ (overnight run): 7 limbs, body-status HUD
- Extraction points — ✅ (6a)

### Phase 7 — Post-Raid Screen ✅ >80% (draft design, live DataStore + 2-player body test pending)
- **Rules (Tarkov):** survived = keep the raid inventory, magazine and equipped gear. Killed / MIA / left = lose the equipped gear and the raid inventory; insured gear goes into `insuranceReturns` and comes back **uninsured** after `ItemModule.insuranceReturnSeconds()` (600 s live / 60 s in Studio, placeholders). Since save v4 the raid inventory is the player's own pockets / rig / backpack grids (copied at deploy; every magazine — the gun in hand and the stowed ones — is stowed back into them at the end); survived writes the carried grids back with fresh ids, death empties them. The stash itself is never touched (the old `brought` ammo counting is gone). `aborted` (server shutting down mid-raid) changes nothing
- **Flow:** `RaidService.finish` → `RaidService.onFinishing` (PostRaidService, synchronous, before the raid inventory / gun state are dropped) → `InventoryService.applyRaidResult(player, {raidId, outcome, carried, owners, loose, xp})` → body in the world (killed / left) → `RaidResult` RemoteEvent → `PostRaidController` (router dest `PostRaid`, opened by RaidController after the outcome overlay)
- **Save v2:** record gains `version` (2; now 3, see Gun modding), `appliedRaids` (last 20 raid ids, `APPLIED_RAIDS_MAX`), `insuranceReturns` `{item, readyAt, raidId}`, `xp`. `sanitize()` migrates v1 (missing fields → defaults); a save with a newer version than the code → offline session (never overwritten by older code)
- **One UpdateAsync, idempotent:** `applyRaidResult` changes the session in memory (never yields), appends the raid id to `appliedRaids` in the same data and starts one save; the same raid id again returns `"duplicate"` and changes nothing. A player leaving mid-raid: `InventoryService.addLeaveHook` runs `RaidService.abandon(player, "left")` before the final save
- **Insurance delivery:** `deliverInsurance` on load, on every 60 s autosave and on every GetInventory (`InventoryService.deliverInsuranceNow`; GetInventory was read-only before, safe because `readyAt` is checked against the server's `os.time()`). Snapshots carry `insurance = {itemId, readyAt}`; the stash shows "INSURANCE · N ITEMS RETURNING · NEXT IN m:ss" and refetches when one is due. Tested in Studio: died with insured AK + helmet → bar counted down from 0:60 → both back in the stash
- **Bodies:** `LootService.spawnBody` = a container spot (SEARCH 4 s, then TAKE). Scav bodies: their AK + 10–30 rounds + 0–2 rolls of `scav_body`. Player bodies (killed / left): uninsured gear + raid inventory + magazine. MIA leaves no body. The corpse is ignored in the reach / line-of-sight raycast (it lay on the box and blocked the search)
- **Results screen:** outcome, map, time in raid, killed by (SCAV / player name), kills Scav / PMC, XP (placeholder: Scav 100, PMC 300, survived 300 + found value / 100), columns FOUND (net, with ₽), USED (carried in and not carried out), LOST, INSURED · RETURNING (minutes left). CONTINUE → MainMenu
- **Tested in Studio (offline session):** death: AK insured + helmet uninsured → LOST helmet, INSURED AK "IN 1 MIN" (delay set to 20 s for the test), USED 5.45 ×60; the AK came back uninsured 20 s later. Survived: took 53 rounds from a Scav body, extracted → FOUND 5.45 ×53 (4 770 ₽), +347 XP, stash 60 + 53. Scav body search + take OK. Weapon pickup (2026-11-25): unarmed player took a Scav's AK → raid slot PRIMARY, armed; extracted → stash `equipment.primary` = AK with a fresh id; killed → AK under LOST
- Not tested: a player body seen by another player (needs 2 players); live DataStore save of a raid result; kill credit from real shots in a full raid (code path shared with HealthService.Died)

### Gun modding — ✅ built (2026-11-25 afternoon session), committed `1c37b20`; full Studio check pending (see NEEDS MIKE #0)
- **Items:** 7 placeholder AK attachments in ItemModule (category `attachment`, `attach = {slot, fits}`): muzzle_brake_ak, suppressor_ak (muzzle), reflex_sight, scope_4x (sight), vertical_grip, polymer_stock, mag_ak_45. `ak74.modSlots` = muzzle, sight, foregrip, stock, magazine (`ItemModule.MOD_SLOTS`). One of each is in the starter kit (so Studio's offline session can test it) **except the 45-round mag** (user, 2026-11-25): it is sold by QUARTERMASTER and rolls in `LootConfig` `weapons` crates and `scav_body`
- **Data:** a weapon instance carries `mods = {[slot] = {instanceId, itemId, insured}}`. Helpers: `ItemModule.canAttach / parts / instanceValue / uninsuredCost / fullyInsured`. `sanitize()` keeps mods that fit their slot on that weapon and moves any other attachment into the grid (never deleted), ids kept unique. Save version 3 (fields optional; bumped so a v2 server refuses rather than drops attachment items)
- **Ops (server-validated like every inventory op):** `InventoryOps.attach(weaponId, partId, slot)` (swaps an occupied slot: old part goes to the new part's cell, else first free, else `noroom`) and `detach(weaponId, slot, x?, y?, rotated?)`; remotes `AttachMod` / `DetachMod`; refused while the stash is locked (queued / in raid). Works on grid and equipped weapons
- **Insurance is per part (Tarkov):** insuring a slot insures the weapon and every uninsured attachment (cost = their sum). On death an insured weapon returns with its insured attachments only (uninsured ones are lost loose); insured attachments on an uninsured weapon return loose. Bodies and the results screen list attachments as separate items
- **Stats:** `Weapons/WeaponStats` folds FeelConfig `attachments.<id>` (recoil, hipSpread, adsTime, adsFov, magSize, reloadTime, loudness). Server: magSize / reloadTime / loudness (`WeaponService.arm(player, id, ammo, mods)`; Fired passes loudness; Scav `hearRange` × loudness). Client: ADS time/FOV, spread, recoil kicks, magSize (`WeaponMods` attribute, set before `Weapon`). Raids and the FeelRange arm with the equipped AK's attachments
- **Look:** `GunModel.build(id, {mods})` adds placeholder parts, hides parts they replace (stock, mag, folded irons) and moves the muzzle (brake / suppressor). Optics are hollow frames on the sight line (red dot; 4x with a crosshair at ADS FOV 18°)
- **UI:** stash right-click **MODIFY** (grid or equipped AK) → `ModdingController` (router dest `Modding`, `{weaponId, returnTo}`; BACK keeps the stash's returnTo): 3D preview, slot list with DETACH, fitting stash attachments with ATTACH, stats with a hover preview (green better / red worse). Stash tooltip lists attachments; value, header total and Raid Prep insurance include them
- **Raid loot:** every AK attachment rolls in `LootConfig` `weapons` crates (weights brake / grip 1 → stock 0.8, reflex 0.7, 4x 0.35, suppressor 0.3; a weapon-box roll is a scope ~2 % of the time) and brake / grip / reflex / 45-mag in `scav_body` (placeholder weights)
- **Not done / later:** no ergonomics stat; placeholder numbers in FeelConfig `attachments` (attachment kg counts in carry weight since Feel P4)

### More weapons ✅ built (2026-11-26, commit `77091ef`), playtest pending (NEEDS MIKE #9a)
- **Guns:** AKM (7.62×39, mods muzzle / sight / foregrip / stock), MP5 (9×19, sight / foregrip), Mosin (7.62×54R, bolt, semi only, sight), Glock 17 (9×19, holster, semi only). New ammo `ammo_762x39`, `ammo_762x54`, `ammo_9x19`. Stats in FeelConfig `weapons.<id>` (+ F8 sliders in FeelSchema), items in ItemModule; attachments' `fits` lists extended (brake / reflex / 4x / grip / stock fit the AKM where real)
- **GunModel:** per-gun placeholder shapes; `mounts` (sight / muzzle / grip positions per gun) and an `arms` alias so the viewmodel hands fit each gun
- **Server fire rate:** burst allowance scales with the gun's rate, `burstCap(rps) = clamp(1 + 0.2 × rps, 1, RATE_BURST)`, jitter 0.2 s — a Mosin can't bank shots, an MP5 isn't refused for network bunching
- **Economy / loot:** QUARTERMASTER sells all four + 30-round ammo packs (Mosin 20); `weapons` crates roll Glock 1.2 / MP5 0.8 / Mosin 0.7 / AKM 0.6 (AK-74 1, PM 2) and the new ammo
- **Scavs:** each rolls a gun (`ScavConfig.WEAPONS`, `ScavWeapon` attribute); stats, reload and mag from FeelConfig; the body drops that gun + 10–30 rounds of its ammo
- **Scav behaviour (`fdde96a`):** squad callouts (a Scav that engages or is hit alerts Scavs within `group.calloutRange`, giving them `awareBoost` awareness of that player), Scavs hear each other's gunfire (hearRange × loudness → search near the target), sidesteps between bursts / after reloads (`combat.strafe*`), single aimed shots for `semiOnly` guns (+`singlePause`). Roof-spawn fix: `floorNear` casts down up to 4 times so zone points under a roof land on the floor. Tested in Studio: callout PASS; MP5 Scav sidesteps 2.9–3.3 m at 1.3–2.1 m/s
- **Review (`roblox-code-reviewer`, fixed in a follow-up commit):** blocker: the new item ids need save **v5** (an old v4 server would have deleted them); should-fix: the fire-rate bucket now travels with a stowed gun (switching 1 ↔ 3 skipped the Mosin's 1.5 s bolt cycle). Not live-tested: the switch fix (server boots clean)
- **Later:** shotgun (multi-pellet server hits), per-gun Scav accuracy
- **Real models (2026-11-26):** `GunModel` `SHAPES.<id>.mesh` = `{yaw, muzzle, parts = {{name, meshId, …}}, mounts, hides}`; meshes are loaded once at runtime with `AssetService:CreateMeshPartAsync` and cloned (`GunModel.meshReady(id)`), a meshId of 0 or a failed load keeps the placeholder. Pipeline: Sketchfab (CC0 / CC BY, token in git-ignored `.secrets/sketchfab_token`) → Blender clean-up (interior removed, merged by colour, rescaled) → `assets/weapons/upload/<id>.glb` → Open Cloud upload → read the MeshIds with `InsertService:LoadAsset` → fill the spec; credit in `CREDITS.md`. Done: AK-74 (asset 139123139444374), AKM (asset 74182096324665), MP5 (asset 109550668629219; optional `arms` on a mesh spec replaces the shape's viewmodel arms), Mosin (asset 81279220620598), PM (asset 96613167439462), Glock 17 (asset 78571179212861)

### Phase 8 — Traders / Economy ✅ basic (draft design, tested in Studio offline; live trading untested)
- **Traders** (`Config/TraderConfig`, placeholder numbers): FIELD MEDIC (markup 1.10, pays 60 %; buys medical / food / misc; 6 offers) and QUARTERMASTER (markup 1.20, pays 50 %; buys weapon / attachment / ammo / equipment; 12 offers incl. ammo ×30). Unlimited stock, no loyalty levels yet
- **Prices from ItemModule:** buy = ceil(value × quantity × markup); sell = max(1, floor(`ItemModule.instanceValue` × sellRate)) — a weapon sells whole with its attachments, and only to a trader that buys every part's category. No buy → sell profit loop (markup > 1 > sellRate)
- **Ops (server-validated):** `InventoryOps.buy(traderId, offerIndex)` (all of the offer must fit: stacks topped up first, else `noroom`; roubles taken only after it fits; `funds` / `invalid`) and `sell(traderId, instanceId)` (grid items only: equipped, overflow and insurance returns can't be sold; `refused` / `invalid`). Remotes `TraderBuy` / `TraderSell`; refused while the stash is locked. `InventoryOps.grant` makes new ids from `nextId`, skipping every live id
- **Buy is not predicted** (`InventoryOps.SERVER_ONLY`): new instance ids need the server's `nextId`, so the client calls `InventoryClient.request("buy", …)` and shows the server's reply. Sell is predicted like other ops
- **Offline stash:** trades are refused outside Studio (`InventoryOps.ONLINE_ONLY`, result `offline`) so a stash that won't save can't be farmed; Studio allows them for testing
- **UI:** main menu TRADERS → `TradersController` (dest `Traders`): trader tabs, BUY list (greyed when unaffordable / locked / offline), SELL list from the stash (two-click CONFIRM, mods and INSURED shown), balance, status line with the server's reason. One purchase in flight at a time
- **Tested in Studio (offline session):** buy bandage (−132), 5.45 ×30 tops up existing stacks, bad trader / index / fractional index → invalid, medic refuses the AK, quartermaster buys it (+11 000), selling a missing id → invalid, 6th AK into a full stash → noroom with no duplicate ids; UI sell / buy / noroom messages
- **Later:** trader loyalty levels, limited stock / restock timers, barter offers, selling from overflow

### Phase 9 — Character Progression ✅ basic (draft design, tested in Studio offline)
- **XP** is stored in the stash save (`xp`, already in save v2/v3; `sanitize()` defaults it to 0). It only changes server-side, in `InventoryService.applyRaidResult` (same UpdateAsync + `appliedRaids` guard as the rest of the raid result, so a repeat can't add XP twice)
- **Raid XP** (`ProgressionConfig.raidXp(outcome, kills, foundValue)`, placeholder numbers): Scav kill 100, PMC kill 300 (any outcome); survived +300 and +1 per 100 ₽ of net loot found; `aborted` = 0. Returns the total and the parts for the results screen
- **Level is derived, never stored:** `ProgressionConfig.levelFor(xp)` → level, xp into the level, xp needed. Curve: level L starts at `STEP × (L−1) × L / 2` (STEP 1000: L2 at 1 000, L3 at 3 000, L4 at 6 000 …), `MAX_LEVEL` 50. Changing the curve re-levels everyone without touching saves
- **UI:** main menu top-right "LEVEL N" + amber XP bar + "into / need XP" (refetched each time the menu shows); results screen shows the XP breakdown and "LEVEL N" or green "LEVEL UP · LEVEL N" (from `totalXp` in the RaidResult payload)
- **Tested in Studio (offline session):** `levelFor` 0 → L1 0/1000, 999 → L1, 1000 → L2, 3500 → L3 500/3000, max → L50, negative / NaN → L1; `raidXp` survived 2 Scav + 1 PMC + 4 770 ₽ → 847, killed 1 Scav → 100, aborted → 0; menu shows LEVEL 1 · 0 / 1 000 XP
- **Later:** skills, level-gated traders / items, PMC level shown to other players

---

## Technical Architecture

### Services Used
| Service | Purpose |
|---|---|
| `ReplicatedFirst` | Loading screen (fires before game loads) |
| `ReplicatedStorage` | Shared modules, RemoteEvents, RemoteFunctions |
| `ServerScriptService` | Server-side game logic |
| `StarterGui` | Per-phase UI (main menu, stash, HUD) |
| `StarterPlayerScripts` | Client-side controllers |
| `SoundService` | Ambient audio, music |

### Code Architecture (modular — read before adding systems)

**Shared (ReplicatedStorage)**
| Module | Role |
|---|---|
| `ItemModule` | Pure data: item templates, `SLOTS`, `MOD_SLOTS`, `INSURANCE_RATE`; helpers `canEquip`, `canAttach`, `parts`, `instanceValue`, `uninsuredCost`, `fullyInsured` (`STARTING_RUBLES` lives in `InventoryService`) |
| `GridUtil` | Grid math: `COLS/ROWS`, `key(x,y)`, `footprint`, `buildOccupancy`, `canPlace`, `findFreeSpot`, `findItem` |
| `InventoryOps` | Pure inventory ops `(data, ...) → ok, detail`: move, stack, discard, equip, unequip, insure, attach, detach, buy, sell, retrieve / discardOverflow. Run by the client (optimistic) and the server (authoritative). `REMOTES` maps op → remote name |
| `Remotes` | The one list of remotes (`DEFS`). Server `init()` builds `ReplicatedStorage.Net`; `Remotes.get(name)` everywhere; unknown names error |
| `InventoryClient` | Client store: `data {items, equipment, rubles}`, `offline`, `loaded`, `Changed` Signal, `fetch()`, `perform(op, ...)` with seq-based reconciliation |
| `Signal` | In-Lua event (tables by reference, each handler in its own thread) |
| `ScreenRouter` | `go(dest, data)` + `Changed(dest, data)` Signal; one fade via `TransitionUtil` |
| `TransitionUtil` | Single black curtain; `run(duration, onBlack)` (onBlack pcall'd so `busy` can't stick) |
| `UITheme` | Palette, fonts, `label`/`button` builders, `formatThousands` |
| `MapCatalog` | Pure data: maps (`MAPS`, `ORDER`), `TIME_SLOTS`, `raidClock`, `formatClock` |
| `MatchmakingClient` | Client store for matchmaking status (seq-ordered), `deploy/cancel/leaveRaid`, `reasonText` |
| `RaidClient` | Client store for the current raid (`RaidState` pushes, seq-ordered): `state`, `Changed`, `timeLeft()`, `clock()`, `OUTCOME_TEXT` |
| `Units` | The only studs ↔ meters conversion: `STUD_M` 0.28, `m(meters)` → studs, `toM(studs)`, `ft`, `inch`, `GRAVITY` (35.04 studs/s², set by ServerMain) |
| `DevAccess` | `isDev(player)`: Studio, place owner (user-owned place) or `DEV_USER_IDS`. Gates the F8 panel (client) and `TravelToRange` (server — the check that counts). Add new dev tools behind it |
| `Config/FeelConfig` | Every feel value (meters), `get/set(path)`, `Changed`, `reset()`, `export()` |
| `Config/FeelSchema` | F8 slider `{min, max, step}` per FeelConfig path |
| `Feel/MovementController` | Character movement rig (see Phase 6b); `attach(char)`, `setOverride`, `info` |
| `Feel/FeelChecks` | Automated movement measurements (`runMovement()`) |
| `Config/HealthConfig` | Tarkov limb health: 7 parts, HP, death parts, blacked-limb spread factors |
| `Config/LootConfig` | Loot tables per spot type, search times, reach, `BODY` (the raid inventory is the player's own grids: `ItemModule.POCKETS` / `CONTAINER_SLOTS` / `RAID_GRIDS` / `isContainer`) |
| `Config/ScavConfig` | Scav movement, senses (view/hear range, reaction, `spawnGrace`), shooting spread (meters, s, °) |
| `Weapons/GunModel` | Placeholder gun model builder (viewmodel, third person, Scavs) |
| `Weapons/Recoil` | Per-shot two-part kick math (camera + gun), shared by WeaponController and FeelChecks |
| `Weapons/WeaponStats` | A weapon's stats with its attachments (FeelConfig `weapons` + `attachments`): `stat`, `handling`, `recoil`, `loudness`, `summary`, `encode/decode` (WeaponMods attribute) |
| `Feel/Stamina` | Client: legs / arms stamina 0…1 (`legs`, `arms`, `stepLegs`, `stepArms`, `jump`, `canSprint`, `breathMul`, `override`, `reset`); FeelConfig `stamina` |
| `Feel/CarryWeight` | Client: carried kg (`kg()`, `speedMul(kg)`, `overweight(kg)`, `instKg`, `Changed`, `override`); FeelConfig `weight` |
| `CameraView` | Client: `firstPerson(on)` — leaving first person also forces the zoom out for two frames (else the cursor stays locked to the centre) |
| `GrassController` (StarterPlayerScripts) | Client grass tufts on `GrassGround`-tagged ground around the camera; FeelConfig `grass` |
| `UIFocus` | Client: which panels need the mouse (`set`, `active`, `Changed`); gameplay input checks it instead of `MouseBehavior` |
| `Config/TraderConfig` | Traders (markup, sellRate, categories they buy, offers), `ORDER`, `offer(trader, index)` (validated), `buyPrice`, `sellPrice(trader, inst)` (nil = refused) |
| `Config/ProgressionConfig` | Level curve (`STEP`, `MAX_LEVEL`, `xpForLevel`, `levelFor(xp)`) and raid XP (`XP`, `raidXp(outcome, kills, foundValue)` → total, breakdown). The level is derived from `xp`, never stored |

**Server (ServerScriptService)** — `ServerMain` is the only Script: `Remotes.init()` → `start()` each module in `SERVICES` (pcall'd) → sets `ReplicatedStorage` attribute `ServerReady`. `Services/InventoryService` (sessions, load/save/lock, sanitize), `Services/InventoryRemotes` (remote handlers → InventoryOps), `Services/MatchmakingService` (queues, matches, status pushes) + `Services/RaidLaunchers/{Local,Teleport}Launcher`, `Services/RaidService` (local raids: map build, spawns, timer, extraction, outcomes), `Maps/MapKit` + `Maps/<Map>` (procedural map modules, `build(kit)`), `Services/FeelRangeService` + `Maps/FeelRange` (feel test range), `Util/RateLimiter`. ServerMain also sets `workspace.Gravity = Units.GRAVITY`.
In-raid combat: `Services/HealthService` (limb HP for players, dummies, Scavs; `register`, `forEach`, `Damaged`, `Died` signals; `HealthState` push), `Services/LagCompensation` (30 Hz limb-pose history, 0.6 s, for every moving target; when the live server ray misses, the shot is re-cast against the poses from `GetNetworkPing()` (round trip, server-measured) + 0 … 0.1 s interpolation ago, capped at 0.35 s; limbs as boxes. Tested with a moving test target: hit at 0.2 / 0.25 s back with 0.2 s ping, miss beyond the window / cap), `Services/WeaponService` (server-checked `FireWeapon`/`ReloadWeapon`: rate, ammo, origin, range, LOS, zone; server resolves the limb; `fireFromNpc`, `Fired` signal, `ShotFired` tracers; `SwitchWeapon` 1/2/3 with stowed magazines, `raidSlotItem` hook, `magRounds(player, raidId)` list), `Services/LootService` (raid loot + in-memory raid inventory: `LootState`, `RaidInventory`, `TakeLoot`, `CancelSearch`), `Services/ScavService` (AI Scavs, one Heartbeat brain; `Util/ScavOutfit` dresses each from a seed), `Maps/TargetDummy`, `Services/LeanService` (`Lean(dir)` remote, rolls the Waist joint). Client: `WeaponController`, `HealthHudController`, `LootController`, `LeanController` (Q/E camera lean), `StaminaHudController`. `MenuCursorController` keeps an invisible Modal button visible on every menu screen (frees the cursor).
Post-raid: `Services/PostRaidService` (kills, XP, `applyRaidResult`, player body, `RaidResult` push); `InventoryService.applyRaidResult` / `addLeaveHook` / `isClosing`; `LootService.raidItems` / `spawnBody` / `bodyFrame`; `WeaponService.magRounds`; `RaidService.onFinishing` / `abandon`. Client: `PostRaidController`.
Gun modding: `InventoryOps.attach/detach` (remotes `AttachMod`/`DetachMod`), `Weapons/WeaponStats`, `GunModel` attachment parts, `WeaponService.arm(…, mods)`. Client: `ModdingController` (dest `Modding`, opened by stash right-click MODIFY).
Traders: `InventoryOps.buy/sell/grant` (remotes `TraderBuy`/`TraderSell`), `InventoryOps.SERVER_ONLY` / `ONLINE_ONLY` (checked in `InventoryRemotes`), `Config/TraderConfig`. Client: `TradersController` (dest `Traders`, main menu TRADERS).
Dev console: `Services/DevConsoleService` (Cmdr from `ServerPackages`, BeforeRun hook = `DevAccess.isDev`) + `DevCommands/{Commands,Types}`. Client: `DevConsoleController` (F2, devs only). Third-party packages: see "Third-party tools".

*New map:* `Maps/<Name>.lua` with `build(kit)` using MapKit — **every MapKit argument is in meters** (MapKit converts via `Units.m`; markers it creates carry world CFrames / stud radii for the services) (`kit:spawnPoint`, `kit:extract{...}`, `kit:lootSpot{...}`, `kit:scavZone{...}` for markers) → `worldModule = "<Name>"` on its `MapCatalog` record.

**Router destinations:** MainMenu, MapSelection, RaidPrep, Stash, Modding, Traders, Matchmaking, Raid, PostRaid, Range (feel test range, no screen). A `go()` during a fade is queued (latest wins) and runs after it.

**Client** — controllers in StarterPlayerScripts (one per screen), each builds its own ScreenGui and listens to `ScreenRouter.Changed`. Boot: LoadingScreen waits for the `ServerReady` attribute, then sets player attribute `ClientLoaded`.

**Recipes**
- *New inventory op:* add the pure function to `InventoryOps` + an entry in `InventoryOps.REMOTES` → add the remote to `Remotes.DEFS` → `InventoryRemotes` handler rate-limits and pcalls the op (the op itself validates every argument — it receives raw network values; handlers must never yield) → client calls `InventoryClient.perform("op", ...)`. An op the client can't predict (it needs `nextId` or other server-only data) goes in `InventoryOps.SERVER_ONLY` and is called with `InventoryClient.request("op", table.pack(...), onReply)` (no local change; the reply is applied). Ops that must not run on an offline (unsaved) stash go in `ONLINE_ONLY`.
- *New remote (non-inventory):* one line in `Remotes.DEFS`; handlers live in a Service; validate every argument type; rate-limit via `RateLimiter`.
- *New server system:* `Services/<Name>.lua` exporting `start()`; add it to `ServerMain.SERVICES`.
- *New screen:* `StarterPlayerScripts/<Name>Controller.client.lua`, ScreenGui `ResetOnSpawn=false`, `Enabled = (dest == "<Name>")` on `ScreenRouter.Changed`; navigate with `ScreenRouter.go("<Name>", data)`.

### Naming Conventions
- Scripts: `PascalCase` (e.g., `LoadingScreenController`)
- RemoteEvents/Functions: `PascalCase` with verb (e.g., `ServerReady`, `RequestStashData`)
- Modules: `PascalCase`, named for their role (e.g., `InventoryOps`, `GridUtil`); the `Module` suffix is legacy (only `ItemModule` keeps it)
- UI frames: `PascalCase` descriptive (e.g., `LoadingBar`, `CoverArtFrame`)

### Asset Swap Pattern
All placeholder assets use a clearly labeled constant at the top of their script:
```lua
-- PLACEHOLDER: swap this asset ID with final cover art
local COVER_ART_ID = "rbxassetid://0"
```

---

## Reference Docs (look these up — do NOT guess Roblox API names)

All Roblox docs are published as plain Markdown: add `.md` to a `create.roblox.com/docs/en-us/...` page URL.
Fetch only the specific page you need. Never fetch the whole docs set in one go.

### How to look things up (in this order)
1. **Search endpoint** (returns JSON with title, url, summary, type; Markdown URLs):
   `https://create.roblox.com/docs/api/search?q=<term>`
   Example: `?q=raycast` returns RaycastParams, RaycastResult, RaycastFilterType, WorldRoot:Raycast.
2. **Docs index for code agents:** `https://create.roblox.com/docs/llms.txt`
   (large, roughly 190k characters — fetch it only to find a link, never to read end to end)
3. **Engine API reference** (classes, data types, enums, globals, libraries):
   - Index: `https://create.roblox.com/docs/reference/engine/llms.txt`
   - Class page pattern: `https://create.roblox.com/docs/en-us/reference/engine/classes/<ClassName>.md`
     (e.g. `TweenService.md`, `WorldRoot.md`)
   - Data types: `.../reference/engine/datatypes/<Name>.md` (e.g. `RaycastParams.md`)
   - Enums: `.../reference/engine/enums/<Name>.md`
4. **Deprecated API list** — check before using anything older-looking:
   `https://create.roblox.com/docs/reference/engine/deprecated.md`
   (e.g. use `WorldRoot:Raycast`, not the `FindPartOnRay*` family)
5. **Recent feature changes:** `https://create.roblox.com/docs/latest-features.json`
6. **Open Cloud (web APIs):** `https://create.roblox.com/docs/cloud/llms.txt`

> `https://create.roblox.com/docs/llms-full.txt` exists but is the full text of every page. Do not fetch it.

### Studio, MCP, and AI tooling
| Topic | URL |
|---|---|
| Studio MCP server (connect a client) | `https://create.roblox.com/docs/en-us/studio/mcp.md` |
| Using a coding agent with Studio (Script Sync + MCP workflow) | `https://create.roblox.com/docs/en-us/ai/coding-harness.md` |
| AI on Roblox overview (Assistant, mesh/material/texture generation) | `https://create.roblox.com/docs/en-us/ai/accelerated-workflows.md` |
| Procedural models | `https://create.roblox.com/docs/en-us/parts/procedural-models.md` |
| Rojo and Git | `https://create.roblox.com/docs/en-us/projects/rojo.md` |
| DCC tools (Blender etc.) | `https://create.roblox.com/docs/en-us/art/overview-dcc.md` |

### Offline copy (optional, large)
The docs source is open: `https://github.com/Roblox/creator-docs`
- Guides: `content/en-us/*.md`
- Engine API (YAML): `content/en-us/reference/`
- The repo is very large and needs Git LFS. Prefer the online lookups above unless offline search is needed.

### Studio workflow facts
- The Studio MCP server is registered with Claude Code for this project folder as `Roblox_Studio`.
  If its tools are missing: in Studio open Assistant → ⋯ → Manage MCP Servers, make sure
  "Enable Studio as MCP server" is on, then restart Claude Code. Run `/mcp` to check status.
- Script Sync (Studio → File → Beta Features) can mirror scripts to files on disk so edits here
  show up in Studio. Per Roblox's guide it covers script containers such as ServerScriptService,
  ReplicatedStorage, StarterPlayerScripts; UI and objects in StarterGui/StarterPack need MCP.
- Ask the user to save a backup copy of the place before large edits. Commit working states to git.
- Build one tested phase at a time. Approve/verify MCP calls; read-only tools first.

### Shooter-relevant APIs to look up (verify each against the docs before use)
Raycasting/hit detection: `WorldRoot:Raycast`, `RaycastParams`, `RaycastResult` ·
Frame/input loop: `RunService`, `UserInputService`, `ContextActionService` ·
Camera/viewmodel: `Camera`, `CFrame` · Tweening: `TweenService` ·
Loading: `ContentProvider`, `ReplicatedFirst` · Persistence: `DataStoreService` ·
Raid servers/matchmaking: `TeleportService`, `MemoryStoreService` ·
World streaming: `Workspace.StreamingEnabled` · Tagging: `CollectionService` ·
AI pathing: `PathfindingService`

---

## Third-party tools (permanent registry — keep current)

> **Standing rule (user, 2026-11-25):** always be on the lookout for free tools that save time and energy, and install whatever helps speed up development. **Every tool brought in gets a row here**: version, where it lives, how to run / update it, and exactly what it does for this project. Remove the row if the tool is removed. Vet first: open source / reputable author, no scripted Toolbox models, no leaked paid plugins. Candidate list (researched, not installed): `docs/free-assets.md`.

**Fresh clone setup:** `wally install` (creates `Packages/` and `ServerPackages/`, both git-ignored), then `rojo serve`. Without `wally install` the game still runs, but the dev console is disabled.

| Tool | Version | Where | How to run / update | What it does here |
|---|---|---|---|---|
| Rojo | 7.6.1 | CLI on PATH + Studio plugin | `rojo serve` (default.project.json) while Studio's Rojo plugin is connected; `rojo build publish.project.json -o x.rbxl` for publishing; `rojo sourcemap default.project.json -o sourcemap.json` for luau-lsp | Syncs `src/`, `Packages/`, `ServerPackages/` from disk into Studio; builds the publishable place file |
| Wally | 0.3.2 | CLI on PATH; `wally.toml` / `wally.lock` | `wally install` after editing `wally.toml`; bump a version there and re-install to update | Package manager for Roblox libraries. `[dependencies]` → `ReplicatedStorage.Packages`, `[server-dependencies]` → `ServerScriptService.ServerPackages` (never sent to clients) |
| selene | 0.32.0 | CLI on PATH; `selene.toml` | `selene src` | Luau linter: unused variables, shadowing, deprecated / wrong Roblox API use. Excludes Packages / ServerPackages |
| luau-lsp | 1.70.1 | `%LOCALAPPDATA%\Programs\luau-lsp\` (`luau-lsp.exe`, `globalTypes.d.luau`) | `luau-lsp.exe analyze --sourcemap=sourcemap.json --definitions=<dir>/globalTypes.d.luau --ignore="Packages/**" --ignore="ServerPackages/**" src` (regenerate the sourcemap first). Update: download the newer release + its `globalTypes.d.luau` | Luau type checker: catches typos in requires, wrong argument counts, nil misuse before Studio runs the code. "Unknown require: CmdrClient" is expected (created at runtime) |
| Cmdr (evaera) | 1.13.1, MIT | `ServerScriptService.ServerPackages.Cmdr` (Wally server-dependency) | Started by `Services/DevConsoleService`; F2 in game (dev accounts only, `DevConsoleController`); type `help` | Dev console. Our commands in `ServerScriptService/DevCommands/Commands` (`give <item> [qty]`, `rubles <±n>`, `xp <±n>`, `insurance-now` / `ins`, `heal`, `extract`, `drop <item> [qty]` = loose item 1.8 m ahead in your raid), item type in `DevCommands/Types`. Built-in groups DefaultUtil / DefaultDebug / Help only (DefaultAdmin left out). Every command refused unless `DevAccess.isDev` (BeforeRun hook). New command: `X.lua` (definition) + `XServer.lua` (`function(context, ...)`) in `DevCommands/Commands` |
| Trove (sleitnick) | 1.8.0, MIT | `ReplicatedStorage.Packages.Trove` | `require(ReplicatedStorage.Packages.Trove)` | Cleanup helper (connections / instances / threads in one object). Installed for teardown code; not used yet |

## Decisions Log

| Date | Decision | Reason |
|---|---|---|
| 2026-11-24 | Loading screen uses ReplicatedFirst | Fires before game loads; correct Roblox pattern |
| 2026-11-24 | Font style: military stencil (Tarkov) | Matches game's dark/gritty visual identity |
| 2026-11-24 | Transition: fade to black → fade in | Cinematic, clean |
| 2026-11-24 | Loading: asset preload + server handshake | Real load state, not fake timer |
| 2026-11-24 | Build order: chronological player journey | Logical, testable, keeps scope contained |
| 2026-11-24 | Docs: link to Roblox's Markdown docs, don't paste them | Keeps this file small; docs are always current |
| 2026-11-24 | Phase 2: ScreenRouter + TransitionUtil as shared modules | Single fade overlay, all screens use one router |
| 2026-11-24 | Phase 3: ItemModule as pure data module in ReplicatedStorage | Shared by server (validation) and client (display) |
| 2026-11-24 | Phase 3: itemLayer is a sibling of gridContainer in scrollFrame | UIGridLayout would treat children as cells — sibling avoids this |
| 2026-11-24 | Phase 3: InventoryServer creates remotes at startup, not PlayerAdded | Ensures remotes exist before any client requests them |
| 2026-11-24 | Phase 3: occupancy key = y*100+x | 10 columns max, so 100 gives no collisions; simple and fast |
| 2026-11-24 | Phase 3: 60s autosave + BindToClose instead of a write per move (dirty flag later dropped, see below) | Avoids DataStore rate limits |
| 2026-11-24 | Phase 3: failed load → offline session, never saved (now via UpdateAsync, not GetAsync) | A failed load must never overwrite the real stash with defaults |
| 2026-11-24 | Phase 3: stacking is a separate StackItem remote | Server owns quantity math; MoveItem stays pure placement |
| 2026-11-24 | UI coords: subtract ScreenGui.AbsolutePosition from mouse pos | IgnoreGuiInset screens are offset by the top-bar inset |
| 2026-11-24 | Publishing: `rojo build publish.project.json` (adds Workspace baseplate/spawn + Lighting) then Open Cloud POST `/universes/v1/{u}/places/{p}/versions?versionType=Published` | default.project.json has no world/lighting; publishing its build would wipe them. Keep publish.project.json in sync if the world changes in Studio |
| 2026-11-24 | Inventory: UpdateAsync + session lock instead of GetAsync/SetAsync | Prevents two servers (quick rejoin / teleport) overwriting each other's stash |
| 2026-11-24 | Inventory: autosave always writes (no dirty flag) | Dirty flag cleared after save lost changes made during the save; write also refreshes the lock |
| 2026-11-24 | Client controllers in StarterPlayerScripts, not StarterGui | StarterGui LocalScripts re-run on respawn; the old FindFirstChild guard left a dead UI |
| 2026-11-24 | Studio playtest: execute_luau runs in its own VM | Requiring ScreenRouter there makes a second copy; drive UI via user_mouse_input |
| 2026-11-24 | user_mouse_input coords = GuiObject.AbsolutePosition space | Not screenshot pixels. On IgnoreGuiInset screens top-bar items have negative Y (e.g. Stash CLOSE ≈ y -36) — query AbsolutePosition via execute_luau, then click; drags need moveTo steps with short waits |
| 2026-11-24 | Modular split: shared GridUtil/InventoryOps/Remotes/Signal/InventoryClient/UITheme; server = ServerMain + Services/ | One source of truth for rules (client + server run the same ops); new systems plug in without editing others |
| 2026-11-24 | Boot handshake via attributes (`ServerReady` on ReplicatedStorage, `ClientLoaded` on player), not a RemoteEvent | Attributes replicate to late joiners; no race with remote creation |
| 2026-11-24 | All inventory ops are RemoteFunctions returning full state (nil = throttled) | Client reconciles to server truth after every op; replaced Move/Stack/Discard RemoteEvents |
| 2026-11-24 | Signal module for ScreenRouter + InventoryClient instead of BindableEvent | Passes tables by reference, no Instance, handler errors isolated |
| 2026-11-24 | Phase 4: insurance flag survives unequip | Tarkov: insurance belongs to the item, not the slot |
| 2026-11-24 | Libraries to use later: FastCast (from author's GitHub/Wally) for Phase 6 projectiles; ProfileStore optional swap for InventoryService; Janitor/Trove for cleanup. Script-free marketplace meshes OK (vet first); avoid free gun kits / scripted models | Saves time without importing unvetted code (backdoors, deprecated APIs) |
| 2026-11-24 | Publishing currently blocked: Open Cloud API key returns 401 | User must regenerate the key in `.env`; never print/commit it |
| 2026-11-24 | Occupancy key stride is now 1000 (`GridUtil.key` = y*1000+x), superseding y*100+x | Leaves room for wider grids / containers without collisions |
| 2026-11-24 | Client confirms purchases from the server reply (`InventoryClient.performThen`), not the local prediction | Prediction can succeed where the server refuses (offline, throttle) |
| 2026-11-24 | Phase 5: stash locked from queue entry until the raid ends | Nothing can change the loadout between deploy and the raid snapshot |
| 2026-11-24 | Phase 5: matchmaking status carries a per-player seq; client keeps the newest | Pushed events and RemoteFunction replies can arrive out of order |
| 2026-11-24 | Phase 5: raid backends behind one launcher interface (Local / Teleport) | Studio can't teleport; the same matchmaking code runs both |
| 2026-11-24 | ScreenRouter queues a `go()` made during a fade | Server-driven navigation (match found) was dropped mid-transition |
| 2026-11-25 | Phase 6a: maps built by code (MapKit), one copy per local raid | Several raids in one Studio/lobby server can't share one map instance; gray-box is placeholder until real art |
| 2026-11-25 | Phase 6a: RaidService → MatchmakingService via `PlayerFinished` Signal | Avoids a circular require (MatchmakingService → launcher → RaidService) |
| 2026-11-25 | Phase 6a: extraction decided by a server poll (0.2s box test), not Touched | Touched is unreliable and client-influenced; the server owns outcomes |
| 2026-11-25 | Raid time of day + first-person set client-side (`Lighting.ClockTime`, `CameraMode`) | Verified in Studio; lobby and raid can show different times |
| 2026-11-25 | Feel work follows `docs/feel-spec.md` (source of truth), one feel phase at a time with user playtest stops | User's instruction |
| 2026-11-25 | Movement inertia scripted in MovementController; GroundController accel/decel times = 0 | Native AccelerationTime ignores Friction: 90° turn still 33° off after 0.55 s ("slippery turn") |
| 2026-11-25 | `EnableMouseLockOption = false` (project.json) | Shift is sprint, not shift-lock |
| 2026-11-25 | ClimbController gets MovingDirection = into the surface | World-Y direction left the character stuck in Climbing (measured) |
| 2026-11-25 | Manual ground sensor (`senseGround` rays) + LegCollider enforce stepHeight | Engine Floor sensing lifted the character onto ledges ahead; R15 legs don't collide |
| 2026-11-25 | GroundController.GroundOffset = HipHeight (ground → root bottom) | HipHeight + root/2 floated the feet 0.9 studs (measured) |
| 2026-11-25 | Air landing reach = 0.05 m + this frame's fall (ground: 0.42 m) | Long reach made a 0.45 m jump land at its apex |
| 2026-11-25 | Feel tuning is done by the user via F8; saved by EXPORT → paste into FeelConfig VALUES | User: "manually adjust ... so long as they are hooked up and saveable" |
| 2026-11-25 | Dev tools gated by `DevAccess` on client and server | Review blocker: in a live game the F8 panel was a speed/jump editor and the range remote let anyone leave the lobby |
| 2026-11-25 | Floor slope limit is `FeelConfig.movement.maxSlope` (45°), not `Humanoid.MaxSlopeAngle` | MaxSlopeAngle defaults to 89°, so the ground sensor treated near-vertical walls as floor |
| 2026-11-25 | Units: meters baseline (ft/in for small sizes), 1 stud = 0.28 m via `Units` module, real-world gravity | User wants realism and attention to detail; one conversion point avoids mixed-unit bugs |
| 2026-11-25 | Characters stay standard Roblox size; world geometry sized to the character (~0.8 × real), physics stays real-world meters | User wants regular Roblox-sized characters; matches Roblox assets/animations and avoids oversized-looking doors and stairs |
| 2026-11-25 | Overnight run: basic gun first, skip Feel P4/P5 for now, then health → PvP → loot → scavs without playtest stops | User's instruction before sleeping; feel polish deferred, not dropped |
| 2026-11-25 | Extended run: fix own flags → Phase 7 post-raid → gun modding → basic traders → basic progression → finish >80% phases; user-only items go to NEEDS MIKE | User's instruction (02:29): keep working until morning, flag what needs him |
| 2026-11-25 | Hits: client sends the shot, the server re-casts and resolves the limb itself; a shooter can't hit its own character | Review: client-claimed limbs allowed forced headshots and self-hits |
| 2026-11-25 | Loot: server decides search timers, reach and line of sight on every tick/take; ProximityPrompt is only a hint. Loot parts are non-collide and non-query | Client prompts can be fired from anywhere; loot props must not block bullets or movement |
| 2026-11-25 | Raid inventory lives in memory per raid; stash ammo is counted (`brought`), not removed | Directive: don't touch the stash save format; Phase 7 moves loot into the stash and consumes what was brought |
| 2026-11-25 | `UIFocus` module instead of reading `MouseBehavior` for "is a panel open" | A visible Modal button frees the cursor but MouseBehavior still reads LockCenter |
| 2026-11-25 | Scavs: server-owned rigs (`SetNetworkOwner(nil)`), one Heartbeat brain for all, shoot through `WeaponService.fireFromNpc` (same damage path as players) | No client can move or kill them; one loop is cheaper than a script per NPC |
| 2026-11-25 | Scavs never spawn/patrol within `spawnClear` 30 m of a player spawn and ignore a player for `spawnGrace` 10 s after spawning | Test: a garage-zone Scav killed the player ~2 s after spawn |
| 2026-11-25 | Raid spawn sets `SpawnLook`/`SpawnSeq` attributes; RaidController turns the camera to it | First-person camera kept its old heading and turned the body back toward the wall |
| 2026-11-25 | Scavs animated by `Util/NpcAnimator` on the server (default R15 clips taken from the rig's Animate script, picked by horizontal speed) | The Animate LocalScript never runs for a server NPC, so Scavs slid; server-loaded tracks replicate to clients |
| 2026-11-25 | Hip-fire climb at 10 m flagged as tuning, not fixed | Measured with the real Recoil/Spring code: the climb matches `camUp`/`burstGrowth`; no bug found (numbers in NEEDS MIKE) |
| 2026-11-25 | Phase 7 (draft): stash save v2 (`version`, `appliedRaids`, `insuranceReturns`, `xp`), v1 migrated in `sanitize()`; a newer version → offline session | Old saves keep loading; older code never overwrites a newer save |
| 2026-11-25 | Phase 7: a raid result is applied in memory and saved by one UpdateAsync together with its raid id in `appliedRaids`; a repeat is refused | Idempotent: a result can't duplicate items, and the change + its marker can't be saved apart |
| 2026-11-25 | Phase 7: insured gear returns uninsured after 600 s (placeholder), not on the body; uninsured gear + carried items go on the body; MIA = no body; server shutdown = `aborted`, no change | Tarkov rules; shutdown isn't the player's fault |
| 2026-11-25 | Phase 7: brought stash ammo is consumed and whatever comes back out is re-added (net shown as FOUND / USED) | Simple and duplication-proof: the raid never touches the stash until the result |
| 2026-11-25 | Gun modding: attachments live inside the weapon instance (`mods = {[slot] = {instanceId, itemId, insured}}`), not as grid items | One record moves with the gun (equip, insurance, bodies); detaching turns a mod back into a normal grid item with the same id |
| 2026-11-25 | Gun modding: insurance per part; insuring a slot covers the weapon + every uninsured attachment | Tarkov rule, and it closes the "insure a bare gun, attach a scope later" gap |
| 2026-11-25 | Gun modding: stash save version 3 (no migration; fields optional) | A v2 server would drop attachment items as unknown; the version guard makes it go offline instead |
| 2026-11-25 | Gun modding: one of each attachment in the starter kit | Lets the offline Studio session test modding before traders / loot tables exist |
| 2026-11-25 | Phase 8 (draft): trader prices = ItemModule value × markup (buy) / × sellRate (sell); unlimited stock; markup > 1 > sellRate | Prices stay tied to one catalog; no buy → sell profit loop |
| 2026-11-25 | Phase 8: buy is not predicted on the client (`SERVER_ONLY`, `InventoryClient.request`); a purchase never goes to overflow (all of it fits or `noroom`) | New ids come from the server's `nextId`; a purchase the player can't see in the grid would feel like lost money |
| 2026-11-25 | Phase 8: trading refused on an offline stash outside Studio (`ONLINE_ONLY`) | An unsaved session could sell its starter kit over and over; Studio keeps it for testing |
| 2026-11-25 | Phase 9 (draft): only `xp` is saved; the level is computed by `ProgressionConfig.levelFor(xp)` (triangular curve, STEP 1000, max 50) | The curve can be retuned without migrating saves; one number can't disagree with itself |
| 2026-11-25 | Phase 9: raid XP rules + numbers moved from PostRaidService into `ProgressionConfig.raidXp`; XP is added in the same `applyRaidResult` UpdateAsync | One place to tune; the `appliedRaids` guard keeps XP idempotent too |
| 2026-11-25 | Overflow: re-placed into the grid on load when there's room; otherwise PLACE / DISCARD from a stash panel (never auto-deleted) | Closes the Phase 3 gap without ever losing an item silently |
| 2026-11-25 | Real pocket / rig / backpack containers NOT built in the extended run; proposal in NEEDS MIKE | Separate grids stop a looted AK (9×2) fitting anywhere until there's in-raid weapon-slot pickup, and packing in the stash needs save v4 — gameplay + save calls for the user |
| 2026-11-25 | Containers built after all (user: "there should be more [than one box for pockets], depending on what is equipped"): pockets 4×1 + rig / backpack grids, packed in the stash, save v4 (`pockets`, `contents`) | Reverses the deferral above; weapon-slot pickup still not built (NEEDS MIKE #9) |
| 2026-11-25 | In-raid weapon pickup into an empty PRIMARY / SECONDARY / HOLSTER slot (`LootService` `inv.slots`, `ItemModule.WEAPON_SLOTS`); the server picks the slot (must be empty in the stash loadout and the raid); survived → equipped (or stashed if the slot is taken), died → lost; always uninsured, fresh id | User: "Yes, add it". Tarkov rule; a looted AK (9×2) fits no personal grid |
| 2026-11-25 | Weapon switching (keys 1/2/3, `SwitchWeapon` remote): the server stows the gun in hand with its magazine per slot (`WeaponService` `stowed`, per raid) and draws the slot's weapon (loadout equipment, else `WeaponService.raidSlotItem` from LootService); no fire/reload until `DrawEnd`; `ArmSeq` (set last) tells the client to rebuild the viewmodel; `magRounds(player, raidId)` returns every magazine (in hand + stowed) for the post-raid stow | User: "Yes, add switching". Tarkov: the magazine stays in the gun; ArmSeq because the same weapon id drawn again wouldn't change the `Weapon` attribute |
| 2026-11-25 | Raid inventory = a copy of the player's grids made at deploy (stash locked); `brought` ammo counting removed. The result rewrites only the carried grids: survived → copies with fresh ids, died → contents cleared | What you pack is what you carry, no double counting; fresh ids can't collide with stash ids |
| 2026-11-25 | Raid results find each container by instance id (`owners`), not by its slot | The slot's occupant can differ from the one carried (insured rig returned, re-equipped) |
| 2026-11-25 | Leaving first person: CameraMode Classic + CameraMinZoomDistance raised to 10 studs for two frames (`CameraView`), plus an invisible Modal button on menu screens (`MenuCursorController`) | Classic alone left the zoom at ~0.58 studs, so the camera stayed first person and the cursor stuck in the centre of the menus |
| 2026-11-25 | Scav detection is gradual (awareness meter per player, `ScavConfig.sense.notice*`) instead of instant on sight | User: Scavs too deadly with their detection; damage / near misses still alarm at once |
| 2026-11-25 | MapKit API takes meters; Industrial + FeelRange rewritten in meters | Units rule (no raw studs in map modules). Verified: a fresh build fingerprints identical to the old stud build (Industrial 205 parts, FeelRange 164, 0 diffs) |
| 2026-11-25 | Insurance returns take 60 s in Studio (600 s live), are delivered on every stash fetch, and pending ones show as a countdown bar in the stash | User died with insured gear in an offline Studio session and saw nothing come back: the 600 s wait outlasted the session and nothing showed it was pending |
| 2026-11-25 | 45-round AK mag removed from the starter kit; buy (QUARTERMASTER) or loot (weapon crates, Scav bodies) | User's call |
| 2026-11-25 | Code reviewer runs once per finished feature, and only when the diff touches remotes, saves, combat, economy or matchmaking | User: the reviewer uses a lot of credits; those areas are where all past blockers were found |
| 2026-11-25 | Install free dev tools that save time (Rojo, Wally, selene, luau-lsp, Cmdr, Trove) and list each in "Third-party tools" | User's standing instruction; one permanent list of what each tool does |
| 2026-11-25 | Cmdr is a Wally server-dependency (ServerPackages) and ships in the publish build; every command gated by a BeforeRun `DevAccess.isDev` hook, DefaultAdmin not registered | Server code never replicates; the hook covers built-in commands too, so a live player gets "Dev tools only." |
| 2026-11-25 | `give` / `rubles` / `xp` stay usable by dev accounts on live servers (not limited to Studio) | User's call: dev accounts are trusted; normal players are refused by `DevAccess.isDev` |
| 2026-11-25 | Feel P4: stamina and carry weight are client-side (no server check yet) | Movement is client-owned (ControllerManager); the server can't enforce speed without a movement validator, which isn't built |
| 2026-11-25 | Feel P4: server lean rolls the Waist via `Attachment0.CFrame` on AnimationConstraint rigs (C0 on Motor6D rigs); the server takes only a direction | Measured: this place's R15 Waist is an AnimationConstraint with read-only C0; a client-sent angle could be abused |
| 2026-11-25 | Feel P4: lean is hold Q / E (not toggle) | Simplest; flagged for the user's call |
| 2026-11-25 | Shot-origin slack 0.3 m upright, 0.5 m only while the server has the player leaning (`LeanService.leaning`) | Review: a single 0.5 m slack let a client shoot from beside a head that stays behind cover |
| 2026-11-25 | Rigs / backpacks picked up in raid go into an empty TACTICAL RIG / BACKPACK slot and open their own raid grid (`LootService.emptyGearSlot` / `addContainerGrid`); `applyRaidResult` keeps them with their contents on survival | Same rule as weapon pickup; containers still don't nest, so a slot is the only place they fit |
| 2026-11-26 | Four more guns (AKM, MP5, Mosin, Glock 17) + 3 calibers while the first real map is made in Blender; no shotgun yet | User asked for more weapons; a shotgun needs multi-pellet server hit validation |
| 2026-11-26 | Server fire-rate burst allowance scales with the gun's rate (`burstCap`) | A fixed burst let slow guns (Mosin) fire banked shots back to back |
| 2026-11-26 | Scavs roll their gun per spawn (`ScavConfig.WEAPONS`) and their body drops that gun | Variety; the loot matches what shot you |
| 2026-11-26 | Scav squad callouts, Scavs hear Scav gunfire, sidesteps, single aimed shots for bolt / semi guns | User asked for Scav improvements; new numbers are placeholders (NEEDS MIKE #9a), existing detection / shoot numbers untouched |
| 2026-11-26 | Stash save v5 for new item ids (no field changes) | Review blocker: an older server drops unknown ids, so it must refuse the newer save instead |
| 2026-11-26 | Magazine rounds weigh their ammo via a server attribute `MagKg` (not computed on the client) | The server owns the magazines (in hand + stowed); the client only reads the total |
| 2026-11-26 | Walk speed depends on direction (`sideMul` / `backMul`, blended by the input-vs-view angle) and quick A/D reversals cost top speed (`strafeSpam`, capped at `min`) | User asked to add the Tarkov mechanics from a video; on by default with placeholder values, 1 / off restores the old feel |
| 2026-11-26 | Moving widens spread and wobbles the aimed camera in step with the footsteps (`aimMove`), scaled by weight inertia | Tarkov: aiming while moving is less steady; strafing more so |
| 2026-11-26 | Fall damage is computed on the server from the landing speed (`FallDamageService`), not the height difference | Ladders and ramps never hurt; still trusts client physics (flagged) |
| 2026-11-26 | Greywater raids clone the imported art from `ServerStorage.MapArt.Greywater`; roads are banked WedgePart triangle strips with fixed-angle verges; gaps in the landscape mesh are closed by an invisible 1 m `CollisionFill` grid | Roads made of boxes cut into slopes and floated over dips; triangle strips follow the ground exactly. The art lives in the place file, so it must be saved in Studio |
| 2026-11-26 | ScavService checks spawn space with `GetPartsInPart` (real geometry), not `GetPartBoundsInBox` | Bounding boxes of the 100 m terrain mesh tiles cover every spot, so only 1 of 17 Scavs spawned on Greywater |
| 2026-11-26 | Real gun meshes load at runtime (`CreateMeshPartAsync`, cloned per gun) with the placeholder as fallback; a per-gun `yaw` fixes an import's facing; attachments get per-mesh `mounts` | The game stays playable before / without an upload; the AK-74 upload came in turned 180° about Y |
| 2026-11-27 | Greywater buildings built in code (MapKit walls with door / window gaps, plinths, steps, roofs) instead of the imported building meshes; loot spots only inside them | The imported meshes floated over dips, had no doorways, and loot crates stood outside. Code-built walls fit any ground and stay tunable in one list |
| 2026-11-27 | Starter kit pre-equipped (guns, gear, ammo packed in pockets / rig) | Smoke test: a new player who pressed DEPLOY without opening the stash went into the raid unarmed. Only new players / offline sessions get it; save format unchanged |

---

## Notes for Future Claude Sessions
- Always check this file at the start of a session to understand current phase and decisions
- Do not skip phases or implement future phases speculatively
- When a phase reaches >80%, prompt the user to confirm before moving to the next
- Keep this file updated as new decisions are made
- Before using a Roblox API you are not certain about, look it up in Reference Docs above

## Review Workflow
- **Reviewer frequency (user, 2026-11-25: it costs a lot of credits):** run the
  `roblox-code-reviewer` subagent **once per finished feature**, not per commit.
  Commit working steps without it and review the feature's whole diff at the end
  (`git diff <first-commit>^..HEAD`), then fix its blockers in a follow-up commit.
  - **Review** when the diff touches: remotes / their handlers, server-side
    validation, saves / DataStore / `sanitize()` / save versions, damage / hits /
    health, trading / roubles / insurance / XP, matchmaking / teleport. These are
    where every past blocker came from (forced headshots, dev tools open to all
    players, duplicate raid results, dropped attachment items).
  - **Skip** for UI-only or layout changes, docs / CLAUDE.md, FeelConfig / tuning
    numbers, map geometry, lint / type-annotation fixes, dev-only tools behind
    `DevAccess`, and small bug fixes in client-only code.
  - Brief the reviewer narrowly: the diff range, the risky files, and what to check;
    ask for blockers and should-fix only (no nit hunting).
  - Report its verdict to the user.
- Before using a Roblox API you are not certain about, use the `roblox-doc-reader`
  subagent instead of guessing or reading whole doc pages.
- A hook scans edited .lua/.luau files for known-bad patterns. If it reports a
  problem, fix it before continuing.
- Never skip phase confirmation: reviews are for catching mistakes, not for
  deciding when to move on.