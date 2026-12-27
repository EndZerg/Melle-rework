# Secondary projectile scan 006
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| MicrowaveAura | Projectiles/Melee/MicrowaveAura.cs | 6.48 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | MicrowaveYoyo | position override, hit hook |
| MirrorBladeSlashCreator | Projectiles/Melee/MirrorBladeSlashCreator.cs | 7.37 | ModProjectile, ILocalizedModType | — | CanDamage | penetrate=-1 | MirrorBladeSlash | spawn, owner guard token, damage use |
| Nebudust | Projectiles/Melee/Nebudust.cs | 6.30 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=6 | — | — |
| NeptunesBountySplitProjectile | Projectiles/Melee/NeptunesBountySplitProjectile.cs | 7.33 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| OblivionBolt | Projectiles/Melee/OblivionBolt.cs | 6.49 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| OblivionFire | Projectiles/Melee/OblivionFire.cs | 6.49 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanDamage | penetrate=1 | — | hit hook |
| Orbacle | Projectiles/Melee/Orbacle.cs | 7.45 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | — |
| PhaseslayerBeam | Projectiles/DraedonsArsenal/PhaseslayerBeam.cs | 7.57 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | — | — |
| PhoenixsPrideFirewall | Projectiles/Melee/Galaxia_PhoenixsPrideFirewall.cs | 7.2 | ModProjectile, ILocalizedModType, IPixelatedPrimitiveRenderer | — | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=FourSeasonsGalaxia.PhoenixAttunement_FlamePillarLocalIFrames | — | line collision |
| PolarisGazeDash | Projectiles/Melee/Galaxia_PolarisGazeDash.cs | 7.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=60 | — | line collision |
| PolarisGazeStar | Projectiles/Melee/Galaxia_PolarisGazeStar.cs | 7.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 * Projectile.MaxUpdates | GalaxiaBolt | spawn, owner guard token, damage use, line collision |
| PrismRay | Projectiles/Melee/PrismRay.cs | 8.3 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | owner guard token, line collision, position override, hit hook |
| PrismTooth | Projectiles/Melee/PrismTooth.cs | 8.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding, ShouldUpdatePosition | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=4 | — | position override, hit hook |
| PrismaticMagicCircle | Projectiles/Melee/PrismaticMagicCircle.cs | 7.56 | ModProjectile, ILocalizedModType | MeleeRangedHybridDamageClass.Instance | CanDamage, ShouldUpdatePosition | — | PrismaticRay | spawn, owner guard token, position override, continuous stats |
| PrismaticWave | Projectiles/Melee/PrismaticWave.cs | 7.56 | ModProjectile, ILocalizedModType | MeleeRangedHybridDamageClass.Instance | — | — | — | — |
| PurityProjectionSigil | Projectiles/Melee/MendedBiomeBlade_PurityProjectionSigil.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1 | — | owner guard token, position override |
