# Secondary projectile scan 009
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| TerrorBlast | Projectiles/Melee/TerrorBlast.cs | 7.12 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanDamage | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | position override |
| ThanatosBoom | Projectiles/Melee/ThanatosBoom.cs | 8.3 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=4 | — | hit hook |
| TinyFlare | Projectiles/Melee/TinyFlare.cs | 6.29, 7.13 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC | penetrate=1 | — | hit hook |
| TriactisHammerExplosion | Projectiles/Melee/TriactisHammerExplosion.cs | 8.10 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | — |
| TriactisHammerFlare | Projectiles/Melee/TriactisHammerFlare.cs | 8.10 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanDamage | — | TriactisHammerProj | spawn, damage use, position override |
| TrueAncientBeam | Projectiles/Melee/TrueAncientBeam.cs | 6.1 | ModProjectile, ILocalizedModType //The boring plain one | DamageClass.Melee | Colliding | penetrate=1 | — | line collision, hit hook |
| TrueAridGrandeurShot | Projectiles/Melee/MendedBiomeBlade_TrueAridGrandeurShot.cs | 6.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | — | line collision |
| TumbleweedRolling | Projectiles/Melee/TumbleweedRolling.cs | 6.31 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=6, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | — | — |
| TyphonsGreedBubble | Projectiles/Melee/TyphonsGreedBubble.cs | 6.42 | ModProjectile, ILocalizedModType | DamageClass.Melee | ModifyDamageHitbox | penetrate=1, penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | damage use, position override, hit hook |
| UrchinSpikeFugu | Projectiles/Melee/UrchinSpikeFugu.cs | 5.32 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanDamage | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| VegaStar | Projectiles/Rogue/VegaStar.cs | 7.8 | ModProjectile, ILocalizedModType | RogueDamageClass.Instance | — | penetrate=5, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | — | hit hook |
| VoidEssence | Projectiles/Melee/VoidEssence.cs | 7.10 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=4, usesLocalNPCImmunity=true, localNPCHitCooldown=4 | VoidTentacle | spawn, owner guard token, damage use, hit hook |
| VoltageStream | Projectiles/DraedonsArsenal/VoltageStream.cs | 6.39 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=40 | — | damage use, position override, hit hook |
| Waterfall | Projectiles/Melee/Waterfall.cs | 7.48 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | usesLocalNPCImmunity=true, localNPCHitCooldown=8, penetrate=3 | — | — |
| YinYoDark | Projectiles/Melee/YinYoDark.cs | 6.54 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | — | — |
| YinYoLight | Projectiles/Melee/YinYoLight.cs | 6.54 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | — | — |
