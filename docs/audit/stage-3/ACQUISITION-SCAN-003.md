# Stage 3 — acquisition source scan 003
Reference 1a8cebd27ec5615316b78f71973446b5528d2b78. Explicit type references with local context; confirm actual loot/drop/chest conditions, not every reference is a drop. Absence of match is not absence of acquisition. No changes.

Scanned:
- NPCs/TownNPCs/SeaKing.cs
- NPCs/TownNPCs/Archmage.cs
- NPCs/Abyss/Viperfish.cs
- World/Abyss.cs
- World/DraedonStructures.cs
- NPCs/NormalNPCs/CloudElemental.cs
- NPCs/NormalNPCs/EarthElemental.cs
- NPCs/Astral/Mantis.cs
- NPCs/Astral/Atlas.cs
- NPCs/AcidRain/SulphurousSkater.cs
- NPCs/Crags/RenegadeWarlock.cs
- NPCs/NormalNPCs/MantisShrimp.cs
- NPCs/Abyss/EidolonWyrmHead.cs
- NPCs/AcidRain/NuclearTerror.cs
- NPCs/SupremeCalamitas/SupremeCalamitas.cs
- Items/Weapons/Melee/Murasama.cs

| Design ID | Weapon | Source | Line | Context |
|---|---|---|---:|---|
| 5.23 | Depth Crusher | NPCs/Abyss/Viperfish.cs | 157 | { var postLevi = npcLoot.DefineConditionalDropSet(DropHelper.PostLevi()); postLevi.Add(DropHelper.NormalVsExpertQuantity(ModContent.ItemType<DepthCells>(), 2, 1, 2, 2, 3)); npcLoot.Add(ItemDropRule.NormalvsExpert(ModContent.ItemType<DepthCrusher>(), 10, 6)); }  |
| 5.32 | Ball O' Fugu | World/Abyss.cs | 1087 | itemChoice = ModContent.ItemType<AnechoicPlating>(); break; //defense acc case 5: itemChoice = ModContent.ItemType<BallOFugu>(); break; //melee case 6: |
| 7.21 | Murasama | World/DraedonStructures.cs | 243 | if (!hasPlacedMurasama) { contents.Insert(0, new ChestItem(ModContent.ItemType<DraedonsLogHell>(), 1)); contents.Insert(1, new ChestItem(ModContent.ItemType<Murasama>(), 1)); contents.Insert(2, new ChestItem(ModContent.ItemType<EncryptedSchematicHell>(), 1)); } |
| 6.19 | Storm Saber | NPCs/NormalNPCs/CloudElemental.cs | 481 | { npcLoot.Add(DropHelper.NormalVsExpertQuantity(ModContent.ItemType<EssenceofSunlight>(), 1, 8, 10, 10, 12)); npcLoot.Add(ModContent.ItemType<EyeoftheStorm>(), 3); npcLoot.Add(ModContent.ItemType<StormSaber>(), 5); } } |
| 6.25 | Earthen Pike | NPCs/NormalNPCs/EarthElemental.cs | 107 | { var weapons = new int[] { ModContent.ItemType<EarthenPike>(), ModContent.ItemType<SlagMagnum>(), }; |
| 6.35 | Astral Scythe | NPCs/Astral/Mantis.cs | 247 | public override void ModifyNPCLoot(NPCLoot npcLoot) { npcLoot.Add(DropHelper.NormalVsExpertQuantity(ModContent.ItemType<StarblightSoot>(), 1, 1, 2, 1, 3)); npcLoot.AddIf(() => DownedBossSystem.downedAstrumAureus, ModContent.ItemType<AstralScythe>(), 10); } } |
| 6.47 | Titan Arm | NPCs/Astral/Atlas.cs | 654 | { npcLoot.Add(ModContent.ItemType<TitanHeart>()); npcLoot.Add(DropHelper.NormalVsExpertQuantity(ModContent.ItemType<StarblightSoot>(), 1, 6, 8, 7, 9)); npcLoot.AddIf(() => DownedBossSystem.downedAstrumAureus, ModContent.ItemType<TitanArm>(), 10); } } |
| 6.53 | Sulphurous Grabber | NPCs/AcidRain/SulphurousSkater.cs | 254 |  public override void ModifyNPCLoot(NPCLoot npcLoot) { npcLoot.Add(ModContent.ItemType<SulphurousGrabber>(), 20); LeadingConditionRule postPolter = npcLoot.DefineConditionalDropSet(() => DownedBossSystem.downedPolterghast); postPolter.Add(ModContent.ItemType<CorrodedFossil>(), 15, 1, 3, !DownedBossSystem.downedPolterghast); |
| 6.71 | Hellkite | NPCs/Crags/RenegadeWarlock.cs | 99 | { npcLoot.Add(ModContent.ItemType<EssenceofHavoc>(), 2);  npcLoot.AddIf(() => (NPC.downedPlantBoss), ModContent.ItemType<Hellkite>(), 8);  LeadingConditionRule postProv = npcLoot.DefineConditionalDropSet(DropHelper.PostProv()); |
| 6.72 | Mantis Claws | NPCs/NormalNPCs/MantisShrimp.cs | 127 |  public override void ModifyNPCLoot(NPCLoot npcLoot) { npcLoot.AddIf(() => NPC.downedPlantBoss, ModContent.ItemType<MantisClaws>(), 5); npcLoot.Add(ItemDropRule.NormalvsExpert(ItemID.ArmorPolish, 100, 50)); } |
| 7.39 | Grand Dad | NPCs/Abyss/EidolonWyrmHead.cs | 470 | aewMinionCondition.Add(postPolter); postPolter.Add(ModContent.ItemType<EidolicWail>(), 3); postPolter.Add(ModContent.ItemType<EidolonStaff>(), 3); postPolter.Add(ModContent.ItemType<GrandDad>(), 3);  // Post-Leviathan: 6-8 Lumenyl (8-11 on Expert) |
| 7.58 | Phosphorescent Gauntlet | NPCs/AcidRain/NuclearTerror.cs | 633 | public override void ModifyNPCLoot(NPCLoot npcLoot) { npcLoot.Add(ModContent.ItemType<GammaHeart>(), 3); npcLoot.Add(ModContent.ItemType<PhosphorescentGauntlet>(), 3); npcLoot.Add(ModContent.ItemType<NuclearTerrorTrophy>(), 10); npcLoot.DefineConditionalDropSet(DropHelper.RevAndMaster).Add(ModContent.ItemType<NuclearTerrorRelic>()); |
| 8.4 | Violence | NPCs/SupremeCalamitas/SupremeCalamitas.cs | 3475 | // Weapons int[] weapons = new int[] { ModContent.ItemType<Violence>(), ModContent.ItemType<Condemnation>(), ModContent.ItemType<Heresy>(), |
| 8.5 | Gael's Greatsword | NPCs/SupremeCalamitas/SupremeCalamitas.cs | 3505 |  // One of the only Death-exclusive drops in the mod, as requested by Leviathan: Levi pet and Gael's Greatsword npcLoot.AddIf(() => CalamityWorld.death, ModContent.ItemType<Levi>()); npcLoot.AddIf(() => CalamityWorld.death, ModContent.ItemType<GaelsGreatsword>());  npcLoot.Add(ModContent.ItemType<SupremeCalamitasTrophy>(), 10); |