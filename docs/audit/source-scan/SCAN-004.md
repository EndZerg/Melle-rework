# Item source scan — 6.14–6.29
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 6.14 | Monolith Sword | ModItem, ILocalizedModType | inherited/indirect | MeleeEffects | — | — |
| 6.15 | Grand Guardian | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | — | GrandGuardianHoldout | native holdout base, noMelee |
| 6.16 | True Biome Blade | ModItem, ILocalizedModType | DamageClass.Melee | ModifyTooltips, SaveData, LoadData, NetSend, NetReceive, ModifyWeaponDamage, HoldItem, CanUseItem, AltFunctionUse, Shoot | ChainedMeatHook, TrueBiomeBladeHoldout, SwordsmithsPride, EarthenTides, SanguineFury, LamentationsOfTheChained | — |
| 6.17 | Aegis Blade | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance; DamageClass.Melee | AltFunctionUse, CanUseItem, Shoot, MeleeEffects, OnHitNPC | AegisBeam, AegisBlast | noMelee |
| 6.18 | Clam Crusher | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | ClamCrusherFlail | native no-speed, noMelee |
| 6.19 | Storm Saber | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | StormBeam | — |
| 6.20 | Axe of Purity | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, AltFunctionUse, MeleeEffects | — | — |
| 6.21 | Inferna Cutter | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | FuckYou, DirectStrike | — |
| 6.22 | Astral Pike | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | CanUseItem | AstralPikeProj | noMelee |
| 6.23 | Botanic Piercer | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | BotanicPiercerProjectile | noMelee |
| 6.24 | Brimlance | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | CanUseItem | BrimlanceProj | noMelee |
| 6.25 | Earthen Pike | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | EarthenPikeSpear | noMelee |
| 6.26 | Galvanizing Glaive | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem, ModifyTooltips, Shoot | GalvanizingGlaiveProjectile | noMelee |
| 6.27 | Hellion Flower Spear | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | HellionFlowerSpearProjectile | noMelee |
| 6.28 | Starnight Lance | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | StarnightLanceProjectile | noMelee |
| 6.29 | Vulcanite Lance | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | CanUseItem | VulcaniteLanceProj | noMelee |