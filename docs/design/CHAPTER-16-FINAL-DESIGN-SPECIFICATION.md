# Melee RW — Chapter 16: Final Design Specification
Date: 2026-12-27
Status: CONCEPT CLOSED — consolidated from user-approved decisions through Chapter 15, with the explicit instruction to close the concept. This is not authorization to implement, use Codex, create development branches, publish source/assets or run builds. No new gameplay decisions are implied. Exact target source/version facts and runtime validation remain pending.

## 16.1 Product identity and immutable reference
Independent melee-only Terraria/tModLoader mod derived from modified Koishi Visual Bugfix 1.5.1.1. Keep original project intact. Preserve original functioning melee systems. Calamity optional and auto-detected; no external Koishi, VFX+ or Terraria Unfiltered dependency. Remove unrelated rework only in derived project after dependency audit. Preserve all unrelated native Calamity systems.

## 16.2 Binding change boundary
Allowed on existing Koishi melee weapons: visual bug fixes, approved True Melee stat integration, explicitly approved Parry/Counter Attack replacements. No general rebalancing, replacement combo engine, forced v2/v3 migration or rewriting working abilities. Additional existing Parry/Counter weapons require individual approval. No Parry/Counter Attack in reworked Calamity weapons; retain unrelated shields, dash, dodge and independent defensive accessories. Original visual quality and per-hit damage coefficients, combo timing, inputs and controls must remain intact except explicit changes.

## 16.3 True Melee rules
| Category | Multiplier |
|---|---:|
| Pure | 1.55x |
| Extended | 1.40x |
| Thrust | 1.40x |
| Hybrid | 1.20x |
| Standard | 1.00x |

Fixed approved default values, one applicable category at a time; no extra global weapon-type multiplier. Individual approved exceptions take precedence. All four True Melee categories receive eligible melee and true melee stat bonuses; Standard does not receive true melee-specific bonuses. Native modifier composition; apply category multiplier once including inherited projectile damage. Distinguish category membership from actual contact-trigger eligibility. Contact geometry represented by held projectiles is valid. Relevant size bonus 100% including applicable associated geometry/hitboxes; no automatic damage, speed, flight range or lifetime changes. Contact spear gained speed bonus 50%, not base speed; normal applicable speed bonus 100%, special weapons/native timing and approved exceptions take precedence. No new global caps; preserve per-attack immunity, native crit/penetration/knockback, healing limits and original debuffs. See full Chapter 2 snapshot.

## 16.4 Animation and weapon integration
Reuse appropriate existing combo/animation families, preserve native unique animations and abilities where approved. New animation only when required. Never run two unintended damage-producing routes. Keep existing weapon profiles and phase timing; no compulsory generic combo/finisher or global cooldown. Preserve approved unique abilities and values in weapon catalog, subject to target version confirmation and individual approval for any design change.

## 16.5 Complete approved weapon catalog
176 Calamity proposals (33+73+59+11), 2 Vanilla exceptions. Counts are documentation coverage, not verified inventory or implementation. Chapter 4 and Chapters 5–8 are reproduced below verbatim in source snapshots. All individual choices retained. A/B/C meaning is per weapon, not a global interpretation. Known provisional classifications and form mapping remain pending; do not silently substitute items or change approved abilities.

## 16.6 Native accessories, armor and other systems
Preserve original stacking, native proc conditions, armor set bonuses and independent native effects. No custom armor attacks or global armor/accessory overhaul. Distinguish weapon effects and independent native effects; no recursive procs/healing, no extra category multiplier for independent effects. Keep recipes, drops, original progression, NPCs, bosses, difficulties, other classes, world generation, Rage and Adrenaline unchanged.

## 16.7 Configuration, controls, UI
Reuse original config, controls, Charge UI and client visual options. Calamity master + progression group + individual weapon toggles; disabled weapon returns entirely to native behavior including removal of Melee RW profile. Original Koishi settings on disk never overwritten. Fixed category modifiers; tooltip additions only for accurate category/changed abilities. Reuse native indicators, no duplicate charge bar, global stamina or new HUD. Preserve localization structure. Shared gameplay rules; client visuals and keybinds local.

## 16.8 Compatibility, performance, safety
Optional Calamity detection, no unrelated mod rework; detect known conflicts, warn without auto-disabling other mods. Preserve original infrastructure and optimize demonstrated extension problems only within approved scope. No automatic visual downgrade or artificial projectile/particle caps. Preserve saves and original item identity; validate disabling and state cleanup. Multiplayer/dedicated server validation required. Verified version combinations only. Compare performance and visual parity under matched conditions. No performance guarantee without evidence.

## 16.9 Development strategy
15.1 A: entire approved scope in one coordinated development effort. 15.7 B: seven pilot weapons. 15.13 B: internal playable builds. Stage 0–11 and proposed branches are validation/integration milestones, not separate commissioning requests or implementation permission. Roadmap, branch plan and completion gates reproduced in Chapter 15 snapshot. No code, assets or branches created by this specification.

## 16.10 Decision precedence
Latest explicit user decision; individual approved ability; individual approved exceptions; global True Melee rules; original native behavior; unapproved examples. Chapter 14 resolves old Chapter 11 wording on Parry scope and disabled fallback, and confirms optional Calamity. Chapter 15 replaces preliminary Stage 0 roadmap numbering. Chapter 12 fixed category defaults supersede old working-value wording for category multipliers; individual weapon numeric examples remain working values where documented. Historical snapshots below are intentionally retained verbatim; conflicting older pending wording is not an active blocker when resolved by later approval. Never infer new approvals.

## 16.11 Outstanding technical conditions
R-01: conceptual policy resolved (14.5 B); inventory additional affected weapons and obtain individual replacement approvals.
R-02: conceptual policy resolved (14.11 A); verify runtime fallback and state cleanup.
R-03: closed in documentation by consolidated Chapters 1 and 3. No blanket approval of historical unapproved proposals.
R-04: policy resolved (active form 14.7 B); actual forms of Biome Blade, True Biome Blade, Galaxia pending target-version review.
R-05: conditional categories of Old Lord Claymore, P-GSS: Auger, Roxcalibur, The Mutilator pending behavior validation.
R-06: actual Calamity inventory, item IDs, aliases, original mechanics, damage classes, progression and omissions pending.
R-07: exact modified Koishi Visual Bugfix 1.5.1.1 source/project, matching build evidence and baseline parity required. Prior Koishi-Recovery 1.5.1 IL report is not equivalent to target source.
R-08: verified Terraria/tModLoader/Calamity versions, exact author permission scope and third-party rights before distribution. Keep recovered baseline and assets private/local until cleared.
No runtime tests, source compilation, implementation, measured FPS or release-readiness evidence. Existing source limitations are not resolved by design closure.

## 16.12 Test requirements
Retain ARM-01–15, BAL-01–25, UI-01–14, COMP-01–12, PERF-01–08 and other approved validation requirements from source snapshots. All future; none marked passed by this document. Verify per-weapon state and original behavior, correct stat routing, visual and collision parity, native fallback, single attack ownership, no duplicate procs, multiplayer, saves, standalone Vanilla, Calamity and non-melee regression.

## 16.13 Closure and canonical source map
All submitted concepts through Chapter 15 are recorded. Chapter 16 is the consolidated reference, not a fresh proposal or permission to begin work. Use linked original batch documents for details where consolidated rows abbreviate the approval. Source snapshots follow for full traceability, including older language superseded by sections 16.1–16.12 and Chapters 14–15. Git blob hashes identify exact snapshots.
- [CHAPTER-01-PROJECT-SCOPE.md](./CHAPTER-01-PROJECT-SCOPE.md) — blob `cc2b548d87f6993a2d2e9e9e0af3ecb029dbd903`
- [CHAPTER-02-TRUE-MELEE-STAT-SCALING.md](./CHAPTER-02-TRUE-MELEE-STAT-SCALING.md) — blob `c4a041b7396c7c5f2a5b8e6aed0f3fec9ddda4e8`
- [CHAPTER-03-ANIMATION-FRAMEWORK.md](./CHAPTER-03-ANIMATION-FRAMEWORK.md) — blob `45e7c796d091f80d79b7f52d14318852b5b7bdd9`
- [CHAPTER-04-VANILLA-PARRY-REWORK.md](./CHAPTER-04-VANILLA-PARRY-REWORK.md) — blob `8e6d93a293912d24d027bc36b41b2ef200a4e3bc`
- [CHAPTER-05-PRE-HARDMODE.md](./CHAPTER-05-PRE-HARDMODE.md) — blob `4f7261b1b39fec5a9273f687c0c79bbc8fc77ea0`
- [CHAPTER-06-HARDMODE.md](./CHAPTER-06-HARDMODE.md) — blob `986963293d1a3136eb027ee7e59f0f4df7b5af69`
- [CHAPTER-07-POST-MOON-LORD.md](./CHAPTER-07-POST-MOON-LORD.md) — blob `0cb61f1bdec1474116edaeaae1e8e93fc98e1343`
- [CHAPTER-08-ENDGAME.md](./CHAPTER-08-ENDGAME.md) — blob `c6a45743fead69055fc5ec999b9dd80931887233`
- [CHAPTER-09-ACCESSORIES.md](./CHAPTER-09-ACCESSORIES.md) — blob `0232db852d4d5e7c0f45e3cde3c93f3b847705fb`
- [CHAPTER-10-ARMOR-SETS.md](./CHAPTER-10-ARMOR-SETS.md) — blob `edde10070182dc4e86c35cf014d8e9437b6774bd`
- [CHAPTER-11-COMBAT-BALANCE.md](./CHAPTER-11-COMBAT-BALANCE.md) — blob `db64c93e2914a921571ca32aa9431a9ec9269018`
- [CHAPTER-12-CONFIGURATION-CONTROLS-UI.md](./CHAPTER-12-CONFIGURATION-CONTROLS-UI.md) — blob `fd226529233649b735c3b1a05286734a7c038727`
- [CHAPTER-13-COMPATIBILITY-PERFORMANCE.md](./CHAPTER-13-COMPATIBILITY-PERFORMANCE.md) — blob `f809eef7dad2a37cb4f77d4347a5f8d5ff8e8275`
- [CHAPTER-14-FINAL-INTEGRATION-AUDIT.md](./CHAPTER-14-FINAL-INTEGRATION-AUDIT.md) — blob `a13f9b93861a9c9918affc8225621f6b3781cd48`
- [CHAPTER-15-DEVELOPMENT-ROADMAP.md](./CHAPTER-15-DEVELOPMENT-ROADMAP.md) — blob `9dfe124dded1bcbb3e8f0c4890b2c6ee5c6e2160`

# Appendix — Complete chapter snapshots

---

## Source: CHAPTER-01-PROJECT-SCOPE.md

# Chapter 1 — Project Scope (consolidated)
Status: consolidation of explicitly approved decisions from Stage 0 and Chapters 2, 4, 9–15. Not a blanket approval of historical unapproved Chapter 1 proposals. Authority: Chapter 14, Chapter 15 and the final design specification. Concept only.

