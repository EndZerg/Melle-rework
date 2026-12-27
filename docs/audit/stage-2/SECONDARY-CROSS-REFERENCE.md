# Secondary projectile cross-reference and remaining frontier
Reference Calamity 2.2.2, commit 1a8cebd27ec5615316b78f71973446b5528d2b78. All 144 second-layer declarations matched and source reads succeeded. Counts reflect file-level lexical signals, not semantic behavior. Relationship to weapon IDs is propagated from references; includes comparisons and non-spawn references.

## Counts
- rows: 144
- unique: 144
- paths: 144
- colliding: 44
- canDamage: 18
- local: 78
- static: 14
- spawn: 33
- damageUse: 39
- owner: 27
- line: 19
- net: 5
- continuous: 1
- tertiary: 19
- designIds: 97

## Per-design secondary evidence
| ID | Secondary source symbols | Class assignments | Collision/authority review signals |
|---|---|---|---|
| 5.11 | RedtideWhirlpool | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 5.13 | Blood2 | DamageClass.MeleeNoSpeed | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 5.14 | Feather | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 5.17 | AncientBeam | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 5.21 | AmidiasWhirlpool | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 5.22 | Blood2 | DamageClass.MeleeNoSpeed | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 5.23 | DepthCrusherSplitProjectile | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 5.24 | AugerPull, AugerSlash | DamageClass.Melee | Colliding, CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 5.29 | Feather | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 5.30 | SlimeStream | — | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 5.31 | AquaStream | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 5.32 | UrchinSpikeFugu | DamageClass.MeleeNoSpeed | CanDamage; 0 spawn-token files; 0 continuous-stat files |
| 6.1 | TrueAncientBeam | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.2 | BitingEmbraceMist, GrovetendersEntanglingVines, HeavensMonolith, TrueAridGrandeurShot | DamageClass.Melee | Colliding, CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 6.4 | Brimlash2 | DamageClass.Melee | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 6.5 | BrimstoneSwordExplosion | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.9 | CometQuasherMeteor | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 6.10 | TenebreusTidesWaterProjectile, TenebreusTidesWaterSpear, TenebreusTidesWaterSword | DamageClass.Melee | CanDamage; 0 spawn-token files; 0 continuous-stat files |
| 6.11 | AbyssBladeSplitProjectile | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.15 | GrandGuardianBoom | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.16 | EarthenTidesBeam, EarthenTidesBlastSpawner, EarthenTidesShockwave, GhastlyChain, PurityProjectionSigil, SanguineFuryDash, SanguineFuryWheel, SwordsmithsPrideAstralEnergy, SwordsmithsPrideMonolith | DamageClass.Melee; — | CanDamage, Colliding, CanHitNPC; 2 spawn-token files; 0 continuous-stat files |
| 6.17 | AegisFlame | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 6.22 | AstralStar | RogueDamageClass.Instance | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.23 | BotanicSpear | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.24 | BrimlanceHellfireExplosion, BrimlanceStandingFire | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.25 | FossilShard | DamageClass.Ranged | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.26 | GaussEnergy, GaussFlux | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.27 | HellionSpike | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.28 | StarnightBeam | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.29 | TinyFlare | DamageClass.Melee | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 6.30 | Nebudust | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.31 | SandCloakVeil, TumbleweedRolling | —; DamageClass.MeleeNoSpeed | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.33 | DarklightGreatswordSlashCreator | — | CanDamage; 1 spawn-token files; 0 continuous-stat files |
| 6.34 | LucreciaBolt, LucreciaDNATrailCreator | DamageClass.MeleeNoSpeed | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.39 | VoltageStream | DamageClass.Melee | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 6.40 | Rox1 | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.41 | RespiteblockBlood | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.42 | TyphonsGreedBubble | DamageClass.Melee | ModifyDamageHitbox; 0 spawn-token files; 0 continuous-stat files |
| 6.44 | BonebreakerFragment1 | DamageClass.MeleeNoSpeed, = DamageClass.Melee) | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.45 | PwnagehammerEcho, PwnagehammerExplosionSmall | DamageClass.MeleeNoSpeed | CanHitNPC, Colliding; 1 spawn-token files; 0 continuous-stat files |
| 6.46 | FallenExplosionSmall, FallenPaladinsHammerEcho | DamageClass.MeleeNoSpeed | Colliding, CanHitNPC; 1 spawn-token files; 0 continuous-stat files |
| 6.48 | MicrowaveAura | DamageClass.MeleeNoSpeed | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.49 | OblivionBolt, OblivionFire | DamageClass.MeleeNoSpeed | CanDamage; 0 spawn-token files; 0 continuous-stat files |
| 6.53 | SulphurousGrabberBubble, SulphurousGrabberBubble2 | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.54 | YinYoDark, YinYoLight | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.55 | FrostShardFriendly | RogueDamageClass.Instance | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.66 | SoulScytheExplosion | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 6.67 | StormMark | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 6.70 | BalefulHarvesterProjectile | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 6.72 | MantisClawJet, MantisClawSlash | DamageClass.Melee; TrueMeleeDamageClass.Instance | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 6.73 | GenericElectricSpark | — | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.2 | AndromedasStrideBoltSpawner, AriesWrathConstellation, GalaxiaBolt, PhoenixsPrideFirewall, PolarisGazeDash, PolarisGazeStar | DamageClass.Melee; — | CanDamage, Colliding; 2 spawn-token files; 0 continuous-stat files |
| 7.3 | StellarStrikerMeteor | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 7.4 | TerratomereMeleeSlash, TerratomereSlashCreator, TerratomereSwordBeam | DamageClass.Melee; — | Colliding, CanDamage; 2 spawn-token files; 0 continuous-stat files |
| 7.8 | VegaStar | RogueDamageClass.Instance | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.9 | StellarContemptEcho | DamageClass.MeleeNoSpeed | CanHitNPC; 1 spawn-token files; 0 continuous-stat files |
| 7.10 | VoidEssence | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 7.11 | GalaxySmasherEcho, GalaxySmasherMini | DamageClass.MeleeNoSpeed | Colliding; 1 spawn-token files; 0 continuous-stat files |
| 7.12 | TerrorBlast | DamageClass.Melee | CanDamage; 0 spawn-token files; 0 continuous-stat files |
| 7.13 | TinyFlare | DamageClass.Melee | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 7.15 | AtaraxiaSplit | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.16 | HolyBlast, HolyBomb, HolyColliderHolyFire, HolyFire, HolyFire2, HolyFlare | —; DamageClass.Melee | CanDamage, Colliding; 4 spawn-token files; 0 continuous-stat files |
| 7.22 | DevilsStrike | DamageClass.MeleeNoSpeed | Colliding; 1 spawn-token files; 0 continuous-stat files |
| 7.24 | BloodstoneHealOrb | — | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.27 | EssenceFlame | — | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.28 | DragonRageFireball | DamageClass.Melee | ModifyDamageHitbox, CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 7.29 | BansheeHookBoom, BansheeHookScythe | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.33 | NeptunesBountySplitProjectile | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.34 | SpatialSpear | DamageClass.Melee | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |
| 7.35 | LightspeedDashHitbox, LightspeedM1Hitbox | TrueMeleeNoSpeedDamageClass.Instance | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 7.36 | CosmicShivAura, CosmicShivTrail | —; DamageClass.Melee | CanDamage; 2 spawn-token files; 0 continuous-stat files |
| 7.37 | MirrorBladeSlashCreator | — | CanDamage; 1 spawn-token files; 0 continuous-stat files |
| 7.38 | DoGFire, MawOfInfinityJaws | —; DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.40 | ArkoftheCosmosConstellation, EonBolt | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 7.41 | DragoonBigBolt, DragoonSmallBolt | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 7.42 | BurningHolyBlast, HolyStarDamage | DamageClass.MeleeNoSpeed; — | Colliding, CanDamage; 1 spawn-token files; 0 continuous-stat files |
| 7.43 | BloodstoneHealOrb | — | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.44 | DoGWeaponTeleportRift | DamageClass.Summon | CanDamage; 0 spawn-token files; 0 continuous-stat files |
| 7.45 | Orbacle | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.46 | CosmicIceBurst | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.47 | CrescentMoonProj, ScorpiusConstellation | DamageClass.MeleeNoSpeed; DamageClass.Melee | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 7.48 | DraconicSpark, Waterfall | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.50 | RemsRevengeExplosion | DamageClass.MeleeNoSpeed | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 7.53 | ScourgeoftheCosmosMini | DamageClass.MeleeNoSpeed | CanHitNPC; 0 spawn-token files; 0 continuous-stat files |
| 7.54 | ScorcherExplosion | DamageClass.Melee | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 7.56 | PrismaticMagicCircle, PrismaticWave | MeleeRangedHybridDamageClass.Instance | CanDamage, ShouldUpdatePosition; 1 spawn-token files; 1 continuous-stat files |
| 7.57 | PhaseslayerBeam | DamageClass.MeleeNoSpeed | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 7.59 | StreamGougePortal | DamageClass.Melee | Colliding, ShouldUpdatePosition; 0 spawn-token files; 0 continuous-stat files |
| 8.1 | Exobeam, ExobeamSlashCreator, Exoboom | DamageClass.MeleeNoSpeed; —; DamageClass.Melee | CanDamage; 2 spawn-token files; 0 continuous-stat files |
| 8.2 | PrismTooth | DamageClass.Melee | Colliding, ShouldUpdatePosition; 0 spawn-token files; 0 continuous-stat files |
| 8.3 | PrismRay, ThanatosBoom | DamageClass.MeleeNoSpeed | Colliding; 0 spawn-token files; 0 continuous-stat files |
| 8.6 | DracoBeam2 | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 8.7 | EarthMeteor | DamageClass.Melee | CanDamage, Colliding; 1 spawn-token files; 0 continuous-stat files |
| 8.8 | RoyalHeal | — | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 8.9 | SandFire | DamageClass.Melee | inherited/none extracted; 0 spawn-token files; 0 continuous-stat files |
| 8.10 | TriactisHammerExplosion, TriactisHammerFlare | DamageClass.Melee | Colliding, CanDamage; 1 spawn-token files; 0 continuous-stat files |
| 8.11 | CosmicOrb | DamageClass.MeleeNoSpeed | inherited/none extracted; 1 spawn-token files; 0 continuous-stat files |

