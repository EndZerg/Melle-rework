# Item source scan — 5.1–5.14
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 5.1 | Seashine Sword | ModItem, ILocalizedModType | DamageClass.Melee | — | SeashineSwordProj | — |
| 5.2 | Burnt Sienna | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC, MeleeEffects | BurntSiennaProj | — |
| 5.3 | Teardrop Cleaver | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC | — | — |
| 5.4 | Mycelial Claws | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC, MeleeEffects | — | — |
| 5.5 | Wind Blade | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | Cyclone | — |
| 5.6 | Bladecrest Oathsword | ModItem, ILocalizedModType, IHoldShiftTooltipItem | DamageClass.Melee | HoldItem, Shoot | BladecrestOathswordThrownBlade | noMelee |
| 5.7 | Old Lord Claymore | CustomUseProjItem, ILocalizedModType, IHoldShiftTooltipItem | TrueMeleeDamageClass.Instance | — | OldLordClaymoreHoldout | native holdout base, noMelee |
| 5.8 | Basher | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | CanUseItem, HoldItem | BasherHoldout | native holdout base, noMelee |
| 5.9 | Sahara Slicers | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | AltFunctionUse, Shoot | SaharaSlicersBolt, SaharaSlicersBladeAlt, SaharaSlicersBlade | noMelee |
| 5.10 | Monstrous Knives | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | MonstrousKnife | native no-speed, noMelee |
| 5.11 | Urchin Mace | ModItem, ILocalizedModType | DamageClass.Melee | HoldItem | UrchinMaceProj | noMelee |
| 5.12 | Smoking Comet | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | SmokingCometYoyo | native no-speed, noMelee |
| 5.13 | Aorta | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | AortaYoyo | native no-speed, noMelee |
| 5.14 | Goldplume Spear | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | GoldplumeSpearProjectile | noMelee |