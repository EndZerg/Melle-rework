# Ingredient source scan 003
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Item declarations and recipes only; raw material sources may reside in NPC, world or tile logic. No inferred exact acquisition gate from rarity.

| Symbol | Path | Evidence |
|---|---|---|
| LivingShard | Items/Materials/LivingShard.cs | L21 Item.rare = ItemRarityID.Lime; |
| Lumenyl | Items/Materials/Lumenyl.cs | L21 Item.rare = ItemRarityID.Lime; |
| MeldBlob | Items/Materials/MeldBlob.cs | L23 Item.rare = ItemRarityID.Cyan; |
| MiracleMatter | Items/Materials/MiracleMatter.cs | L28 Item.rare = ModContent.RarityType<ExoticRainbow>();; L86 CreateRecipe().; L87 AddIngredient<AuricBar>(5).; L88 AddIngredient<ExoPrism>(5).; L89 AddIngredient<LifeAlloy>().; L90 AddIngredient<AscendantSpiritEssence>().; L91 AddIngredient(ItemID.FragmentSolar, 3).; L92 AddIngredient(ItemID.FragmentVortex, 3).; L93 AddIngredient(ItemID.FragmentNebula, 3).; L94 AddIngredient(ItemID.FragmentStardust, 3).; L95 AddIngredient<MeldBlob>(3).; L96 AddIngredient<CoreofCalamity>().; L97 AddTile<DraedonsForge>().; L98 Register(); |
| MysteriousCircuitry | Items/Materials/MysteriousCircuitry.cs | L21 Item.rare = ModContent.RarityType<DarkOrange>(); |
| Navystone | Items/Placeables/SunkenSea/Navystone.cs | L20 CreateRecipe().; L21 AddIngredient<NavystoneWall>(4).; L22 AddTile(TileID.WorkBenches).; L24 Register();; L26 CreateRecipe().; L27 AddIngredient<NavystonePlatform>(2).; L29 Register(); |
| Necroplasm | Items/Materials/Necroplasm.cs | L29 Item.rare = ItemRarityID.Purple; |
| NightmareFuel | Items/Materials/NightmareFuel.cs | L32 Item.rare = ModContent.RarityType<CosmicPurple>(); |
| OrnateShield | Items/Accessories/OrnateShield.cs | L26 Item.rare = ItemRarityID.Pink;; L39 CreateRecipe().; L40 AddIngredient<CryonicBar>(12).; L41 AddIngredient(ItemID.CrystalShard, 20).; L42 AddTile(TileID.MythrilAnvil).; L43 Register(); |
| PearlShard | Items/Materials/PearlShard.cs | L23 Item.rare = ItemRarityID.Green; |
| PerennialBar | Items/Materials/PerennialBar.cs | L22 Item.rare = ItemRarityID.Lime;; L26 CreateRecipe().; L27 AddIngredient<PerennialOre>(4).; L28 AddTile(TileID.AdamantiteForge).; L29 Register(); |
| PlagueCellCanister | Items/Materials/PlagueCellCanister.cs | L22 Item.rare = ItemRarityID.Yellow; |
| PurifiedGel | Items/Materials/PurifiedGel.cs | L22 Item.rare = ItemRarityID.LightRed; |
| ReaperTooth | Items/Materials/ReaperTooth.cs | L21 Item.rare = ModContent.RarityType<PureGreen>(); |
| RuinousSoul | Items/Materials/RuinousSoul.cs | L26 Item.rare = ModContent.RarityType<PureGreen>(); |
| ScorchedBone | Items/Placeables/Crags/ScorchedBone.cs | L24 CreateRecipe().; L25 AddIngredient<ScorchedBoneWall>(4).; L26 AddTile(TileID.WorkBenches).; L28 Register(); |
