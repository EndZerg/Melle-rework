# Preliminary animation reuse and integration candidate matrix
Reference Calamity 2.2.2 commit 1a8cebd27ec5615316b78f71973446b5528d2b78; Koishi recovery 1.5.1. All 176 item source files statically scanned. This table is a conservative planning aid: candidate families selected using approved profiles, known weapon modes and observed Koishi type names. It is not a verified inheritance/animation binding, new design approval or claim that all animations can be reused. Native Calamity holdouts take precedence for original unique animation where approved. No source changes.

| ID | Weapon | Native damage class | Approved category | Route | Candidate reuse |
|---|---|---|---|---|---|
| 5.1 | Seashine Sword | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 5.2 | Burnt Sienna | DamageClass.Melee | Pure True Melee 1.55x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.3 | Teardrop Cleaver | DamageClass.Melee | Pure True Melee 1.55x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 5.4 | Mycelial Claws | DamageClass.Melee | Pure True Melee 1.55x | Native ability preservation first | BladedGloveProjectile / FetidBaghnakhsProjectile reference |
| 5.5 | Wind Blade | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.6 | Bladecrest Oathsword | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.7 | Old Lord Claymore | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x provisionally, conditional on secondary effects being synergy rather than independent projectile attack. | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 5.8 | Basher | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 5.9 | Sahara Slicers | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.10 | Monstrous Knives | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 5.11 | Urchin Mace | DamageClass.Melee | Standard Melee 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 5.12 | Smoking Comet | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native attack; existing throwable/held family only after explicit mapping |
| 5.13 | Aorta | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native attack; existing throwable/held family only after explicit mapping |
| 5.14 | Goldplume Spear | DamageClass.Melee | Thrust True Melee 1.40x | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 5.15 | Perfect Dark | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.16 | Vein Burster | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.17 | Fractured Ark | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native scissor holdout + existing charge UI; approved awakening replacement |
| 5.18 | Broken Biome Blade | DamageClass.Melee | Active form only: Unattuned Pure 1.55x; Pure Clarity Hybrid 1.20x; Biting Embrace Pure 1.55x; Arid Grandeur Extended 1.40x; Decay's Retort Pure 1.55x | Approved individual ability delta | Native attunement controller; individual form adapters only |
| 5.19 | Gelitic Blade | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 5.20 | Tainted Blade | DamageClass.Melee | Pure True Melee 1.55x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.21 | Amidias' Trident | DamageClass.Melee | Thrust True Melee 1.40x | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 5.22 | Sausage Maker | TrueMeleeDamageClass.Instance | Thrust True Melee 1.40x, individual classification | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 5.23 | Depth Crusher | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 5.24 | P-GSS: Auger | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x, provisional | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.25 | Wulfrum Screwdriver | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.26 | Driftwood Sword | inherited/indirect | Pure True Melee 1.55x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.27 | Acidwood Sword | inherited/indirect | Pure True Melee 1.55x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.28 | Feller of Evergreens | DamageClass.Melee | Pure True Melee 1.55x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 5.29 | Air Spinner | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 5.30 | The God's Gambit | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 5.31 | Riptide | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 5.32 | Ball O' Fugu | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 5.33 | Yateveo Bloom | TrueMeleeDamageClass.Instance | Flail Standard 1.00x; spear Thrust True Melee 1.40x, 100% size scaling and 50% attack speed bonus efficiency | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 6.1 | Ark of the Ancients | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native scissor holdout + existing charge UI; approved awakening replacement |
| 6.2 | Biome Blade | DamageClass.Melee | Per form; pending classification | Native ability preservation first | Native attunement controller; individual form adapters only |
| 6.3 | Caustic Edge | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.4 | Brimlash | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.5 | Brimstone Sword | DamageClass.Melee; DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.6 | Absolute Zero | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.7 | Flarefrost Blade | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 6.8 | Majestic Guard | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.9 | Comet Quasher | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.10 | Tenebreus Tides | DamageClass.Melee | Thrust True Melee 1.40x, size 100%, spear speed bonus 50% | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.11 | Abyss Blade | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 6.12 | Anarchy Blade | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.13 | Blighted Cleaver | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.14 | Monolith Sword | inherited/indirect | Extended True Melee 1.40x | Native ability preservation first | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 6.15 | Grand Guardian | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.16 | True Biome Blade | DamageClass.Melee | Per form, pending | Native ability preservation first | Native attunement controller; individual form adapters only |
| 6.17 | Aegis Blade | TrueMeleeDamageClass.Instance; DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.18 | Clam Crusher | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 6.19 | Storm Saber | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.20 | Axe of Purity | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.21 | Inferna Cutter | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.22 | Astral Pike | TrueMeleeDamageClass.Instance | Thrust True Melee 1.40x | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.23 | Botanic Piercer | DamageClass.Melee | Thrust True Melee 1.40x | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.24 | Brimlance | TrueMeleeDamageClass.Instance | Thrust True Melee 1.40x | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.25 | Earthen Pike | DamageClass.Melee | Thrust True Melee 1.40x | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.26 | Galvanizing Glaive | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 6.27 | Hellion Flower Spear | DamageClass.Melee | Thrust True Melee 1.40x | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.28 | Starnight Lance | DamageClass.Melee | Thrust True Melee 1.40x | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.29 | Vulcanite Lance | TrueMeleeDamageClass.Instance | Thrust True Melee 1.40x | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.30 | Nebulash | DamageClass.MeleeNoSpeed | Extended True Melee 1.40x | Native ability preservation first | Native chain / held controller; BaseThrowableHeldProj chain and collision reference only |
| 6.31 | Tumbleweed | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 6.32 | Fault Line | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.33 | Darklight Greatsword | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.34 | Lucrecia | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.35 | Astral Scythe | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | DeathSickleProjectile / existing held combo; native controller first |
| 6.36 | Omniblade | TrueMeleeNoSpeedDamageClass.Instance | Pure True Melee 1.55x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.37 | Forbidden Oathblade | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.38 | Exalted Oathblade | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.39 | Hydraulic Volt Crasher | TrueMeleeNoSpeedDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.40 | Roxcalibur | DamageClass.Melee | Hybrid True Melee 1.20x, provisional | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.41 | Respiteblock | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.42 | Typhon's Greed | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.43 | Stygian Shield | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Native ability preservation first | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 6.44 | Bonebreaker | DamageClass.MeleeNoSpeed | Thrust True Melee 1.40x; size 100%, attack speed bonus 50% | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 6.45 | Pwnagehammer | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 6.46 | Fallen Paladin's Hammer | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 6.47 | Titan Arm | DamageClass.Melee | Pure True Melee 1.55x | Native ability preservation first | BladedGloveProjectile / FetidBaghnakhsProjectile reference |
| 6.48 | The Microwave | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.49 | Oblivion | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.50 | Pandemic | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.51 | Quagmire | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.52 | Shimmerspark | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.53 | Sulphurous Grabber | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.54 | Yin-Yo | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 6.55 | Avalanche | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.56 | Briny Baron | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.57 | Carnage | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.58 | Celestial Claymore | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.59 | The Dark Master | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.60 | Entropic Claymore | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.61 | Feralthorn Claymore | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.62 | Floodtide | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.63 | Forsaken Saber | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.64 | Greentide | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.65 | Hellfire Flamberge | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.66 | Soul Harvester | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | DeathSickleProjectile / existing held combo; native controller first |
| 6.67 | Storm Ruler | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.68 | Ultimus Cleaver | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 6.69 | Virulence | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 6.70 | Baleful Harvester | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | DeathSickleProjectile / existing held combo; native controller first |
| 6.71 | Hellkite | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 6.72 | Mantis Claws | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BladedGloveProjectile / FetidBaghnakhsProjectile reference |
| 6.73 | Submarine Shocker | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | ShortSwordProjectile / PreHardShortswordsProjectile reference; preserve native special controller |
| 7.1 | Ark of the Elements | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native scissor holdout + existing charge UI; approved awakening replacement |
| 7.2 | Galaxia | DamageClass.Melee | Per form, pending | Native ability preservation first | Native attunement controller; individual form adapters only |
| 7.3 | Stellar Striker | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.4 | Terratomere | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.5 | Void Edge (formerly Soul Edge, verify alias) | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.6 | Lifehunt Scythe | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | DeathSickleProjectile / existing held combo; native controller first |
| 7.7 | Swordsplosion | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.8 | Galileo Gladius | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | ShortSwordProjectile / PreHardShortswordsProjectile reference; preserve native special controller |
| 7.9 | Stellar Contempt | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.10 | Nadir | DamageClass.Melee | Thrust True Melee 1.40x; size 100%, speed bonus 50% | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 7.11 | Galaxy Smasher | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.12 | Terror Blade | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.13 | The Last Mourning | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.14 | Death's Ascension | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.15 | Ataraxia | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.16 | Holy Collider | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.17 | Greatsword of Judgement | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 7.18 | Orderbringer | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.19 | Mourningstar | DamageClass.MeleeNoSpeed | Extended True Melee 1.40x | Native ability preservation first | Native chain / held controller; BaseThrowableHeldProj chain and collision reference only |
| 7.20 | Gilded Proboscis | TrueMeleeNoSpeedDamageClass.Instance | Thrust True Melee 1.40x; size 100%, speed bonus 50% | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 7.21 | Murasama | TrueMeleeNoSpeedDamageClass.Instance | Extended True Melee 1.40x | Native ability preservation first | BaseHeldCombov2/v3 with attached blade geometry; SwordBladeProjectile / SwingingEnergySwordProjectile reference |
| 7.22 | Devil's Devastation | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.23 | Galactus Blade | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.24 | The Mutilator | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x, conditional on absence of independent offensive projectiles | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.25 | Devil's Sunrise | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.26 | Defiled Greatsword | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 7.27 | Essence Flayer | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.28 | Dragon Rage | TrueMeleeNoSpeedDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.29 | Banshee Hook | DamageClass.Melee | Thrust True Melee 1.40x; size 100%, speed bonus 50% | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 7.30 | Lion Heart | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.31 | Grax | DamageClass.Melee | Pure True Melee 1.55x | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 7.32 | Solstice Claymore | DamageClass.Melee | Extended True Melee 1.40x | Approved individual ability delta | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 7.33 | Neptune's Bounty | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.34 | Vanishing Point (formerly Elemental Lance, verify alias) | DamageClass.Melee | Thrust True Melee 1.40x; size 100%, speed bonus 50% | Approved individual ability delta | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 7.35 | Lightspeed (formerly Elemental Shiv, verify alias) | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x | Native ability preservation first | ShortSwordProjectile / PreHardShortswordsProjectile reference; preserve native special controller |
| 7.36 | Cosmic Shiv | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | ShortSwordProjectile / PreHardShortswordsProjectile reference; preserve native special controller |
| 7.37 | Mirror Blade | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.38 | Maw of Infinity (formerly Excelsus, verify alias) | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.39 | Grand Dad | TrueMeleeDamageClass.Instance | Pure True Melee 1.55x | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 7.40 | Ark of the Cosmos | DamageClass.MeleeNoSpeed | Hybrid 1.20x | Approved individual ability delta | Native scissor holdout + existing charge UI; approved awakening replacement |
| 7.41 | Skytide Dragoon | DamageClass.Melee | Thrust 1.40x, size 100%, speed bonus 50% | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 7.42 | Burning Revelation | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 7.43 | Lacerator | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 7.44 | The Obliterator | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 7.45 | The Oracle | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native yoyo; no forced Koishi combo |
| 7.46 | Cosmic Discharge | DamageClass.MeleeNoSpeed | Extended 1.40x | Native ability preservation first | Native chain / held controller; BaseThrowableHeldProj chain and collision reference only |
| 7.47 | Crescent Moon | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 7.48 | Dragon Pow | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 7.49 | Pulse Dragon | DamageClass.MeleeNoSpeed | Extended 1.40x | Native ability preservation first | Native chain / held controller; BaseThrowableHeldProj chain and collision reference only |
| 7.50 | Rem's Revenge | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 7.51 | Empyrean Knives | DamageClass.MeleeNoSpeed | Hybrid 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.52 | Insidious Impaler | DamageClass.MeleeNoSpeed | Thrust 1.40x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.53 | Scourge of the Cosmos | DamageClass.MeleeNoSpeed | Standard 1.00x | Native ability preservation first | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.54 | Seeking Scorcher | DamageClass.MeleeNoSpeed | Hybrid 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 7.55 | The Burning Sky | DamageClass.Melee | Hybrid 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.56 | Prismatic Breaker | MeleeRangedHybridDamageClass.Instance | Standard 1.00x | Native ability preservation first | Native attack; existing throwable/held family only after explicit mapping |
| 7.57 | Phaseslayer | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 7.58 | Phosphorescent Gauntlet | TrueMeleeNoSpeedDamageClass.Instance | Pure True Melee 1.55x | Native ability preservation first | BladedGloveProjectile / FetidBaghnakhsProjectile reference |
| 7.59 | Stream Gouge | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BaseSpearProjectile / native spear; verify non-spear exceptions |
| 8.1 | Exoblade | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Native ability preservation first | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 8.2 | Photon Ripper | DamageClass.Melee | Standard Melee 1.00x | Native ability preservation first | Native attack; existing throwable/held family only after explicit mapping |
| 8.3 | Spine of Thanatos | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native flail; Koishi MaceProj / ChainGuillotinesProj as candidate reference |
| 8.4 | Violence | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 8.5 | Gael's Greatsword | DamageClass.Melee | Hybrid True Melee 1.20x | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 8.6 | Draconic Destruction | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 8.7 | Earth | TrueMeleeDamageClass.Instance | Hybrid True Melee 1.20x | Native ability preservation first | BreakerBladeProjectile / existing heavy held-combo family; retain tool mode |
| 8.8 | Illustrious Knives | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 8.9 | Red Sun | DamageClass.Melee | Hybrid True Melee 1.20x | Approved individual ability delta | BaseHeldCombov2/v3 or native holdout; choose actual existing animation family after geometry audit |
| 8.10 | Triactis' True Paladinian Mage-Hammer of Might | DamageClass.MeleeNoSpeed | Hybrid True Melee 1.20x | Approved individual ability delta | Native throw or BaseThrowableHeldProj; contact combo only where approved |
| 8.11 | Ozzathoth | DamageClass.MeleeNoSpeed | Standard Melee 1.00x | Native ability preservation first | Native attack; existing throwable/held family only after explicit mapping |

Never apply a category multiplier twice. A projectile that represents contact is not necessarily a detached attack. For each row confirm actual geometry, hit timing, native class inheritance, all native item/projectile hooks, special ability state and ownership before implementing. Confirm exact Koishi 1.5.1.1 source. No claim of numerical reuse percentage or exact individual animation parity.
