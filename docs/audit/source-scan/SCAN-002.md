# Item source scan — 5.15–5.30
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 5.15 | Perfect Dark | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC | DarkBall | — |
| 5.16 | Vein Burster | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC | BloodBall | — |
| 5.17 | Fractured Ark | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | ModifyTooltips, HoldItem, AltFunctionUse, CanUseItem, Shoot, NetSend, NetReceive | ArkoftheAncientsSwungBlade, ArkoftheAncientsParryHoldout, TrueArkoftheAncientsParryHoldout, ArkoftheElementsParryHoldout, ArkoftheCosmosParryHoldout | parry token, native no-speed, noMelee |
| 5.18 | Broken Biome Blade | CustomUseProjItem, ILocalizedModType | DamageClass.Melee | ModifyTooltips, SaveData, LoadData, NetSend, NetReceive, ModifyWeaponDamage, HoldItem, CanUseItem, AltFunctionUse, Shoot | BrokenBiomeBladeHoldout, BitingEmbrace, AridGrandeur | native holdout base |
| 5.19 | Gelitic Blade | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | GelWave | — |
| 5.20 | Tainted Blade | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | — | — |
| 5.21 | Amidias' Trident | ModItem, ILocalizedModType | DamageClass.Melee | CanUseItem | AmidiasTridentProj | noMelee |
| 5.22 | Sausage Maker | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | CanUseItem | SausageMakerSpear | noMelee |
| 5.23 | Depth Crusher | ModItem, ILocalizedModType | DamageClass.Melee | — | DepthCrusherProjectile | noMelee |
| 5.24 | P-GSS: Auger | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | ModifyTooltips, CanUseItem, AltFunctionUse, HoldItem, Shoot | AugerHoldout | noMelee |
| 5.25 | Wulfrum Screwdriver | ModItem, ILocalizedModType | TrueMeleeDamageClass.Instance | HoldItem, AltFunctionUse, CanUseItem, ModifyShootStats, Shoot | WulfrumScrewdriverProj, WulfrumScrew | noMelee |
| 5.26 | Driftwood Sword | ModItem, ILocalizedModType | inherited/indirect | MeleeEffects | — | — |
| 5.27 | Acidwood Sword | ModItem, ILocalizedModType | inherited/indirect | — | — | — |
| 5.28 | Feller of Evergreens | ModItem, ILocalizedModType | DamageClass.Melee | — | — | — |
| 5.29 | Air Spinner | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | AirSpinnerYoyo | native no-speed, noMelee |
| 5.30 | The God's Gambit | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | GodsGambitYoyo | native no-speed, noMelee |