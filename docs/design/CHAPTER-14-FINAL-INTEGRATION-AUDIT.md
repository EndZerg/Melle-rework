# Chapter 14 — Final Integration & Concept Audit
Status: all sections 14.1–14.15 and the R-01–R-08 resolution procedure approved without objections. Concept only, no implementation or Codex. This chapter is the authoritative integration clarification for earlier design documents.

| ID | Topic | Selection | Approved rule |
|---|---|---|---|
| 14.1 | Chapter audit | Approved | Chapters 1 and 3 need standalone consolidated documentation based on actual earlier approved decisions; do not infer blanket approval. Chapter 4 scope clarified by 14.5. Chapters 2 and 5–13 documented. |
| 14.2 | Catalog audit | Approved | Repository audit found 176 Calamity design rows, 176 distinct IDs and normalized names, no missing sequence numbers; 33 pre-Hardmode, 73 Hardmode, 59 post-Moon Lord, 11 Endgame. A/B/C counts 98/61/17. Two Vanilla replacement proposals in Chapter 4 bring submitted total to 178. This is not verified target-version weapon coverage. |
| 14.3 | Scope | Approved | Independent melee-only Melee RW based on modified Koishi Visual Bugfix 1.5.1.1; original project remains untouched. Add approved True Melee integration and optional Calamity extension. |
| 14.4 | Baseline preservation | Approved | Preserve original animations, combo sequences, per-hit coefficients, timing, working abilities, configuration, controls and UI. Visual bug fixes and True Melee integration permitted; no general rebalance/rewrite. Specific exception in 14.5. |
| 14.5 | Parry/Counter Attack | B | Preserve original Koishi except previously approved replacements of Parry/Counter Attack, specifically Brand of the Inferno A (Infernal Cleave) and Sergeant United Shield C (Ricochet Mastery). Identify any additional affected existing weapons and individually approve their replacements before changing them. No Parry/Counter Attack in reworked Calamity weapons; retain unrelated original dodge, dash, shields and accessory defensive mechanics. |
| 14.6 | True Melee | Approved | Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x, Standard 1.00x. Category multiplier exactly once, no extra physical-type global multiplier, preserve approved individual exceptions. |
| 14.7 | Multiple forms | B | One category for the active weapon form, never stack categories. Broken Biome Blade approved mapping retained. Biome Blade, True Biome Blade and Galaxia forms pending target-version verification. Old Lord Claymore, P-GSS: Auger, Roxcalibur and The Mutilator classifications remain conditional/provisional. |
| 14.8 | Size and speed | Approved | Reuse existing Koishi calculation paths. Relevant true melee size bonus 100%; relevant contact spear speed bonus 50% applied once; other weapons native/default or individually approved rules. No artificial global caps. |
| 14.9 | Calamity abilities | Approved | Use individual approved profiles from Chapters 5–8, not generic meaning of A/B/C. Preserve native abilities when approved; reuse existing framework, add new animation only where required. |
| 14.10 | Out of scope | Approved | No armor/accessory overhaul, custom armor attacks, enemy/boss changes, other class changes, new stamina/difficulty/crafting/progression/animation engine/HUD or global DPS cap. |
| 14.11 | Disabled weapon fallback | A | Fully restore native weapon behavior when its rework is disabled, including removal of Melee RW True Melee profile. Native Calamity effects may return outside active rework. Verify state cleanup and toggles. |
| 14.12 | Precedence | Approved | Latest explicit user decision; individually approved ability; individually approved exceptions; global True Melee rules; original native behavior; unapproved suggestions and examples. Resolve real conflicts explicitly, do not silently change approved mechanics. |
| 14.13 | Technical inputs | Approved | Design repository and historical Koishi-Recovery 1.5.1 available; exact modified 1.5.1.1 source, target tML/Calamity versions, distribution rights documentation and runtime validation pending. Author permission reported by user; verify scope and third-party asset licenses before publication. |
| 14.14 | Resolution register | Approved | See below. |
| 14.15 | Project status | Approved | Submitted 178 designs approved; implementation, full source inventory, target-version validation and game tests remain separate future stages. Complete Chapters 15–16 before implementation. |

## Resolution register
| ID | Issue | Status / next action |
|---|---|---|
| R-01 | Original weapon Parry scope | Resolved in concept by 14.5 B; additional affected weapons require inventory and individual approval. |
| R-02 | Disabled weapon behavior | Resolved in concept by 14.11 A; implementation and testing pending. |
| R-03 | Chapters 1 and 3 documentation | Consolidate known approved scope in final specification; do not invent approvals. |
| R-04 | Active form mapping | Policy resolved by 14.7 B; exact remaining forms require target version audit. |
| R-05 | Four conditional categories | Verify original abilities and confirm exact category; no silent changes. |
| R-06 | Catalog names, aliases, classes and progression | Validate selected Calamity release against actual item inventory. |
| R-07 | Modified Koishi 1.5.1.1 | Obtain matching source and baseline evidence before implementation. |
| R-08 | Versions and rights | Determine verified version combinations and document authorization before publication. |

## Authority and limitations
This chapter supersedes earlier unresolved wording about Vanilla Parry/Counter replacements, disabled-weapon fallback and whether Calamity is optional (optional as already approved in Chapters 12–13). Historical records remain intact. No source code, assets or game behavior changed. No runtime tests, performance measurements or release readiness asserted.
