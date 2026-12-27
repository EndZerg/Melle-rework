# Stage 3 — acquisition source scan 002
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Explicit type references with local context; confirm actual loot/drop/chest conditions, not every reference is a drop. Absence of match is not absence of acquisition. No changes.

Scanned:
- Items/TreasureBags/LeviathanBag.cs
- Items/TreasureBags/OldDukeBag.cs
- Items/TreasureBags/PerforatorBag.cs
- Items/TreasureBags/PlaguebringerGoliathBag.cs
- Items/TreasureBags/PolterghastBag.cs
- Items/TreasureBags/ProvidenceBag.cs
- Items/TreasureBags/RavagerBag.cs
- Items/TreasureBags/SignusBag.cs
- Items/TreasureBags/SlimeGodBag.cs
- Items/TreasureBags/StormWeaverBag.cs
- Items/TreasureBags/YharonBag.cs
- Items/TreasureBags/MiscGrabBags/AbyssalTreasure.cs
- Items/TreasureBags/MiscGrabBags/SulphuricTreasure.cs
- NPCs/SunkenSea/GiantClam.cs
- NPCs/Abyss/Bloatfish.cs
- World/AstralChestGeneration.cs

| Design ID | Weapon | Source | Line | Context |
|---|---|---|---:|---|
| 6.64 | Greentide | Items/TreasureBags/LeviathanBag.cs | 67 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Greentide>(), ModContent.ItemType<Leviatitan>(), |
| 7.52 | Insidious Impaler | Items/TreasureBags/OldDukeBag.cs | 67 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<InsidiousImpaler>(), ModContent.ItemType<FetidEmesis>(), |
| 5.13 | Aorta | Items/TreasureBags/PerforatorBag.cs | 70 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new WeightedItemStack[] { ModContent.ItemType<Aorta>(), ModContent.ItemType<SausageMaker>(), |
| 5.16 | Vein Burster | Items/TreasureBags/PerforatorBag.cs | 72 | ModContent.ItemType<Aorta>(), ModContent.ItemType<SausageMaker>(), ModContent.ItemType<VeinBurster>(), ModContent.ItemType<Eviscerator>(), |
| 5.22 | Sausage Maker | Items/TreasureBags/PerforatorBag.cs | 71 | { ModContent.ItemType<Aorta>(), ModContent.ItemType<SausageMaker>(), ModContent.ItemType<VeinBurster>(), |
| 6.69 | Virulence | Items/TreasureBags/PlaguebringerGoliathBag.cs | 69 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Virulence>(), ModContent.ItemType<Malevolence>(), |
| 7.12 | Terror Blade | Items/TreasureBags/PolterghastBag.cs | 75 | { ModContent.ItemType<BansheeHook>(), ModContent.ItemType<TerrorBlade>(), ModContent.ItemType<DaemonsFlame>(), |
| 7.29 | Banshee Hook | Items/TreasureBags/PolterghastBag.cs | 74 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<BansheeHook>(), ModContent.ItemType<TerrorBlade>(), |
| 7.16 | Holy Collider | Items/TreasureBags/ProvidenceBag.cs | 67 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<HolyCollider>(), ModContent.ItemType<BurningRevelation>(), |
| 7.42 | Burning Revelation | Items/TreasureBags/ProvidenceBag.cs | 68 | { ModContent.ItemType<HolyCollider>(), ModContent.ItemType<BurningRevelation>(), ModContent.ItemType<BlissfulBombardier>(), |
| 6.68 | Ultimus Cleaver | Items/TreasureBags/RavagerBag.cs | 69 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<UltimusCleaver>(), ModContent.ItemType<RealmRavager>(), |
| 7.41 | Skytide Dragoon | Items/TreasureBags/StormWeaverBag.cs | 65 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<SkytideDragoon>(), ModContent.ItemType<TheStorm>(), |
| 7.28 | Dragon Rage | Items/TreasureBags/YharonBag.cs | 69 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<DragonRage>(), ModContent.ItemType<TheBurningSky>(), |
| 7.55 | The Burning Sky | Items/TreasureBags/YharonBag.cs | 70 | { ModContent.ItemType<DragonRage>(), ModContent.ItemType<TheBurningSky>(), ModContent.ItemType<ChickenCannon>(), |
| 6.18 | Clam Crusher | NPCs/SunkenSea/GiantClam.cs | 548 | int[] weapons = new int[] { ModContent.ItemType<ClamCrusher>(), ModContent.ItemType<ClamorRifle>(), |