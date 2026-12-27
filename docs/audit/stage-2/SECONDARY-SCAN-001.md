# Secondary projectile scan 001
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction from candidate source files; declaration checked. Not semantic proof; child references may be comparisons, assignments conditional or inherited. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| AbyssBladeSplitProjectile | Projectiles/Melee/AbyssBladeSplitProjectile.cs | 6.11 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | hit hook |
| AegisFlame | Projectiles/Melee/AegisFlame.cs | 6.17 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | AegisBlast2 | spawn, owner guard token, hit hook |
| AmidiasWhirlpool | Projectiles/Melee/AmidiasWhirlpool.cs | 5.21 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | — | — |
| AncientBeam | Projectiles/Melee/AncientBeam.cs | 5.17 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=1 | — | line collision, hit hook |
| AndromedasStrideBoltSpawner | Projectiles/Melee/Galaxia_AndromedasStrideBoltSpawner.cs | 7.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanDamage | penetrate=-1 | GalaxiaBolt | spawn, owner guard token, damage use, position override |
| AquaStream | Projectiles/Melee/AquaStream.cs | 5.31 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | — | penetrate=2 | — | — |
| AriesWrathConstellation | Projectiles/Melee/Galaxia_AriesWrathConstellation.cs | 7.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=30 | — | line collision, position override |
| ArkoftheCosmosConstellation | Projectiles/Melee/ArkoftheCosmos_Constellation.cs | 7.40 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=(int)ConstellationSwapTime | — | line collision, position override |
| AstralStar | Projectiles/Typeless/AstralStar.cs | 6.22 | ModProjectile, ILocalizedModType | RogueDamageClass.Instance | — | penetrate=1 | — | hit hook |
| AtaraxiaSplit | Projectiles/Melee/AtaraxiaSplit.cs | 7.15 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=6 | — | — |
| AugerPull | Projectiles/DraedonsArsenal/AugerPull.cs | 5.24 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | — | — |
| AugerSlash | Projectiles/DraedonsArsenal/AugerSlash.cs | 5.24 | ModProjectile, ILocalizedModType | DamageClass.Melee | CanHitNPC, Colliding | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=-1 | AugerPull | line collision, hit hook |
| BalefulHarvesterProjectile | Projectiles/Melee/BalefulHarvesterProjectile.cs | 6.70 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=1 | TinyFlare | spawn, owner guard token, damage use, hit hook |
| BansheeHookBoom | Projectiles/Melee/BansheeHookBoom.cs | 7.29 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | — | position override |
| BansheeHookScythe | Projectiles/Melee/BansheeHookScythe.cs | 7.29 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=10 | — | — |
| BitingEmbraceMist | Projectiles/Melee/MendedBiomeBlade_BitingEmbraceMist.cs | 6.2 | ModProjectile, ILocalizedModType | DamageClass.Melee | Colliding | penetrate=2, usesIDStaticNPCImmunity=true, idStaticNPCHitCooldown=10 | — | — |