1. Melee RW is an independent melee-only Terraria/tModLoader mod derived from the user's modified Koishi Visual Bugfix 1.5.1.1 project. Preserve the original project unchanged. No runtime dependency on original Koishi, VFX+ or Terraria Unfiltered.
2. Calamity is optional, automatically detected; the mod operates without it. Integrate the individually approved Calamity weapon catalog using existing Koishi infrastructure. No automatic rework of other mods' weapons.
3. Preserve existing working melee animations, combos, timings, per-hit coefficients, abilities, controls, configuration, UI and visual quality. Allowed changes in the derived implementation: visual bug fixes, approved True Melee integration, explicitly approved Parry/Counter Attack replacements, and minimal technical adaptation needed for independence and compatibility. No broad original weapon rebalance or engine rewrite.
4. Preserve unrelated native Terraria and Calamity systems: armor, accessories, bosses, NPCs, difficulties, progression, recipes, world generation, other classes, Rage/Adrenaline. No custom armor attacks, global stamina, global DPS cap or new difficulty.
5. The two previously approved Vanilla replacements remain binding; additional affected existing weapons require individual approval. No Parry/Counter Attack in reworked Calamity weapons. Native defensive accessories and unrelated dodge/shields remain.
6. All 176 submitted Calamity designs approved, subject to version-specific inventory and source verification. Native abilities retained when individually approved. New animation only when required. Do not equate approved design counts with implemented weapon coverage.
7. Approved category/stat rules in Chapter 2; configuration in Chapter 12; compatibility in Chapter 13; precedence and resolved scope in Chapter 14; one coordinated full-scope development effort with internal validation milestones in Chapter 15.
8. User reports permission from Koishi author. Document exact scope, attribution and third-party rights before distributing source/assets; keep baseline private/local until cleared.
9. Design phase only. No implementation or Codex authorized by design closure. Exact modified source, versions and runtime validation pending.


---

## Source: CHAPTER-02-TRUE-MELEE-STAT-SCALING.md

# Melee RW — Chapter 2: True Melee & Stat Scaling
Status: APPROVED, sections 2.1–2.16; no objections or rejected proposals. Design only; no implementation, no Codex. Existing modified Koishi animation framework and weapon-type animations retained. Values are working balance values, examples are not final weapon stats or test results.

## 2.1 Category modifiers
| Category | Damage |
|---|---:|
| Pure True Melee | 1.55x |
| Extended True Melee | 1.40x |
| Hybrid True Melee | 1.20x |
| Thrust True Melee | 1.40x |
| Standard Melee | 1.00x |

## 2.2 Classification
Assign one default category per weapon individually according to actual reworked combat style. No additional global damage multiplier by physical weapon type. Individual exceptions require explicit weapon design approval.

## 2.3 Projectile classification
Held blade/controller projectiles do not disqualify contact-only weapons. Attached energy blades and attack auras are Extended; spear-representing projectiles are Thrust; detached combo finishers and contact-triggered secondary shots may be Hybrid. Continuous detached shooting is individually assessed; primarily/exclusively projectile weapons are Standard. These are design categories, not necessarily separate tModLoader damage classes.

## 2.4 Damage
Base weapon damage, player bonuses, category multiplier and individual attack multiplier form the damage calculation. Apply category multiplier exactly once, including projectile inheritance. Preserve game damage modifier semantics; simplified arithmetic examples are not an implementation specification.

## 2.5 Equipment
All categories receive applicable normal melee damage/crit bonuses. All four True Melee categories receive full applicable True Melee damage/crit benefits; Standard does not. Verify Calamity class inheritance and avoid duplicate bonuses during future implementation.

## 2.6 Weapon Size
100% effectiveness for True Melee weapon size, blade length, contact hitbox, energy blade/aura, spear reach, trails and associated Hybrid projectiles. Scale from grip; align visual and damage geometry. No automatic damage increase. Standard scaling is individually determined.

## 2.7 Projectile size
Associated True Melee projectile sprite, geometry and hitbox scale; no automatic change to flight speed, lifetime, travel distance or damage. Secondary explosions/summoned objects evaluated individually.

## 2.8 Attack Speed
Full bonus effectiveness by default for Pure, Extended and Hybrid; spears receive 50% of gained attack-speed bonuses, not a reduction of base speed. Standard and unusual timing weapons evaluated individually. Example: +100% player speed -> +50% spear speed, 1.5x base rate. Thrust non-spear exceptions individually defined.

## 2.9 Timing
Scale existing attack timing, windup, recovery, combo and hit geometry synchronously; synchronize projectile spawn with attack. No automatic projectile flight speed scaling; special ability cooldown/charge timing individual. Do not redesign functioning generic animations.

## 2.10 Critical hits
Preserve original crit system; no global category crit multiplier. Individual weapon-specific critical effects allowed subject to approval.

## 2.11 Knockback
Preserve base knockback and enemy resistance; per-attack exceptions individually designed. No global physical-category knockback modifier.

## 2.12 Attack and projectile damage
Individual damage multipliers for each attack or associated projectile. Same category multiplier applies once, not reapplied when inherited. Example values illustrative only.

## 2.13 Multi-hit and immunity
Individual hit rules per attack. Ordinary swings should not acquire repeated hits merely from larger hitbox; deliberate multi-hit effects may do so with explicit immunity/timing rules. Avoid unintended item/projectile damage duplication.

## 2.14 Stat limits
No new global gameplay caps or diminishing returns on size or attack speed. Only necessary technical protection and approved individual rules; document engine limitations separately.

## 2.15 Unique exceptions
Each unique weapon may individually define category, override its category modifier (not stack another category), attack/projectile coefficients, size/speed effectiveness, crit, knockback, hit immunity and special stat interactions. Require individual approval.

## 2.16 Tooltips
Show True Melee category; optional detailed category multiplier and size/speed scaling. Do not double-count already displayed damage. Mockups are not actual weapon statistics.

## Project constraints
Melee RW independent project based on modified Koishi Visual Bugfix 1.5.1.1. Preserve or improve animation quality; reuse generic weapon-type animations. Vanilla and Calamity unique weapons designed individually. Parry and Counter Attack excluded; replace affected abilities. Finish concept before implementation; no Codex at this stage. Source-level feasibility and runtime tests remain pending.


---

## Source: CHAPTER-03-ANIMATION-FRAMEWORK.md

# Chapter 3 — Animation & Combat Framework (consolidated)
Status: consolidation of approved framework preservation decisions in Chapters 2, 11, 12, 13 and 14; no new animation framework proposed or approved. Concept only.

- Use the modified Koishi Visual Bugfix 1.5.1.1 foundation. Preserve the original project intact. Preserve existing melee animation families, combo sequences, per-hit damage coefficients, prep/active/recovery timing, finisher behavior, grip, aim, hitboxes, immunity, VFX, trails, shaders, input and configuration, except approved True Melee adaptations, visual bug fixes and specifically approved ability replacements under 14.5.
- Reuse native Koishi attack lifecycle and animation paths, not a parallel engine or universal combo template. Do not migrate all v2 to v3 just for consistency. Prior documented static inspection of the older 1.5.1 IL reported BaseHeldCombov2, BaseHeldCombov3, BaseSpearProjectile, BaseThrowableHeldProj, AdvancedHitboxProjectile, SwordBladeProjectile, SwingingEnergySwordProjectile, TrailProjectile and BaseHitEffectProj. Exact names and behavior in target 1.5.1.1 must be checked before implementation.
- Reuse existing scale/speed calculations for approved Chapter 2 rules. Preserve original phase timing relationships; synchronize visual geometry, hit windows and projectile timing. No duplicate size or damage scaling and no extra damage route.
- New Calamity weapons: map native behavior and item identity first; retain unique original animations and abilities where approved. Reuse an appropriate existing family. Create new animation or effect only where an individually approved design requires it or existing animation cannot meet it. Do not downgrade visual quality.
- Preserve existing UI, keybindings and network infrastructure, extending only what new abilities require. Preserve native dedicated-server separation. No new unrelated HUD, graphics engine, generic stamina/cooldown or global hit limit.
- Distinguish true contact (including held projectile representation), detached weapon projectiles, and independent native armor/accessory effects. Honor original per-attack hit immunity and legitimate multi-hits; prevent unintended duplicate attacks or recursive effects.
- Visual parity and compatibility gates follow Chapters 11 and 13 and Stage 0; compare unchanged target baseline under matched conditions. Fix verified visual regressions without unrelated rewriting. Source acquisition, target-version code map, compilation, performance and actual runtime testing remain pending.


---

## Source: CHAPTER-04-VANILLA-PARRY-REWORK.md

# Chapter 4 — Vanilla Parry & Counter Attack Rework

Status: Approved decisions for two confirmed vanilla weapons. Design only; no implementation or Codex. Working values subject to balancing.

## 4.1 Rules
Remove Parry and Counter Attack; preserve unrelated existing animations, combos and abilities. Existing modified Koishi 1.5.1.1 remains the foundation. No complete source-derived inventory of additional Koishi parry weapons is available yet.

## 4.2 Brand of the Inferno — A: Infernal Cleave (approved)
- Right click: powerful fiery slash with extended reach, igniting enemies.
- Preserve existing basic attacks and unrelated abilities.
- Proposed category carried forward: Extended True Melee (1.40x). Size and speed follow Chapter 2 unless individually approved otherwise.
- Replaces parry/counter and their linked rewards. No energy gauge or awakened form from rejected B/C variants. Damage, range, burn duration and cooldown remain to balance; no values from variant C imported.

## 4.3 Sergeant United Shield — C: Ricochet Mastery (approved)
- Left click: preserve existing normal throw.
- Right click: enhanced throw ricochets between enemies and gains strength with each successful bounce.
- Standard Melee (1.00x); working parameters: maximum 8 hits, +10% power per bounce, 5 s cooldown, no invulnerability.
- Exact stacking formula, targeting and repeated-target behavior remain to specify during balancing. Remove parry/counter and associated rewards.

## 4.4 Pending inventory
Additional vanilla weapons given parry/counter by Koishi are pending source inspection. Do not invent replacements for existing interesting abilities. Continue Calamity concept, with each unique weapon individually reviewed. No source changes.


---

## Source: CHAPTER-05-PRE-HARDMODE.md

# Chapter 5 — Calamity Pre-Hardmode — consolidated approved concept
Status: all 33 submitted weapon designs approved, no objections. This closes the submitted design list, not the version-specific inventory audit. Original behavior descriptions, weapon availability, damage-class eligibility and possible omissions must be verified against the selected Calamity version. Any discrepancy requires explicit reconciliation, not silent redesign. All values are working balance values.

