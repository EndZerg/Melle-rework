# Stage 3 — shops, use gates and key material dependencies
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Pinned source observations; recipes and drops may have multiple paths, so do not equate any single route with a universal earliest acquisition gate. No design changes.

## NPCs/TownNPCs/SeaKing.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/TownNPCs/SeaKing.cs)
- L77: public override bool CanTownNPCSpawn(int numTownNPCs) => DownedBossSystem.downedCLAM && DownedBossSystem.downedDesertScourge;
- L204: .Add<AmidiasTrident>()

## NPCs/TownNPCs/Archmage.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/TownNPCs/Archmage.cs)
- L90: public override bool CanTownNPCSpawn(int numTownNPCs)
- L165: .Add<AbsoluteZero>(Condition.DownedEverscream, Condition.DownedSantaNK1, Condition.DownedIceQueen)

## NPCs/CalamityGlobalTownNPC.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/CalamityGlobalTownNPC.cs)
- L1385: .Add<LionHeart>(CalamityConditions.DownedPolterghast);

## Items/Weapons/Melee/Murasama.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Melee/Murasama.cs)
- L18: public bool IDUnlocked(Player player) => DownedBossSystem.downedDoG;
- L55: if (IDUnlocked(Main.LocalPlayer))
- L74: if (IDUnlocked(Main.LocalPlayer))
- L89: if (!IDUnlocked(Main.LocalPlayer))
- L99: return IDUnlocked(player);

## Items/Materials/AuricBar.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Materials/AuricBar.cs)
- L93: CreateRecipe(5).
- L94: AddIngredient<AuricOre>(50).
- L95: AddIngredient<YharonSoulFragment>().
- L96: AddTile(TileID.AdamantiteForge).

## Items/Materials/ShadowspecBar.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Materials/ShadowspecBar.cs)
- L52: CreateRecipe()
- L53: .AddIngredient<AuricBar>()
- L54: .AddIngredient<ExoPrism>()
- L55: .AddIngredient<AshesofAnnihilation>()
- L56: .AddTile<DraedonsForge>()

## Items/Materials/MiracleMatter.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Materials/MiracleMatter.cs)
- L86: CreateRecipe().
- L87: AddIngredient<AuricBar>(5).
- L88: AddIngredient<ExoPrism>(5).
- L89: AddIngredient<LifeAlloy>().
- L90: AddIngredient<AscendantSpiritEssence>().
- L91: AddIngredient(ItemID.FragmentSolar, 3).
- L92: AddIngredient(ItemID.FragmentVortex, 3).
- L93: AddIngredient(ItemID.FragmentNebula, 3).
- L94: AddIngredient(ItemID.FragmentStardust, 3).
- L95: AddIngredient<MeldBlob>(3).
- L96: AddIngredient<CoreofCalamity>().
- L97: AddTile<DraedonsForge>().

## Items/Placeables/Furniture/CraftingStations/DraedonsForge.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Placeables/Furniture/CraftingStations/DraedonsForge.cs)
- L26: CreateRecipe().
- L27: AddIngredient<CosmicAnvilItem>().
- L29: AddIngredient(ItemID.TinkerersWorkshop).
- L30: AddIngredient(ItemID.LunarCraftingStation).
- L31: AddIngredient<AuricBar>(15).
- L32: AddIngredient<ExoPrism>(12).
- L33: AddIngredient<AscendantSpiritEssence>(15).

## Items/Placeables/Furniture/CraftingStations/CosmicAnvilItem.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Placeables/Furniture/CraftingStations/CosmicAnvilItem.cs)
- L28: CreateRecipe().
- L30: AddIngredient<CosmiliteBar>(10).
- L31: AddIngredient(ItemID.LunarBar, 10).
- L32: AddIngredient<ExodiumCluster>(20).
- L33: AddTile(TileID.LunarCraftingStation).

## Items/Materials/AstralBar.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Materials/AstralBar.cs)
- L31: CreateRecipe().
- L32: AddIngredient<AstralOre>(2).
- L33: AddIngredient<StarblightSoot>(3).
- L34: AddTile(TileID.LunarCraftingStation).

## Items/Materials/UelibloomBar.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Materials/UelibloomBar.cs)
- L27: CreateRecipe().
- L28: AddIngredient<UelibloomOre>(4).
- L29: AddTile(TileID.AdamantiteForge).

## Items/Materials/LifeAlloy.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Materials/LifeAlloy.cs)
- L27: CreateRecipe().
- L28: AddIngredient<CryonicBar>().
- L29: AddIngredient<PerennialBar>().
- L30: AddIngredient<ScoriaBar>().
- L31: AddTile(TileID.MythrilAnvil).

## CustomRecipes/ArsenalTierGatedRecipe.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/CustomRecipes/ArsenalTierGatedRecipe.cs)
- L8: public static LocalizedText ConstructRecipeCondition(int tier, out Func<bool> condition)
- L18: 1 => RecipeUnlockHandler.HasUnlockedT1ArsenalRecipes,
- L19: 2 => RecipeUnlockHandler.HasUnlockedT2ArsenalRecipes,
- L20: 3 => RecipeUnlockHandler.HasUnlockedT3ArsenalRecipes,
- L21: 4 => RecipeUnlockHandler.HasUnlockedT4ArsenalRecipes,
- L22: 5 => RecipeUnlockHandler.HasUnlockedT5ArsenalRecipes,

## NPCs/Yharon/Yharon.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Yharon/Yharon.cs)
- L2991: normalOnly.Add(DropHelper.PerPlayer(ModContent.ItemType<YharonSoulFragment>(), 1, 35, 40));

## NPCs/DevourerofGods/DevourerofGodsHead.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/DevourerofGods/DevourerofGodsHead.cs)
- L2618: normalOnly.Add(DropHelper.PerPlayer(ModContent.ItemType<CosmiliteBar>(), 1, 65, 80));

## NPCs/ExoMechs/Draedon.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/ExoMechs/Draedon.cs)
No selected symbol extracted.

## Conclusions
- 5.21 Amidias' Trident: Sea King shop; spawn requires Giant Clam and Desert Scourge defeated (SeaKing.cs L77, L204).
- 6.6 Absolute Zero: Archmage shop; Cryogen spawn condition plus Everscream, Santa-NK1 and Ice Queen conditions (Archmage.cs L90–95, L165).
- 7.30 Lion Heart: Cyborg shop, Polterghast defeated (CalamityGlobalTownNPC.cs L1385).
- 7.21 Murasama: placed in lab chest (ACQUISITION-SCAN-003); use explicitly requires downedDoG and no existing owned attack projectile (Murasama.cs L18, L95–100). Do not gate acquisition itself or introduce new unlock rules.
- Five Arsenal recipe condition calls map to world recipe-unlock flags. Preserve native schematic progression, not just material or crafting-station checks.
- Cosmic Anvil requires Lunar Bar, Exodium Cluster and Cosmilite Bar; Auric Bar requires YharonSoulFragment; Draedon's Forge requires Auric Bar and Exo Prism. Shadowspec Bar requires Auric Bar, Exo Prism and Ashes of Annihilation; do not assume Exo Mechs OR Supreme Calamitas alone unlocks Shadowspec crafting. These are native ingredient dependencies, not new requirements.
