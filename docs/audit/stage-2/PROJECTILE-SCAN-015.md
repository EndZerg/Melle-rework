# Projectile source scan 015
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Static lexical extraction; not semantic proof. Class declaration checked. Assignments may be conditional or inherited. Child references include comparisons; owner token does not establish authority. No source changes.

| Symbol | Path | Design IDs | Declared base | Damage assignments | Collision hooks | Immunity/penetration assignments | Projectile type references | Signals |
|---|---|---|---|---|---|---|---|---|
| YinYoyo | Projectiles/Melee/Yoyos/YinYoyo.cs | 6.54 | ModProjectile | DamageClass.MeleeNoSpeed | — | penetrate=-1, usesLocalNPCImmunity=true, localNPCHitCooldown=12 * MaxUpdates | YinYoDark, YinYoLight | — |
