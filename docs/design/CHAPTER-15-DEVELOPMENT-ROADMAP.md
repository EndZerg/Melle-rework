# Chapter 15 — Development Roadmap
Status: all sections 15.1–15.18 approved without objections. Selected 15.1 A (implement all changes together), 15.7 B (seven-weapon pilot), 15.13 B (internal playable builds). Concept only. No implementation, Codex, source import, branch creation or build initiated.

## Interpretation of combined decisions
15.1 A supersedes the recommended B: implement the entire approved scope in one coordinated development effort, not as separately commissioned progression modules or public incremental releases. The simultaneously approved Stage 0–11, pilot, dependent branches and internal builds remain validation/integration milestones, not a requirement to stop and commission each group separately. This interpretation reconciles the selected alternatives; no implementation authorization is inferred.

| ID | Topic | Approved rule |
|---|---|---|
| 15.1 | Strategy A | Implement all approved changes together in one coordinated effort, preserving original Koishi foundation. |
| 15.2 | Roadmap | Stages 0–11 below supersede preliminary Stage 0 roadmap numbering. |
| 15.3 | Stage 0 | Finish concept; acquire exact modified Koishi 1.5.1.1 source, matching evidence, versions and rights documentation; audit actual item inventory before implementation. |
| 15.4 | Stage 1 | Independent Melee RW foundation. Original project untouched; preserve relevant combo, damage, timing, visuals, UI and shared dependencies. Remove unrelated rework only in derived project after dependency audit. Gate: clean build/load and baseline parity. |
| 15.5 | Stage 2 | True Melee integration per Chapter 2, categorize original weapons individually, single multiplier, approved size/speed and inheritance. Preserve existing per-hit coefficients. |
| 15.6 | Stage 3 | Approved Vanilla exceptions: Brand of the Inferno / Infernal Cleave; Sergeant United Shield / Ricochet Mastery. Identify further Parry/Counter weapons and individually approve replacements. |
| 15.7 | Stage 4, B | Pilot: Burnt Sienna, Seashine Sword, Goldplume Spear, Wind Blade, Urchin Mace, Fractured Ark, Broken Biome Blade. Covers five categories, healing, extension, spear speed, hybrid finisher, flail, charge and active forms. Verify availability/behavior first; no silent substitution. |
| 15.8 | Stage 5 | 33 pre-Hardmode designs, including seven pilot weapons once verified; no duplicate implementation. |
| 15.9 | Stage 6 | 73 Hardmode designs. Verify multiple forms, alternate modes and weapon lineages. |
| 15.10 | Stage 7 | 59 Post-Moon Lord designs. Reuse earlier functional components. |
| 15.11 | Stage 8 | 11 Endgame designs. Total 176 Calamity proposals, target-version coverage not yet verified. |
| 15.12 | Stage 9 | Full integration: native armor/accessory compatibility, existing config/UI, tooltips, multiplayer, optional detection, toggles, performance; check these throughout development as well. |
| 15.13 | Builds B | Internal playable milestones: Foundation Build; True Melee Build including Vanilla exceptions; Calamity Prototype; Pre-Hardmode Preview; development builds for later groups; Full Alpha; Beta; 1.0. No promise of public incremental releases. |
| 15.14 | Git structure | Proposed main; baseline/koishi; dev/foundation; dev/true-melee; dev/vanilla; dev/calamity-pilot; dev/calamity-pre-hardmode; dev/calamity-hardmode; dev/calamity-post-ml; dev/calamity-endgame; dev/integration; release/alpha. Dependent branches use validated predecessors. Baseline local/private until rights documented. No branches created now. |
| 15.15 | Gates | Clean compilation and loading; animation parity; combo/ability correctness; no duplicate damage; aligned hitboxes; no unresolved critical performance regressions; evidence and documentation; no unintended changes. Compile alone does not establish runtime success. |
| 15.16 | Per-weapon tracking | Concept approved; native behavior verified; animation base mapped; ability implemented; compiled; damage/hitbox test; visual game test; final validation. No status advances without evidence. |
| 15.17 | Stage 10–11 | Prototype = validated foundation/pilot; full Alpha = implemented complete approved scope; Beta = critical fixes and verified compatibility; RC = required regressions passed; 1.0 = stable release for tested versions with documented rights. |
| 15.18 | Future expansion | Prioritize Calamity version support, visual fixes and necessary animation improvements. Thorium, Spirit Classic and other content expansions are future possibilities, not approved initial scope. |

## Constraints
All Chapter 14 reconciliation decisions apply. Source acquisition, target-version item/ability audit, form mappings, provisional categories, permissions and runtime evidence remain pending. Counts describe approved proposals, not verified support. Do not start implementation or Codex on approval of this roadmap. No code, assets, branches, builds or test results produced.
