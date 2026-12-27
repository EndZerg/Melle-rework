# Stage 2 — weapons without direct generic projectile references
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. All ten item files re-read. Absence of an explicit ProjectileType<T> in the original extraction is not absence of native behavior or projectiles. Extracted source evidence is partial; inherited/global hooks and runtime behavior still require verification. No gameplay changes.

## 5.3 Teardrop Cleaver
Source: [Items/Weapons/Melee/TeardropCleaver.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/TeardropCleaver.cs)

- L21: `Item.damage = 33;`
- L22: `Item.DamageType = DamageClass.Melee;`
- L24: `Item.useStyle = ItemUseStyleID.Swing;`
- L26: `Item.knockBack = 5.5f;`
- L33: `public override void OnHitNPC(Player player, NPC target, NPC.HitInfo hit, int damageDone)`
- L35: `target.AddBuff(ModContent.BuffType<TemporalSadness>(), 60);`

## 5.4 Mycelial Claws
Source: [Items/Weapons/Melee/MycelialClaws.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/MycelialClaws.cs)

- L17: `Item.damage = 28;`
- L18: `Item.DamageType = DamageClass.Melee;`
- L20: `Item.useStyle = ItemUseStyleID.Swing;`
- L23: `Item.knockBack = 3.75f;`
- L30: `public override void OnHitNPC(Player player, NPC target, NPC.HitInfo hit, int damageDone) => player.AddBuff(ModContent.BuffType<Mushy>(), 360);`
- L32: `public override void OnHitPvp(Player player, Player target, Player.HurtInfo hurtInfo) => player.AddBuff(ModContent.BuffType<Mushy>(), 360);`
- L34: `public override void MeleeEffects(Player player, Rectangle hitbox)`

## 5.20 Tainted Blade
Source: [Items/Weapons/Melee/TaintedBlade.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/TaintedBlade.cs)

- L17: `Item.damage = 48;`
- L18: `Item.DamageType = DamageClass.Melee;`
- L21: `Item.useStyle = ItemUseStyleID.Swing;`
- L23: `Item.knockBack = 5f;`
- L30: `public override void MeleeEffects(Player player, Rectangle hitbox)`
- L40: `public override void OnHitNPC(Player player, NPC target, NPC.HitInfo hit, int damageDone)`
- L42: `target.AddBuff(BuffID.Poisoned, 240);`
- L47: `target.AddBuff(BuffID.Poisoned, 240);`

## 5.26 Driftwood Sword
Source: [Items/Weapons/Melee/DriftwoodSword.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/DriftwoodSword.cs)

- L15: `Item.CloneDefaults(ItemID.ShadewoodSword); // Driftwood (base) = Shadewood`
- L20: `public override void MeleeEffects(Player player, Rectangle hitbox)`
- L22: `if (player.Calamity().countsAsAnyWet)`
- L26: `public override float UseSpeedMultiplier(Player player) => player.Calamity().countsAsAnyWet ? 1.25f : 1f;`
- L28: `public override void ModifyWeaponKnockback(Player player, ref StatModifier knockback) => knockback.Base += player.Calamity().countsAsAnyWet ? 1.25f : 0f;`

## 5.27 Acidwood Sword
Source: [Items/Weapons/Melee/AcidwoodSword.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/AcidwoodSword.cs)

- L12: `Item.CloneDefaults(ItemID.ShadewoodSword); // Ash Wood > Acidwood > Shadewood`
- L15: `Item.damage = 12;`
- L17: `Item.knockBack = 3f;`

## 5.28 Feller of Evergreens
Source: [Items/Tools/FellerofEvergreens.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Tools/FellerofEvergreens.cs)

- L13: `Item.damage = 18;`
- L14: `Item.knockBack = 5f;`
- L17: `Item.axe = 100 / 5;`
- L19: `Item.DamageType = DamageClass.Melee;`
- L21: `Item.useStyle = ItemUseStyleID.Swing;`

## 6.14 Monolith Sword
Source: [Items/Weapons/Melee/MonolithSword.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/MonolithSword.cs)

- L21: `Item.CloneDefaults(ItemID.PearlwoodSword); // Monolith >= Pearlwood`
- L24: `Item.damage = 30;`
- L28: `public override void UseItemHitbox(Player player, ref Rectangle hitbox, ref bool noHitbox)`
- L43: `public override void MeleeEffects(Player player, Rectangle hitbox)`

## 6.20 Axe of Purity
Source: [Items/Tools/AxeofPurity.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Tools/AxeofPurity.cs)

- L25: `Item.damage = 55;`
- L26: `Item.knockBack = 5f;`
- L29: `Item.axe = AxePower;`
- L30: `Item.shoot = ProjectileID.PurificationPowder;`
- L31: `Item.DamageType = DamageClass.Melee;`
- L33: `Item.useStyle = ItemUseStyleID.Swing;`
- L38: `Item.shootSpeed = PowderSpeed;`
- L41: `public override bool CanShoot(Player player)`
- L51: `public override bool Shoot(Player player, EntitySource_ItemUse_WithAmmo source, Vector2 position, Vector2 velocity, int type, int damage, float knockback)`
- L54: `int idx = Projectile.NewProjectile(source, position, velocity, type, powderDamage, knockback, player.whoAmI);`
- L59: `public override bool AltFunctionUse(Player player) => true;`
- L64: `Item.axe = AxePower;`
- L67: `Item.axe = 0;`
- L70: `public override void MeleeEffects(Player player, Rectangle hitbox)`

## 6.47 Titan Arm
Source: [Items/Weapons/Melee/TitanArm.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/TitanArm.cs)

- L15: `Item.damage = 200;`
- L16: `Item.crit = 100;`
- L17: `Item.knockBack = 80f; //This number doesn't mean anything, but it's not 9001f because that caused bugs.`
- L19: `Item.DamageType = DamageClass.Melee;`
- L22: `Item.useStyle = ItemUseStyleID.Swing;`
- L28: `public override void OnHitNPC(Player player, NPC target, NPC.HitInfo hit, int damageDone)`
- L30: `target.AddBuff(ModContent.BuffType<AstralInfectionDebuff>(), 300);`
- L34: `public override void ModifyHitNPC(Player player, NPC target, ref NPC.HitModifiers modifiers)`
- L36: `modifiers.SetCrit();`
- L37: `float critDamage = player.GetTotalCritChance(Item.DamageType) * 0.02f;`
- L38: `modifiers.CritDamage += critDamage;`
- L43: `target.AddBuff(ModContent.BuffType<AstralInfectionDebuff>(), 300);`
- L52: `float kbAmt = player.GetWeaponKnockback(Item, Item.knockBack) * target.knockBackResist; //That obligatory over 9000 reference`

## 7.31 Grax
Source: [Items/Tools/Grax.cs](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Tools/Grax.cs)

- L30: `Item.damage = 472;`
- L31: `Item.knockBack = 8f;`
- L34: `Item.hammer = HammerPower;`
- L35: `Item.axe = AxePower;`
- L37: `Item.DamageType = DamageClass.Melee;`
- L38: `Item.useStyle = ItemUseStyleID.Swing;`
- L46: `public override bool AltFunctionUse(Player player) => true;`
- L48: `public override bool CanUseItem(Player player)`
- L53: `Item.axe = 0;`
- L54: `Item.hammer = 0;`
- L58: `Item.axe = AxePower;`
- L59: `Item.hammer = HammerPower;`
- L74: `public override void OnHitNPC(Player player, NPC target, NPC.HitInfo hit, int damageDone)`
- L76: `player.AddBuff(ModContent.BuffType<GraxBoost>(), GraxBoostDuration);`
