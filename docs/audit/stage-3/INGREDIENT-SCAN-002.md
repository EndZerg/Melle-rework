# Ingredient source scan 002
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Item declarations and recipes only; raw material sources may reside in NPC, world or tile logic. No inferred exact acquisition gate from rarity.

| Symbol | Path | Evidence |
|---|---|---|
| CryonicBar | Items/Materials/CryonicBar.cs | L28 Item.rare = ItemRarityID.Pink;; L50 CreateRecipe().; L51 AddIngredient<CryonicOre>(4).; L52 AddTile(TileID.AdamantiteForge).; L53 Register(); |
| DarkPlasma | Items/Materials/DarkPlasma.cs | L27 Item.rare = ModContent.RarityType<Turquoise>(); |
| DarksunFragment | Items/Materials/DarksunFragment.cs | L32 Item.rare = ModContent.RarityType<CosmicPurple>(); |
| DepthCells | Items/Materials/DepthCells.cs | L21 Item.rare = ItemRarityID.Lime; |
| DivineGeode | Items/Materials/DivineGeode.cs | L23 Item.rare = ModContent.RarityType<Turquoise>(); |
| Driftwood | Items/Placeables/FurnitureDriftwood/Driftwood.cs | L24 CreateRecipe().; L25 AddIngredient<DriftwoodPlatform>(2).; L27 Register();; L28 CreateRecipe().; L29 AddIngredient<Walls.DriftwoodWall>(4).; L30 AddTile(TileID.WorkBenches).; L32 Register(); |
| DubiousPlating | Items/Materials/DubiousPlating.cs | L21 Item.rare = ModContent.RarityType<DarkOrange>(); |
| EffulgentFeather | Items/Materials/EffulgentFeather.cs | L25 Item.rare = ItemRarityID.Purple; |
| EndothermicEnergy | Items/Materials/EndothermicEnergy.cs | L32 Item.rare = ModContent.RarityType<CosmicPurple>(); |
| EssenceofEleum | Items/Materials/EssenceofEleum.cs | L27 Item.rare = ItemRarityID.LightRed; |
| EssenceofHavoc | Items/Materials/EssenceofHavoc.cs | L28 Item.rare = ItemRarityID.LightRed; |
| EssenceofSunlight | Items/Materials/EssenceofSunlight.cs | L28 Item.rare = ItemRarityID.LightRed; |
| ExodiumCluster | Items/Placeables/Ores/ExodiumCluster.cs | L22 Item.rare = ItemRarityID.Red; |
| GrandScale | Items/Materials/GrandScale.cs | L21 Item.rare = ItemRarityID.Lime; |
| InfectedArmorPlating | Items/Materials/InfectedArmorPlating.cs | L21 Item.rare = ItemRarityID.Yellow; |
| LifeAlloy | Items/Materials/LifeAlloy.cs | L23 Item.rare = ItemRarityID.Yellow;; L27 CreateRecipe().; L28 AddIngredient<CryonicBar>().; L29 AddIngredient<PerennialBar>().; L30 AddIngredient<ScoriaBar>().; L31 AddTile(TileID.MythrilAnvil).; L32 Register(); |
