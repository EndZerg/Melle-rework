# Item source scan — 7.53–8.9
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 7.53 | Scourge of the Cosmos | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | ScourgeoftheCosmosProj | native no-speed, noMelee |
| 7.54 | Seeking Scorcher | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | SeekingScorcherProj | parry token, native no-speed, noMelee |
| 7.55 | The Burning Sky | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, OnHitNPC | BurningMeteor | noMelee |
| 7.56 | Prismatic Breaker | ModItem, ILocalizedModType | MeleeRangedHybridDamageClass.Instance | — | PrismaticBreakerHoldout | noMelee |
| 7.57 | Phaseslayer | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | CanUseItem, Shoot, ModifyTooltips | PhaseslayerProjectile | native no-speed, noMelee |
| 7.58 | Phosphorescent Gauntlet | ModItem, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | CanUseItem, Shoot | PhosphorescentGauntletPunches | native no-speed, noMelee |
| 7.59 | Stream Gouge | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | StreamGougeProj | noMelee |
| 8.1 | Exoblade | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | HoldItem, AltFunctionUse, Shoot | ExobladeProj | native no-speed |
| 8.2 | Photon Ripper | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem, AltFunctionUse, HoldItem, Shoot | PhotonRipperProjectile | noMelee |
| 8.3 | Spine of Thanatos | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | CanUseItem, Shoot | SpineOfThanatosProjectile | native no-speed, noMelee |
| 8.4 | Violence | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | AltFunctionUse, CanUseItem, Shoot | ViolenceThrownProjectile | native no-speed, noMelee |
| 8.5 | Gael's Greatsword | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, Shoot | GaelSkull, LightningThing, GaelExplosion | — |
| 8.6 | Draconic Destruction | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | DracoBeam | — |
| 8.7 | Earth | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | ModifyTooltips | EarthHoldout | native holdout base, noMelee |
| 8.8 | Illustrious Knives | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | Shoot | IllustriousKnife | native no-speed, noMelee |
| 8.9 | Red Sun | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | RSSolarFlare | — |