## Approved designs
| ID | Weapon | Selection | Approved concept | Category |
|---|---|---|---|---|
| 5.1 | Seashine Sword | C | Replace independent projectile with extended water blade. | Extended True Melee 1.40x |
| 5.2 | Burnt Sienna | A | Preserve existing healing orb ability. | Pure True Melee 1.55x |
| 5.3 | Teardrop Cleaver | B | Preserve slowing effect and add enhanced combo finisher against slowed targets. | Pure True Melee 1.55x |
| 5.4 | Mycelial Claws | A | Preserve Mushy buff and fast contact attacks. | Pure True Melee 1.55x |
| 5.5 | Wind Blade | B | Cyclone Finisher: contact attacks with cyclone at end of combo; retain enemy attraction subject to original restrictions. | Hybrid True Melee 1.20x |
| 5.6 | Bladecrest Oathsword | B | Contact combo ending in thrown embedding blade; preserve synergy with Old Lord Claymore. | Hybrid True Melee 1.20x |
| 5.7 | Old Lord Claymore | A | Preserve original abilities and Bladecrest Oathsword synergy. | Pure True Melee 1.55x provisionally, conditional on secondary effects being synergy rather than independent projectile attack. |
| 5.8 | Basher | B | Crushing Impact: combo finisher with heavy crushing hit and increased knockback. | Pure True Melee 1.55x |
| 5.9 | Sahara Slicers | A | Preserve original contact-based projectile accumulation and release. | Hybrid True Melee 1.20x |
| 5.10 | Monstrous Knives | B | Vampiric Assault: contact combo with life steal and alternative knife throwing. | Hybrid True Melee 1.20x |
| 5.11 | Urchin Mace | A | Preserve rotating flail and charged vortex release. | Standard Melee 1.00x |
| 5.12 | Smoking Comet | A | Preserve original falling stars behavior. | Standard Melee 1.00x |
| 5.13 | Aorta | A | Preserve existing blood projectile and Burning Blood effects. | Standard Melee 1.00x |
| 5.14 | Goldplume Spear | B | Golden Thrust: extended golden energy spearhead instead of separate feathers. | Thrust True Melee 1.40x |
| 5.15 | Perfect Dark | C | Shadow Mark: contact hits mark enemies; combo finisher triggers dark explosion; retain Brain Rot. | Hybrid True Melee 1.20x |
| 5.16 | Vein Burster | C | Rupture: contact hits accumulate blood marks, bursting at required stack threshold. Preserve blood theme. | Hybrid True Melee 1.20x |
| 5.17 | Fractured Ark | B | Ancient Awakening: gain one charge per successful basic contact attack, max 10; right-click activates empowered form; +50% damage, consumes one charge per empowered attack and emits Ancient Beam. Empowered attacks cannot replenish charges. Remove Parry, Counter Attack and associated invulnerability. | Hybrid True Melee 1.20x |
| 5.18 | Broken Biome Blade | B | Retain attunements and existing unique animations; Pure Clarity becomes contact combo with energy projectile finisher. | Active form only: Unattuned Pure 1.55x; Pure Clarity Hybrid 1.20x; Biting Embrace Pure 1.55x; Arid Grandeur Extended 1.40x; Decay's Retort Pure 1.55x |
| 5.19 | Gelitic Blade | C | Gel Extension: elastic blade extends during swing instead of detached slime waves; size scales entire attack. | Extended True Melee 1.40x |
| 5.20 | Tainted Blade | B | Toxic Accumulation: repeated contact hits intensify poison on target. | Pure True Melee 1.55x |
| 5.21 | Amidias' Trident | B | Oceanic Thrust: rotating water vortex attached to trident tip, moves with it. | Thrust True Melee 1.40x |
| 5.22 | Sausage Maker | A | Preserve original contact-triggered blood projectiles; size scales spear and relevant projectiles. | Thrust True Melee 1.40x, individual classification |
| 5.23 | Depth Crusher | B | Abyssal Crusher: heavy contact attacks, alternate original throwing attack with rebounds. | Hybrid True Melee 1.20x |
| 5.24 | P-GSS: Auger | A | Preserve original individual animation and abilities, including existing crit/speed interaction. | Hybrid True Melee 1.20x, provisional |
| 5.25 | Wulfrum Screwdriver | A | Preserve original screw collection and launch mechanic. | Hybrid True Melee 1.20x |
| 5.26 | Driftwood Sword | A | Preserve original water-condition bonuses. | Pure True Melee 1.55x |
| 5.27 | Acidwood Sword | B | Acidic Edge: contact hits inflict a weak acid debuff. | Pure True Melee 1.55x |
| 5.28 | Feller of Evergreens | B | Timber Strike: heavy slashing combo finisher with increased knockback; preserve woodcutting and fruit mechanics. | Pure True Melee 1.55x |
| 5.29 | Air Spinner | A | Preserve existing feather projectiles. | Standard Melee 1.00x |
| 5.30 | The God's Gambit | A | Preserve original slime projectiles and unlimited active duration. | Standard Melee 1.00x |
| 5.31 | Riptide | A | Preserve rotating water streams. | Standard Melee 1.00x |
| 5.32 | Ball O' Fugu | A | Preserve spin, throw and spike release. | Standard Melee 1.00x |
| 5.33 | Yateveo Bloom | A | Preserve both original modes: left-click flail, right-click spear. | Flail Standard 1.00x; spear Thrust True Melee 1.40x, 100% size scaling and 50% attack speed bonus efficiency |

## Binding integration rules
Preserve existing modified Koishi animation foundation, animations and abilities unless individually approved otherwise. Extend to Calamity using the existing framework. No Parry or Counter Attack. One category multiplier per attack, not stacked; no global damage multipliers by physical weapon type. Pure 1.55x, Extended 1.40x, Hybrid 1.20x, Thrust 1.40x, Standard 1.00x. Chapter 2 size, attack speed, true melee bonuses and individual exception rules apply, including 50% spear attack-speed bonus effectiveness and 100% relevant true melee size scaling. Preserve utility effects; non-damaging orbs are not offensive projectiles. Multiple weapon modes use the corresponding approved category without stacking. No implementation or Codex until full concept approved.

## Approval trace
- [CHAPTER-05-PRE-HARDMODE-01-07.md](CHAPTER-05-PRE-HARDMODE-01-07.md)
- [CHAPTER-05-PRE-HARDMODE-08-16.md](CHAPTER-05-PRE-HARDMODE-08-16.md)
- [CHAPTER-05-PRE-HARDMODE-17-26.md](CHAPTER-05-PRE-HARDMODE-17-26.md)
- [CHAPTER-05-PRE-HARDMODE-27-33.md](CHAPTER-05-PRE-HARDMODE-27-33.md)
Prior batch records remain unchanged and retain detail.


---

## Source: CHAPTER-06-HARDMODE.md

# Chapter 6 — Calamity Hardmode — consolidated approved concept
Status: all 73 submitted weapon designs approved without objections. This closes the submitted design list, not the version-specific inventory audit. Original behavior descriptions, weapon availability, damage-class eligibility, progression and possible omissions must be verified against selected Calamity release. Any discrepancy requires explicit reconciliation, not silent redesign. Numeric values remain working balance values.

