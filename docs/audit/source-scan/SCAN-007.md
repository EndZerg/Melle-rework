# Item source scan — 6.62–7.4
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 6.62 | Floodtide | ModItem, ILocalizedModType | DamageClass.Melee | UseStyle, Shoot, MeleeEffects | FloodtideShark | — |
| 6.63 | Forsaken Saber | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | SandBlade | — |
| 6.64 | Greentide | ModItem, ILocalizedModType | DamageClass.Melee | HoldItem, Shoot, OnHitNPC, MeleeEffects | GreenWater | — |
| 6.65 | Hellfire Flamberge | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | VolcanicFireball, VolcanicFireballLarge | — |
| 6.66 | Soul Harvester | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | SoulScythe, DirectStrike | — |
| 6.67 | Storm Ruler | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects | StormRulerProj | — |
| 6.68 | Ultimus Cleaver | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, OnHitNPC, MeleeEffects | UltimusCleaverDust, DirectStrike | — |
| 6.69 | Virulence | ModItem, ILocalizedModType | DamageClass.Melee | ModifyShootStats, OnHitNPC | VirulentWave | — |
| 6.70 | Baleful Harvester | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | — | BalefulHarvesterHoldout | native holdout base, noMelee |
| 6.71 | Hellkite | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | AltFunctionUse, Shoot, ModifyTooltips | HellkiteHoldout | native holdout base, noMelee |
| 6.72 | Mantis Claws | CustomUseProjItem, ILocalizedModType | DamageClass.Melee | AltFunctionUse | MantisClawHoldout | native holdout base, noMelee |
| 6.73 | Submarine Shocker | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | — | SubmarineShockerProj | noMelee |
| 7.1 | Ark of the Elements | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | ModifyTooltips, AltFunctionUse, HoldItem, CanUseItem, Shoot, NetSend, NetReceive | ArkoftheElementsSwungBlade, ArkoftheAncientsParryHoldout, TrueArkoftheAncientsParryHoldout, ArkoftheElementsParryHoldout, ArkoftheCosmosParryHoldout, SolarNeedle, ElementalGlassStar | parry token, native no-speed, noMelee |
| 7.2 | Galaxia | ModItem, ILocalizedModType | DamageClass.Melee | ModifyTooltips, SaveData, LoadData, NetSend, NetReceive, AltFunctionUse, Shoot, ModifyWeaponDamage, HoldItem, CanUseItem | GalaxiaHoldout, PhoenixsPride, AndromedasStride, PolarisGaze, AriesWrath | — |
| 7.3 | Stellar Striker | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | — | StellarStrikerHoldout | native holdout base, noMelee |
| 7.4 | Terratomere | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | TerratomereHoldoutProj | noMelee |