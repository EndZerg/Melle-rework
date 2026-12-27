# Material and mining gate review
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Selected ore/tile and boss-bag sources; local conditions only. Multiple sources and mining alternatives can exist; exact earliest gates remain conditional. No gameplay changes.

## Tiles/Ores/AerialiteOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/AerialiteOre.cs)
- L12: public class AerialiteOre : ModTile
- L21: GlowTexture = ModContent.Request<Texture2D>("CalamityMod/Tiles/Ores/AerialiteOre", AssetRequestMode.ImmediateLoad).Value;
- L42: MinPick = 65;

## Tiles/Ores/AerialiteOreDisenchanted.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/AerialiteOreDisenchanted.cs)
- L9: public class AerialiteOreDisenchanted : ModTile
- L23: CalamityUtils.SetMerge(Type, ModContent.TileType<AerialiteOre>());
- L35: MinPick = 110;
- L54: public override bool CanExplode(int i, int j)

## Tiles/Ores/AstralOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/AstralOre.cs)
- L12: public class AstralOre : ModTile
- L30: MinPick = 210;
- L73: public override bool CanKillTile(int i, int j, ref bool blockDamaged)
- L75: return DownedBossSystem.downedAstrumDeus;
- L78: public override bool CanExplode(int i, int j)

## Tiles/Ores/AuricOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/AuricOre.cs)
- L33: MinPick = 250;
- L40: public override bool CanExplode(int i, int j)

## Tiles/Ores/CryonicOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/CryonicOre.cs)
- L25: MinPick = 180;
- L30: public override bool CanExplode(int i, int j) => false;

## Tiles/Ores/InfernalSuevite.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/InfernalSuevite.cs)
- L29: MinPick = 150;
- L38: public override bool CanExplode(int i, int j)

## Tiles/Ores/PerennialOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/PerennialOre.cs)
- L31: MinPick = 200;
- L40: public override bool CanExplode(int i, int j)

## Tiles/Ores/ScoriaOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/ScoriaOre.cs)
- L12: public class ScoriaOre : GlowMaskTile
- L29: MinPick = 210;
- L74: public override bool CanExplode(int i, int j)

## Tiles/Ores/UelibloomOre.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Ores/UelibloomOre.cs)
- L8: public class UelibloomOre : ModTile
- L24: MinPick = 225;
- L34: public override bool CanExplode(int i, int j)

## Tiles/Abyss/LumenylCrystals.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Tiles/Abyss/LumenylCrystals.cs)
- L9: public class LumenylCrystals : ModTile
- L18: AddMapEntry(new Color(0, 150, 200), CalamityUtils.GetItemName<Lumenyl>());

## Items/TreasureBags/DraedonBag.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/TreasureBags/DraedonBag.cs)
- L69: itemLoot.Add(ModContent.ItemType<ExoPrism>(), 1, 30, 40);
- L72: var ares = itemLoot.DefineConditionalDropSet(() => DownedBossSystem.downedAres);
- L78: var thanatos = itemLoot.DefineConditionalDropSet(() => DownedBossSystem.downedThanatos);
- L84: var artemisAndApollo = itemLoot.DefineConditionalDropSet(() => DownedBossSystem.downedArtemisAndApollo);

## Items/TreasureBags/CalamitasCoffer.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/TreasureBags/CalamitasCoffer.cs)
- L63: itemLoot.Add(ModContent.ItemType<AshesofAnnihilation>(), 1, 30, 40);

## Items/TreasureBags/PolterghastBag.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/TreasureBags/PolterghastBag.cs)
- L68: itemLoot.Add(ModContent.ItemType<RuinousSoul>(), 1, 25, 30);

## Items/TreasureBags/ProvidenceBag.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/TreasureBags/ProvidenceBag.cs)
- L62: itemLoot.Add(ModContent.ItemType<DivineGeode>(), 1, 60, 70);

## Items/TreasureBags/AstrumDeusBag.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/TreasureBags/AstrumDeusBag.cs)
No selected declaration.

## Items/Weapons/Magic/Atlantis.cs
[Source](https://github.com/CalamityTeam/CalamityModPublic/blob/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Weapons/Magic/Atlantis.cs)
No selected declaration.