## Approved designs
| ID | Weapon | Selection | Approved concept | Category |
|---|---|---|---|---|
| 6.1 | Ark of the Ancients | B | Celestial Awakening: gain one charge per basic successful contact attack, maximum 15; empowered form consumes one charge per attack, +50% damage, combines energy blade, stars and Ancient Beam. Replace Parry and Counter Attack. | Hybrid True Melee 1.20x |
| 6.2 | Biome Blade | A | Preserve original attunements, animations, passive abilities and switching; classify each form individually by actual combat style. | Per form; pending classification |
| 6.3 | Caustic Edge | B | Toxic Release: contact hits accumulate poison, combo finisher releases original bouncing blade, following Tainted Blade design. | Hybrid True Melee 1.20x |
| 6.4 | Brimlash | B | Infernal Split: contact combo ending with original splitting homing projectile; retain Brimstone Flames. | Hybrid True Melee 1.20x |
| 6.5 | Brimstone Sword | A | Preserve original contact and throwing abilities, subject to verification of actual original behavior. | Hybrid True Melee 1.20x |
| 6.6 | Absolute Zero | B | Absolute Shatter: contact hits create frost explosions; ice projectiles on combo finisher only. | Hybrid True Melee 1.20x |
| 6.7 | Flarefrost Blade | C | Dual Element Blade: alternate fiery and icy extended blades with Hellfire/Frostbite; finisher combines elements into one attached energy swing, no detached projectile. | Extended True Melee 1.40x |
| 6.8 | Majestic Guard | A | Preserve original attacks and abilities. | Pure True Melee 1.55x |
| 6.9 | Comet Quasher | A | Preserve original animations and meteor abilities. | Hybrid True Melee 1.20x |
| 6.10 | Tenebreus Tides | A | Preserve original contact-triggered water attacks. | Thrust True Melee 1.40x, size 100%, spear speed bonus 50% |
| 6.11 | Abyss Blade | B | Abyssal Devastation: heavy contact combos, right-click preserves original throwing attack. Follows Depth Crusher. | Hybrid True Melee 1.20x |
| 6.12 | Anarchy Blade | A | Preserve original missing-health damage scaling, explosions and Execution, including original restrictions. | Hybrid True Melee 1.20x |
| 6.13 | Blighted Cleaver | B | Blighted Phantom: contact combo finisher releases original homing phantom blade; follows Tainted Blade and Caustic Edge. | Hybrid True Melee 1.20x |
| 6.14 | Monolith Sword | A | Preserve original extended swing and armor penetration. | Extended True Melee 1.40x |
| 6.15 | Grand Guardian | A | Preserve original unique animations, healing, knockback and cosmic explosions, including healing limits and boss interactions. | Hybrid True Melee 1.20x |
| 6.16 | True Biome Blade | A | Preserve all original forms, animations, abilities and passive attunements; classify each form individually later. | Per form, pending |
| 6.17 | Aegis Blade | A | Preserve original contact and alternate explosive projectile attacks. | Hybrid True Melee 1.20x |
| 6.18 | Clam Crusher | A | Preserve original falling flail impact mechanic. | Standard Melee 1.00x |
| 6.19 | Storm Saber | C | Thunderblade: contact attacks apply electrical marks; combo finisher summons lightning on marked targets. Replaces conventional projectile spam. | Hybrid True Melee 1.20x |
| 6.20 | Axe of Purity | A | Preserve original melee, woodcutting and purification powder/environmental utility. | Hybrid True Melee 1.20x |
| 6.21 | Inferna Cutter | A | Preserve original abilities and explosions on critical hits. | Hybrid True Melee 1.20x |
| 6.22 | Astral Pike | A | Preserve original contact-triggered astral stars. | Thrust True Melee 1.40x |
| 6.23 | Botanic Piercer | B | Botanical Extension: energy spearhead remains attached to spear. | Thrust True Melee 1.40x |
| 6.24 | Brimlance | A | Preserve original explosions and sparks. | Thrust True Melee 1.40x |
| 6.25 | Earthen Pike | B | Fossil Impalement: original fossil fragments spawn only on contact hit. | Thrust True Melee 1.40x |
| 6.26 | Galvanizing Glaive | C | Electromagnetic Blade: replace independent projectiles with attached wide electromagnetic edge; retain contact-triggered discharge and original sweeping attacks. Individual attack speed bonus efficiency 50%. | Extended True Melee 1.40x |
| 6.27 | Hellion Flower Spear | B | Predatory Thorns: thorns become attached spear extension; critical hits still summon petals. | Thrust True Melee 1.40x |
| 6.28 | Starnight Lance | B | Starlight Impaler: attached long stellar spearhead replacing separate beam. | Thrust True Melee 1.40x |
| 6.29 | Vulcanite Lance | A | Preserve original explosions, critical-hit projectiles and Hellfire. | Thrust True Melee 1.40x |
| 6.30 | Nebulash | A | Preserve original chain blade and explosions; reclassify as Extended True Melee. Size scales reach, hitbox and secondary explosions. | Extended True Melee 1.40x |
| 6.31 | Tumbleweed | A | Preserve original flail and detached projectile behavior. | Standard Melee 1.00x |
| 6.32 | Fault Line | A | Preserve original yoyo hit-triggered explosions. | Standard Melee 1.00x |
| 6.33 | Darklight Greatsword | C | Darklight Phantom: contact swings create additional phantom slashes directly on hit targets; retain alternating blue/purple effects, replace detached blades on every swing. | Hybrid True Melee 1.20x |
| 6.34 | Lucrecia | A | Preserve original Darklight Energy, animations and charged double-helix attack. | Hybrid True Melee 1.20x |
| 6.35 | Astral Scythe | C | Astral Reaper: wide rotating energy blade attached to weapon rather than detached scythe; reuse scythe animations. | Extended True Melee 1.40x |
| 6.36 | Omniblade | A | Preserve original attacks and critical properties, including individual attack speed interactions without double application. | Pure True Melee 1.55x |
| 6.37 | Forbidden Oathblade | B | Forbidden Oath: contact combo finisher throws embedding blade; preserve original alternate devastating slash, blade release and follow-up attack. | Hybrid True Melee 1.20x |
| 6.38 | Exalted Oathblade | B | Exalted Oath: advanced contact combo finisher throws embedding blade; preserve original devastating alternate slash, blade release and Demonic Flames. Working capacity four embedded blades per target. | Hybrid True Melee 1.20x |
| 6.39 | Hydraulic Volt Crasher | A | Preserve original contact-triggered chain lightning and hammer utility. | Hybrid True Melee 1.20x |
| 6.40 | Roxcalibur | A | Preserve original charged attacks and directional abilities. | Hybrid True Melee 1.20x, provisional |
| 6.41 | Respiteblock | A | Preserve original contact attacks, healing and blood projectiles; retain healing restrictions and tool utility. | Hybrid True Melee 1.20x |
| 6.42 | Typhon's Greed | A | Preserve original rotating attack and water bubbles. | Hybrid True Melee 1.20x |
| 6.43 | Stygian Shield | A | Preserve original charged offensive dash and ricocheting shield throw, including existing defensive bonuses and dash protection; no Parry or Counter Attack. | Hybrid True Melee 1.20x |
| 6.44 | Bonebreaker | B | Skeletal Impalement: contact thrusts embed bone fragments; alternate attack preserves original thrown javelins and associated effects. | Thrust True Melee 1.40x; size 100%, attack speed bonus 50% |
| 6.45 | Pwnagehammer | B | Spectral Crusher: heavy contact combos and alternate original hammer throw; direct contact and thrown hammer hits count toward spectral hammer on fourth hit. | Hybrid True Melee 1.20x |
| 6.46 | Fallen Paladin's Hammer | B | Fallen Crusader: advanced contact combos and alternate original hammer throw, terrain penetration, spectral hammer on third hit and Brimstone Flames as proposed. Secondary explosions do not recursively charge spectral hammers. | Hybrid True Melee 1.20x |
| 6.47 | Titan Arm | A | Preserve original critical-hit, critical chance conversion and knockback mechanics. Account for guaranteed critical hits during balance pass. | Pure True Melee 1.55x |
| 6.48 | The Microwave | A | Preserve original offensive yoyo aura. | Standard Melee 1.00x |
| 6.49 | Oblivion | A | Preserve original charge, increased projectile frequency, overload and cooldown mechanics. | Standard Melee 1.00x |
| 6.50 | Pandemic | A | Preserve original infection, growth and active duration mechanics; individual yoyo growth remains separate from global weapon size. | Standard Melee 1.00x |
| 6.51 | Quagmire | A | Preserve original spore clouds and associated effects. | Standard Melee 1.00x |
| 6.52 | Shimmerspark | A | Preserve original stellar projectiles. | Standard Melee 1.00x |
| 6.53 | Sulphurous Grabber | A | Preserve original bubbles and temporary empowerment mechanic. | Standard Melee 1.00x |
| 6.54 | Yin-Yo | A | Preserve original light and dark projectiles. | Standard Melee 1.00x |
| 6.55 | Avalanche | A | Preserve original ice bombs and fragments. | Hybrid True Melee 1.20x |
| 6.56 | Briny Baron | A | Preserve original contact typhoon and alternate water blade. | Hybrid True Melee 1.20x |
| 6.57 | Carnage | A | Preserve Heavy Bleeding and kill-triggered blood projectiles. | Hybrid True Melee 1.20x |
| 6.58 | Celestial Claymore | C | Celestial Constellation: contact hits create colored stars around hit target; preserve color-dependent debuffs. | Hybrid True Melee 1.20x |
| 6.59 | The Dark Master | B | Shadow Legion: three shadow copies mimic player's contact attacks, combos, weapon size and attack speed, each at 40% damage (working value); no recursive clone or proc chains. | Hybrid True Melee 1.20x |
| 6.60 | Entropic Claymore | B | Entropic Finisher: original energy volley at combo finisher; retain unique animation and armor penetration. | Hybrid True Melee 1.20x |
| 6.61 | Feralthorn Claymore | A | Preserve contact-triggered thorns and poison. | Hybrid True Melee 1.20x |
| 6.62 | Floodtide | B | Shark Finisher: contact combo ends with two shark projectiles. | Hybrid True Melee 1.20x |
| 6.63 | Forsaken Saber | C | Delayed Sand Slash: contact hit creates two delayed sand blades around target. | Hybrid True Melee 1.20x |
| 6.64 | Greentide | A | Preserve contact-triggered Leviathan teeth. | Hybrid True Melee 1.20x |
| 6.65 | Hellfire Flamberge | C | Hellfire Wave: attached wavy fiery edge expands during swing instead of detached fireballs. | Extended True Melee 1.40x |
| 6.66 | Soul Harvester | B | Soul Reaper: contact combo finisher releases plague scythe; preserve original low-target-health bonus damage, not instant execution. | Hybrid True Melee 1.20x |
| 6.67 | Storm Ruler | C | Storm Dominion: contact hits mark targets, combo finisher summons storms around marked targets. Thematically follows Wind Blade and Storm Saber. | Hybrid True Melee 1.20x |
| 6.68 | Ultimus Cleaver | B | Ultimus Impact: preserve contact explosions and their specific scaling; sparks only at combo finisher. | Hybrid True Melee 1.20x |
| 6.69 | Virulence | C | Virulent Edge: attached extended plague blade spreads infection through contact attacks; reuse katana animation. | Extended True Melee 1.40x |
| 6.70 | Baleful Harvester | A | Preserve original rotating attack sequence, animations and contact-triggered skulls/fire projectiles. | Hybrid True Melee 1.20x |
| 6.71 | Hellkite | A | Preserve original heavy swings, charged critical attack and crit chance conversion. | Pure True Melee 1.55x |
| 6.72 | Mantis Claws | A | Preserve original rapid slashes and charged water jet. | Hybrid True Melee 1.20x |
| 6.73 | Submarine Shocker | A | Preserve original contact-triggered electric sparks and Static Discharge; full attack speed bonus efficiency (shortsword, not spear). | Hybrid True Melee 1.20x |

## Binding integration rules
Preserve existing modified Koishi animation foundation, functional animations and abilities unless individually approved otherwise. Extend to Calamity with existing framework; preserve weapon-specific Calamity animations where appropriate. No Parry or Counter Attack. One category multiplier per attack, not stacked; no global damage multiplier by physical weapon type. Pure 1.55x, Extended 1.40x, Hybrid 1.20x, Thrust 1.40x, Standard 1.00x. Chapter 2 size, attack speed, true melee bonuses and individual exception rules apply, including 50% spear attack-speed bonus effectiveness and 100% relevant true melee size scaling. Preserve utility effects. Multiple modes use corresponding category without stacking. Pending form classifications for Biome Blade and True Biome Blade require individual review. No implementation or Codex until full concept approved.

## Approval trace
- [CHAPTER-06-HARDMODE-01-10.md](CHAPTER-06-HARDMODE-01-10.md)
- [CHAPTER-06-HARDMODE-11-21.md](CHAPTER-06-HARDMODE-11-21.md)
- [CHAPTER-06-HARDMODE-22-32.md](CHAPTER-06-HARDMODE-22-32.md)
- [CHAPTER-06-HARDMODE-33-43.md](CHAPTER-06-HARDMODE-33-43.md)
- [CHAPTER-06-HARDMODE-44-54.md](CHAPTER-06-HARDMODE-44-54.md)
- [CHAPTER-06-HARDMODE-55-73.md](CHAPTER-06-HARDMODE-55-73.md)
Prior batch records remain unchanged and retain detail.


---

## Source: CHAPTER-07-POST-MOON-LORD.md

# Chapter 7 — consolidated approved Post-Moon Lord concept

All 59 submitted designs approved; previously missing 7.46–7.56 details restored from original proposals. Inventory completeness and progression remain subject to target-release audit. Endgame split: weapons requiring defeat of Exo Mechs or Supreme Calamitas go to chapter 8; verify progression and aliases.

