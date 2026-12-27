# Secondary projectile scan 003
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| DepthCrusherSplitProjectile | Projectiles/Melee/DepthCrusherSplitProjectile.cs | 5.23 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | hit hook |
| DevilsStrike | Projectiles/Melee/DevilsStrike.cs | 7.22 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=0 | DevilsStrike | spawn, owner guard token, damage use |
| DoGFire | Projectiles/Boss/DoGFire.cs | 7.38 | ModProjectile, ILocalizedModType, IPixelatedPrimitiveRenderer | — | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=15 | — | hit hook |
| DoGWeaponTeleportRift | Projectiles/Summon/DoGWeaponTeleportRift.cs | 7.44 | ModProjectile, ILocalizedModType | DamageClass.Summon | CanDamage | penetrate=-1 | — | — |
| DracoBeam2 | Projectiles/Melee/DracoBeam2.cs | 8.6 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | hit hook |
| DraconicSpark | Projectiles/Melee/DraconicSpark.cs | 7.48 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=1 | — | hit hook |
| DragonRageFireball | Projectiles/Melee/DragonRageFireball.cs | 7.28 | ModProjectile, ILocalizedModType | DamageClass.Melee | ModifyDamageHitbox, CanHitNPC | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | hit hook |
| DragoonBigBolt | Projectiles/Melee/DragoonBigBolt.cs | 7.41 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | line collision, hit hook |
| DragoonSmallBolt | Projectiles/Melee/DragoonSmallBolt.cs | 7.41 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | line collision, hit hook |
| EarthMeteor | Projectiles/Melee/EarthMeteor.cs | 8.7 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | EarthMeteor, EarthBoom | spawn, damage use, hit hook |
| EarthenTidesBeam | Projectiles/Melee/TrueBiomeBlade_EarthenTidesBeam.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | PurityProjectionSigil | — |
| EarthenTidesBlastSpawner | Projectiles/Melee/TrueBiomeBlade_EarthenTidesBlastSpawner.cs | 6.16 | ModProjectile, ILocalizedModType | — | CanDamage | — | EarthenTidesBlast | spawn, owner guard token, damage use, position override |
| EarthenTidesShockwave | Projectiles/Melee/TrueBiomeBlade_EarthenTidesShockwave.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | — |
| EonBolt | Projectiles/Melee/EonBolt.cs | 7.40 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | — |
| EssenceFlame | Projectiles/Healing/EssenceFlame.cs | 7.27 | ModProjectile, ILocalizedModType | — | — | penetrate=1 | — | — |
| Exobeam | Projectiles/Melee/Exobeam.cs | 8.1 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 12 | ExobeamSlashCreator | spawn, owner guard token, damage use, hit hook |
