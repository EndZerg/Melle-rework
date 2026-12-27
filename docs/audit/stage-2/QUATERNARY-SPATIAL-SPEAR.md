# Fourth-layer check — SpatialSpear3
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78; source path Projectiles/Melee/SpatialSpear3.cs; design 7.34 (Vanishing Point). Declaration ModProjectile, ILocalizedModType. Additional generic ProjectileType references: SpatialSpear4. Static read only; vanilla, dynamic and inherited routes not exhausted.

Observed assignments/hooks (line references, summarized):
- L10: public class SpatialSpear3 : ModProjectile, ILocalizedModType
- L33: Projectile.DamageType = DamageClass.Melee;
- L34: Projectile.penetrate = 2;
- L93: Projectile.NewProjectile(Projectile.GetSource_FromThis(), Projectile.Center, perturbedSpeed, ModContent.ProjectileType<SpatialSpear4>(), (int)(Projectile.damage * 0.8), Projectile.knockBack * 0.5f, Projectile.owner);
- L110: public override void OnHitNPC(NPC target, NPC.HitInfo hit, int damageDone)