| ID | Weapon | Selection | Approved concept | Category |
|---|---|---|---|---|
| 7.1 | Ark of the Elements | B | Elemental Awakening: basic successful contact attacks grant 1 charge, max 20; empowered attacks consume 1 charge, +50% damage; retain five-hit combo, timed scissor snap and original elemental effects. Big Rip while empowered consumes remaining charges, proposed input Up + right click. Remove Parry and Counter Attack. Empowered attacks do not replenish charges, consistent with prior Ark design. | Hybrid True Melee 1.20x |
| 7.2 | Galaxia | A | Preserve all original forms, animations, visual effects, passives and switching; classify each active form individually later. | Per form, pending |
| 7.3 | Stellar Striker | A | Preserve original contact-triggered meteor attacks. | Hybrid True Melee 1.20x |
| 7.4 | Terratomere | B | Terra Ascension: extended energy edge during basic swings; homing projectiles only at combo finisher (four in illustration); retain contact-only healing and original lifesteal restrictions. | Hybrid True Melee 1.20x |
| 7.5 | Void Edge (formerly Soul Edge, verify alias) | B | Soul Dominion: retain contact-triggered souls from below; original three independent souls released at combo finisher. | Hybrid True Melee 1.20x |
| 7.6 | Lifehunt Scythe | C | Soul Reaping: energy scythe remains attached to weapon and extends contact reach; preserve healing rules and prevent duplicate healing from expanded hitbox. | Extended True Melee 1.40x |
| 7.7 | Swordsplosion | B | Swordstorm Finisher: contact combo ends with original sword projectile barrage. | Hybrid True Melee 1.20x |
| 7.8 | Galileo Gladius | A | Preserve Starburst, chain, throw, impalement and extraction mechanics; full attack-speed bonus (shortsword, not spear). | Hybrid True Melee 1.20x |
| 7.9 | Stellar Contempt | B | Stellar Crusher: heavy contact combos, original alternate hammer throw and empowered cosmic hammer; direct contact and thrown hammer hits charge special hammer, secondary explosions cannot recursively trigger it. | Hybrid True Melee 1.20x |
| 7.10 | Nadir | B | Abyssal Impalement: original void essences and tentacles spawn on direct spear hit. | Thrust True Melee 1.40x; size 100%, speed bonus 50% |
| 7.11 | Galaxy Smasher | B | Galactic Crusher: heavy contact combos, alternate original hammer throw, preserve empowered cosmic hammer; direct contact and thrown hammer hits charge special attack (eight hits as working value), no recursive secondary procs. | Hybrid True Melee 1.20x |
| 7.12 | Terror Blade | B | Terror Finisher: contact combo ends with original bouncing, piercing explosive beam. | Hybrid True Melee 1.20x |
| 7.13 | The Last Mourning | A | Preserve all original skull, pumpkin, homing fire projectile and debuff mechanics. | Hybrid True Melee 1.20x |
| 7.14 | Death's Ascension | A | Preserve original scythes, rifts and alternate attack. | Hybrid True Melee 1.20x |
| 7.15 | Ataraxia | B | Shadow Blossom: preserve contact-triggered floral explosion; independent projectiles occur only at combo finisher. | Hybrid True Melee 1.20x |
| 7.16 | Holy Collider | A | Preserve original charged attacks and holy flame manipulation. | Hybrid True Melee 1.20x |
| 7.17 | Greatsword of Judgement | B | Judgement Finisher: retain unique directional animation and contact-triggered stars; energy wave only at combo finisher. | Hybrid True Melee 1.20x |
| 7.18 | Orderbringer | B | Absolute Judgement: retain contact-triggered beams; move independent energy attacks to combo finisher where applicable. | Hybrid True Melee 1.20x |
| 7.19 | Mourningstar | A | Preserve dual chain blades and explosions; reclassify as Extended True Melee, size and speed bonus efficiency 100%. | Extended True Melee 1.40x |
| 7.20 | Gilded Proboscis | A | Preserve original charge, offensive dash, healing and critical mechanics; apply 50% attack speed bonus efficiency to charge time as approved proposal. | Thrust True Melee 1.40x; size 100%, speed bonus 50% |
| 7.21 | Murasama | A | Preserve original three-hit combo, animations, energy slashes, third-hit multiplier and unlock requirement; full size and attack speed bonus efficiency, avoid double scaling. | Extended True Melee 1.40x |
| 7.22 | Devil's Devastation | B | Devil's Oath: contact combo ends with thrown embedding blade; preserve original devastating alternate stance, regeneration, Devil Mark and restrictions. Follows approved Oathblade series. No Parry/Counter Attack. | Hybrid True Melee 1.20x |
| 7.23 | Galactus Blade | B | Galactic Rain: contact combo ends with original star rain; retain unique swing animation. | Hybrid True Melee 1.20x |
| 7.24 | The Mutilator | A | Preserve original Laceration and progressive charge damage mechanics. | Pure True Melee 1.55x, conditional on absence of independent offensive projectiles |
| 7.25 | Devil's Sunrise | A | Preserve original rapid slashes, charge, healing blades, animations and healing restrictions. | Hybrid True Melee 1.20x |
| 7.26 | Defiled Greatsword | B | Defiled Trinity: contact combo finisher releases original three distinct blades; follows Tainted Blade, Caustic Edge and Blighted Cleaver. | Hybrid True Melee 1.20x |
| 7.27 | Essence Flayer | B | Essence Reaping: contact combo finisher releases original rotating scythe; retain healing essences and original projectile behavior. | Hybrid True Melee 1.20x |
| 7.28 | Dragon Rage | A | Preserve original rotation, animation, explosions, fireballs, fireball cooldown and specific boss multipliers; full size and attack speed bonus efficiency. | Hybrid True Melee 1.20x |
| 7.29 | Banshee Hook | B | Banshee Impalement: retain contact explosions; independent spectral projectiles triggered by successful thrust. Resolve original speed/projectile-count interaction without double application. | Thrust True Melee 1.40x; size 100%, speed bonus 50% |
| 7.30 | Lion Heart | A | Preserve original contact energy explosions and alternate protective shield, including original duration, reduction and cooldown. Shield is not Parry or Counter Attack. | Hybrid True Melee 1.20x |
| 7.31 | Grax | A | Preserve original Grax Boost, alternate combat mode and tool utility. | Pure True Melee 1.55x |
| 7.32 | Solstice Claymore | C | Solstice Edge: attached energy blade replaces independent projectiles, preserves seasonal visual color changes; no automatic seasonal damage modifier. | Extended True Melee 1.40x |
| 7.33 | Neptune's Bounty | B | Neptune's Wrath: heavy contact combos and original alternate throw, preserving water projectiles, gravity and acceleration; size scales applicable thrown blade geometry. | Hybrid True Melee 1.20x |
| 7.34 | Vanishing Point (formerly Elemental Lance, verify alias) | B | Elemental Fracture: original splitting beams spawn only upon direct spear hit. | Thrust True Melee 1.40x; size 100%, speed bonus 50% |
| 7.35 | Lightspeed (formerly Elemental Shiv, verify alias) | A | Preserve Elemental Mastery, contact thrusts and special dash, original energy return and restrictions; full attack-speed bonus (shortsword). | Pure True Melee 1.55x |
| 7.36 | Cosmic Shiv | B | Cosmic Impalement: contact thrusts spawn original cosmic stars on hit; full attack-speed bonus (shortsword). | Hybrid True Melee 1.20x |
| 7.37 | Mirror Blade | B | Mirror Shatter: retain original additional slashes; contact hits accumulate shards (working max 10); right-click manually releases all stored shards; remove defensive automatic counterattack. Review The Evolution interaction separately so it does not restore prohibited weapon ability. | Hybrid True Melee 1.20x |
| 7.38 | Maw of Infinity (formerly Excelsus, verify alias) | A | Preserve original three-hit combo, animations, fireballs and Devourer Bite. | Hybrid True Melee 1.20x |
| 7.39 | Grand Dad | A | Preserve original heavy swings, healing and Execution, including original restrictions and knockback resistance. | Pure True Melee 1.55x |
| 7.40 | Ark of the Cosmos | B | Cosmic Awakening: max 25 charges, +1 per basic contact attack, 1 per empowered attack, +50% empowered damage, Big Rip consumes remaining charges; preserve unique animations, no self-recharge, remove Parry/Counter Attack. | Hybrid 1.20x |
| 7.41 | Skytide Dragoon | A | Preserve original charge, lightning and redirection of own lightning; review charge timing. | Thrust 1.40x, size 100%, speed bonus 50% |
| 7.42 | Burning Revelation | A | Preserve original charge and star rings. | Standard 1.00x |
| 7.43 | Lacerator | A | Preserve original blood saw and orbs. | Standard 1.00x |
| 7.44 | The Obliterator | A | Preserve Dimensional Drive and counterweight interaction. | Standard 1.00x |
| 7.45 | The Oracle | A | Preserve original growing aura and orbs. | Standard 1.00x |
| 7.46 | Cosmic Discharge | A | Preserve chain blade, ice explosions and Cosmic Freeze; size scales reach, hitbox and associated explosions. | Extended 1.40x |
| 7.47 | Crescent Moon | A | Preserve original Starburst, rotation, throw and explosion; preserve shared Starburst with Galileo Gladius. | Standard 1.00x |
| 7.48 | Dragon Pow | A | Preserve dragon head, sparks and secondary X-shaped attacks. | Standard 1.00x |
| 7.49 | Pulse Dragon | A | Preserve dual electric whips, technological mechanics and original energy consumption; size and speed bonus 100%. | Extended 1.40x |
| 7.50 | Rem's Revenge | A | Preserve rotation, throwing, blood explosions and enemy defense debuffs. | Standard 1.00x |
| 7.51 | Empyrean Knives | B | Empyrean Assault: rapid contact combo with lifesteal and original alternate knife throw; shared lifesteal restrictions; no recursive healing. | Hybrid 1.20x |
| 7.52 | Insidious Impaler | B | Insidious Thrust: add contact thrusts and preserve original alternate harpoon throw; contact size 100%, speed bonus 50%, original throw timing. | Thrust 1.40x |
| 7.53 | Scourge of the Cosmos | A | Preserve original throw, bounces and cosmic worms. | Standard 1.00x |
| 7.54 | Seeking Scorcher | B | Crystalline Cleaver: heavy contact combos and original alternate axe throw; preserve crystal mechanics and interactions. | Hybrid 1.20x |
| 7.55 | The Burning Sky | B | Armageddon Blade: fiery heavy contact sword combo on left click; original meteor shower on right click. | Hybrid 1.20x |
| 7.56 | Prismatic Breaker | A | Preserve original Melee/Ranged dual class and both modes; do not grant true melee bonuses merely because of hybrid damage class. | Standard 1.00x |
| 7.57 | Phaseslayer | A | Preserve original laser blade and unique directional control. | Hybrid True Melee 1.20x |
| 7.58 | Phosphorescent Gauntlet | A | Preserve original offensive dash and contact fist attack. | Pure True Melee 1.55x |
| 7.59 | Stream Gouge | A | Preserve original portal mechanics and animations, including independent spear copies. Size 100%, attack speed bonus 50%. | Hybrid True Melee 1.20x |

Chapter 2 applies: single category multiplier, no global weapon-type damage multiplier, relevant true melee size scaling 100%, spear attack-speed bonus efficiency 50%. Preserve the existing modified Koishi animation foundation, functional animations and unique weapon animations as appropriate. No Parry/Counter Attack. Original descriptions, names, progression and numeric examples require target-version validation; reconcile discrepancies explicitly without silently altering approved choices. Concept only, no implementation or Codex.

## Approval trace
- [Batch 01-10](CHAPTER-07-POST-MOON-LORD-01-10.md)
- [Batch 11-20](CHAPTER-07-POST-MOON-LORD-11-20.md)
- [Batch 21-30](CHAPTER-07-POST-MOON-LORD-21-30.md)
- [Batch 31-39](CHAPTER-07-POST-MOON-LORD-31-39.md)
- [Batch 40-56](CHAPTER-07-POST-MOON-LORD-40-56.md)
- [Batch 57-59](CHAPTER-07-POST-MOON-LORD-57-59.md)
Galaxia forms pending individual classification.


---

## Source: CHAPTER-08-ENDGAME.md

# Chapter 8 — consolidated approved Endgame concept

All listed choices approved without objections. Endgame split remains provisional pending target release audit.

