# Stage 3 — acquisition source scan 001
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Explicit type references with local context; confirm actual loot/drop/chest conditions, not every reference is a drop. Absence of match is not absence of acquisition. No changes.

Scanned:
- NPCs/CalamityGlobalNPCLoot.cs
- Items/CalamityGlobalItemLoot.cs
- Items/TreasureBags/AquaticScourgeBag.cs
- Items/TreasureBags/AstrumAureusBag.cs
- Items/TreasureBags/AstrumDeusBag.cs
- Items/TreasureBags/BrimstoneElementalBag.cs
- Items/TreasureBags/CalamitasCloneBag.cs
- Items/TreasureBags/CalamitasCoffer.cs
- Items/TreasureBags/CeaselessVoidBag.cs
- Items/TreasureBags/CrabulonBag.cs
- Items/TreasureBags/CryogenBag.cs
- Items/TreasureBags/DesertScourgeBag.cs
- Items/TreasureBags/DevourerofGodsBag.cs
- Items/TreasureBags/DraedonBag.cs
- Items/TreasureBags/DragonfollyBag.cs
- Items/TreasureBags/HiveMindBag.cs

| Design ID | Weapon | Source | Line | Context |
|---|---|---|---:|---|
| 5.2 | Burnt Sienna | NPCs/CalamityGlobalNPCLoot.cs | 245 | // Burnt Sienna @ 4% Normal, 6.67% Expert+ case NPCID.TombCrawlerHead: npcLoot.Add(ItemDropRule.NormalvsExpert(ModContent.ItemType<BurntSienna>(), 25, 15)); break; |
| 5.3 | Teardrop Cleaver | NPCs/CalamityGlobalNPCLoot.cs | 1107 |  // Would be in the bag otherwise npcLoot.AddNormalOnly(ModContent.ItemType<TeardropCleaver>(), DropHelper.NormalWeaponDropRateFraction); npcLoot.AddNormalOnly(ModContent.ItemType<DeathstareRod>(), DropHelper.NormalWeaponDropRateFraction); |
| 5.6 | Bladecrest Oathsword | NPCs/CalamityGlobalNPCLoot.cs | 616 | case NPCID.Demon: case NPCID.VoodooDemon: npcLoot.AddIf((info) => !NPC.downedBoss2, ModContent.ItemType<BladecrestOathsword>(), 50); npcLoot.AddIf((info) => NPC.downedBoss2, ModContent.ItemType<BladecrestOathsword>(), 15); |
| 5.6 | Bladecrest Oathsword | NPCs/CalamityGlobalNPCLoot.cs | 617 | case NPCID.VoodooDemon: npcLoot.AddIf((info) => !NPC.downedBoss2, ModContent.ItemType<BladecrestOathsword>(), 50); npcLoot.AddIf((info) => NPC.downedBoss2, ModContent.ItemType<BladecrestOathsword>(), 15); npcLoot.ChangeDropRate(ItemID.DemonScythe, 1, 20); |
| 5.7 | Old Lord Claymore | NPCs/CalamityGlobalNPCLoot.cs | 624 | // Old Lord Oathsword @ 4% Normal, 12.5% after defeating EoW/BoC case NPCID.BoneSerpentHead: npcLoot.AddIf((info) => !NPC.downedBoss2, ModContent.ItemType<OldLordClaymore>(), 25); npcLoot.AddIf((info) => NPC.downedBoss2, ModContent.ItemType<OldLordClaymore>(), 8); |
| 5.7 | Old Lord Claymore | NPCs/CalamityGlobalNPCLoot.cs | 625 | case NPCID.BoneSerpentHead: npcLoot.AddIf((info) => !NPC.downedBoss2, ModContent.ItemType<OldLordClaymore>(), 25); npcLoot.AddIf((info) => NPC.downedBoss2, ModContent.ItemType<OldLordClaymore>(), 8); break; |
| 6.17 | Aegis Blade | NPCs/CalamityGlobalNPCLoot.cs | 1578 | // Would be in the bag otherwise normalOnly.Add(ModContent.ItemType<EssenceofSunlight>(), 1, 8, 10); normalOnly.Add(ModContent.ItemType<AegisBlade>(), 10); npcLoot.AddNormalOnly(ModContent.ItemType<ThankYouPainting>(), ThankYouPainting.DropInt); |
| 6.56 | Briny Baron | NPCs/CalamityGlobalNPCLoot.cs | 1673 |  // Would be in the bag otherwise npcLoot.AddNormalOnly(ModContent.ItemType<BrinyBaron>(), 10); npcLoot.AddNormalOnly(ModContent.ItemType<ThankYouPainting>(), ThankYouPainting.DropInt); |
| 6.57 | Carnage | NPCs/CalamityGlobalNPCLoot.cs | 1297 | { ItemID.BreakerBlade, ModContent.ItemType<Carnage>(), ItemID.ClockworkAssaultRifle, |
| 6.58 | Celestial Claymore | NPCs/CalamityGlobalNPCLoot.cs | 482 | // Celestial Claymore @ 14.29% Normal, 25% Expert+ case NPCID.BigMimicCorruption: npcLoot.Add(ItemDropRule.NormalvsExpert(ModContent.ItemType<CelestialClaymore>(), 7, 4)); npcLoot.Add(ItemID.CorruptionKey, 10); |
| 6.58 | Celestial Claymore | NPCs/CalamityGlobalNPCLoot.cs | 490 | // Crimson Key @ 10% case NPCID.BigMimicCrimson: npcLoot.Add(ItemDropRule.NormalvsExpert(ModContent.ItemType<CelestialClaymore>(), 7, 4)); npcLoot.Add(ItemID.CrimsonKey, 10); |
| 6.58 | Celestial Claymore | NPCs/CalamityGlobalNPCLoot.cs | 498 | // Hallowed Key @ 10% case NPCID.BigMimicHallow: npcLoot.Add(ItemDropRule.NormalvsExpert(ModContent.ItemType<CelestialClaymore>(), 7, 4)); npcLoot.Add(ItemID.HallowedKey, 10); |
| 6.58 | Celestial Claymore | NPCs/CalamityGlobalNPCLoot.cs | 520 | // Celestial Claymore @ 14.29% Normal, 25% Expert+ case NPCID.BigMimicJungle: npcLoot.Add(ItemDropRule.NormalvsExpert(ModContent.ItemType<CelestialClaymore>(), 7, 4)); break; |
| 5.3 | Teardrop Cleaver | Items/CalamityGlobalItemLoot.cs | 44 | case ItemID.EyeOfCthulhuBossBag: loot.Add(ModContent.ItemType<DeathstareRod>(), DropHelper.BagWeaponDropRateFraction); // 33% Deathstare Rod loot.Add(ModContent.ItemType<TeardropCleaver>(), DropHelper.BagWeaponDropRateFraction); // 33% Teardrop Cleaver loot.AddRevBagAccessories(); |
| 6.17 | Aegis Blade | Items/CalamityGlobalItemLoot.cs | 193 | }; loot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, golemItems)); loot.Add(ModContent.ItemType<AegisBlade>(), 10); // 10% Aegis Blade loot.Add(ModContent.ItemType<EssenceofSunlight>(), 1, 10, 12); // 100% 10-12 Essence of Sunlight |
| 6.56 | Briny Baron | Items/CalamityGlobalItemLoot.cs | 224 | }; loot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, dukeItems)); loot.Add(ModContent.ItemType<BrinyBaron>(), 10); // 10% Briny Baron loot.AddRevBagAccessories(); |
| 6.57 | Carnage | Items/CalamityGlobalItemLoot.cs | 109 | { ItemID.BreakerBlade, ModContent.ItemType<Carnage>(), ItemID.ClockworkAssaultRifle, |
| 6.73 | Submarine Shocker | Items/TreasureBags/AquaticScourgeBag.cs | 66 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<SubmarineShocker>(), ModContent.ItemType<Barinautical>(), |
| 6.30 | Nebulash | Items/TreasureBags/AstrumAureusBag.cs | 73 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Nebulash>(), ModContent.ItemType<AuroraBlazer>(), |
| 6.48 | The Microwave | Items/TreasureBags/AstrumDeusBag.cs | 72 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<TheMicrowave>(), ModContent.ItemType<StarSputter>(), |
| 6.24 | Brimlance | Items/TreasureBags/BrimstoneElementalBag.cs | 68 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Brimlance>(), ModContent.ItemType<SeethingDischarge>(), |
| 6.49 | Oblivion | Items/TreasureBags/CalamitasCloneBag.cs | 67 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Oblivion>(), ModContent.ItemType<Animosity>(), |
| 8.4 | Violence | Items/TreasureBags/CalamitasCoffer.cs | 68 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Violence>(), ModContent.ItemType<Condemnation>(), |
| 7.37 | Mirror Blade | Items/TreasureBags/CeaselessVoidBag.cs | 63 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<MirrorBlade>(), ModContent.ItemType<VoidConcentrationStaff>() |
| 5.4 | Mycelial Claws | Items/TreasureBags/CrabulonBag.cs | 69 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<MycelialClaws>(), ModContent.ItemType<Fungicide>(), |
| 6.55 | Avalanche | Items/TreasureBags/CryogenBag.cs | 67 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<Avalanche>(), ModContent.ItemType<Icebreaker>(), |
| 5.9 | Sahara Slicers | Items/TreasureBags/DesertScourgeBag.cs | 70 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<SaharaSlicers>(), ModContent.ItemType<Barinade>(), |
| 7.38 | Maw of Infinity (formerly Excelsus, verify alias) | Items/TreasureBags/DevourerofGodsBag.cs | 79 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<MawOfInfinity>(), ModContent.ItemType<TheObliterator>(), |
| 7.44 | The Obliterator | Items/TreasureBags/DevourerofGodsBag.cs | 80 | { ModContent.ItemType<MawOfInfinity>(), ModContent.ItemType<TheObliterator>(), ModContent.ItemType<ThreadOfEradication>(), |
| 7.46 | Cosmic Discharge | Items/TreasureBags/DevourerofGodsBag.cs | 86 | ModContent.ItemType<DimensionTearingDisk>() })); itemLoot.Add(ModContent.ItemType<CosmicDischarge>(), 10);  |
| 8.2 | Photon Ripper | Items/TreasureBags/DraedonBag.cs | 73 | // Boss-specific items var ares = itemLoot.DefineConditionalDropSet(() => DownedBossSystem.downedAres); ares.Add(ModContent.ItemType<PhotonRipper>()); ares.Add(ModContent.ItemType<TheJailor>()); |
| 8.3 | Spine of Thanatos | Items/TreasureBags/DraedonBag.cs | 79 |  var thanatos = itemLoot.DefineConditionalDropSet(() => DownedBossSystem.downedThanatos); thanatos.Add(ModContent.ItemType<SpineOfThanatos>()); thanatos.Add(ModContent.ItemType<RefractionRotor>()); |
| 7.20 | Gilded Proboscis | Items/TreasureBags/DragonfollyBag.cs | 68 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new int[] { ModContent.ItemType<GildedProboscis>(), ModContent.ItemType<GoldenEagle>(), |
| 5.15 | Perfect Dark | Items/TreasureBags/HiveMindBag.cs | 70 | itemLoot.Add(DropHelper.CalamityStyle(DropHelper.BagWeaponDropRateFraction, new WeightedItemStack[] { ModContent.ItemType<PerfectDark>(), ModContent.ItemType<Shadethrower>(), |