## Third reference frontier (not scanned as a full layer)
| Symbol | Referring secondary types | Related design IDs |
|---|---|---|
| AegisBlast2 | AegisFlame | 6.17 |
| CosmicBolt | CosmicOrb | 8.11 |
| CosmicShivBlade | CosmicShivAura | 7.36 |
| DarklightGreatswordSlash | DarklightGreatswordSlashCreator | 6.33 |
| EarthBoom | EarthMeteor | 8.7 |
| EarthenTidesBlast | EarthenTidesBlastSpawner | 6.16 |
| ExobeamSlash | ExobeamSlashCreator | 8.1 |
| FallenBlast | FallenPaladinsHammerEcho | 6.46 |
| GalaxySmasherBlast | GalaxySmasherEcho | 7.11 |
| HolyBlastFrags | HolyBlast | 7.16 |
| MirrorBladeSlash | MirrorBladeSlashCreator | 7.37 |
| PrismaticRay | PrismaticMagicCircle | 7.56 |
| PwnagehammerExplosionBig | PwnagehammerEcho | 6.45 |
| SpatialSpear2 | SpatialSpear | 7.34 |
| StellarContemptBlast | StellarContemptEcho | 7.9 |
| TerratomereExplosion | TerratomereSwordBeam | 7.4 |
| TerratomereSlash | TerratomereSlashCreator | 7.4 |
| Tornado | StormMark | 6.67 |
| VoidTentacle | VoidEssence | 7.10 |

The 369 indexed direct/secondary classes are not a closed graph: dynamic IDs, Vanilla ProjectileID, inherited controllers, global hooks and the additional frontier remain. No runtime tests or implementation.
