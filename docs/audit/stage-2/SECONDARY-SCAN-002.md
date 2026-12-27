# Secondary projectile scan 002
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| Blood2 | Projectiles/Melee/Blood2.cs | 5.13, 5.22 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanHitNPC | penetrate=1 | — | hit hook |
| BloodstoneHealOrb | Projectiles/Healing/BloodstoneHealOrb.cs | 7.24, 7.43 | ModProjectile, ILocalizedModType //Modified copy from SanguineHealOrb | — | — | penetrate=1 | — | damage use |
| BonebreakerFragment1 | Projectiles/Melee/BonebreakerFragment1.cs | 6.44 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed, = DamageClass.Melee) | — | penetrate=1 | — | hit hook |
| BotanicSpear | Projectiles/Melee/BotanicSpear.cs | 6.23 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | — |
| BrimlanceHellfireExplosion | Projectiles/Melee/BrimlanceHellfireExplosion.cs | 6.24 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=3, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=30 | — | hit hook |
| BrimlanceStandingFire | Projectiles/Melee/BrimlanceStandingFire.cs | 6.24 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| Brimlash2 | Projectiles/Melee/Brimlash2.cs | 6.4 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC | penetrate=1 | — | hit hook |
| BrimstoneSwordExplosion | Projectiles/Melee/BrimstoneSwordExplosion.cs | 6.5 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=20 | — | hit hook |
| BurningHolyBlast | Projectiles/Melee/BurningHolyBlast.cs | 7.42 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | damage use |
| CometQuasherMeteor | Projectiles/Melee/CometQuasherMeteor.cs | 6.9 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1, penetrate=-1 | CometQuasherMeteor | spawn, owner guard token, damage use |
| CosmicIceBurst | Projectiles/Melee/CosmicIceBurst.cs | 7.46 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=6 | — | position override, hit hook |
| CosmicOrb | Projectiles/Melee/CosmicOrb.cs | 8.11 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | CosmicBolt, DirectStrike | spawn, damage use |
| CosmicShivAura | Projectiles/Melee/CosmicShivAura.cs | 7.36 | ModProjectile, ILocalizedModType | — | CanDamage | penetrate=-1 | CosmicShivBlade | spawn, damage use, position override |
| CosmicShivTrail | Projectiles/Melee/CosmicShivTrail.cs | 7.36 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | CosmicShivAura, DirectStrike | spawn, owner guard token, damage use, hit hook |
| CrescentMoonProj | Projectiles/Melee/CrescentMoonProj.cs | 7.47 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | CanHitNPC | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=60 | — | — |
| DarklightGreatswordSlashCreator | Projectiles/Melee/DarklightGreatswordSlashCreator.cs | 6.33 | ModProjectile, ILocalizedModType | — | CanDamage | penetrate=-1 | DarklightGreatswordSlash | spawn, owner guard token, damage use |