| ID | Weapon | Selection | Approved concept | Category |
|---|---|---|---|---|
| 8.1 | Exoblade | A | Preserve original abilities, animations, charged dash, rebound, empowered slash, healing and explosion; avoid double scaling existing blade enlargement. | Hybrid True Melee 1.20x |
| 8.2 | Photon Ripper | A | Preserve original charge, teeth, animations and tool utility. | Standard Melee 1.00x |
| 8.3 | Spine of Thanatos | A | Preserve original triple flails and collision. | Standard Melee 1.00x |
| 8.4 | Violence | A | Preserve original cursor control and alternate throw; preserve original timing rather than imposing contact spear speed restriction. | Standard Melee 1.00x |
| 8.5 | Gael's Greatsword | A | Preserve all original abilities, Rage mechanics, low-health effects and restrictions. | Hybrid True Melee 1.20x |
| 8.6 | Draconic Destruction | B | Draconic Cataclysm: contact combo finisher releases original splitting dragon blade. | Hybrid True Melee 1.20x |
| 8.7 | Earth | A | Preserve original animations, healing, knockback and meteors. | Hybrid True Melee 1.20x |
| 8.8 | Illustrious Knives | B | Immortal Assault: rapid contact combos with lifesteal plus original alternate knife throw; retain original healing restrictions. | Hybrid True Melee 1.20x |
| 8.9 | Red Sun | C | Red Sun Dominion: contact hits mark enemies; combo finisher summons solar eruptions over marked targets. | Hybrid True Melee 1.20x |
| 8.10 | Triactis' True Paladinian Mage-Hammer of Might | B | Divine Crusher: heavy contact combos and original alternate hammer throw; direct hits generate flares, four hits trigger converging energy hammers (working count); preserve explosion crit properties and prevent recursive charging. | Hybrid True Melee 1.20x |
| 8.11 | Ozzathoth | A | Preserve original cosmic orbs, lasers and unlimited attack duration; verify former name Azathoth. | Standard Melee 1.00x |

Chapter 2 applies: single category multiplier, no global weapon-type damage multiplier, relevant true melee size scaling 100%, spear attack-speed bonus efficiency 50%. Preserve the existing modified Koishi animation foundation, functional animations and unique weapon animations as appropriate. No Parry/Counter Attack. Original descriptions, names, progression and numeric examples require target-version validation; reconcile discrepancies explicitly without silently altering approved choices. Concept only, no implementation or Codex.


---

## Source: CHAPTER-09-ACCESSORIES.md

# Chapter 9 — Accessories & Melee Interactions
Status: all sections 9.1–9.16 approved without objections. Concept only, no implementation or Codex. Test requirements are not completed tests. Chapter 2 rules remain unchanged.

## Approved specification
| ID | Topic | Selection | Binding design |
|---|---|---|---|
| 9.1 | Scope | B | Full compatibility and targeted fixes only; retain accessory stats, effects, recipes, rarity and progression unless a specific Melee RW interaction requires correction. |
| 9.2 | Damage classes | Approved | Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x receive full eligible generic, melee and true melee stat bonuses; Standard 1.00x receives generic and melee, not true melee. All eligible crit and penetration bonuses retained. |
| 9.3 | Damage stacking | Approved | Preserve native Terraria/Calamity stat composition; apply category multiplier exactly once. Illustrative additive example is not a replacement for native StatModifier rules. |
| 9.4 | Gloves | A | Preserve native stacking rules in active vanilla/Calamity context and original effects of Feral Claws, Titan Glove, Power Glove, Berserker's Glove, Mechanical Glove, Fire Gauntlet and Elemental Gauntlet. |
| 9.5 | Weapon Size | Approved | 100% scaling of applicable physical blade, contact hitbox, attached energy extension, spear and Extended chain blade. Independent explosions individually classified. No automatic flight range, damage or speed change. |
| 9.6 | Attack Speed | Approved | 100% default for swords, katanas, axes, hammers, fists/claws and shortswords; 50% bonus efficiency for contact spears; native rules for yoyos and thrown weapons, individual charged attacks and approved exceptions take precedence. Synchronize animation, collision and combo timing. |
| 9.7 | Calamity melee accessories | Approved | Preserve original values and abilities of Bloody Worm Tooth, Bloody Worm Scarf, Badge of Bravery, Elemental Gauntlet, Hide of Astrum Deus, Warbanner of the Righteous. Adapt eligible damage/proc interactions and prevent recursive star generation. Verify effects in selected version. |
| 9.8 | Proc system | B | Evaluate effect eligibility by actual hit origin, damage class, native conditions and cooldown. Distinguish direct contact from detached weapon projectiles and secondary accessory effects. True melee stat eligibility does not itself imply contact-hit eligibility. No recursive proc loops. |
| 9.9 | General combat accessories | Approved | Preserve Warrior Emblem, Avenger Emblem, Destroyer Emblem, Celestial Shell, Reaper Tooth Necklace, Yharim's Gift, Dark Sun Ring, Luxor's Gift, Fungal Symbiote and Arc Flash Ring effects and original trigger conditions; verify version-specific mechanics. |
| 9.10 | Yoyo accessories | Approved | Retain string range, counterweights, Yoyo Glove and Yoyo Bag; preserve individual yoyo effects and native conditions, do not convert these bonuses to global Weapon Size. All approved yoyos Standard Melee. |
| 9.11 | Defense and mobility | A | Preserve standalone dash, dodge, offensive dash, protective shields, damage reduction and thorns. Remove Parry/Counter Attack from reworked weapons, do not restore via accessory synergy. Preserve standalone Counter Scarf and The Evolution behavior subject to version verification. No unrelated class overhaul. |
| 9.12 | Lifesteal | B | Retain native healing restrictions and compatible new contact attacks; no recursive healing. No new global cap or removal of existing limits. |
| 9.13 | Critical hits and penetration | Approved | Preserve crit chance/damage, armor penetration, knockback, generic/melee bonuses. Respect individual crit conversions such as Titan Arm, Hellkite, Gilded Proboscis. No new global crit or penetration cap. |
| 9.14 | Autoswing | B | Preserve original autoswing, accessory and game-setting support. Holding attack advances supported combos; alternate abilities do not automatically trigger unless native or individually approved. |
| 9.15 | Reforge and buffs | Approved | Preserve weapon and accessory prefixes, Menacing, Lucky, Violent (approved speed efficiency), Warding, potions, Rage, Adrenaline and temporary buffs. No economy/prefix overhaul. |
| 9.16 | Compatibility tests | Approved | Future tests: damage applied once; visual/hitbox scale agreement; synchronized attack timing; no recursive procs/healing; cooldowns cannot be bypassed by weapon switching; no duplicate multiplayer hits/effects; vanilla standalone operation; no unintended non-melee changes. |

## Constraints
Existing modified Koishi animation foundation and functional animations preserved. No Parry/Counter Attack in reworked weapons. Individual approved weapon exceptions take precedence over defaults. Original accessory descriptions and exact mechanics remain subject to target Calamity version verification; reconcile differences explicitly. No source changes, no game testing claimed.


---

## Source: CHAPTER-10-ARMOR-SETS.md

# Chapter 10 — Armor Sets & Melee Interactions
Status: user approves chapter 10 with an explicit scope correction: leave Calamity armor sets as close to original Calamity as possible, no secondary armor attacks etc. Interpretation: Melee RW does not add, redesign, independently implement or rebalance armor secondary attacks; original native armor abilities, including existing secondary effects, remain under their original game's/mod's control. Do not remove native effects without explicit approval. This correction takes precedence over any previous proposal to modify armor behavior. Concept only, no implementation or Codex.

| ID | Topic | Approved rule |
|---|---|---|
| 10.1 | Scope | Minimal intervention: weapon-side compatibility only where required. No armor overhaul, new set bonuses or secondary attack subsystem. |
| 10.2 | Stats | Preserve native defense, damage reduction, movement, melee and other bonuses. Eligible weapon stat inheritance follows Chapter 2. |
| 10.3 | Composition | Native stat composition; weapon category multiplier exactly once. |
| 10.4 | Vanilla pre-Hardmode | Preserve native armor, including changes made by Calamity when installed. |
| 10.5 | Vanilla Hardmode | Preserve native armor and set bonuses. Beetle native stacking; Solar Flare native shields, dash and effects; armor dash is not weapon combo advancement. |
| 10.6 | Calamity pre-Hardmode | Preserve original armor and class variants. |
| 10.7 | Calamity Hardmode | Preserve original armor, specialization and effects. |
| 10.8 | Post-Moon Lord | Preserve original armor and set bonuses. |
| 10.9 | Bloodflare | Preserve native Blood Frenzy conditions, values, duration, cooldown and restrictions. For weapon-side compatibility, actual contact hits from all four True Melee categories can qualify when native conditions are satisfied; detached projectiles and independent armor effects are not falsely reported as contact. No custom Blood Frenzy counter or replacement armor system. |
| 10.10 | God Slayer | Preserve native armor and class-specific effects. |
| 10.11 | Auric Tesla | Preserve native combined effects; use same weapon-side contact compatibility without duplicate charging. |
| 10.12 | Endgame | Preserve native Demonshade, Gem Tech and other armor effects. No new armor or set bonuses. |
| 10.13 | Speed | Native armor bonuses combined with other relevant speed bonuses; apply approved spear 50% bonus efficiency once on weapon side, other defaults/exceptions per Chapter 2. |
| 10.14 | Secondary effects | No custom armor attacks or independent armor proc framework. Native armor and accessory damage remain native; no extra held-weapon category multiplier on independent effects. Avoid double application when a native effect derives from weapon damage. |
| 10.15 | Active abilities | Preserve native hotkeys, behavior, cooldowns and required interruptions; no replacement armor abilities. |
| 10.16 | Loadouts | Preserve native equipment switching; Melee RW introduces no new duplicated bonuses or cooldown bypass. |
| 10.17 | Other classes | No modifications to other damage classes or armor class specialization. |
| 10.18 | Future tests | ARM-01–15 approved as future compatibility/non-regression checks: damage, true melee eligibility, no duplicate multiplier, speed, animation/hitbox sync, native Bloodflare/Auric Tesla behavior, no added proc loops, cooldown/loadout behavior, native active abilities, other classes, standalone vanilla, multiplayer, mixed pieces and weapon exceptions. Not completed tests. |

Preserve original stats, recipes, rarity, appearance and progression. No new secondary armor attacks, armor-specific balance changes, replacement systems or armor reworks. Preserve existing modified Koishi animation framework; no Parry/Counter Attack in reworked weapons. Exact native behavior requires target-release verification. No source changes.


---

## Source: CHAPTER-11-COMBAT-BALANCE.md

# Chapter 11 — Combat Balance & Koishi Framework Extension (revised)
Status: user explicitly approves continuing the existing Koishi system, preserving original combos, per-hit damage, timing and animations, and extending it to Calamity. This supersedes any proposal for a parallel or replacement combat framework. User reaffirmed the minimal-change boundary for the existing Koishi implementation: visual bug fixes and approved True Melee integration only; no redesign or general rebalance of existing working weapons. The revised chapter is accepted subject to this scope clarification. Previously approved Calamity designs remain binding. The interaction with earlier specific Vanilla Parry/Counter Attack replacement approvals requires explicit reconciliation before altering those existing weapons. Concept only, no implementation or Codex.

