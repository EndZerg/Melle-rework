# Third-layer projectile scan 002
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction; not semantic proof. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| TerratomereSlash | Projectiles/Melee/TerratomereSlash.cs | 7.4 | ModProjectile, ILocalizedModType | DamageClass.MeleeNoSpeed | Colliding, ShouldUpdatePosition | penetrate=2, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 12 | — | — |
| Tornado | Projectiles/Melee/Tornado.cs | 6.67 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=15 | — | owner guard token, damage use, position override, hit hook |
| VoidTentacle | Projectiles/Melee/VoidTentacle.cs | 7.10 | ModProjectile, ILocalizedModType | DamageClass.Melee | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=Projectile.MaxUpdates * 4 | — | — |
