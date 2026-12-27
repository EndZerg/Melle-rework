# Chapter 12 — Configuration, Controls & UI
Status: all sections 12.1–12.15 approved without objections, including UI-01–UI-14 as future test requirements. Concept only, no implementation or Codex. Preserve the existing Koishi implementation and UI; extend only as needed for approved True Melee and Calamity integration. Chapter 11 minimal-change boundary remains binding.

| ID | Topic | Selection | Approved design |
|---|---|---|---|
| 12.1 | Existing configuration | Approved | Reuse relevant WeaponResetConfig and ClientConfig options, including main melee and individual weapon toggles, screen shake, warp and hitbox debug. Remove irrelevant non-melee options only from the independent Melee RW project; original Koishi remains intact. |
| 12.2 | Configuration preservation | A | Preserve relevant original names, defaults, behavior and existing configuration interface; extend rather than replace. |
| 12.3 | Calamity configuration | C | Master Calamity melee toggle, progression group toggles and individual weapon toggles. Clearly describe native fallback when a rework is disabled; do not silently restore prohibited abilities inside active rework. Exact inventory and fallback scope require version verification and reconciliation with Chapter 11. |
| 12.4 | True Melee values | A | Fixed approved multipliers: Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x, Standard 1.00x. No new damage editor. |
| 12.5 | Weapon controls | Approved | Preserve original Koishi and Calamity controls, combos, autoswing, charging, aiming and individual inputs; approved new abilities use their specified inputs. |
| 12.6 | Keybinds | Approved | No new global keybinds unless needed for an approved specific ability. Original Calamity keybinds unchanged. Original Sentry Teleport, Stored Mana and Gun Magazine bindings are outside melee-only scope. |
| 12.7 | Charge UI | Approved | Reuse existing ChargeUISystem, ChargePlayer, ChargeState and ChargeConfig where suitable; retain native drawing and fade behavior. |
| 12.8 | Calamity charge display | Approved | Use existing charge UI for approved Ark series and Mirror Shatter where compatible; preserve native Starburst, Elemental Mastery and other existing indicators; never display duplicate indicators for one resource. Charge limits per individual approvals. |
| 12.9 | Tooltips | B | Preserve original tooltip structure; add accurate True Melee category and changed-ability information. Replace stale descriptions only when necessary; no double multiplier in displayed damage. |
| 12.10 | Visual configuration | Approved | Preserve relevant ClientConfig options and target 1.5.1.1 defaults, including screen shake, warp and hitbox debug; visual bug fixes permitted, no new graphical engine or global presets. |
| 12.11 | HUD | Approved | Preserve Vanilla, Calamity and Koishi interfaces, Rage and Adrenaline. No new combo counter, stamina bar, ability hotbar or separate abilities menu. |
| 12.12 | Localization | Approved | Preserve existing localization structure, English and Chinese texts where relevant, and add new category, ability and configuration strings. Czech translation optional later, not initial release gate. |
| 12.13 | Multiplayer and persistence | Approved | Shared gameplay settings; client-local visuals, debug and keybinds. Preserve meaning of relevant config keys under independent mod identity; never overwrite original Koishi configuration. |
| 12.14 | Calamity detection | A | Optional Calamity integration detected automatically when available; vanilla-only operation without Calamity. No mandatory original Koishi, VFX+ or Terraria Unfiltered dependency. |
| 12.15 | Validation | Approved | Future UI-01–UI-14 tests below. |

## Future validation
UI-01 original configuration preservation; UI-02 weapon toggles; UI-03 automatic Calamity detection; UI-04 native controls; UI-05 alternative abilities; UI-06 original Charge UI; UI-07 new indicators without duplication; UI-08 tooltips and displayed damage; UI-09 screen shake and warp; UI-10 debug hitboxes; UI-11 localization; UI-12 configuration persistence; UI-13 multiplayer; UI-14 vanilla without Calamity.

## Evidence and scope
Previously inspected Koishi-Recovery.zip analysis of OriginalWeaponResetBH 1.5.1 informs the component names; exact modified Koishi Visual Bugfix 1.5.1.1 source, configuration defaults and runtime behavior are not verified. UI examples are illustrative, not implemented screens. The 176 Calamity and 2 Vanilla approved weapon proposals are not a verified target-version inventory. Preserve original framework, stats, timing and working abilities; visual fixes and approved True Melee integration only for existing Koishi, with earlier Vanilla Parry/Counter replacement scope still requiring explicit reconciliation. New Calamity profiles follow their individually approved designs. No source changes, compilation or runtime tests performed.
