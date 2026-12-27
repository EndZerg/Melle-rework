# Item source scan — 6.30–6.45
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 6.30 | Nebulash | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | NebulashFlail | native no-speed, noMelee |
| 6.31 | Tumbleweed | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | TumbleweedFlail | native no-speed, noMelee |
| 6.32 | Fault Line | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | FaultLineYoyo | native no-speed, noMelee |
| 6.33 | Darklight Greatsword | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, OnHitNPC | DarkBeam, LightBeam | — |
| 6.34 | Lucrecia | BaseSwordHoldoutItem, ILocalizedModType | DamageClass.Melee | AltFunctionUse, HoldItem | LucreciaHoldout | native holdout base, noMelee |
| 6.35 | Astral Scythe | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC | AstralScytheProjectile | — |
| 6.36 | Omniblade | ModItem, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | CanUseItem | OmnibladeSwing | native no-speed, noMelee |
| 6.37 | Forbidden Oathblade | ModItem, ILocalizedModType, IHoldShiftTooltipItem | DamageClass.Melee | CanUseItem, HoldItem, Shoot | ForbiddenOathbladeThrownBlade, ForbiddenOathbladeHoldout | noMelee |
| 6.38 | Exalted Oathblade | ModItem, ILocalizedModType, IHoldShiftTooltipItem | DamageClass.Melee | CanUseItem, HoldItem, Shoot | ExaltedOathbladeThrownBlade, ExaltedOathbladeHoldout | noMelee |
| 6.39 | Hydraulic Volt Crasher | ModItem, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | AltFunctionUse, ModifyTooltips, CanUseItem, HoldItem | HydraulicVoltCrasherProjectile | native no-speed, noMelee |
| 6.40 | Roxcalibur | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem, Shoot, ModifyTooltips | RoxcaliburProj | noMelee |
| 6.41 | Respiteblock | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | RespiteblockHoldout | noMelee |
| 6.42 | Typhon's Greed | ModItem, ILocalizedModType | DamageClass.Melee | — | TyphonsGreedStaff | noMelee |
| 6.43 | Stygian Shield | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | AltFunctionUse, CanUseItem, ModifyShootStats, HoldItem | StygianShieldThrown, StygianShieldAttack | native no-speed, noMelee |
| 6.44 | Bonebreaker | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | BonebreakerProjectile | native no-speed, noMelee |
| 6.45 | Pwnagehammer | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | PwnagehammerProj | native no-speed, noMelee |