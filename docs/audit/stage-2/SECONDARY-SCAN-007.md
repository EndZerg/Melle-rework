# Secondary projectile scan 007
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| PwnagehammerEcho | Projectiles/Melee/PwnagehammerEcho.cs | 6.45 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanHitNPC | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | PwnagehammerExplosionBig | spawn, damage use, hit hook |
| PwnagehammerExplosionSmall | Projectiles/Melee/PwnagehammerExplosionSmall.cs | 6.45 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | damage use |
| RedtideWhirlpool | Projectiles/Melee/RedtideWhirlpool.cs | 5.11 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | — | hit hook |
| RemsRevengeExplosion | Projectiles/Melee/RemsRevengeExplosion.cs | 7.50 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| RespiteblockBlood | Projectiles/Melee/RespiteblockBlood.cs | 6.41 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| Rox1 | Projectiles/Melee/Rox1.cs | 6.40 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | — | — | — |
| RoyalHeal | Projectiles/Healing/RoyalHeal.cs | 8.8 | ModProjectile, ILocalizedModType | — | — | — | — | — |
| SandCloakVeil | Projectiles/Typeless/SandCloakVeil.cs | 6.31 | ModProjectile, ILocalizedModType | — | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | — |
| SandFire | Projectiles/Melee/SandFire.cs | 8.9 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | hit hook |
| SanguineFuryDash | Projectiles/Melee/TrueBiomeBlade_SanguineFuryDash.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=60 | — | line collision, hit hook |
| SanguineFuryWheel | Projectiles/Melee/TrueBiomeBlade_SanguineFuryWheel.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=60 | — | line collision, hit hook |
| ScorcherExplosion | Projectiles/Melee/ScorcherExplosion.cs | 7.54 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | damage use |
| ScorpiusConstellation | Projectiles/Melee/ScorpiusConstellation.cs | 7.47 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | position override, hit hook |
| ScourgeoftheCosmosMini | Projectiles/Melee/ScourgeoftheCosmosMini.cs | 7.53 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanHitNPC | penetrate=1 | — | — |
| SlimeStream | Projectiles/Typeless/SlimeStream.cs | 5.30 | ModProjectile, ILocalizedModType | — | — | — | — | hit hook |
| SoulScytheExplosion | Projectiles/Melee/SoulScytheExplosion.cs | 6.66 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
