# Item source scan — 7.37–7.52
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 7.37 | Mirror Blade | BaseSwordHoldoutItem, ILocalizedModType, IHoldShiftTooltipItem | TrueMeleeDamageClass.Instance | CanUseItem, Shoot, AltFunctionUse | MirrorBladeProjectile, MirrorBlast, DoGLaserWalls | native holdout base |
| 7.38 | Maw of Infinity (formerly Excelsus, verify alias) | BaseSwordHoldoutItem, ILocalizedModType | DamageClass.Melee | — | MawOfInfinityHoldout | native holdout base |
| 7.39 | Grand Dad | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | ModifyTooltips | GrandDadHoldout, BasicBurst | native holdout base, noMelee |
| 7.40 | Ark of the Cosmos | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | ModifyTooltips, AltFunctionUse, HoldItem, CanUseItem, Shoot, NetSend, NetReceive | ArkoftheCosmosBlast, ArkoftheCosmosSwungBlade, ArkoftheCosmosParryHoldout, ArkoftheAncientsParryHoldout, TrueArkoftheAncientsParryHoldout, ArkoftheElementsParryHoldout, RendingNeedle | parry token, native no-speed, noMelee |
| 7.41 | Skytide Dragoon | CustomUseProjItem, ILocalizedModType | DamageClass.Melee | — | SkytideDragoonHoldout | native holdout base, noMelee |
| 7.42 | Burning Revelation | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | BurningRevelationYoyo | native no-speed, noMelee |
| 7.43 | Lacerator | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | ModifyTooltips | LaceratorYoyo | native no-speed, noMelee |
| 7.44 | The Obliterator | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | ModifyTooltips, CanUseItem | ObliteratorYoyo | native no-speed, noMelee |
| 7.45 | The Oracle | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | OracleYoyo | native no-speed, noMelee |
| 7.46 | Cosmic Discharge | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | CosmicDischargeFlail | native no-speed, noMelee |
| 7.47 | Crescent Moon | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | HoldItem, Shoot | CrescentMoonFlail | native no-speed, noMelee |
| 7.48 | Dragon Pow | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | DragonPowFlail | native no-speed, noMelee |
| 7.49 | Pulse Dragon | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot, ModifyTooltips | PulseDragonProjectile | native no-speed, noMelee |
| 7.50 | Rem's Revenge | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | RemsRevengeProj | native no-speed, noMelee |
| 7.51 | Empyrean Knives | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | EmpyreanKnife | native no-speed, noMelee |
| 7.52 | Insidious Impaler | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | InsidiousHarpoon | native no-speed, noMelee |