# Independent technical audit — Stage 3
Date: 2026-12-27. Calamity reference 2.2.2, commit [1a8cebd](https://github.com/CalamityTeam/CalamityModPublic/commit/1a8cebd27ec5615316b78f71973446b5528d2b78). Exact installed target and modified Koishi Visual Bugfix 1.5.1.1 remain unavailable. Documentation only; no Codex, implementation, gameplay code, asset, approved mechanic or test-result changes.

## Verified static coverage
- 176/176 approved item source files re-read: 120 with recipe-related declarations; 56 with no extracted local recipe declarations. All 56 have at least one identified native acquisition route from pinned NPC loot, boss bags, shop or world generation sources.
- 176/176 rows in [progression matrix](PROGRESSION-MATRIX.md), readback confirmed 176 distinct IDs. No direct generic ingredient reference from approved weapon to later approved chapter. Not proof of actual complete progression.
- 110 distinct generic mod ingredient symbols extracted: 49 in approved weapon catalog, 61 external. All 61 external identities mapped and item files inspected; readback confirmed. Full upstream mining, spawn, alternative recipe/loot and vanilla prerequisite closure still open.
- Inherited item bases: 15 CustomUseProjItem, 6 BaseSwordHoldoutItem, plus 155 ModItem declarations. Shared native controller and global hook review includes base sword, custom use, spear, mace, gun, native classification, Rippers, accessory/armor on-hit and native boss resistance.
- 20 classification candidates documented: four provisional weapon categories, 14 named active forms, two unattuned states. Readback confirmed; none newly approved.

## Results
1. [Progression matrix](PROGRESSION-MATRIX.md) covers every submitted design and native route with gate notes. Exact earliest obtain/use phase not verified for every weapon; keep approved chapter grouping. Native recipe, drop and unlock rules remain intact.
2. Sea King, Archmage and Cyborg shop conditions verified; Murasama acquired in lab but use requires downedDoG. Native Frost Moon conditions for Absolute Zero and Plantera conditions for Hellkite/Mantis Claws documented.
3. Shadowspec Bar requires both Exo Prism and Ashes of Annihilation in reference recipe, in addition to Auric Bar; six approved Endgame recipes depend on it. Exoblade has Miracle Matter and Forge dependencies. Keep actual native acquisition routes. Astral Ore CanKillTile requires Astrum Deus. Tenebreus Tides depends on Atlantis (Leviathan loot), Influx Waver and Lumenyl; Lunar Crafting Station alone does not establish Moon Lord defeat. No automatic progression change.
4. [Inherited and dynamic hooks](INHERITED-DYNAMIC-HOOKS.md): automatic native class assignment for no-projectile melee; inherited CanShoot/CanUseItem gates; native continuous stat recalculation and dynamic numeric projectile routes. Original speed clamp in BaseSwordHoldoutProjectile remains native (not a new RW cap). Native class membership influences Rage/Adrenaline, Bloodflare, Hide of Astrum Deus and boss class resistance. Separate RW stat eligibility from actual native contact proc semantics; no global class blanket changes.
5. [True Melee reconciliation](TRUE-MELEE-RECONCILIATION.md): evidence supports provisional Pure Old Lord Claymore, Hybrid Auger/Roxcalibur, Pure Mutilator; classify pending forms individually. Mutilator orb uses damage field as potion-delay/regen parameter, not offensive damage. Majestic Guard native lifesteal verified, Monolith Sword armor penetration verified. Prismatic Breaker native channelled holdout/waves/laser rather than earlier separate swing/beam modes. Pulse Dragon native outbound/return projectile behavior remains discrepancy; approved category and mechanics not silently changed.

## Evidence index
- [PROGRESSION-MATRIX.md](PROGRESSION-MATRIX.md)
- [TRUE-MELEE-RECONCILIATION.md](TRUE-MELEE-RECONCILIATION.md)
- [INHERITED-DYNAMIC-HOOKS.md](INHERITED-DYNAMIC-HOOKS.md)
- [INGREDIENT-SCAN-001.md](INGREDIENT-SCAN-001.md)
- [INGREDIENT-SCAN-002.md](INGREDIENT-SCAN-002.md)
- [INGREDIENT-SCAN-003.md](INGREDIENT-SCAN-003.md)
- [INGREDIENT-SCAN-004.md](INGREDIENT-SCAN-004.md)
- [Shop/use gates and materials](SHOPS-USE-GATES-MATERIALS.md)
- [Selected material/mining gates](MATERIAL-GATE-REVIEW.md)
- [Ingredient source index](INGREDIENT-SOURCE-INDEX.md)
- [Item scan 1](ITEM-SCAN-001.md)
- [Item scan 2](ITEM-SCAN-002.md)
- [Item scan 3](ITEM-SCAN-003.md)
- [Item scan 4](ITEM-SCAN-004.md)
- [Item scan 5](ITEM-SCAN-005.md)
- [Item scan 6](ITEM-SCAN-006.md)
- [Item scan 7](ITEM-SCAN-007.md)
- [Item scan 8](ITEM-SCAN-008.md)
- [Item scan 9](ITEM-SCAN-009.md)
- [Item scan 10](ITEM-SCAN-010.md)
- [Item scan 11](ITEM-SCAN-011.md)
- [Item scan 12](ITEM-SCAN-012.md)
- [Acquisition scan 1](ACQUISITION-SCAN-001.md)
- [Acquisition scan 2](ACQUISITION-SCAN-002.md)
- [Acquisition scan 3](ACQUISITION-SCAN-003.md)

## Open before implementation
- Confirm installed target Calamity/tML versions and obtain exact Koishi source, rights.
- Confirm the 20 proposed category selections and explicitly reconcile any actual native-vs-approved discrepancies; no approved mechanics changed by this audit.
- Further verify exact earliest progression (including alternate recipes, global additions, spawn/mining gates and vanilla prerequisites), full semantic inherited/global call graph and per-weapon original ability behavior. Source catalog eligibility outside submitted scope remains open (Evil Smasher).
- Design exact adapter only after target source; native runtime, collision, multiplayer and visual parity tests remain unperformed.

This is a completed Stage 3 static evidence pass, not complete verified implementation readiness.