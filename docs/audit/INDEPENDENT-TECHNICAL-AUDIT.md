# Independent technical audit — Melee RW
Date 2026-12-27. Documentation only; no implementation, Codex, code changes, build or game tests. Approved design Chapter 16 unchanged.

## Scope and evidence
- [Koishi static audit](KOISHI-STATIC-AUDIT.md): recovery archive IL/PDB/type inventory and concrete hooks, version 1.5.1 only.
- [Calamity reference catalog](CALAMITY-REFERENCE-CATALOG.md): 176/176 distinct approved records mapped to source files at official public reference commit [1a8cebd](https://github.com/CalamityTeam/CalamityModPublic/commit/1a8cebd27ec5615316b78f71973446b5528d2b78), build.txt version 2.2.2; not approved target.
- [Animation reuse matrix](ANIMATION-REUSE-MATRIX.md): 176 candidate routes; provisional, no verified compatibility percentage.
- Static item-level source scan: 176 records, 176 distinct IDs; all item source reads succeeded. Automated extraction of explicit damage type assignment, base type, selected hook names, and up to 12 projectile type references. Not a complete semantic or transitive projectile/AI audit.
- [SCAN-001](source-scan/SCAN-001.md)
- [SCAN-002](source-scan/SCAN-002.md)
- [SCAN-003](source-scan/SCAN-003.md)
- [SCAN-004](source-scan/SCAN-004.md)
- [SCAN-005](source-scan/SCAN-005.md)
- [SCAN-006](source-scan/SCAN-006.md)
- [SCAN-007](source-scan/SCAN-007.md)
- [SCAN-008](source-scan/SCAN-008.md)
- [SCAN-009](source-scan/SCAN-009.md)
- [SCAN-010](source-scan/SCAN-010.md)
- [SCAN-011](source-scan/SCAN-011.md)
- [SCAN-012](source-scan/SCAN-012.md)

## Results
| Native class assignment extracted | Records |
|---|---:|
| DamageClass.Melee | 90 |
| TrueMeleeDamageClass.Instance | 24 |
| DamageClass.MeleeNoSpeed | 50 |
| inherited/indirect | 3 |
| DamageClass.Melee; DamageClass.MeleeNoSpeed | 1 |
| TrueMeleeDamageClass.Instance; DamageClass.Melee | 1 |
| TrueMeleeNoSpeedDamageClass.Instance | 6 |
| MeleeRangedHybridDamageClass.Instance | 1 |
Flags overlap: 111 explicit noMelee=true, 57 native no-speed token in damage class, 21 CustomUseProjItem/HoldoutItem base names, 5 Parry/CounterAttack textual matches. Three unextracted DamageType assignments resolved to CloneDefaults: Driftwood Sword and Acidwood Sword use ShadewoodSword; Monolith Sword uses PearlwoodSword; inspect target Terraria defaults, do not claim new class. Native class is not the approved RW category. The official TrueMeleeDamageClasses.cs defines a no-speed subclass that inherits eligible true melee stats except attack speed. Verify custom speed paths, especially Murasama, Pulse Dragon, chain blades, Ark, Bonebreaker and Hydraulic Volt Crasher; retain individual exceptions. Do not blanket convert classes or change native projectile timings.

## Pilot findings
| Weapon | Verified item/projectile evidence | Candidate integration |
|---|---|---|
| Burnt Sienna | Native Melee swing; OnHitNPC spawns zero-damage healing projectiles | Existing contact combo + native healing trigger; preserve native healing restrictions |
| Seashine Sword | Melee, SeashineSwordProj | Replace detached projectile with approved attached water blade; held-combo geometry |
| Goldplume Spear | Item.noMelee, GoldplumeSpearProjectile derives from Calamity BaseSpearProjectile, emits feather projectile | Reuse spear path; replace detached feathers as approved, avoid duplicate speed scaling |
| Wind Blade | Native Shoot creates Cyclone at fractional damage | Route original cyclone to approved finisher; prevent extra Shoot each attack |
| Urchin Mace | UrchinMaceProj derives from BaseMaceFlailProjectile, launches RedtideWhirlpool | Preserve original flail and charge mechanics; avoid forcing sword combo |
| Fractured Ark | MeleeNoSpeed, native parry holdout and scissor controller | Preserve approved contact/charge awakening and replace parry route |
| Broken Biome Blade | CustomUseProjItem, native attunement state, save/network behavior | Preserve native switching and approved per-form changes; do not replace all forms |

## Specific discrepancies and candidate resolutions (no mechanics changed)
A-01: 176/176 source identity mapping complete; 167/168 files in Items/Weapons/Melee covered plus four Tools and five DraedonsArsenal. Correct internal names TrueBiomeBlade=Biome Blade, OmegaBiomeBlade=True Biome Blade, FourSeasonsGalaxia=Galaxia, TrueArkoftheAncients=Ark of the Ancients, TrueCausticEdge=Caustic Edge, Auger=P-GSS: Auger. Other path corrections in catalog. No silent renames in approved designs.
A-02: EvilSmasher.cs (unmapped melee-directory item) uses AllClassDamageClass. Do not automatically add or remove it; scope decision pending. Other Tools and Arsenal entries not blanket approved; sample check CountermeasureMitt Magic, Nidhogg Ranged, PoleWarper Summon, ShortCircuit Ranged, HolofibreImmolator Ranged, WavePounder Rogue. Full cross-directory eligibility audit still pending.
A-03: 57 no-speed assignment matches require checking native vs approved speed policy; 111 noMelee matches require actual projectile collision/ownership review. Koishi combo bases use GetTotalAttackSpeed, spear base GetAttackSpeed. No blanket change to native DamageType.
A-04: Four Ark item files contain actual parry routes. Fifth textual hit Seeking Scorcher is a reused BlazingCoreParry sound asset, not evidence of parry; inspected item and projectile retain crystal/throw behavior. MirrorBladeProjectile separately creates MirrorBlast when reflecting incoming projectiles; approved Mirror Shatter replacement must cover that route, not just item source. Token scan is not semantic completeness.
A-05: Old Lord Claymore native item and holdout use TrueMeleeDamageClass; inspected holdout contains contact hooks, no offensive projectile spawn found in sampled path; Pure supported provisionally, synergy dependencies still verify. P-GSS Auger item/holdout TrueMelee, AugerSlash moving hitbox native Melee, AugerPull noncolliding; Hybrid candidate supported, no redesign. RoxcaliburProj spawns damaging rock projectiles; Hybrid candidate supported. Mutilator native TrueMelee holdout, spawns BloodstoneHealOrb; not evidence of independent offensive projectile; Pure provisional pending base/secondary projectile audit. Bonebreaker native MeleeNoSpeed, not Rogue in this reference. Prismatic Breaker native MeleeRangedHybridDamageClass. Keep all approved conditional entries unchanged pending final explicit confirmation.
A-06: Pulse Dragon item spawns two separate dragon-head projectiles using MeleeNoSpeed, not proven attached whips; approved Extended description requires semantic projectile audit and explicit reconciliation, no automatic category change. Tenebreus Tides recipe uses Lunar Crafting Station; recipe alone does not establish exact boss gate. Full progression and original mechanics audit pending.
A-07: Attunement localization confirms form inventory in table below; active form rule from 14.7 remains. Candidate categories are suggestions, not approved; inspect each form's projectile/controller, contact geometry and passive effect separately.
A-08: Koishi original non-melee equipment hooks, SpearToJavelin and ContinentOfJourney references require isolation audit in target source. No blanket removal of shared infrastructure. Six Koishi *ShotCounter projectile classes return false from CanDamage; KatanaShotCounter uses an attack count/timer to spawn projectiles. Do not assume a counterattack from name alone. ShieldReflectPlayer/DD2SquireDemonSwordReset are concrete Parry candidates, TitaniumStormShard2 OrbitParry requires armor-effect scope distinction.
A-09: exact modified Koishi 1.5.1.1 remains missing; no source changes or runtime proof. Rights/target versions pending.

## Multi-form candidate inventory (from reference localization)
| Weapon | Form | Preliminary category candidate (not approved) | Reason to verify |
|---|---|---|---|
| Biome Blade | Pure Clarity | Hybrid | Beam and charged contact lunge |
| Biome Blade | Arid Grandeur | Hybrid | Attached blades and released blade |
| Biome Blade | Biting Embrace | Hybrid | Three-hit glacial combo and damaging mist |
| Biome Blade | Grovetender's Touch | Hybrid | Vine whip and critical-hit spreading vines |
| Biome Blade | Decay's Retort | Extended / Thrust review | Ghost rapier lunge, no automatic spear speed rule |
| Biome Blade | Heaven's Might | Hybrid | Rotating contact and thrown sword |
| True Biome Blade | Swordsmith's Pride | Hybrid | Rotation, homing energy and throw |
| True Biome Blade | Lamentations of the Chained | Hybrid | Chained strikes and detached phantom chains |
| True Biome Blade | Sanguine Fury | Hybrid | Molten blade, wheel throw and dash |
| True Biome Blade | Earthen Tides | Hybrid | Charged contact lunge and beams |
| Galaxia | Phoenix's Pride | Hybrid | Rotation, bolts and throw |
| Galaxia | Aries' Wrath | Extended / Hybrid / Standard review | Cursor-tethered sword, independent bolts; verify contact/range |
| Galaxia | Polaris' Gaze | Hybrid / Standard review | Vortex, released star and dash contact |
| Galaxia | Andromeda's Stride | Hybrid | Charged lunge and independent stars |

Exact names and descriptions from [Attunement localization](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Localization/en-US/Mods.CalamityMod.Attunement.hjson). Preserve native active/secondary forms and passive mechanics, do not stack category multipliers. Broken Biome Blade approved mapping unchanged.

## Remaining work / readiness
Completed: static Koishi recovery inventory, all 176 item identities, all 176 item-level source scans, preliminary reuse candidates, seven pilot source pathways, selected projectile and conditional-category checks. Not complete: entire Calamity transitive projectile graph, all native abilities and progression per item, full all-class/tools eligibility audit, actual target Koishi source/Vanilla ItemID registry mapping, per-form final classification, exact animation geometry compatibility, runtime tests. No credible percentage of animations that need no new work yet. All design decisions remain intact. Next independent audit: resolve semantic projectile paths and actual installed target version, prioritizing flagged cases; obtain exact 1.5.1.1 source before implementation.