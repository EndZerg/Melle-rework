# Melee RW — Stage 0: baseline audit and migration plan
Date: 2026-12-26
Status: preliminary audit complete; source audit and runtime validation BLOCKED pending baseline source.
Repository: EndZerg/Melle-rework. The inspected initial main branch contained README.md only (903df7d78440cf4027fb95e8e4db6511621c21b3).

## 0.1 Scope and approved constraints
Independent melee-only mod derived from the previously modified Koishi Visual Bugfix 1.5.1.1; no dependency on original Koishi, VFX+ or Terraria Unfiltered. Preserve or improve Koishi animation quality. Extend the existing working foundation to Calamity rather than rewrite it. Remove Parry and Counter Attack, including replacements for every affected supported weapon. Individual ability redesign is allowed; specific replacements and other chapter 1 proposals are not blanket approved.
Author permission is reported by project owner; document exact scope/attribution and audit third-party assets before any source publication. Calamity's source is reference only; integrate with installed mod and do not redistribute its code/assets. Calamity optional vs mandatory dependency remains a design decision; prefer optional for vanilla-only operation if feasible.

## 0.2 Evidence and limitations
Historical project report: 1.5.1.1, ~44 MB, zero compilation errors, 5,599 items and 1,884 projectiles reported in test context (not weapon coverage). Historical fixes named Thorn Chakram, Blade of Grass, Bee Keeper, Mythril Sword, Christmas Tree Sword, Leaf Blower, screen shake reset, shader parameters and render layers. These are historical reports, not a fresh build or verified source diff. The user previously reported visual issues appeared fixed. Current source tree, binaries, logs and dependency versions unavailable; no code has been inspected, compiled or runtime-tested in this stage. No source/asset changes.

## 0.3 System disposition
| System | Action | Verification required |
|---|---|---|
| Melee animation curves, timings, poses, drawing | KEEP | Inventory actual engine and per-weapon classes; capture baseline recordings |
| Directional aim, combos, held projectiles, attack state | KEEP / adapt | Confirm actual capabilities and reuse paths |
| Trails, shader passes, particle effects, impact VFX, audio | KEEP | Verify shader parameter order, sprite batch state, layer cleanup, device/server safety |
| Existing visual bug fixes | KEEP | Reproduce before/after for each named item; screen shake disable reset, screen warp, KnifeLight, Blood Butcherer |
| Collision and damage | ADAPT | Compare drawn blade vs damage geometry; no duplicate item/projectile hits; honor immunities and tile collision rules |
| Weapon registration | EXTEND | Discover hardcoded ItemID switches/tables; add stable mod/item identities, explicit weapon profiles |
| Existing vanilla melee | KEEP / selectively revise | Preserve tested visuals and mechanics except approved removals; document per-weapon deltas |
| Ranged, magic, summon, rogue rework | REMOVE | Dependency graph first; retain shared infrastructure needed by melee |
| Parry / Counter Attack | REMOVE / replace | Audit actual semantic behavior, state, inputs, buffs, projectiles, tooltips, configs, localization; do not strip unrelated dodge/shield systems |
| Identity, namespaces, localization, assets, configs | ADAPT | New internal name MeleeRW proposed; update resource paths, save/load, old mod detection, avoid simultaneous conflicting hooks |
| Calamity compatibility | EXTEND | Registry, damage class handling, custom projectile logic, per-weapon adapters |
| Networking | AUDIT / adapt | Owner/server authority consistent with tML; dedup and sync; headless no graphics |
| Configuration | KEEP / adapt | Client VFX vs shared gameplay; rework bypass cannot reintroduce prohibited abilities without explicit decision |

## 0.4 Source acquisition and immutable baseline
1. Obtain original modified source project, matching .tmod and historical build log, not just original Workshop mod.
2. Record SHA256 of archive/binary; inventory files, build.txt, csproj, assembly references, shader source/compiled assets, localization, third-party notices, exact Terraria/tML/Calamity versions.
3. Build unchanged on target tML. Record commands, output, warnings and errors; run baseline test scene. Keep original folder intact. Import permitted files only into private/local staging until rights clear (current GitHub repository public).
4. Produce code map: actual type/method names, paths, dependencies and classifications; proposed identifiers are not factual until source verified. Keep archived baseline and git tag after successful authorized import.
5. Rename in separate commit; run visual parity before removing code. Remove unrelated weapon overrides only after shared dependency mapping. No wholesale engine rewrite.

