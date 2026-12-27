# Independent technical audit — Stage 2
Date: 2026-12-27. Reference: Calamity 2.2.2, official source commit [1a8cebd](https://github.com/CalamityTeam/CalamityModPublic/commit/1a8cebd27ec5615316b78f71973446b5528d2b78). Koishi reference remains recovery 1.5.1, exact modified 1.5.1.1 source unavailable. Documentation only; no Codex, code, asset, approved mechanic or test-result changes.

## Verified static coverage
| Layer | Distinct indexed symbols read | Matched declarations |
|---|---:|---:|
| Direct item references extracted in Stage 1 | 225 | 225 |
| New secondary references | 144 | 144 |
| New third-layer references | 19 | 19 |
| Further Vanishing Point chain | 2 | 2 |
| Total | 390 | 390 |

All 176 approved Calamity records linked in the revised [Animation Reuse Matrix](../ANIMATION-REUSE-MATRIX.md). Readback confirmed all 176 IDs, names and approved category strings agree with the reference catalog. No duplicated IDs or missing records. The remaining ten items without direct generic projectile references were re-read individually. Fourteen previously unresolved active form controllers directly inspected, plus supporting paths and fallback states. Approved categories unchanged.

The four-layer chain closes the generic ProjectileType<T> symbol set reached from the Stage 1 extracted references in the scanned files. This is not a full runtime call graph: initial item extraction was limited to up to 12 references per item, regex may match non-spawn references or miss dynamic/non-generic identifiers, and vanilla IDs, inherited methods, global hooks and dynamic projectile type selection need further checking. Additional targeted form/support sources were inspected separately, not counted in 390. No exact animation binding or native ability equivalence claim for all weapons.

## File-level scan observations
| Signal | Direct 225 | Secondary 144 |
|---|---:|---:|
| Colliding | 70 | 44 |
| CanDamage | 45 | 18 |
| Explicit local immunity true | 151 | 78 |
| Explicit ID-static immunity true | 25 | 14 |
| Projectile.NewProjectile token | 117 | 33 |
| Damage-use token | 140 | 39 |
| Owner guard token | 104 | 27 |
| Line collision token | 44 | 19 |
| Extra AI net hook token | 39 | 5 |

Counts are overlapping lexical signals, not measured mechanics, correct authority, or proof of behavior. A file can include multiple classes, inherited defaults, comments and chained assignments. Check source for final decisions.

## Technical findings and decisions
- Reuse native yoyo controllers for Smoking Comet, Aorta, Air Spinner and other identified yoyo paths; do not force sword/throw templates merely because of names. Preserve approved mechanics. Remove spurious tool-mode assumptions from non-tool candidate rows.
- Native scissor and attunement controller reuse prioritized. All 14 remaining named forms reviewed and candidate categories documented; two additional unattuned fallback states found (Biome Blade and True Biome Blade), Galaxia defaults to Phoenix. None newly approved.
- Damage routing distinguishes base, modified item damage, projectile originalDamage/current damage, actual hit values, native passive base and continuously updated damage. Grovetender/Lamentations/Aries use already-resolved hit damage for children; prevent double category application. Ark Cosmos uses more than one damage path; preserve native coefficients, avoid duplicate blast.
- Pulse Dragon has outward/return heads and a vanilla Electrosphere path, not proven attached whip. Preserve approved Extended and speed rules until explicit reconciliation. Vanishing Point split chain followed through SpatialSpear4. Mirror Blade reflection and on-hit routes distinguished. Tenebreus Tides spear and water paths documented.
- Apparent attunement serialization-width mismatch resolved: EmptyID is int property, conditional expression passed to BinaryWriter.Write is int; no unsupported bug claim or rewrite. Multiplayer runtime remains pending.
- Ten no-generic-reference items checked: original hit debuffs, wet speed/knockback, CloneDefaults, hitbox, tool modes, Titan Arm crit conversion, GraxBoost and dynamic vanilla powder route documented. No new behavior inferred.
- Existing approved conditional categories, Parry replacement scope and all 178 submitted design records remain intact. Evil Smasher scope, complete cross-directory eligibility, progression and installed target versions remain open from Stage 1.

## Evidence index
- [Direct projectile index](PROJECTILE-REFERENCE-INDEX.md)
- [Direct weapon evidence](DIRECT-WEAPON-EVIDENCE.md)
- [Secondary frontier](SECONDARY-REFERENCE-FRONTIER.md), [secondary candidates](SECONDARY-SOURCE-CANDIDATES.md), [secondary cross-reference](SECONDARY-CROSS-REFERENCE.md)
- [Third-layer candidates](TERTIARY-SOURCE-CANDIDATES.md), [SpatialSpear3](QUATERNARY-SPATIAL-SPEAR.md), [SpatialSpear4 chain](SPATIAL-SPEAR-CHAIN.md)
- [Form and damage routing review](FORM-AND-DAMAGE-ROUTING-REVIEW.md)
- [No-direct-reference item review](NO-DIRECT-REFERENCE-REVIEW.md)
- [Direct scan 1](PROJECTILE-SCAN-001.md)
- [Direct scan 2](PROJECTILE-SCAN-002.md)
- [Direct scan 3](PROJECTILE-SCAN-003.md)
- [Direct scan 4](PROJECTILE-SCAN-004.md)
- [Direct scan 5](PROJECTILE-SCAN-005.md)
- [Direct scan 6](PROJECTILE-SCAN-006.md)
- [Direct scan 7](PROJECTILE-SCAN-007.md)
- [Direct scan 8](PROJECTILE-SCAN-008.md)
- [Direct scan 9](PROJECTILE-SCAN-009.md)
- [Direct scan 10](PROJECTILE-SCAN-010.md)
- [Direct scan 11](PROJECTILE-SCAN-011.md)
- [Direct scan 12](PROJECTILE-SCAN-012.md)
- [Direct scan 13](PROJECTILE-SCAN-013.md)
- [Direct scan 14](PROJECTILE-SCAN-014.md)
- [Direct scan 15](PROJECTILE-SCAN-015.md)
- [Secondary scan 1](SECONDARY-SCAN-001.md)
- [Secondary scan 2](SECONDARY-SCAN-002.md)
- [Secondary scan 3](SECONDARY-SCAN-003.md)
- [Secondary scan 4](SECONDARY-SCAN-004.md)
- [Secondary scan 5](SECONDARY-SCAN-005.md)
- [Secondary scan 6](SECONDARY-SCAN-006.md)
- [Secondary scan 7](SECONDARY-SCAN-007.md)
- [Secondary scan 8](SECONDARY-SCAN-008.md)
- [Secondary scan 9](SECONDARY-SCAN-009.md)
- [Third scan 1](TERTIARY-SCAN-001.md)
- [Third scan 2](TERTIARY-SCAN-002.md)

## Readiness and remaining work
Stage 2 static reference expansion, targeted semantic reviews and revised 176-row integration matrix completed; full independent audit still open. Remaining before implementation: exact modified Koishi source, actual target tML/Calamity versions, native controller inheritance and dynamic/vanilla/global routing, full per-weapon semantic/visual validation, explicit form category approvals and discrepancies, progression and rights documentation. Source-level mapping is not compilation or game validation. No game tests or performance measurements performed, no implementation authorized.
