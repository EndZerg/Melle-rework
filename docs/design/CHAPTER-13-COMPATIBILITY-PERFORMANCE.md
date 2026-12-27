# Chapter 13 — Compatibility & Performance
Status: all 13.1–13.16 approved without objections. Future test plans COMP-01–COMP-12 and PERF-01–PERF-08 approved, not executed. Concept only, no implementation or Codex.

| ID | Topic | Selection | Approved rule |
|---|---|---|---|
| 13.1 | Foundation | A | Preserve existing Koishi infrastructure; minimal necessary extensions only. Chapter 11 minimal-change boundary applies. |
| 13.2 | Dependencies | Approved | Terraria/tModLoader required, Calamity optional and auto-detected; independent Melee RW derived from modified Koishi foundation, no external Koishi, VFX+ or Terraria Unfiltered dependency. |
| 13.3 | Calamity | Approved | Limit changes to approved melee weapon integration; native armor, accessories, bosses, NPCs, difficulties, Rage/Adrenaline, other classes, crafting, progression, biomes and world generation unchanged. |
| 13.4 | Other mods | Approved | Future compatibility tests for Thorium, Spirit Classic, Fargo's Souls, Calamity addons, QoL, VFX, texture packs and melee overhauls. No automatic rework of other mods' weapons. Compatibility not yet verified. |
| 13.5 | Conflict handling | B | Detect known conflicts and warn; no automatic removal or disabling of other mods. Avoid simultaneous rework of same weapon; expose existing individual toggles. |
| 13.6 | Attack ownership | Approved | One intended damage-producing attack route per action; preserve legitimate multi-hits and approved secondary weapon projectiles, prevent unintentional duplicate attacks. |
| 13.7 | Optimization | A | Preserve original framework; optimize only demonstrated problems, prioritize extension-specific issues; do not rewrite or preemptively tune working original Koishi. Respect Chapter 11 change boundary. |
| 13.8 | Visual quality | Approved | Maintain or improve target Koishi visual quality; preserve existing animations, trails, particles, shaders, lights, shake, warp and hit effects. No automatic quality downgrade; retain existing client options. |
| 13.9 | Projectiles/particles | Approved | Preserve original counts/lifetimes/effects unless individually approved weapon design changes them; fix unintended duplicates and recursive bugs. No new artificial global projectile or particle caps; respect engine limits. |
| 13.10 | Resources | Approved | Reuse existing assets where permitted, use installed Calamity assets where feasible, avoid duplicate loads and Calamity-specific loads when absent. No replacement asset manager without demonstrated need. |
| 13.11 | Multiplayer | Approved | Preserve native network infrastructure, extend only required new ability state; validate combo, animation, aim, damage, charges, cooldowns, alt abilities and category rules. |
| 13.12 | Dedicated server | Approved | Verify existing separation of gameplay from client-only rendering, shaders, visual particles, shake and UI; extend only as necessary. |
| 13.13 | Version support | B | Explicit tested version combinations, incremental compatibility updates; exact target tML/Calamity versions pending baseline source and compatibility audit. |
| 13.14 | Save compatibility | Approved | Preserve native world and item identities, inventory, prefixes, equipment and progression. Verify disabling rework/native fallback including ability state; no guarantee before tests. |
| 13.15 | Performance | Approved | Matched-condition benchmark against modified Koishi baseline and native Calamity where relevant; measure FPS, frame time, RAM, CPU/GPU, representative single weapon, crowds, boss, endgame and multiplayer scenarios. No invented performance target or claimed improvement. |
| 13.16 | Tests | Approved | See future test matrix. |

## Future validation
COMP-01 vanilla without Calamity; COMP-02 auto-detection; COMP-03 original Koishi parity; COMP-04 unrelated Calamity systems unchanged; COMP-05 conflict detection; COMP-06 other mod compatibility; COMP-07 no duplicate attacks; COMP-08 multiplayer; COMP-09 dedicated server; COMP-10 save/load; COMP-11 toggles/fallback; COMP-12 Calamity update.
PERF-01 existing animation performance; PERF-02 new Calamity animations; PERF-03 secondary abilities; PERF-04 shaders and particles; PERF-05 memory; PERF-06 long-session stability; PERF-07 visual parity; PERF-08 multiplayer performance.

No source changes, compilation, runtime tests or measured performance results. Original Koishi 1.5.1.1 source is still unverified. Earlier Vanilla-specific Parry/Counter Attack replacement approvals versus Chapter 11 minimal-change clarification require explicit reconciliation before altering original weapons. Preserve approved Calamity replacements.
