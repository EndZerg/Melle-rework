# Item source scan — 8.10–8.11
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; static declarations and symbol scan only, not verified runtime behavior or complete projectile call graph. Native class is not the approved RW category; conditionals and inherited values require review.

| ID | Weapon | Native base | Explicit damage class | Hooks | Projectile type references (max 12) | Flags |
|---|---|---|---|---|---|---|
| 8.10 | Triactis' True Paladinian Mage-Hammer of Might | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | TriactisHammerProj | native no-speed, noMelee |
| 8.11 | Ozzathoth | ModItem, ILocalizedModType | DamageClass.MeleeNoSpeed | — | OzzathothYoyo | native no-speed, noMelee |