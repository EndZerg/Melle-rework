# Third-layer projectile scan 001
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| AegisBlast2 | Projectiles/Melee/AegisBlast2.cs | 6.17 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | — |
| CosmicBolt | Projectiles/Melee/CosmicBolt.cs | 8.11 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | — | — | — |
| CosmicShivBlade | Projectiles/Melee/CosmicShivBlade.cs | 7.36 | ModProjectile, ILocalizedModType | — | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| DarklightGreatswordSlash | Projectiles/Melee/DarklightGreatswordSlash.cs | 6.33 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding, ShouldUpdatePosition | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 12 | — | — |
| EarthBoom | Projectiles/Melee/EarthBoom.cs | 8.7 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | — |
| EarthenTidesBlast | Projectiles/Melee/TrueBiomeBlade_EarthenTidesBlast.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=40 | — | — |
| ExobeamSlash | Projectiles/Melee/ExobeamSlash.cs | 8.1 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding, ShouldUpdatePosition | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 12 | — | hit hook |
| FallenBlast | Projectiles/Melee/FallenBlast.cs | 6.46 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=600 | — | hit hook |
| GalaxySmasherBlast | Projectiles/Melee/GalaxySmasherBlast.cs | 7.11 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| HolyBlastFrags | Projectiles/Boss/HolyBlastFrags.cs | 7.16 | ModProjectile, ILocalizedModType | — | — | penetrate=-1 | — | — |
| MirrorBladeSlash | Projectiles/Melee/MirrorBladeSlash.cs | 7.37 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding, ShouldUpdatePosition | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | damage use, hit hook |
| PrismaticRay | Projectiles/Melee/PrismaticRay.cs | 7.56 | BaseLaserbeamProjectile, ILocalizedModType | MeleeRangedHybridDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=9 | — | position override, hit hook, continuous stats |
| PwnagehammerExplosionBig | Projectiles/Melee/PwnagehammerExplosionBig.cs | 6.45 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | hit hook |
| SpatialSpear2 | Projectiles/Melee/SpatialSpear2.cs | 7.34 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=3, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | SpatialSpear3 | spawn, owner guard token, damage use, hit hook |
| StellarContemptBlast | Projectiles/Melee/StellarContemptBlast.cs | 7.9 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | hit hook |
| TerratomereExplosion | Projectiles/Melee/TerratomereExplosion.cs | 7.4 | ModProjectile, IAdditiveDrawer, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 14 | — | — |
