# Direct projectile evidence by weapon — Stage 2
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. 176 approved IDs; 225 direct symbols scanned. Empty row means no direct generic reference extracted, not no projectiles. Signals from whole files, not proof of hit behavior; inherited/dynamic and vanilla IDs pending.

| ID | Weapon | Direct symbols | Explicit projectile damage assignments | Collision hooks | Immunity flags | Damage/authority signals |
|---|---|---|---|---|---|---|
| 5.1 | Seashine Sword | SeashineSwordProj | DamageClass.Melee | — | penetrate=1 | — |
| 5.2 | Burnt Sienna | BurntSiennaProj | — | — | penetrate=1 | — |
| 5.3 | Teardrop Cleaver | — | — | — | — | — |
| 5.4 | Mycelial Claws | — | — | — | — | — |
| 5.5 | Wind Blade | Cyclone | DamageClass.Melee | — | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | hit hook |
| 5.6 | Bladecrest Oathsword | BladecrestOathswordThrownBlade | DamageClass.Melee | ShouldUpdatePosition, CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | owner guard token, net hook, position override, hit hook |
| 5.7 | Old Lord Claymore | OldLordClaymoreHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | hit hook |
| 5.8 | Basher | BasherHoldout | TrueMeleeDamageClass.Instance | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | position override |
| 5.9 | Sahara Slicers | SaharaSlicersBlade, SaharaSlicersBladeAlt, SaharaSlicersBolt | TrueMeleeDamageClass.Instance, DamageClass.Melee | CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=2 | spawn, damage use, position override, hit hook |
| 5.10 | Monstrous Knives | MonstrousKnife | DamageClass.MeleeNoSpeed | — | — | damage use, hit hook |
| 5.11 | Urchin Mace | UrchinMaceProj | — | — | localNPCHitCooldown=SpinIFrames * Projectile.MaxUpdates | spawn, owner guard token, damage use, position override, hit hook |
| 5.12 | Smoking Comet | SmokingCometYoyo | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | spawn, net hook, damage use |
| 5.13 | Aorta | AortaYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 * MaxUpdates | hit hook |
| 5.14 | Goldplume Spear | GoldplumeSpearProjectile | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, owner guard token, damage use |
| 5.15 | Perfect Dark | DarkBall | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | owner guard token, hit hook |
| 5.16 | Vein Burster | BloodBall | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | owner guard token, hit hook |
| 5.17 | Fractured Ark | ArkoftheAncientsParryHoldout, ArkoftheAncientsSwungBlade, ArkoftheCosmosParryHoldout, ArkoftheElementsParryHoldout, TrueArkoftheAncientsParryHoldout | DamageClass.MeleeNoSpeed | CanDamage, Colliding | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10, usesLocalNPCImmunity=true, localNPCHitCooldown=(int)MaxTime | owner guard token, net hook, line collision, position override, hit hook, spawn, damage use |
| 5.18 | Broken Biome Blade | AridGrandeur, BitingEmbrace, BrokenBiomeBladeHoldout | DamageClass.Melee | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=BrokenBiomeBlade.HotAttunement_LocalIFrames, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | owner guard token, net hook, line collision, position override, hit hook, damage use |
| 5.19 | Gelitic Blade | GelWave | DamageClass.Melee | Colliding, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | hit hook |
| 5.20 | Tainted Blade | — | — | — | — | — |
| 5.21 | Amidias' Trident | AmidiasTridentProj | DamageClass.Melee | — | penetrate=-1 | spawn, damage use |
| 5.22 | Sausage Maker | SausageMakerSpear | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | spawn, owner guard token, damage use, hit hook |
| 5.23 | Depth Crusher | DepthCrusherProjectile | DamageClass.Melee | ShouldUpdatePosition, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | spawn, damage use, position override, hit hook |
| 5.24 | P-GSS: Auger | AugerHoldout | TrueMeleeDamageClass.Instance | CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, position override |
| 5.25 | Wulfrum Screwdriver | WulfrumScrew, WulfrumScrewdriverProj | DamageClass.Melee, TrueMeleeDamageClass.Instance | CanDamage, ShouldUpdatePosition, Colliding | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=1, penetrate=-1 | owner guard token, hit hook, line collision, position override |
| 5.26 | Driftwood Sword | — | — | — | — | — |
| 5.27 | Acidwood Sword | — | — | — | — | — |
| 5.28 | Feller of Evergreens | — | — | — | — | — |
| 5.29 | Air Spinner | AirSpinnerYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 * MaxUpdates | — |
| 5.30 | The God's Gambit | GodsGambitYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 * MaxUpdates | hit hook |
| 5.31 | Riptide | RiptideYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=20 | spawn, net hook, damage use |
| 5.32 | Ball O' Fugu | BallOFuguProj | — | — | — | spawn, owner guard token, damage use, hit hook |
| 5.33 | Yateveo Bloom | YateveoBloomMace, YateveoBloomSpear | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | hit hook |
| 6.1 | Ark of the Ancients | AncientStar, ArkoftheAncientsParryHoldout, ArkoftheCosmosParryHoldout, ArkoftheElementsParryHoldout, TrueArkoftheAncientsParryHoldout, TrueArkoftheAncientsSwungBlade | DamageClass.Melee, DamageClass.MeleeNoSpeed, TrueMeleeNoSpeedDamageClass.Instance | CanDamage, Colliding | penetrate=1, penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10, usesLocalNPCImmunity=true, localNPCHitCooldown=(int)MaxTime | owner guard token, net hook, line collision, position override, hit hook, spawn, damage use |
| 6.2 | Biome Blade | BiomeBladeHoldout, HeavensMight, TrueAridGrandeur, TrueBitingEmbrace, TrueGrovetendersTouch | DamageClass.Melee | Colliding, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=TrueBiomeBlade.HolyAttunement_LocalIFrames, localNPCHitCooldown=TrueBiomeBlade.HotAttunement_LocalIFrames, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10, localNPCHitCooldown=TrueBiomeBlade.TropicalAttunement_LocalIFrames | owner guard token, damage use, position override, spawn, net hook, line collision, hit hook |
| 6.3 | Caustic Edge | CausticEdgeProjectile | DamageClass.Melee | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | hit hook |
| 6.4 | Brimlash | BrimlashProj | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | spawn, owner guard token, damage use, hit hook |
| 6.5 | Brimstone Sword | Brimblast, BrimstoneSwordProj | DamageClass.Melee | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, localNPCHitCooldown=10 * Projectile.MaxUpdates | hit hook, spawn, owner guard token, damage use |
| 6.6 | Absolute Zero | DarkIceZero | DamageClass.Melee | — | penetrate=1, penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | damage use, position override, hit hook |
| 6.7 | Flarefrost Blade | Flarefrost | DamageClass.Melee | — | penetrate=1 | hit hook |
| 6.8 | Majestic Guard | MajesticGuardHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | hit hook |
| 6.9 | Comet Quasher | CometQuasherHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, hit hook |
| 6.10 | Tenebreus Tides | TenebreusTidesProjectile | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=15 | spawn, owner guard token, damage use, hit hook |
| 6.11 | Abyss Blade | AbyssBladeProjectile | DamageClass.Melee | ShouldUpdatePosition, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15, penetrate=1 | spawn, damage use, position override, hit hook |
| 6.12 | Anarchy Blade | BrimstoneBoom | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | — |
| 6.13 | Blighted Cleaver | BlazingPhantomBlade | DamageClass.Melee | Colliding, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=20 | hit hook |
| 6.14 | Monolith Sword | — | — | — | — | — |
| 6.15 | Grand Guardian | GrandGuardianHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, hit hook |
| 6.16 | True Biome Blade | ChainedMeatHook, EarthenTides, LamentationsOfTheChained, SanguineFury, SwordsmithsPride, TrueBiomeBladeHoldout | DamageClass.Melee | CanHitNPC, CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=40, localNPCHitCooldown=16, localNPCHitCooldown=OmegaBiomeBlade.FlailBladeAttunement_LocalIFrames, localNPCHitCooldown=OmegaBiomeBlade.SuperPogoAttunement_LocalIFrames, localNPCHitCooldown=OmegaBiomeBlade.WhirlwindAttunement_LocalIFrames | position override, hit hook, spawn, owner guard token, net hook, damage use, line collision |
| 6.17 | Aegis Blade | AegisBeam, AegisBlast | DamageClass.Melee, TrueMeleeDamageClass.Instance | — | penetrate=1, penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=20 | spawn, owner guard token, damage use, position override |
| 6.18 | Clam Crusher | ClamCrusherFlail | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | damage use, hit hook |
| 6.19 | Storm Saber | StormBeam | DamageClass.Melee | — | penetrate=1 | hit hook |
| 6.20 | Axe of Purity | — | — | — | — | — |
| 6.21 | Inferna Cutter | DirectStrike, FuckYou | — | CanHitNPC, Colliding | penetrate=1, penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=600 | position override, hit hook |
| 6.22 | Astral Pike | AstralPikeProj | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | owner guard token, damage use, hit hook |
| 6.23 | Botanic Piercer | BotanicPiercerProjectile | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, damage use |
| 6.24 | Brimlance | BrimlanceProj | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=60 | spawn, owner guard token, damage use, hit hook |
| 6.25 | Earthen Pike | EarthenPikeSpear | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=8 | spawn, owner guard token, damage use, hit hook |
| 6.26 | Galvanizing Glaive | GalvanizingGlaiveProjectile | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | spawn, damage use, line collision, hit hook |
| 6.27 | Hellion Flower Spear | HellionFlowerSpearProjectile | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, owner guard token, damage use, hit hook |
| 6.28 | Starnight Lance | StarnightLanceProjectile | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, damage use, hit hook |
| 6.29 | Vulcanite Lance | VulcaniteLanceProj | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=12 | spawn, owner guard token, damage use, hit hook |
| 6.30 | Nebulash | NebulashFlail | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | spawn, owner guard token, damage use, line collision, hit hook |
| 6.31 | Tumbleweed | TumbleweedFlail | — | CanDamage | — | spawn, owner guard token, damage use, hit hook |
| 6.32 | Fault Line | FaultLineYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * MaxUpdates | spawn, owner guard token, damage use, hit hook |
| 6.33 | Darklight Greatsword | DarkBeam, LightBeam | DamageClass.Melee | CanDamage | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=24 | spawn, damage use, hit hook |
| 6.34 | Lucrecia | LucreciaHoldout | DamageClass.Melee | — | — | spawn, owner guard token, damage use, hit hook |
| 6.35 | Astral Scythe | AstralScytheProjectile | DamageClass.Melee | — | penetrate=8, usesLocalNPCImmunity=true, localNPCHitCooldown=7 | hit hook |
| 6.36 | Omniblade | OmnibladeSwing | TrueMeleeNoSpeedDamageClass.Instance | ModifyDamageHitbox, CanDamage | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=5 | owner guard token, position override |
| 6.37 | Forbidden Oathblade | ForbiddenOathbladeHoldout, ForbiddenOathbladeThrownBlade | TrueMeleeDamageClass.Instance, DamageClass.Melee | ShouldUpdatePosition, CanDamage, Colliding | usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=-1 | owner guard token, net hook, hit hook, position override |
| 6.38 | Exalted Oathblade | ExaltedOathbladeHoldout, ExaltedOathbladeThrownBlade | TrueMeleeDamageClass.Instance, DamageClass.Melee | ShouldUpdatePosition, CanDamage, Colliding | usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=-1 | hit hook, position override |
| 6.39 | Hydraulic Volt Crasher | HydraulicVoltCrasherProjectile | TrueMeleeNoSpeedDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, owner guard token, damage use, position override, hit hook |
| 6.40 | Roxcalibur | RoxcaliburProj | DamageClass.Melee | CanDamage, ModifyDamageHitbox, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=150, localNPCHitCooldown=(int)Math.Ceiling(origAnimMax) | spawn, owner guard token, damage use, line collision, position override, hit hook |
| 6.41 | Respiteblock | RespiteblockHoldout | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=4 | spawn, owner guard token, damage use, line collision, position override, hit hook |
| 6.42 | Typhon's Greed | TyphonsGreedStaff | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | owner guard token, damage use, line collision, position override, hit hook |
| 6.43 | Stygian Shield | StygianShieldAttack, StygianShieldThrown | TrueMeleeNoSpeedDamageClass.Instance, DamageClass.MeleeNoSpeed | Colliding, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | damage use, position override, hit hook |
| 6.44 | Bonebreaker | BonebreakerProjectile | DamageClass.MeleeNoSpeed | Colliding, CanHitNPC | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-2 | spawn, owner guard token, damage use, hit hook |
| 6.45 | Pwnagehammer | PwnagehammerProj | DamageClass.MeleeNoSpeed | — | usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, owner guard token, damage use, hit hook |
| 6.46 | Fallen Paladin's Hammer | FallenPaladinsHammerProj | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=120 | spawn, owner guard token, damage use, hit hook |
| 6.47 | Titan Arm | — | — | — | — | — |
| 6.48 | The Microwave | MicrowaveYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * MaxUpdates | spawn, owner guard token, net hook, damage use, hit hook |
| 6.49 | Oblivion | OblivionYoyo | DamageClass.MeleeNoSpeed | CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 * MaxUpdates | spawn, owner guard token, damage use, position override, hit hook |
| 6.50 | Pandemic | PandemicYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=20 | hit hook |
| 6.51 | Quagmire | QuagmireYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * MaxUpdates | spawn, owner guard token, damage use, hit hook |
| 6.52 | Shimmerspark | ShimmersparkYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * MaxUpdates | hit hook |
| 6.53 | Sulphurous Grabber | SulphurousGrabberYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * Projectile.MaxUpdates, localNPCHitCooldown=12 * Projectile.MaxUpdates | spawn, owner guard token, damage use, hit hook |
| 6.54 | Yin-Yo | YinYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=12 * MaxUpdates | — |
| 6.55 | Avalanche | IceBombFriendly | DamageClass.Melee | CanDamage | penetrate=1 | spawn, owner guard token, damage use, position override, hit hook |
| 6.56 | Briny Baron | BrinySpout, BrinyTyphoonBubble, Razorwind | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=8, idStaticNPCHitCooldown=10, penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=8 | spawn, owner guard token, damage use, hit hook |
| 6.57 | Carnage | Blood | DamageClass.Melee | CanHitNPC | penetrate=1 | hit hook |
| 6.58 | Celestial Claymore | CosmicSpiritBomb | DamageClass.Melee | — | penetrate=1 | hit hook |
| 6.59 | The Dark Master | DarkMasterBeam, DarkMasterClone | DamageClass.Melee | CanDamage | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | spawn, owner guard token, damage use, position override |
| 6.60 | Entropic Claymore | EntropicFlechette | DamageClass.Melee | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | owner guard token, hit hook |
| 6.61 | Feralthorn Claymore | ThornBase | DamageClass.Melee | ShouldUpdatePosition | penetrate=2, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=8 | spawn, owner guard token, damage use |
| 6.62 | Floodtide | FloodtideShark | DamageClass.Melee | — | — | — |
| 6.63 | Forsaken Saber | SandBlade | DamageClass.Melee | — | penetrate=1 | — |
| 6.64 | Greentide | GreenWater | DamageClass.Melee | — | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | hit hook |
| 6.65 | Hellfire Flamberge | VolcanicFireball, VolcanicFireballLarge | DamageClass.Melee | — | penetrate=1 | hit hook |
| 6.66 | Soul Harvester | DirectStrike, SoulScythe | DamageClass.Melee | CanHitNPC, Colliding | penetrate=1, penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | position override, spawn, owner guard token, damage use, hit hook |
| 6.67 | Storm Ruler | StormRulerProj | DamageClass.Melee | — | penetrate=1 | spawn, owner guard token, damage use, hit hook |
| 6.68 | Ultimus Cleaver | DirectStrike, UltimusCleaverDust | DamageClass.Melee, = RogueDamageClass.Instance) | CanHitNPC, Colliding | penetrate=1, penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | position override, hit hook |
| 6.69 | Virulence | VirulentWave | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=5 | damage use, hit hook |
| 6.70 | Baleful Harvester | BalefulHarvesterHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | damage use, hit hook |
| 6.71 | Hellkite | HellkiteHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | hit hook |
| 6.72 | Mantis Claws | MantisClawHoldout | DamageClass.Melee | CanDamage | — | spawn, damage use |
| 6.73 | Submarine Shocker | SubmarineShockerProj | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, owner guard token, damage use, hit hook |
| 7.1 | Ark of the Elements | ArkoftheAncientsParryHoldout, ArkoftheCosmosParryHoldout, ArkoftheElementsParryHoldout, ArkoftheElementsSwungBlade, ElementalGlassStar, SolarNeedle, TrueArkoftheAncientsParryHoldout | DamageClass.MeleeNoSpeed, DamageClass.Melee | CanDamage, Colliding | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10, usesLocalNPCImmunity=true, localNPCHitCooldown=Thrown ? 10 : (int)MaxSwingTime, localNPCHitCooldown=(int)SnapEndTime, penetrate=1 | owner guard token, net hook, line collision, position override, hit hook |
| 7.2 | Galaxia | AndromedasStride, AriesWrath, GalaxiaHoldout, PhoenixsPride, PolarisGaze | DamageClass.Melee | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=16, localNPCHitCooldown=FourSeasonsGalaxia.AriesAttunement_LocalIFrames, localNPCHitCooldown=FourSeasonsGalaxia.PhoenixAttunement_LocalIFrames, localNPCHitCooldown=FourSeasonsGalaxia.PolarisAttunement_LocalIFrames, localNPCHitCooldown=FourSeasonsGalaxia.PolarisAttunement_LocalIFrames - (int)(MathHelper.Lerp(0, FourSeasonsGalaxia.PolarisAttunement_LocalIFrames - FourSeasonsGalaxia.PolarisAttunement_LocalIFramesCharged, ShredRatio)) | spawn, owner guard token, net hook, damage use, line collision, position override, hit hook |
| 7.3 | Stellar Striker | StellarStrikerHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, hit hook |
| 7.4 | Terratomere | TerratomereHoldoutProj | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 7 | spawn, owner guard token, damage use, line collision, position override, hit hook |
| 7.5 | Void Edge (formerly Soul Edge, verify alias) | GhastlySoulLarge, GhastlySoulMedium, GhastlySoulSmall | DamageClass.Melee | — | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=0, penetrate=-1 | damage use |
| 7.6 | Lifehunt Scythe | LifeScythe | DamageClass.Melee | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=4 | — |
| 7.7 | Swordsplosion | SwordsplosionBlue, SwordsplosionGreen, SwordsplosionPurple, SwordsplosionRed | DamageClass.Melee | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — |
| 7.8 | Galileo Gladius | GalileoGladiusProj, GalileoGladiusThrown | DamageClass.Melee | Colliding | penetrate=1 | line collision, hit hook, spawn, damage use, position override |
| 7.9 | Stellar Contempt | StellarContemptHammer | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=120 | spawn, owner guard token, damage use, hit hook |
| 7.10 | Nadir | NadirSpear | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=4 | spawn, owner guard token, damage use, hit hook |
| 7.11 | Galaxy Smasher | GalaxySmasherHammer | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=120 | spawn, owner guard token, damage use, hit hook |
| 7.12 | Terror Blade | TerrorBeam | DamageClass.Melee | — | penetrate=4, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, owner guard token, damage use, hit hook |
| 7.13 | The Last Mourning | MourningSkull | DamageClass.Melee | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, owner guard token, damage use, hit hook |
| 7.14 | Death's Ascension | DeathsAscensionProjectile, DeathsAscensionRift, DeathsAscensionSwing | DamageClass.Melee, TrueMeleeNoSpeedDamageClass.Instance | CanDamage | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=30, penetrate=-1, localNPCHitCooldown=8, idStaticNPCHitCooldown=8, idStaticNPCHitCooldown=12 | spawn, owner guard token, damage use, hit hook |
| 7.15 | Ataraxia | AtaraxiaBoom, AtaraxiaMain, AtaraxiaSide | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=1 | spawn, owner guard token, damage use, hit hook |
| 7.16 | Holy Collider | HolyColliderHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, hit hook |
| 7.17 | Greatsword of Judgement | JudgementProj, StarofJudgement | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=2, localNPCHitCooldown=20, penetrate=1 | spawn, damage use, hit hook |
| 7.18 | Orderbringer | OrderbringerBeam, OrderbringerWaveProj, StarofOrder | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=4, localNPCHitCooldown=7 | damage use, hit hook |
| 7.19 | Mourningstar | MourningstarFlail | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=7 | spawn, owner guard token, damage use, hit hook |
| 7.20 | Gilded Proboscis | GildedProboscisProj | — | — | — | damage use, hit hook |
| 7.21 | Murasama | MurasamaSlash | TrueMeleeNoSpeedDamageClass.Instance | Colliding, CanDamage | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=6 | owner guard token, damage use, line collision, position override, hit hook |
| 7.22 | Devil's Devastation | DevilsDevastationHoldout, DevilsDevastationThrownBlade | TrueMeleeDamageClass.Instance, DamageClass.Melee | ShouldUpdatePosition, CanDamage, Colliding | usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=-1 | spawn, owner guard token, net hook, damage use, hit hook, position override |
| 7.23 | Galactus Blade | GalacticaComet | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | damage use, hit hook |
| 7.24 | The Mutilator | MutilatorSwordProj | — | — | — | spawn, hit hook |
| 7.25 | Devil's Sunrise | DevilsSunriseCyclone, DevilsSunriseProj | DamageClass.MeleeNoSpeed | Colliding, CanHitNPC | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=7, localNPCHitCooldown=10 | owner guard token, position override, hit hook, spawn, damage use, line collision |
| 7.26 | Defiled Greatsword | BlazingPhantomBlade | DamageClass.Melee | Colliding, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=20 | hit hook |
| 7.27 | Essence Flayer | EssenceScythe | DamageClass.Melee | — | penetrate=5, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=3 | hit hook |
| 7.28 | Dragon Rage | DragonRageStaff | TrueMeleeNoSpeedDamageClass.Instance | CanHitNPC, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, owner guard token, damage use, line collision, position override, hit hook |
| 7.29 | Banshee Hook | BansheeHookProj | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=5 | spawn, damage use, line collision, hit hook |
| 7.30 | Lion Heart | EnergyShell, PlanarRipperExplosion | DamageClass.Ranged | CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | position override, damage use, hit hook |
| 7.31 | Grax | — | — | — | — | — |
| 7.32 | Solstice Claymore | SolsticeBeam | DamageClass.Melee | — | penetrate=1 | hit hook |
| 7.33 | Neptune's Bounty | NeptunesBountyProjectile | DamageClass.Melee | ShouldUpdatePosition, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, damage use, position override, hit hook |
| 7.34 | Vanishing Point (formerly Elemental Lance, verify alias) | VanishingPointProjectile | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | spawn, damage use, hit hook |
| 7.35 | Lightspeed (formerly Elemental Shiv, verify alias) | LightspeedHoldout | TrueMeleeNoSpeedDamageClass.Instance | CanDamage | penetrate=-1 | spawn, damage use, position override |
| 7.36 | Cosmic Shiv | CosmicShivProj | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, hit hook |
| 7.37 | Mirror Blade | DoGLaserWalls, MirrorBladeProjectile, MirrorBlast | DamageClass.Melee, DamageClass.Generic | CanHitPlayer, Colliding, CanDamage, CanHitNPC | penetrate=-1, penetrate=1 | line collision, spawn, damage use, hit hook, net hook, position override |
| 7.38 | Maw of Infinity (formerly Excelsus, verify alias) | MawOfInfinityHoldout | — | — | — | spawn, owner guard token, damage use |
| 7.39 | Grand Dad | BasicBurst, GrandDadHoldout | TrueMeleeDamageClass.Instance | Colliding, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | net hook, damage use, position override |
| 7.40 | Ark of the Cosmos | ArkoftheAncientsParryHoldout, ArkoftheCosmosBlast, ArkoftheCosmosParryHoldout, ArkoftheCosmosSwungBlade, ArkoftheElementsParryHoldout, RendingNeedle, TrueArkoftheAncientsParryHoldout | DamageClass.MeleeNoSpeed, DamageClass.Melee | CanDamage, Colliding, ShouldUpdatePosition | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, localNPCHitCooldown=Thrown ? 10 : (int)(MaxSwingTime), localNPCHitCooldown=(int)(Projectile.localNPCHitCooldown / 4f), localNPCHitCooldown=(int)SnapEndTime, penetrate=3 | owner guard token, net hook, line collision, position override, hit hook, spawn, damage use |
| 7.41 | Skytide Dragoon | SkytideDragoonHoldout | DamageClass.Melee | Colliding | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, line collision, hit hook |
| 7.42 | Burning Revelation | BurningRevelationYoyo | DamageClass.MeleeNoSpeed | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=18 * MaxUpdates | spawn, owner guard token, damage use, hit hook |
| 7.43 | Lacerator | LaceratorYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 * MaxUpdates, usesIDStaticNPCImmunity=true, usesIDStaticNPCImmunity=false | spawn, net hook, damage use, position override, hit hook |
| 7.44 | The Obliterator | ObliteratorYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=7 * Projectile.MaxUpdates | spawn, owner guard token, net hook, position override, hit hook |
| 7.45 | The Oracle | OracleYoyo | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=5 * UpdatesPerFrame | spawn, owner guard token, net hook, damage use, position override, hit hook |
| 7.46 | Cosmic Discharge | CosmicDischargeFlail | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 * Projectile.MaxUpdates | spawn, owner guard token, damage use, line collision, hit hook |
| 7.47 | Crescent Moon | CrescentMoonFlail | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=8 | spawn, damage use, position override, hit hook |
| 7.48 | Dragon Pow | DragonPowFlail | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, owner guard token, damage use, hit hook |
| 7.49 | Pulse Dragon | PulseDragonProjectile | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=4 | spawn, owner guard token, net hook, damage use |
| 7.50 | Rem's Revenge | RemsRevengeProj | — | — | — | spawn, damage use, hit hook |
| 7.51 | Empyrean Knives | EmpyreanKnife | DamageClass.MeleeNoSpeed | — | penetrate=1 | damage use, hit hook |
| 7.52 | Insidious Impaler | InsidiousHarpoon | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * Projectile.MaxUpdates | — |
| 7.53 | Scourge of the Cosmos | ScourgeoftheCosmosProj | DamageClass.MeleeNoSpeed | — | penetrate=1 | spawn, owner guard token, damage use |
| 7.54 | Seeking Scorcher | SeekingScorcherProj | DamageClass.MeleeNoSpeed | ShouldUpdatePosition, CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, position override, hit hook |
| 7.55 | The Burning Sky | BurningMeteor | DamageClass.Melee | ModifyDamageHitbox | penetrate=1 | hit hook |
| 7.56 | Prismatic Breaker | PrismaticBreakerHoldout | MeleeRangedHybridDamageClass.Instance | — | — | spawn, owner guard token, damage use |
| 7.57 | Phaseslayer | PhaseslayerProjectile | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | spawn, owner guard token, net hook, damage use, line collision, position override |
| 7.58 | Phosphorescent Gauntlet | PhosphorescentGauntletPunches | TrueMeleeNoSpeedDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=12 | owner guard token, position override, hit hook |
| 7.59 | Stream Gouge | StreamGougeProj | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 13 | spawn, owner guard token, net hook, damage use, position override, hit hook |
| 8.1 | Exoblade | ExobladeProj | DamageClass.MeleeNoSpeed | ShouldUpdatePosition, CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 8 | spawn, owner guard token, net hook, damage use, line collision, position override, hit hook |
| 8.2 | Photon Ripper | PhotonRipperProjectile | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=8 | spawn, owner guard token, damage use, line collision, position override, hit hook |
| 8.3 | Spine of Thanatos | SpineOfThanatosProjectile | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=22 | spawn, owner guard token, damage use, line collision, position override |
| 8.4 | Violence | ViolenceThrownProjectile | DamageClass.Melee, DamageClass.MeleeNoSpeed | ModifyDamageHitbox | penetrate=-1, localNPCHitCooldown=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=8 | owner guard token, damage use, position override, hit hook |
| 8.5 | Gael's Greatsword | GaelExplosion, GaelSkull, LightningThing | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=GaelsGreatsword.ImmunityFrames, penetrate=1 | damage use, position override, spawn |
| 8.6 | Draconic Destruction | DracoBeam | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=2 | spawn, owner guard token, damage use, hit hook |
| 8.7 | Earth | EarthHoldout | TrueMeleeDamageClass.Instance | — | usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, hit hook |
| 8.8 | Illustrious Knives | IllustriousKnife | DamageClass.MeleeNoSpeed | Colliding | penetrate=1 | damage use, line collision, hit hook |
| 8.9 | Red Sun | RSSolarFlare | DamageClass.Melee | — | penetrate=1 | spawn, owner guard token, damage use, hit hook |
| 8.10 | Triactis' True Paladinian Mage-Hammer of Might | TriactisHammerProj | DamageClass.MeleeNoSpeed | CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | spawn, damage use, position override, hit hook |
| 8.11 | Ozzathoth | OzzathothYoyo | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=2 * MaxUpdates | spawn, owner guard token, damage use |