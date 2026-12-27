# Item source scan — 6.46–6.61
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 6.46 | Fallen Paladin's Hammer | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | FallenPaladinsHammerProj | native no-speed, noMelee |
| 6.47 | Titan Arm | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC, ModifyHitNPC | — | — |
| 6.48 | The Microwave | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | MicrowaveYoyo | native no-speed, noMelee |
| 6.49 | Oblivion | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | CanUseItem | OblivionYoyo | native no-speed, noMelee |
| 6.50 | Pandemic | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | PandemicYoyo | native no-speed, noMelee |
| 6.51 | Quagmire | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | QuagmireYoyo | native no-speed, noMelee |
| 6.52 | Shimmerspark | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | ShimmersparkYoyo | native no-speed, noMelee |
| 6.53 | Sulphurous Grabber | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | SulphurousGrabberYoyo | native no-speed, noMelee |
| 6.54 | Yin-Yo | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | YinYoyo | native no-speed, noMelee |
| 6.55 | Avalanche | ModItem, ILocalizedModType | DamageClass.Melee | OnHitNPC, MeleeEffects | IceBombFriendly | — |
| 6.56 | Briny Baron | ModItem, ILocalizedModType | DamageClass.Melee | AltFunctionUse, UseItem, ModifyShootStats, MeleeEffects, OnHitNPC | Razorwind, BrinySpout, BrinyTyphoonBubble | noMelee |
| 6.57 | Carnage | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | Blood | — |
| 6.58 | Celestial Claymore | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | CosmicSpiritBomb | — |
| 6.59 | The Dark Master | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, AltFunctionUse, CanUseItem | DarkMasterBeam, DarkMasterClone | noMelee |
| 6.60 | Entropic Claymore | ModItem, ILocalizedModType | DamageClass.Melee | Shoot, MeleeEffects | EntropicFlechette | — |
| 6.61 | Feralthorn Claymore | ModItem, ILocalizedModType | DamageClass.Melee | MeleeEffects, OnHitNPC | ThornBase | — |