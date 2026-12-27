# Item source scan — 7.21–7.36
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 7.21 | Murasama | ModItem, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | CanUseItem | MurasamaSlash | native no-speed, noMelee |
| 7.22 | Devil's Devastation | ModItem, ILocalizedModType, IHoldShiftTooltipItem | DamageClass.Melee | CanUseItem, HoldItem, Shoot | DevilsDevastationThrownBlade, DevilsDevastationHoldout | noMelee |
| 7.23 | Galactus Blade | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | GalacticaComet | — |
| 7.24 | The Mutilator | BaseSwordHoldoutItem, ILocalizedModType | TrueMeleeDamageClass.Instance | ModifyWeaponDamage | MutilatorSwordProj | native holdout base |
| 7.25 | Devil's Sunrise | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | CanUseItem, HoldItem | DevilsSunriseProj, DevilsSunriseCyclone | native no-speed, noMelee |
| 7.26 | Defiled Greatsword | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | BlazingPhantomBlade | — |
| 7.27 | Essence Flayer | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | EssenceScythe | — |
| 7.28 | Dragon Rage | ModItem, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | — | DragonRageStaff | native no-speed, noMelee |
| 7.29 | Banshee Hook | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem, Shoot | BansheeHookProj | noMelee |
| 7.30 | Lion Heart | ModItem, ILocalizedModType | DamageClass.Melee | AltFunctionUse, CanUseItem, Shoot, OnHitNPC, MeleeEffects | EnergyShell, PlanarRipperExplosion | — |
| 7.31 | Grax | ModItem, ILocalizedModType | DamageClass.Melee | AltFunctionUse, CanUseItem, OnHitNPC | — | — |
| 7.32 | Solstice Claymore | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | SolsticeBeam | — |
| 7.33 | Neptune's Bounty | ModItem, ILocalizedModType | DamageClass.Melee | — | NeptunesBountyProjectile | noMelee |
| 7.34 | Vanishing Point (formerly Elemental Lance, verify alias) | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem, ModifyTooltips | VanishingPointProjectile | noMelee |
| 7.35 | Lightspeed (formerly Elemental Shiv, verify alias) | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | AltFunctionUse, HoldItem | LightspeedHoldout | noMelee |
| 7.36 | Cosmic Shiv | ModItem, ILocalizedModType | DamageClass.Melee | — | CosmicShivProj | noMelee |