# Item source scan — 7.5–7.20
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 7.5 | Void Edge (formerly Soul Edge, verify alias) | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | GhastlySoulLarge, GhastlySoulMedium, GhastlySoulSmall | — |
| 7.6 | Lifehunt Scythe | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | LifeScythe | — |
| 7.7 | Swordsplosion | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | SwordsplosionBlue, SwordsplosionGreen, SwordsplosionPurple, SwordsplosionRed | — |
| 7.8 | Galileo Gladius | BaseSwordHoldoutItem, ILocalizedModType | TrueMeleeDamageClass.Instance | HoldItem, AltFunctionUse, Shoot | GalileoGladiusProj, GalileoGladiusThrown | native holdout base |
| 7.9 | Stellar Contempt | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | StellarContemptHammer | native no-speed, noMelee |
| 7.10 | Nadir | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | NadirSpear | noMelee |
| 7.11 | Galaxy Smasher | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | GalaxySmasherHammer | native no-speed, noMelee |
| 7.12 | Terror Blade | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects | TerrorBeam | — |
| 7.13 | The Last Mourning | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC, MeleeEffects | MourningSkull | — |
| 7.14 | Death's Ascension | ModItem, ILocalizedModType | DamageClass.Melee | AltFunctionUse, UseItem, CanUseItem, Shoot | DeathsAscensionSwing, DeathsAscensionProjectile, DeathsAscensionRift | noMelee |
| 7.15 | Ataraxia | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, OnHitNPC, MeleeEffects | AtaraxiaMain, AtaraxiaSide, AtaraxiaBoom | — |
| 7.16 | Holy Collider | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | Shoot | HolyColliderHoldout | native holdout base, noMelee |
| 7.17 | Greatsword of Judgement | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | JudgementProj, StarofJudgement | — |
| 7.18 | Orderbringer | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC, ModifyTooltips | OrderbringerWaveProj, StarofOrder, OrderbringerBeam | — |
| 7.19 | Mourningstar | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | MourningstarFlail | native no-speed, noMelee |
| 7.20 | Gilded Proboscis | BaseSwordHoldoutItem, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | AltFunctionUse | GildedProboscisProj | native no-speed, native holdout base |