## Binding minimal-change boundary (2026-12-27)
- Keep the original Koishi project and baseline intact. Existing Koishi weapon implementations, animations, combos, timings, base damage, per-hit coefficients, abilities, VFX and controls remain unchanged apart from necessary visual bug fixes and the approved True Melee stat integration.
- Do not use the balance chapter as authorization for tuning, rewriting, migrating or replacing functioning original weapons. Any new combat profiles or individual ability designs belong to the Calamity extension, not a blanket rework of existing Koishi.
- Earlier Chapter 4 Vanilla-specific Parry/Counter Attack approvals remain documented; the latest minimal-change statement potentially conflicts with them. Do not silently cancel them or apply additional changes to existing Koishi before that scope is explicitly reconciled. The prohibition and approved replacements for Calamity reworked weapons remain in force.
- The original 1.5.1.1 source remains unavailable; no code modifications or game tests performed.

## Evidence and limits
Re-inspected Koishi-Recovery.zip, analysis-1.5.1/CIL.txt and metadata-report.json. OriginalWeaponResetBH version 1.5.1: 1,642 type definitions, 17,890 method definitions, 17,868 disassembled method bodies, no reported disassembly errors. This is a CIL inspection dump, not recompilable source. Target modified Koishi Visual Bugfix 1.5.1.1 source is not available; exact differences and runtime behavior are unverified. Do not commit proprietary recovered binaries/assets or imply redistribution rights have been audited.

| ID | Topic | Revised concept |
|---|---|---|
| 11.1 | Foundation | Reuse existing animation, combo, damage, timing, collision and VFX systems. Original Koishi remains unchanged except visual bug fixes and approved True Melee integration; see scope clarification regarding prior Vanilla-specific Parry/Counter approvals. No parallel engine. |
| 11.2 | Existing components | Verified type names in 1.5.1: BaseHeldCombov2/v3, BaseSpearProjectile, BaseThrowableHeldProj, AdvancedHitboxProjectile, SwordBladeProjectile, SwingingEnergySwordProjectile, TrailProjectile, BaseHitEffectProj. Retain appropriate existing variant; no mandatory v2-to-v3 migration. |
| 11.3 | Existing weapon profiles | Retain native combo sequences, phases, per-hit damage, finisher, directional controls, hit windows and visuals in target 1.5.1.1. Verified method names include get_DefaultComboSequence, GetPrepFramesForStep, GetExecFramesForStep, GetUnwindFramesForStep, ModifyHitNPCDuringAction. Preserve actual target values; no blanket replacement. |
| 11.4 | Calamity integration priority | First identify weapon's native ability and existing Koishi coverage. Reuse suitable combo/animation family for unhandled weapons; preserve unique native animations where appropriate. Add bespoke animation only if approved ability requires it or no suitable existing animation exists. Do not run two damage-producing attack controllers concurrently. |
| 11.5 | Weapon profile mapping | Map actual internal item identity, existing/native attack route, combo family, damage category, approved changes, projectiles, collision, scale, timing, and exceptions. No mandatory generic three-hit combo or imposed per-type damage multiplier. Existing weapon data remains authoritative. |
| 11.6 | Damage | Preserve existing per-hit damage coefficients and native damage composition; apply approved category multiplier exactly once, including associated weapon projectiles without double application. Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x, Standard 1.00x. Stat inheritance per Chapter 2. |
| 11.7 | Timing and speed | Both verified combo bases call Terraria.Player.GetTotalAttackSpeed. Adapt the existing path only where needed: 100% relevant bonus by default, contact spears 50% bonus efficiency once, native/approved exceptions take precedence. Preserve phase ratios and base timing; synchronize hit windows and animation. |
| 11.8 | Size and reach | Both verified combo bases call Terraria.Player.GetAdjustedItemScale. Reuse existing scale/geometry path; relevant true melee size scaling 100%, including attached extensions and hitboxes, without doubling scale. No automatic damage, speed, flight range or lifetime changes. Individual secondary effects per weapon design. |
| 11.9 | Collision and immunity | Preserve existing Colliding, CanHitNPC, MaxTotalHitsPerAction and lap reset behavior where applicable. Audit duplicate vanilla/projectile hits, overlapping hitboxes, legitimate multi-hits and original immunity rules. No uniform one-hit cap. |
| 11.10 | Finisher | Keep existing finisher behavior and coefficients. For newly integrated Calamity weapons, route individually approved finishers through existing action lifecycle; preserve native ability when approved A. No universal finisher cooldown. |
| 11.11 | Alternative abilities | Preserve original input and state where allowed. Integrate approved Ark, Mirror Shards, Starburst and other individual abilities without replacing the core combo engine. No global stamina, mana, energy or cooldown. No Parry/Counter Attack in newly reworked Calamity weapons; existing Koishi exceptions require the scope reconciliation above. |
| 11.12 | Projectiles and effects | Reuse existing held, secondary and visual projectile components where suitable. Preserve Calamity-native projectile behavior unless individually approved otherwise. Distinguish contact representation from detached projectiles and independent armor/accessory effects; no recursive procs or duplicate spawning. |
| 11.13 | Accessories and armor | Chapters 9–10 apply; minimal weapon-side compatibility. No custom armor attacks, armor overhaul or unrelated accessory rework. Native independent effects do not inherit held-weapon category multiplier automatically. |
| 11.14 | Crit, healing, debuffs | Preserve existing and native critical conversion, knockback, penetration, lifesteal restrictions, execution, debuffs and immunities; retain approved exceptions. No new global caps. |
| 11.15 | Progression | Preserve original recipes, drops, unlock requirements, progression and other game classes. Approved thematic weapon series do not introduce new crafting requirements. Verify version-specific inventory and progression separately. |
| 11.16 | Balance method | Compare original Koishi behavior (unchanged target baseline) against Melee RW and native Calamity weapons using matched gear, difficulty and encounter. Measure full combo, single target, AoE, burst, sustained DPS, reach, uptime and risk. Existing combo coefficients and timing are preserved; any proposed change to existing behavior requires separate explicit approval, not automatic rebalance. New Calamity profiles can use existing templates and individually tuned working values pending validation. |
| 11.17 | Bosses and difficulty | Preserve all original NPC and boss HP, damage, defense, AI, phases, difficulties, Rage and Adrenaline. No global DPS cap or new difficulty. |
| 11.18 | Visual parity | Preserve existing visual quality, hand grip, direction, trails, effects, scale, timing and prior visual fixes. Compare target 1.5.1.1 baseline and extension; new attacks use approved design. No silent graphical downgrade. |
| 11.19 | Compatibility and scope | Existing synchronization methods SendExtraAI/ReceiveExtraAI verified in combo bases; actual network behavior still needs tests. Preserve standalone vanilla operation per prior plans; no non-melee overrides, no dependency on original Koishi or VFX+. Target source and dependency versions must be acquired and audited before implementation. |
| 11.20 | Future tests | See matrix below; none completed in-game. |

## Future validation matrix
BAL-01 baseline 1.5.1.1 source acquisition, provenance and unchanged build; BAL-02 existing combo sequence parity; BAL-03 existing per-hit coefficient parity; BAL-04 prep/exec/unwind timing parity; BAL-05 visual parity and historical bug fixes; BAL-06 correct category and single multiplier; BAL-07 native stat inheritance; BAL-08 speed and phase synchronization; BAL-09 size and collision correspondence; BAL-10 immunity and legitimate multi-hits; BAL-11 native/approved finisher; BAL-12 alternative ability routing and prohibited mechanic removal; BAL-13 projectiles and proc deduplication; BAL-14 charge/cooldown and equipment switch; BAL-15 crit/healing/execution/debuffs; BAL-16 new Calamity profile single-target; BAL-17 AoE; BAL-18 moving boss and sustained/burst DPS; BAL-19 progression and weapon series; BAL-20 native bosses/difficulties; BAL-21 accessories; BAL-22 native armor; BAL-23 multiplayer and dedicated server; BAL-24 vanilla standalone; BAL-25 no non-melee regressions.

No source changes, compilation or runtime test claimed. Exact per-weapon mapping and numerical balance for newly integrated weapons await target-version source audit.


---

## Source: CHAPTER-12-CONFIGURATION-CONTROLS-UI.md

# Chapter 12 — Configuration, Controls & UI
Status: all sections 12.1–12.15 approved without objections, including UI-01–UI-14 as future test requirements. Concept only, no implementation or Codex. Preserve the existing Koishi implementation and UI; extend only as needed for approved True Melee and Calamity integration. Chapter 11 minimal-change boundary remains binding.

| ID | Topic | Selection | Approved design |
|---|---|---|---|
| 12.1 | Existing configuration | Approved | Reuse relevant WeaponResetConfig and ClientConfig options, including main melee and individual weapon toggles, screen shake, warp and hitbox debug. Remove irrelevant non-melee options only from the independent Melee RW project; original Koishi remains intact. |
| 12.2 | Configuration preservation | A | Preserve relevant original names, defaults, behavior and existing configuration interface; extend rather than replace. |
| 12.3 | Calamity configuration | C | Master Calamity melee toggle, progression group toggles and individual weapon toggles. Clearly describe native fallback when a rework is disabled; do not silently restore prohibited abilities inside active rework. Exact inventory and fallback scope require version verification and reconciliation with Chapter 11. |
| 12.4 | True Melee values | A | Fixed approved multipliers: Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x, Standard 1.00x. No new damage editor. |
| 12.5 | Weapon controls | Approved | Preserve original Koishi and Calamity controls, combos, autoswing, charging, aiming and individual inputs; approved new abilities use their specified inputs. |
| 12.6 | Keybinds | Approved | No new global keybinds unless needed for an approved specific ability. Original Calamity keybinds unchanged. Original Sentry Teleport, Stored Mana and Gun Magazine bindings are outside melee-only scope. |
| 12.7 | Charge UI | Approved | Reuse existing ChargeUISystem, ChargePlayer, ChargeState and ChargeConfig where suitable; retain native drawing and fade behavior. |
| 12.8 | Calamity charge display | Approved | Use existing charge UI for approved Ark series and Mirror Shatter where compatible; preserve native Starburst, Elemental Mastery and other existing indicators; never display duplicate indicators for one resource. Charge limits per individual approvals. |
| 12.9 | Tooltips | B | Preserve original tooltip structure; add accurate True Melee category and changed-ability information. Replace stale descriptions only when necessary; no double multiplier in displayed damage. |
| 12.10 | Visual configuration | Approved | Preserve relevant ClientConfig options and target 1.5.1.1 defaults, including screen shake, warp and hitbox debug; visual bug fixes permitted, no new graphical engine or global presets. |
| 12.11 | HUD | Approved | Preserve Vanilla, Calamity and Koishi interfaces, Rage and Adrenaline. No new combo counter, stamina bar, ability hotbar or separate abilities menu. |
| 12.12 | Localization | Approved | Preserve existing localization structure, English and Chinese texts where relevant, and add new category, ability and configuration strings. Czech translation optional later, not initial release gate. |
| 12.13 | Multiplayer and persistence | Approved | Shared gameplay settings; client-local visuals, debug and keybinds. Preserve meaning of relevant config keys under independent mod identity; never overwrite original Koishi configuration. |
| 12.14 | Calamity detection | A | Optional Calamity integration detected automatically when available; vanilla-only operation without Calamity. No mandatory original Koishi, VFX+ or Terraria Unfiltered dependency. |
| 12.15 | Validation | Approved | Future UI-01–UI-14 tests below. |

