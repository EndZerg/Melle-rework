# Koishi independent static audit — available recovery baseline
Date: 2026-12-27. No implementation or Codex. Original project and approved mechanics unchanged.

## Evidence
Library archive Koishi-Recovery.zip (84,191,187 bytes), SHA256 6c4b3f1e682a2ec9ec85b2d0c6fe87cfb8ae1f529e9638578fb030f8610f46ba. Re-read analysis-1.5.1/CIL.txt, metadata-report.json, pdb-source-paths.txt and animation-index.txt; extracted-1.5.1/OriginalWeaponResetBH.dll SHA256 abc9bef3157eda6a6a1ad6ee70afd1961d86e921c0d6383bbaa3b337a94f83b2. Archive contains 1.3.0.1000, 1.4.0.1001, 1.5.1 artifacts; exact modified 1.5.1.1 source not present in this archive. 1,642 metadata type definitions, 17,890 method definitions, 17,868 disassembled method bodies, 1,028 PDB documents; textual CIL contains 1,379 type headings (not full metadata count). Static inspection only, no game run or source recovery claimed.

## Inventory counts (type headings by namespace, not weapon count)
| Family | Items.Weapons.Melee | Projectiles.Melee |
|---|---:|---:|
| Sword | 63 | 245 |
| Spear | 22 | 47 |
| Boomerang | 16 | 27 |
| Flail | 15 | 57 |
| Total | 116 | 376 |

Item-side inventory, top-level names grouped by namespace. Nested/helper types and custom/example items are not necessarily vanilla weapons. Grouped reset classes may cover multiple item IDs; exact unique item coverage requires registration evaluation with matching Terraria ItemID data and target source.

Sword: AdamantiteSwordReset, AntlionClawReset, BatBatReset, BeamSwordReset, BeeKeeperReset, BladedGloveReset, BladeofGrassReset, BladetongueReset, BloodButchererReset, BoneSwordReset, BreakerBladeReset, CactusSwordReset, CandyCaneSwordReset, ChlorophyteClaymoreReset, ChlorophyteSaberReset, ChristmasTreeSwordReset, CobaltSwordReset, CutlassReset, DD2SquireBetsySwordReset, DD2SquireDemonSwordReset, DeathSickleReset, DyeTradersScimitarReset, EnchantedSwordReset, ExcaliburReset, FalconBladeReset, FetidBaghnakhsReset, FieryGreatswordReset, Flare, FrostbrandReset, GladiusReset, HamBatReset, IceBladeReset, IceSickleReset, InfluxWaverReset, KatanaReset, KeybrandReset, LightsBaneReset, MeowmereReset, MuramasaReset, MythrilSwordReset, NightsEdgeReset, OrichalcumSwordReset, PalladiumSwordReset, PhasebladeReset, PhasesaberReset, PrismaticSaber, PurpleClubberfishReset, SeedlerReset, StarfuryReset, StarWrathReset, StylistKilLaKillScissorsIWishReset, TentacleSpikeReset, TerraBladeReset, TheHorsemansBladeReset, TitaniumSwordReset, TrueExcaliburReset, TrueNightsEdgeReset, WoodSwordReset, ZombieArmReset, PreHardBroadswords.PreHardBroadswordsReset, PreHardBroadswords.PreHardBroadswordFeatures, PreHardBroadswords.PreHardShortswordsReset, PreHardBroadswords.PreHardShortswordFeatures.

Spear: AdamantiteGlaiveReset, ChlorophytePartisanReset, CobaltNaginataReset, DarkLanceReset, DayBreakItem, GungnirReset, MonkStaffT1Reset, MonkStaffT2Reset, MonkStaffT3Reset, MushroomSpearReset, MythrilHalberdReset, NorthPoleWeaponReset, ObsidianSwordfishReset, OrichalcumHalberdReset, PalladiumPikeReset, ScourgeoftheCorruptorReset, SpearReset, SwordfishReset, TheRottedForkReset, ThunderSpearReset, TitaniumTridentReset, TridentReset.

Boomerang: BananarangReset, BloodyMacheteReset, BouncingShieldReset, CombatWrenchReset, EnchantedBoomerangReset, FlamarangReset, FlyingKnifeReset, FruitcakeChakramReset, IceBoomerangReset, LightDiscReset, PaladinsHammerReset, PossessedHatchetReset, ShroomerangReset, ThornChakramReset, Trimaran[g]Reset (actual identifier TrimarangReset), WoodenBoomerangReset.

