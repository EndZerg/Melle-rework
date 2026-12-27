# Chapter 9 — Accessories & Melee Interactions
Status: all sections 9.1–9.16 approved without objections. Concept only, no implementation or Codex. Test requirements are not completed tests. Chapter 2 rules remain unchanged.

## Approved specification
| ID | Topic | Selection | Binding design |
|---|---|---|---|
| 9.1 | Scope | B | Full compatibility and targeted fixes only; retain accessory stats, effects, recipes, rarity and progression unless a specific Melee RW interaction requires correction. |
| 9.2 | Damage classes | Approved | Pure 1.55x, Extended 1.40x, Thrust 1.40x, Hybrid 1.20x receive full eligible generic, melee and true melee stat bonuses; Standard 1.00x receives generic and melee, not true melee. All eligible crit and penetration bonuses retained. |
| 9.3 | Damage stacking | Approved | Preserve native Terraria/Calamity stat composition; apply category multiplier exactly once. Illustrative additive example is not a replacement for native StatModifier rules. |
| 9.4 | Gloves | A | Preserve native stacking rules in active vanilla/Calamity context and original effects of Feral Claws, Titan Glove, Power Glove, Berserker's Glove, Mechanical Glove, Fire Gauntlet and Elemental Gauntlet. |
| 9.5 | Weapon Size | Approved | 100% scaling of applicable physical blade, contact hitbox, attached energy extension, spear and Extended chain blade. Independent explosions individually classified. No automatic flight range, damage or speed change. |
| 9.6 | Attack Speed | Approved | 100% default for swords, katanas, axes, hammers, fists/claws and shortswords; 50% bonus efficiency for contact spears; native rules for yoyos and thrown weapons, individual charged attacks and approved exceptions take precedence. Synchronize animation, collision and combo timing. |
| 9.7 | Calamity melee accessories | Approved | Preserve original values and abilities of Bloody Worm Tooth, Bloody Worm Scarf, Badge of Bravery, Elemental Gauntlet, Hide of Astrum Deus, Warbanner of the Righteous. Adapt eligible damage/proc interactions and prevent recursive star generation. Verify effects in selected version. |
| 9.8 | Proc system | B | Evaluate effect eligibility by actual hit origin, damage class, native conditions and cooldown. Distinguish direct contact from detached weapon projectiles and secondary accessory effects. True melee stat eligibility does not itself imply contact-hit eligibility. No recursive proc loops. |
| 9.9 | General combat accessories | Approved | Preserve Warrior Emblem, Avenger Emblem, Destroyer Emblem, Celestial Shell, Reaper Tooth Necklace, Yharim's Gift, Dark Sun Ring, Luxor's Gift, Fungal Symbiote and Arc Flash Ring effects and original trigger conditions; verify version-specific mechanics. |
| 9.10 | Yoyo accessories | Approved | Retain string range, counterweights, Yoyo Glove and Yoyo Bag; preserve individual yoyo effects and native conditions, do not convert these bonuses to global Weapon Size. All approved yoyos Standard Melee. |
| 9.11 | Defense and mobility | A | Preserve standalone dash, dodge, offensive dash, protective shields, damage reduction and thorns. Remove Parry/Counter Attack from reworked weapons, do not restore via accessory synergy. Preserve standalone Counter Scarf and The Evolution behavior subject to version verification. No unrelated class overhaul. |
| 9.12 | Lifesteal | B | Retain native healing restrictions and compatible new contact attacks; no recursive healing. No new global cap or removal of existing limits. |
| 9.13 | Critical hits and penetration | Approved | Preserve crit chance/damage, armor penetration, knockback, generic/melee bonuses. Respect individual crit conversions such as Titan Arm, Hellkite, Gilded Proboscis. No new global crit or penetration cap. |
| 9.14 | Autoswing | B | Preserve original autoswing, accessory and game-setting support. Holding attack advances supported combos; alternate abilities do not automatically trigger unless native or individually approved. |
| 9.15 | Reforge and buffs | Approved | Preserve weapon and accessory prefixes, Menacing, Lucky, Violent (approved speed efficiency), Warding, potions, Rage, Adrenaline and temporary buffs. No economy/prefix overhaul. |
| 9.16 | Compatibility tests | Approved | Future tests: damage applied once; visual/hitbox scale agreement; synchronized attack timing; no recursive procs/healing; cooldowns cannot be bypassed by weapon switching; no duplicate multiplayer hits/effects; vanilla standalone operation; no unintended non-melee changes. |

## Constraints
Existing modified Koishi animation foundation and functional animations preserved. No Parry/Counter Attack in reworked weapons. Individual approved weapon exceptions take precedence over defaults. Original accessory descriptions and exact mechanics remain subject to target Calamity version verification; reconcile differences explicitly. No source changes, no game testing claimed.