## Future validation
UI-01 original configuration preservation; UI-02 weapon toggles; UI-03 automatic Calamity detection; UI-04 native controls; UI-05 alternative abilities; UI-06 original Charge UI; UI-07 new indicators without duplication; UI-08 tooltips and displayed damage; UI-09 screen shake and warp; UI-10 debug hitboxes; UI-11 localization; UI-12 configuration persistence; UI-13 multiplayer; UI-14 vanilla without Calamity.

## Evidence and scope
Previously inspected Koishi-Recovery.zip analysis of OriginalWeaponResetBH 1.5.1 informs the component names; exact modified Koishi Visual Bugfix 1.5.1.1 source, configuration defaults and runtime behavior are not verified. UI examples are illustrative, not implemented screens. The 176 Calamity and 2 Vanilla approved weapon proposals are not a verified target-version inventory. Preserve original framework, stats, timing and working abilities; visual fixes and approved True Melee integration only for existing Koishi, with earlier Vanilla Parry/Counter replacement scope still requiring explicit reconciliation. New Calamity profiles follow their individually approved designs. No source changes, compilation or runtime tests performed.


---

## Source: CHAPTER-13-COMPATIBILITY-PERFORMANCE.md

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


---

## Source: CHAPTER-14-FINAL-INTEGRATION-AUDIT.md

# Chapter 14 — Final Integration & Concept Audit
Status: all sections 14.1–14.15 and the R-01–R-08 resolution procedure approved without objections. Concept only, no implementation or Codex. This chapter is the authoritative integration clarification for earlier design documents.

| ID | Topic | Selection | Approved rule |
|---|---|---|---|
| 14.1 | Chapter audit | Approved | Chapters 1 and 3 need standalone consolidated documentation based on actual earlier approved decisions; do not infer blanket approval. Chapter 4 scope clarified by 14.5. Chapters 2 and 5–13 documented. |
| 14.2 | Catalog audit | Approved | Repository audit found 176 Calamity design rows, 176 distinct IDs and normalized names, no missing sequence numbers; 33 pre-Hardmode, 73 Hardmode, 59 post-Moon Lord, 11 Endgame. A/B/C counts 98/61/17. Two Vanilla replacement proposals in Chapter 4 bring submitted total to 178. This is not verified target-version weapon coverage. |
| 14.3 | Scope | Approved | Independent melee-only Melee RW based on modified Koishi Visual Bugfix 1.5.1.1; original project remains untouched. Add approved True Melee integration and optional Calamity extension. |
| 14.4 | Baseline preservation | Approved | Preserve original animations, combo sequences, per-hit coefficients, timing, working abilities, configuration, controls and UI. Visual bug fixes and True Melee integration permitted; no general rebalance/rewrite. Specific exception in 14.5. |
| 14.5 | Parry/Counter Attack | B | Preserve original Koishi except previously approved replacements of Parry/Counter Attack, specifically Brand of the Inferno A (Infernal Cleave) and Sergeant United Shield C (Ricochet Mastery). Identify any additional affected existing weapons and individually approve their replacements before changing them. No Parry/Counter Attack in reworked Calamity weapons; retain unrelated original dodge, dash, shields and accessory defensive mechanics. |
| 14.6 | True Melee | Approved | Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x, Standard 1.00x. Category multiplier exactly once, no extra physical-type global multiplier, preserve approved individual exceptions. |
| 14.7 | Multiple forms | B | One category for the active weapon form, never stack categories. Broken Biome Blade approved mapping retained. Biome Blade, True Biome Blade and Galaxia forms pending target-version verification. Old Lord Claymore, P-GSS: Auger, Roxcalibur and The Mutilator classifications remain conditional/provisional. |
| 14.8 | Size and speed | Approved | Reuse existing Koishi calculation paths. Relevant true melee size bonus 100%; relevant contact spear speed bonus 50% applied once; other weapons native/default or individually approved rules. No artificial global caps. |
| 14.9 | Calamity abilities | Approved | Use individual approved profiles from Chapters 5–8, not generic meaning of A/B/C. Preserve native abilities when approved; reuse existing framework, add new animation only where required. |
| 14.10 | Out of scope | Approved | No armor/accessory overhaul, custom armor attacks, enemy/boss changes, other class changes, new stamina/difficulty/crafting/progression/animation engine/HUD or global DPS cap. |
| 14.11 | Disabled weapon fallback | A | Fully restore native weapon behavior when its rework is disabled, including removal of Melee RW True Melee profile. Native Calamity effects may return outside active rework. Verify state cleanup and toggles. |
| 14.12 | Precedence | Approved | Latest explicit user decision; individually approved ability; individually approved exceptions; global True Melee rules; original native behavior; unapproved suggestions and examples. Resolve real conflicts explicitly, do not silently change approved mechanics. |
| 14.13 | Technical inputs | Approved | Design repository and historical Koishi-Recovery 1.5.1 available; exact modified 1.5.1.1 source, target tML/Calamity versions, distribution rights documentation and runtime validation pending. Author permission reported by user; verify scope and third-party asset licenses before publication. |
| 14.14 | Resolution register | Approved | See below. |
| 14.15 | Project status | Approved | Submitted 178 designs approved; implementation, full source inventory, target-version validation and game tests remain separate future stages. Complete Chapters 15–16 before implementation. |

## Resolution register
| ID | Issue | Status / next action |
|---|---|---|
| R-01 | Original weapon Parry scope | Resolved in concept by 14.5 B; additional affected weapons require inventory and individual approval. |
| R-02 | Disabled weapon behavior | Resolved in concept by 14.11 A; implementation and testing pending. |
| R-03 | Chapters 1 and 3 documentation | Consolidate known approved scope in final specification; do not invent approvals. |
| R-04 | Active form mapping | Policy resolved by 14.7 B; exact remaining forms require target version audit. |
| R-05 | Four conditional categories | Verify original abilities and confirm exact category; no silent changes. |
| R-06 | Catalog names, aliases, classes and progression | Validate selected Calamity release against actual item inventory. |
| R-07 | Modified Koishi 1.5.1.1 | Obtain matching source and baseline evidence before implementation. |
| R-08 | Versions and rights | Determine verified version combinations and document authorization before publication. |

## Authority and limitations
This chapter supersedes earlier unresolved wording about Vanilla Parry/Counter replacements, disabled-weapon fallback and whether Calamity is optional (optional as already approved in Chapters 12–13). Historical records remain intact. No source code, assets or game behavior changed. No runtime tests, performance measurements or release readiness asserted.


---

## Source: CHAPTER-15-DEVELOPMENT-ROADMAP.md

# Chapter 15 — Development Roadmap
Status: all sections 15.1–15.18 approved without objections. Selected 15.1 A (implement all changes together), 15.7 B (seven-weapon pilot), 15.13 B (internal playable builds). Concept only. No implementation, Codex, source import, branch creation or build initiated.

## Interpretation of combined decisions
15.1 A supersedes the recommended B: implement the entire approved scope in one coordinated development effort, not as separately commissioned progression modules or public incremental releases. The simultaneously approved Stage 0–11, pilot, dependent branches and internal builds remain validation/integration milestones, not a requirement to stop and commission each group separately. This interpretation reconciles the selected alternatives; no implementation authorization is inferred.

| ID | Topic | Approved rule |
|---|---|---|
| 15.1 | Strategy A | Implement all approved changes together in one coordinated effort, preserving original Koishi foundation. |
| 15.2 | Roadmap | Stages 0–11 below supersede preliminary Stage 0 roadmap numbering. |
| 15.3 | Stage 0 | Finish concept; acquire exact modified Koishi 1.5.1.1 source, matching evidence, versions and rights documentation; audit actual item inventory before implementation. |
| 15.4 | Stage 1 | Independent Melee RW foundation. Original project untouched; preserve relevant combo, damage, timing, visuals, UI and shared dependencies. Remove unrelated rework only in derived project after dependency audit. Gate: clean build/load and baseline parity. |
| 15.5 | Stage 2 | True Melee integration per Chapter 2, categorize original weapons individually, single multiplier, approved size/speed and inheritance. Preserve existing per-hit coefficients. |
| 15.6 | Stage 3 | Approved Vanilla exceptions: Brand of the Inferno / Infernal Cleave; Sergeant United Shield / Ricochet Mastery. Identify further Parry/Counter weapons and individually approve replacements. |
| 15.7 | Stage 4, B | Pilot: Burnt Sienna, Seashine Sword, Goldplume Spear, Wind Blade, Urchin Mace, Fractured Ark, Broken Biome Blade. Covers five categories, healing, extension, spear speed, hybrid finisher, flail, charge and active forms. Verify availability/behavior first; no silent substitution. |
| 15.8 | Stage 5 | 33 pre-Hardmode designs, including seven pilot weapons once verified; no duplicate implementation. |
| 15.9 | Stage 6 | 73 Hardmode designs. Verify multiple forms, alternate modes and weapon lineages. |
| 15.10 | Stage 7 | 59 Post-Moon Lord designs. Reuse earlier functional components. |
| 15.11 | Stage 8 | 11 Endgame designs. Total 176 Calamity proposals, target-version coverage not yet verified. |
| 15.12 | Stage 9 | Full integration: native armor/accessory compatibility, existing config/UI, tooltips, multiplayer, optional detection, toggles, performance; check these throughout development as well. |
| 15.13 | Builds B | Internal playable milestones: Foundation Build; True Melee Build including Vanilla exceptions; Calamity Prototype; Pre-Hardmode Preview; development builds for later groups; Full Alpha; Beta; 1.0. No promise of public incremental releases. |
| 15.14 | Git structure | Proposed main; baseline/koishi; dev/foundation; dev/true-melee; dev/vanilla; dev/calamity-pilot; dev/calamity-pre-hardmode; dev/calamity-hardmode; dev/calamity-post-ml; dev/calamity-endgame; dev/integration; release/alpha. Dependent branches use validated predecessors. Baseline local/private until rights documented. No branches created now. |
| 15.15 | Gates | Clean compilation and loading; animation parity; combo/ability correctness; no duplicate damage; aligned hitboxes; no unresolved critical performance regressions; evidence and documentation; no unintended changes. Compile alone does not establish runtime success. |
| 15.16 | Per-weapon tracking | Concept approved; native behavior verified; animation base mapped; ability implemented; compiled; damage/hitbox test; visual game test; final validation. No status advances without evidence. |
| 15.17 | Stage 10–11 | Prototype = validated foundation/pilot; full Alpha = implemented complete approved scope; Beta = critical fixes and verified compatibility; RC = required regressions passed; 1.0 = stable release for tested versions with documented rights. |
| 15.18 | Future expansion | Prioritize Calamity version support, visual fixes and necessary animation improvements. Thorium, Spirit Classic and other content expansions are future possibilities, not approved initial scope. |

## Constraints
All Chapter 14 reconciliation decisions apply. Source acquisition, target-version item/ability audit, form mappings, provisional categories, permissions and runtime evidence remain pending. Counts describe approved proposals, not verified support. Do not start implementation or Codex on approval of this roadmap. No code, assets, branches, builds or test results produced.

