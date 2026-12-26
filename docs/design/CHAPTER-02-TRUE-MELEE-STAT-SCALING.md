# Melee RW — Chapter 2: True Melee & Stat Scaling
Status: APPROVED, sections 2.1–2.16; no objections or rejected proposals. Design only; no implementation, no Codex. Existing modified Koishi animation framework and weapon-type animations retained. Values are working balance values, examples are not final weapon stats or test results.

## 2.1 Category modifiers
| Category | Damage |
|---|---:|
| Pure True Melee | 1.55x |
| Extended True Melee | 1.40x |
| Hybrid True Melee | 1.20x |
| Thrust True Melee | 1.40x |
| Standard Melee | 1.00x |

## 2.2 Classification
Assign one default category per weapon individually according to actual reworked combat style. No additional global damage multiplier by physical weapon type. Individual exceptions require explicit weapon design approval.

## 2.3 Projectile classification
Held blade/controller projectiles do not disqualify contact-only weapons. Attached energy blades and attack auras are Extended; spear-representing projectiles are Thrust; detached combo finishers and contact-triggered secondary shots may be Hybrid. Continuous detached shooting is individually assessed; primarily/exclusively projectile weapons are Standard. These are design categories, not necessarily separate tModLoader damage classes.

## 2.4 Damage
Base weapon damage, player bonuses, category multiplier and individual attack multiplier form the damage calculation. Apply category multiplier exactly once, including projectile inheritance. Preserve game damage modifier semantics; simplified arithmetic examples are not an implementation specification.

## 2.5 Equipment
All categories receive applicable normal melee damage/crit bonuses. All four True Melee categories receive full applicable True Melee damage/crit benefits; Standard does not. Verify Calamity class inheritance and avoid duplicate bonuses during future implementation.

## 2.6 Weapon Size
100% effectiveness for True Melee weapon size, blade length, contact hitbox, energy blade/aura, spear reach, trails and associated Hybrid projectiles. Scale from grip; align visual and damage geometry. No automatic damage increase. Standard scaling is individually determined.

## 2.7 Projectile size
Associated True Melee projectile sprite, geometry and hitbox scale; no automatic change to flight speed, lifetime, travel distance or damage. Secondary explosions/summoned objects evaluated individually.

## 2.8 Attack Speed
Full bonus effectiveness by default for Pure, Extended and Hybrid; spears receive 50% of gained attack-speed bonuses, not a reduction of base speed. Standard and unusual timing weapons evaluated individually. Example: +100% player speed -> +50% spear speed, 1.5x base rate. Thrust non-spear exceptions individually defined.

## 2.9 Timing
Scale existing attack timing, windup, recovery, combo and hit geometry synchronously; synchronize projectile spawn with attack. No automatic projectile flight speed scaling; special ability cooldown/charge timing individual. Do not redesign functioning generic animations.

## 2.10 Critical hits
Preserve original crit system; no global category crit multiplier. Individual weapon-specific critical effects allowed subject to approval.

## 2.11 Knockback
Preserve base knockback and enemy resistance; per-attack exceptions individually designed. No global physical-category knockback modifier.

## 2.12 Attack and projectile damage
Individual damage multipliers for each attack or associated projectile. Same category multiplier applies once, not reapplied when inherited. Example values illustrative only.

## 2.13 Multi-hit and immunity
Individual hit rules per attack. Ordinary swings should not acquire repeated hits merely from larger hitbox; deliberate multi-hit effects may do so with explicit immunity/timing rules. Avoid unintended item/projectile damage duplication.

## 2.14 Stat limits
No new global gameplay caps or diminishing returns on size or attack speed. Only necessary technical protection and approved individual rules; document engine limitations separately.

## 2.15 Unique exceptions
Each unique weapon may individually define category, override its category modifier (not stack another category), attack/projectile coefficients, size/speed effectiveness, crit, knockback, hit immunity and special stat interactions. Require individual approval.

## 2.16 Tooltips
Show True Melee category; optional detailed category multiplier and size/speed scaling. Do not double-count already displayed damage. Mockups are not actual weapon statistics.

## Project constraints
Melee RW independent project based on modified Koishi Visual Bugfix 1.5.1.1. Preserve or improve animation quality; reuse generic weapon-type animations. Vanilla and Calamity unique weapons designed individually. Parry and Counter Attack excluded; replace affected abilities. Finish concept before implementation; no Codex at this stage. Source-level feasibility and runtime tests remain pending.
