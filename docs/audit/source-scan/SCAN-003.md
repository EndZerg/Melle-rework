# Item source scan — 5.31–6.13
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 5.31 | Riptide | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | RiptideYoyo | native no-speed, noMelee |
| 5.32 | Ball O' Fugu | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | BallOFuguProj | native no-speed, noMelee |
| 5.33 | Yateveo Bloom | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | AltFunctionUse, CanUseItem, Shoot | YateveoBloomMace, YateveoBloomSpear | noMelee |
| 6.1 | Ark of the Ancients | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | ModifyTooltips, AltFunctionUse, CanUseItem, HoldItem, Shoot, NetSend, NetReceive | TrueArkoftheAncientsSwungBlade, ArkoftheAncientsParryHoldout, TrueArkoftheAncientsParryHoldout, ArkoftheElementsParryHoldout, ArkoftheCosmosParryHoldout, AncientStar | parry token, native no-speed, noMelee |
| 6.2 | Biome Blade | CustomUseProjItem, ILocalizedModType | DamageClass.Melee | ModifyTooltips, SaveData, LoadData, NetSend, NetReceive, ModifyWeaponDamage, HoldItem, CanUseItem, AltFunctionUse, Shoot | BiomeBladeHoldout, TrueBitingEmbrace, TrueGrovetendersTouch, TrueAridGrandeur, HeavensMight | native holdout base |
| 6.3 | Caustic Edge | ModItem, ILocalizedModType | DamageClass.Melee | ModifyShootStats, MeleeEffects, OnHitNPC | CausticEdgeProjectile | — |
| 6.4 | Brimlash | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | BrimlashProj | — |
| 6.5 | Brimstone Sword | ModItem, ILocalizedModType | DamageClass.Melee; DamageClass.MeleeNoSpeed | AltFunctionUse, UseItem, ModifyShootStats, OnHitNPC, MeleeEffects | BrimstoneSwordProj, Brimblast | native no-speed, noMelee |
| 6.6 | Absolute Zero | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC | DarkIceZero | — |
| 6.7 | Flarefrost Blade | ModItem, ILocalizedModType | DamageClass.Melee | ModifyShootStats, MeleeEffects, OnHitNPC | Flarefrost | — |
| 6.8 | Majestic Guard | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | — | MajesticGuardHoldout | native holdout base, noMelee |
| 6.9 | Comet Quasher | CustomUseProjItem, ILocalizedModType | TrueMeleeDamageClass.Instance | — | CometQuasherHoldout | native holdout base, noMelee |
| 6.10 | Tenebreus Tides | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | TenebreusTidesProjectile | noMelee |
| 6.11 | Abyss Blade | ModItem, ILocalizedModType | DamageClass.Melee | — | AbyssBladeProjectile | noMelee |
| 6.12 | Anarchy Blade | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, ModifyWeaponDamage, OnHitNPC | BrimstoneBoom | — |
| 6.13 | Blighted Cleaver | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects, OnHitNPC | BlazingPhantomBlade | — |