Flail: AnchorReset, BallOHurtReset, BlueMoonReset, ChainGuillotinesReset, ChainKnifeReset, DripplerFlailReset, ExampleAdvancedFlail, FlaironReset, FlamingMaceReset, FlowerPowReset, MaceReset, RainbowBoulderMace, SunfuryReset, TheDaoofPowReset, TheMeatballReset.

## Reusable framework evidence
| Type | Method declarations in CIL | Reuse candidate / evidence |
|---|---:|---|
| BaseHeldCombov2 | 109 | Action lifecycle, prep/exec/unwind, collision, immunity, VFX, SendExtraAI/ReceiveExtraAI; GetAdjustedItemScale in get_ItemSizeMul token 0x06003348; GetTotalAttackSpeed in get_AtkSpd 0x06003359 |
| BaseHeldCombov3 | 92 | Action lifecycle, geometry, animation, SendEXAI/ReceiveEXAI extension points; size token 0x060033c6, attack speed 0x060033d2 |
| BaseSpearProjectile | 55 | Dedicated GetMeleeSpeed 0x0600346c calls Player.GetAttackSpeed, not the held-combo calculation; separately verify 50% bonus integration |
| BaseThrowableHeldProj | 170 | Windup, charge, release, outbound, bounce, tracking, stuck, return, chaining, collisions; reuse appropriate paths |
| AdvancedHitboxProjectile | 22 | Line, rectangle, circle, sector and polygon collisions |
| SwingingEnergySwordProjectile / SwordBladeProjectile / TrailProjectile | Present | Candidate geometry and VFX reuse; not a compatibility guarantee |
| ChargePlayer / ChargeUISystem | Present | Candidate approved charge UI integration |

Do not force migration, overwrite original damage coefficients, or run two controllers. V2 and V3 are separate existing paths; do not assume identical action semantics.

## Critical isolation and dependency findings
K-01: CalamityGlobalItem.Load token 0x06003f9d locates CalamityMod items ManaPolarizer, BrimflameRobes, AstralHelm, PrismaticHelmet, PrismaticRegalia, PrismaticGreaves, SilvaMaskedCap, AuricTeslaWireHemmedVisage. UpdateAccessory and UpdateEquip hooks present (0x06003f9e/9f). Review and isolate non-melee effects in derived project; do not inherit wholesale or alter native Calamity armor/accessories.
K-02: BaseWeaponGlobalItem.TryTransIntoJavelin 0x0600414e references SpearToJavelin; metadata AssemblyRef includes SpearToJavelin and ContinentOfJourney (also tML/FNA/ReLogic/TerrariaHooks/Newtonsoft.Json etc.). AssemblyRef alone does not establish a hard mod dependency; inspect all type references, optional guards and build metadata before removing any shared dependency. PDB contains ContinentOfJourneyModSystem.
K-03: DD2SquireDemonSwordReset.AppliesToEntity 0x06003672 tests integer item ID 3823; CustomShoot 0x06003677 reads ParryProjBuff and DD2SquireDemonSwordShots. BouncingShieldReset.AppliesToEntity 0x060039de tests ID 4760. ShieldReflectPlayer.PostUpdate 0x060044a3 reads native shieldParryTimeLeft, writes sword charge state. Candidate routes for two approved Chapter 4 replacements; validate item IDs and all hooks against target source.
K-04: TitaniumStormShard2.OrbitParry and TitaniumStormShardPlayer.ModifyHitByProjectile reference OrbitParryProjHits; armor-set-related state present. Do not blanket-delete symbol matches; separate independent armor effects from weapon parry. Scope under Chapters 10 and 14.
K-05: generic literal Parry/CounterAttack scan cannot prove absence of semantic counterattacks. Further source inspection of input paths, localization, buffs, effects and on-hit hooks required; new replacements require approval.
K-06: original project remains immutable; no IL, DLL or assets published. Exact target source, baseline behavior and permissions pending. Static type inventory does not imply runtime support.

Related reference catalog: CALAMITY-REFERENCE-CATALOG.md. Calamity reference commit 1a8cebd27ec5615316b78f71973446b5528d2b78 is not an approved installed target.