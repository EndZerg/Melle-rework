# Secondary projectile scan 005
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| HeavensMonolith | Projectiles/Melee/MendedBiomeBlade_HeavensMonolith.cs | 6.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=20 | — | line collision, position override |
| HellionSpike | Projectiles/Melee/HellionSpike.cs | 6.27 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | — | — | owner guard token, damage use, hit hook |
| HolyBlast | Projectiles/Boss/HolyBlast.cs | 7.16 | ModProjectile, ILocalizedModType | — | — | penetrate=1 | HolyBlastFrags | spawn, owner guard token, net hook |
| HolyBomb | Projectiles/Boss/HolyBomb.cs | 7.16 | ModProjectile, ILocalizedModType | — | — | penetrate=-1 | HolyFlare | spawn, owner guard token |
| HolyColliderHolyFire | Projectiles/Melee/HolyColliderHolyFire.cs | 7.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * Projectile.MaxUpdates, localNPCHitCooldown=60 * Projectile.MaxUpdates, penetrate=1 | BurningHolyBlast | spawn, damage use, hit hook |
| HolyFire | Projectiles/Boss/HolyFire.cs | 7.16 | ModProjectile, ILocalizedModType | — | — | penetrate=-1 | HolyFire2 | spawn, owner guard token, damage use |
| HolyFire2 | Projectiles/Boss/HolyFire2.cs | 7.16 | ModProjectile, ILocalizedModType | — | — | penetrate=-1 | — | — |
| HolyFlare | Projectiles/Boss/HolyFlare.cs | 7.16 | ModProjectile, ILocalizedModType | — | — | penetrate=-1 | — | — |
| HolyStarDamage | Projectiles/Typeless/HolyStarDamage.cs | 7.42 | ModProjectile, ILocalizedModType | — | CanDamage, Colliding | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | BurningHolyBlast | spawn, owner guard token, damage use |
| LightspeedDashHitbox | Projectiles/Melee/LightspeedDashHitbox.cs | 7.35 | ModProjectile, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | position override, hit hook |
| LightspeedM1Hitbox | Projectiles/Melee/LightspeedM1Hitbox.cs | 7.35 | ModProjectile, ILocalizedModType | TrueMeleeNoSpeedDamageClass.Instance | Colliding | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=4 | — | line collision, hit hook |
| LucreciaBolt | Projectiles/Melee/LucreciaBolt.cs | 6.34 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 12 | — | damage use |
| LucreciaDNATrailCreator | Projectiles/Melee/LucreciaDNATrailCreator.cs | 6.34 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1 | — | — |
| MantisClawJet | Projectiles/Melee/MantisClawJet.cs | 6.72 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | usesLocalNPCImmunity=true, localNPCHitCooldown=60, penetrate=-1 | — | — |
| MantisClawSlash | Projectiles/Melee/MantisClawSlash.cs | 6.72 | ModProjectile, ILocalizedModType | TrueMeleeDamageClass.Instance | Colliding | usesLocalNPCImmunity=true, localNPCHitCooldown=60, penetrate=-1 | — | hit hook |
| MawOfInfinityJaws | Projectiles/Melee/MawOfInfinityJaws.cs | 7.38 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | net hook, position override, hit hook |
