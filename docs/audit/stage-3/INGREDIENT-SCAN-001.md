# Ingredient source scan 001
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Item declarations and recipes only; raw material sources may reside in NPC, world or tile logic. No inferred exact acquisition gate from rarity.

| Symbol | Path | Evidence |
|---|---|---|
| Acidwood | Items/Placeables/FurnitureAcidwood/Acidwood.cs | L26 CreateRecipe().; L27 AddIngredient<AcidwoodPlatform>(2).; L29 Register();; L30 CreateRecipe().; L31 AddIngredient<AcidwoodWallItem>(4).; L32 AddTile(TileID.WorkBenches).; L34 Register(); |
| AerialiteBar | Items/Materials/AerialiteBar.cs | L22 Item.rare = ItemRarityID.Orange;; L26 CreateRecipe().; L27 AddIngredient<AerialiteOre>(3).; L28 AddTile(TileID.Furnaces).; L29 Register(); |
| ArmoredShell | Items/Materials/ArmoredShell.cs | L23 Item.rare = ModContent.RarityType<Turquoise>(); |
| AscendantSpiritEssence | Items/Materials/AscendantSpiritEssence.cs | L32 Item.rare = ModContent.RarityType<CosmicPurple>();; L55 CreateRecipe().; L56 AddIngredient<Necroplasm>(2).; L57 AddIngredient<NightmareFuel>(5).; L58 AddIngredient<EndothermicEnergy>(5).; L59 AddIngredient<DarksunFragment>(2).; L60 AddTile(TileID.MythrilAnvil).; L61 Register(); |
| AshesofCalamity | Items/Materials/AshesofCalamity.cs | L25 Item.rare = ItemRarityID.Lime; |
| AstralBar | Items/Materials/AstralBar.cs | L25 Item.rare = ItemRarityID.Cyan;; L31 CreateRecipe().; L32 AddIngredient<AstralOre>(2).; L33 AddIngredient<StarblightSoot>(3).; L34 AddTile(TileID.LunarCraftingStation).; L35 Register(); |
| AstralMonolith | Items/Placeables/FurnitureMonolith/AstralMonolith.cs | L26 CreateRecipe().; L27 AddIngredient<AstralMonolithWall>(4).; L28 AddTile(TileID.WorkBenches).; L30 Register();; L32 CreateRecipe().; L33 AddIngredient<MonolithPlatform>(2).; L35 Register(); |
| Atlantis | Items/Weapons/Magic/Atlantis.cs | L33 Item.rare = ItemRarityID.Lime; |
| AuricBar | Items/Materials/AuricBar.cs | L46 Item.rare = ModContent.RarityType<BurnishedAuric>();; L93 CreateRecipe(5).; L94 AddIngredient<AuricOre>(50).; L95 AddIngredient<YharonSoulFragment>().; L96 AddTile(TileID.AdamantiteForge).; L97 Register(); |
| BlightedGel | Items/Materials/BlightedGel.cs | L24 Item.rare = ItemRarityID.Blue; |
| BloodOrb | Items/Materials/BloodOrb.cs | L24 Item.rare = ItemRarityID.Green; |
| Bloodstone | Items/Materials/Bloodstone.cs | L24 Item.rare = ModContent.RarityType<Turquoise>(); |
| CoreofCalamity | Items/Materials/CoreofCalamity.cs | L26 Item.rare = ItemRarityID.Yellow;; L35 CreateRecipe().; L36 AddIngredient<EssenceofSunlight>().; L37 AddIngredient<EssenceofHavoc>().; L38 AddIngredient<EssenceofEleum>().; L39 AddIngredient<AshesofCalamity>().; L40 AddIngredient(ItemID.Ectoplasm).; L41 AddTile(TileID.MythrilAnvil).; L42 Register(); |
| CorrodedFossil | Items/Materials/CorrodedFossil.cs | L21 Item.rare = ItemRarityID.Pink; |
| CosmicRainbow | Items/Weapons/Magic/CosmicRainbow.cs | L33 Item.rare = ItemRarityID.Purple;; L52 CreateRecipe().; L53 AddIngredient(ItemID.RainbowGun).; L54 AddIngredient(ItemID.LunarBar, 5).; L55 AddIngredient(ItemID.CrystalShard, 10).; L56 AddIngredient(ItemID.SoulofLight, 10).; L57 AddTile(TileID.LunarCraftingStation).; L58 Register(); |
| CosmiliteBar | Items/Materials/CosmiliteBar.cs | L25 Item.rare = ModContent.RarityType<CosmicPurple>(); |