## 0.5 Calamity extension architecture
Prefer adapting the existing registry/animation engine, not parallel engine. If it is tightly coupled to vanilla, introduce the smallest adapter at item selection and attack activation.
- Inventory installed Calamity weapon items at load, using stable ModName/InternalItemName; runtime numeric IDs are not persisted.
- Classify melee/true melee, MeleeNoSpeed variants and hybrids using actual damage class and behavior, not name or sprite alone. Exclude tools without relevant combat behavior and non-melee categories; decide hybrids individually.
- Profiles: base animation family, blade geometry, pivot, grip, scale, timing, combo/alt attack routing, hit immunity and projectile policy. Reuse existing assets/curves where rights and quality permit. Preserve original item identity, recipes, prefixes and other mod integration unless explicitly redesigned.
- tML GlobalItem hooks can intercept item use/shoot and stats; ModProjectile supports custom collision and extra AI synchronization. Audit whether existing Calamity ModItem hooks already create side effects; suppressing Shoot alone may not undo earlier side effects. Choose one authoritative attack route per supported item.
- Modes: retain behavior, adapt, replace ability, full redesign. Never blanket-disable all Calamity projectiles; distinguish held attack controller, damage projectiles, purely visual effects and on-hit effects.
- True melee: preserve actual damage-class inheritance and attack-speed/no-speed behavior; test class bonuses, boss resistances, on-hit effects and accessory interactions.
- Unsupported or incompatible weapon: no generic override until validated; report explicit coverage status. For known parry weapons do not mark supported until replacement is complete.
- Network: define state and owner/server routing, serialize attack phase/direction only as needed; prevent duplicate spawns and validate server-side where appropriate. Dedicated server must not touch graphics.

## 0.6 Pilot (proposed, not approved weapon redesigns)
Vanilla baseline: Blade of Grass, Bee Keeper, Mythril Sword, Christmas Tree Sword, Thorn Chakram (regression). Leaf Blower is a non-melee regression to verify no unwanted override, not a supported weapon. Calamity pilot: one ordinary sword, one true melee weapon, one custom held-projectile weapon, one hybrid projectile melee, and one parry-based weapon (candidate Ark of the Cosmos family; verify exact installed version and behavior). Select exact items after inventory, design replacements individually.
Per weapon: identity, original behavior, damage class, current hooks, animation family, ability disposition, damage routing, dependencies, tests, acceptance status.

## 0.7 Animation quality gate
Same hardware/resolution/tML version, gear, target, effects settings and capture speed. Compare baseline and new footage side-by-side at 1x and slow motion. Inspect hand grip, pivot, continuity, trail alignment, draw layers, attack timing, facing, aim, scale and attack-speed extremes. Require no new visible regression or unintended attacks; redesigned attacks are compared against approved design rather than pixel-identical baseline. Test hit timing via debug overlay; graphics intensity may be configurable but default quality cannot be downgraded as workaround. Measure frame times (median/p95), projectile counts, allocations when possible, and document deltas. Numeric thresholds to be agreed after baseline measurement.

## 0.8 Test gates
- Clean load/unload/reload, no missing content/shader assets; unchanged baseline and renamed build compile.
- Named visual regression set and screen-shake disable mid-effect; multiple concurrent effects and different zoom/facing.
- Hitboxes at slow/fast attack speeds, slopes/platforms, multiple NPCs, contact plus projectile, immunity, knockback, buffs, accessories.
- Alt attack, hold, switch item, death, disconnect, cancel; no stale states or duplicated projectiles.
- Non-melee weapons unchanged by Melee RW; verify no hidden Parry/Counter state, input, tooltip or enabled path on supported items.
- Vanilla-only (if optional design chosen), Calamity enabled, original Koishi coexistence guard, multiplayer host/client and headless dedicated server.
- Actual build logs, test environment, repro steps and results attached; no test marked pass without evidence.

## 0.9 Risks and decisions
P0: missing baseline source; scope of redistribution permission and third-party rights; public repository. P1: hardcoded vanilla registration, shader asset paths, damage duplication, custom Calamity attack interactions, true melee classification, net synchronization. P2: performance, configs, localization, progression.
Open: Calamity optional vs mandatory; precise target versions; exact ability replacements; PvP scope; detailed chapter 1 variants. No implicit approval.

## 0.10 Next stages
Stage 1: baseline import/rename and clean build. Stage 2: isolate melee-only modules. Stage 3: remove/replace prohibited mechanics with individual designs. Stage 4: Calamity registry/adapter pilot. Stage 5: per-weapon animations; Stage 6: per-weapon ability designs; Stage 7: quality improvements; Stage 8: compatibility tests; Stage 9: alpha.
Stage 0 exit: baseline acquired, hashes/build evidence, actual component map and dependency graph, rights check, quality baseline, pilot list and unresolved decisions documented. These criteria are not yet met.

## References
- https://docs.tmodloader.net/docs/stable/class_global_item.html
- https://docs.tmodloader.net/docs/stable/class_mod_projectile.html
- https://github.com/CalamityTeam/CalamityModPublic
- https://github.com/CalamityTeam/CalamityModPublic/blob/1.4.4/DamageClasses/TrueMeleeDamageClasses.cs
- https://github.com/CalamityTeam/CalamityModPublic/blob/1.4.4/LICENSE.md
