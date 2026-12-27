# Projectile source scan 003
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction; not semantic proof. Class declaration checked. Assignments may be conditional or inherited. Child references include comparisons; owner token does not establish authority. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| Blood | Projectiles/Melee/Blood.cs | 6.57 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC | penetrate=1 | — | hit hook |
| BloodBall | Projectiles/Melee/BloodBall.cs | 5.16 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | — | owner guard token, hit hook |
| BonebreakerProjectile | Projectiles/Melee/BonebreakerProjectile.cs | 6.44 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding, CanHitNPC | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-2 | BonebreakerFragment1 | spawn, owner guard token, damage use, hit hook |
| BotanicPiercerProjectile | Projectiles/Melee/Spears/BotanicPiercerProjectile.cs | 6.23 | BaseSpearProjectile | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | BotanicSpear | spawn, damage use |
| Brimblast | Projectiles/Melee/Brimblast.cs | 6.5 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | — | hit hook |
| BrimlanceProj | Projectiles/Melee/Spears/BrimlanceProj.cs | 6.24 | BaseSpearProjectile | TrueMeleeDamageClass.Instance | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=60 | BrimlanceHellfireExplosion, BrimlanceStandingFire | spawn, owner guard token, damage use, hit hook |
| BrimlashProj | Projectiles/Melee/BrimlashProj.cs | 6.4 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | Brimlash2 | spawn, owner guard token, damage use, hit hook |
| BrimstoneBoom | Projectiles/Melee/BrimstoneBoom.cs | 6.12 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | — | — |
| BrimstoneSwordProj | Projectiles/Melee/BrimstoneSwordProj.cs | 6.5 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=5, usesLocalNPCImmunity=true, localNPCHitCooldown=10 * Projectile.MaxUpdates | BrimstoneSwordExplosion | spawn, owner guard token, damage use, hit hook |
| BrinySpout | Projectiles/Melee/BrinySpout.cs | 6.56 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=8 | — | spawn, owner guard token, damage use, hit hook |
| BrinyTyphoonBubble | Projectiles/Melee/BrinyTyphoonBubble.cs | 6.56 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | BrinySpout | spawn, owner guard token, damage use |
| BrokenBiomeBladeHoldout | Projectiles/Melee/BrokenBiomeBladeHoldout.cs | 5.18 | ModProjectile, ILocalizedModType //Visuals | — | — | penetrate=-1 | — | owner guard token, damage use, position override |
| BurningMeteor | Projectiles/Melee/BurningMeteor.cs | 7.55 | ModProjectile, ILocalizedModType | DamageClass.Melee | ModifyDamageHitbox | penetrate=1 | — | hit hook |
| BurningRevelationYoyo | Projectiles/Melee/Yoyos/BurningRevelationYoyo.cs | 7.42 | ModProjectile | DamageClass.MeleeNoSpeed | CanDamage, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=18 * MaxUpdates | HolyStarDamage, BurningHolyBlast | spawn, owner guard token, damage use, hit hook |
| BurntSiennaProj | Projectiles/Healing/BurntSiennaProj.cs | 5.2 | ModProjectile, ILocalizedModType | — | — | penetrate=1 | — | — |
| CausticEdgeProjectile | Projectiles/Melee/CausticEdgeProjectile.cs | 6.3 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=3, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | hit hook |
