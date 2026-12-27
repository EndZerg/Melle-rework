# Secondary projectile scan 004
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| ExobeamSlashCreator | Projectiles/Melee/ExobeamSlashCreator.cs | 8.1 | ModProjectile, ILocalizedModType | — | CanDamage | penetrate=-1 | ExobeamSlash | spawn, owner guard token, damage use |
| Exoboom | Projectiles/Melee/Exoboom.cs | 8.1 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | hit hook |
| FallenExplosionSmall | Projectiles/Melee/FallenExplosionSmall.cs | 6.46 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | damage use |
| FallenPaladinsHammerEcho | Projectiles/Melee/FallenPaladinsHammerEcho.cs | 6.46 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanHitNPC | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | FallenBlast | spawn, damage use, hit hook |
| Feather | Projectiles/Melee/Feather.cs | 5.14, 5.29 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=1 | — | — |
| FossilShard | Projectiles/Ranged/FossilShard.cs | 6.25 | ModProjectile, ILocalizedModType | DamageClass.Ranged | — | penetrate=1 | — | hit hook |
| FrostShardFriendly | Projectiles/Rogue/FrostShardFriendly.cs | 6.55 | ModProjectile, ILocalizedModType | RogueDamageClass.Instance | — | penetrate=1 | — | hit hook |
| GalaxiaBolt | Projectiles/Melee/GalaxiaBolt.cs | 7.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | — |
| GalaxySmasherEcho | Projectiles/Melee/GalaxySmasherEcho.cs | 7.11 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | GalaxySmasherBlast | spawn, damage use, hit hook |
| GalaxySmasherMini | Projectiles/Melee/GalaxySmasherMini.cs | 7.11 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| GaussEnergy | Projectiles/DraedonsArsenal/GaussEnergy.cs | 6.26 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | — |
| GaussFlux | Projectiles/DraedonsArsenal/GaussFlux.cs | 6.26 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=15 | — | position override |
| GenericElectricSpark | Projectiles/Typeless/GenericElectricSpark.cs | 6.73 | ModProjectile, ILocalizedModType | — | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | — | hit hook |
| GhastlyChain | Projectiles/Melee/TrueBiomeBlade_GhastlyChain.cs | 6.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | — | position override |
| GrandGuardianBoom | Projectiles/Melee/GrandGuardianBoom.cs | 6.15 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | — |
| GrovetendersEntanglingVines | Projectiles/Melee/MendedBiomeBlade_GrovetendersEntanglingVines.cs | 6.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | — | position override |
