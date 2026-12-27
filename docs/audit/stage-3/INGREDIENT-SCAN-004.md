# Ingredient source scan 004
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Item declarations and recipes only; raw material sources may reside in NPC, world or tile logic. No inferred exact acquisition gate from rarity.

| Symbol | Path | Evidence |
|---|---|---|
| ScoriaBar | Items/Materials/ScoriaBar.cs | L29 Item.rare = ItemRarityID.Yellow;; L51 CreateRecipe().; L52 AddIngredient<ScoriaOre>(4).; L53 AddTile(TileID.AdamantiteForge).; L54 Register(); |
| SeaPrism | Items/Placeables/SunkenSea/SeaPrism.cs | L19 Item.rare = ItemRarityID.Green;; L24 CreateRecipe().; L25 AddIngredient<PrismShard>(5).; L26 AddTile(TileID.Anvils).; L27 Register(); |
| SeaRemains | Items/Materials/SeaRemains.cs | L23 Item.rare = ItemRarityID.Green;; L27 CreateRecipe().; L28 AddIngredient<PearlShard>(2).; L29 AddIngredient(ItemID.Coral, 2).; L30 AddIngredient(ItemID.Starfish, 2).; L31 AddIngredient(ItemID.Seashell, 2).; L32 AddTile(TileID.Furnaces).; L33 Register(); |
| ShadowspecBar | Items/Materials/ShadowspecBar.cs | L29 Item.rare = ModContent.RarityType<HotPink>();; L52 CreateRecipe(); L53 .AddIngredient<AuricBar>(); L54 .AddIngredient<ExoPrism>(); L55 .AddIngredient<AshesofAnnihilation>(); L56 .AddTile<DraedonsForge>(); L57 .Register(); |
| StarblightSoot | Items/Materials/StarblightSoot.cs | L22 Item.rare = ItemRarityID.LightRed; |
| SulphuricScale | Items/Materials/SulphuricScale.cs | L22 Item.rare = ItemRarityID.Green; |
| TwistingNether | Items/Materials/TwistingNether.cs | L25 Item.rare = ModContent.RarityType<Turquoise>(); |
| UelibloomBar | Items/Materials/UelibloomBar.cs | L23 Item.rare = ModContent.RarityType<Turquoise>();; L27 CreateRecipe().; L28 AddIngredient<UelibloomOre>(4).; L29 AddTile(TileID.AdamantiteForge).; L30 Register(); |
| UnholyCore | Items/Materials/UnholyCore.cs | L23 Item.rare = ItemRarityID.Pink;; L27 CreateRecipe().; L28 AddIngredient<InfernalSuevite>(3).; L29 AddIngredient(ItemID.Hellstone, 2).; L30 AddTile(TileID.Hellforge).; L31 Register(); |
| UnholyEssence | Items/Materials/UnholyEssence.cs | L26 Item.rare = ItemRarityID.Purple; |
| Voidstone | Items/Placeables/Abyss/Voidstone.cs | L19 CreateRecipe().; L20 AddIngredient<VoidstoneWall>(4).; L21 AddTile(TileID.WorkBenches).; L23 Register(); |
| WulfrumMetalScrap | Items/Materials/WulfrumMetalScrap.cs | L34 Item.rare = ItemRarityID.Blue;; L101 CreateRecipe().; L102 AddIngredient<WulfrumPlatform>(2).; L104 Register(); |
| YharonSoulFragment | Items/Materials/YharonSoulFragment.cs | L32 Item.rare = ModContent.RarityType<BurnishedAuric>(); |
