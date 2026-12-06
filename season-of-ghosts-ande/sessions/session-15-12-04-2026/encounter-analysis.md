# Session 15 — Encounter Analysis

**Party**: 5 PCs, level 6 (Zhen, Kaelen, Kaoru, Mu-Jin, Iryoku; Weaver not counted). **Party HP pool: 352** (Zhen 74 · Kaelen 86 · Kaoru 68 · Mu-Jin 44 · Iryoku 80, from the export's exact max-HP block).
**5-player thresholds** (4-player + per-extra-player adjustment): Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.
**Sources**: `rolls-backup.txt` (foundry-export v2, session 3 of 3, no double paste), the cleaned S15 transcript, and the full pack JSONs in `pf2e/season-of-ghosts-bestiary/book-2-let-the-leaves-fall/` and `pf2e/pathfinder-monster-core/hell-hound.json`. Level medians were built from 4,000+ NPC JSONs across every local bestiary pack.

---

## THE VERDICT

| Fight | XP at book levels (tier) | XP at as-run levels (per creature) | **VERDICT** | Grind (enemy HP cleared) | Threat (% of pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| **E1: Three Sojiruh** (Pharasma statue) | 3 × L4 (PL−2) = 3 × 20 = **60 (Trivial)** | 2 × Sojiruh L4 (20) + elite Sojiruh L5 (30) = **70** | **TRIVIAL** | 189 | 18 HP = **5%** | 0 | surprise + 2 |
| **E2: The Chewer + 3 elite hell hounds** (cavern) | Chewer L6 (40) + 3 × hound L3 (15) = **85 (Low)** | Chewer L6 (40) + 3 × elite hound L4 (20) = **100** | **MODERATE** | 255 | 171 HP = **49%**, 81% of it on one PC; **Kaelen killed** | 53 (Zhen) | 3 |
| **E3: Xin Yue, two phases** (root cavern) | Xin Yue L7 (60) + her reincarnation, elite Sojiruh L5 (30) + 6 × Meokdan L2 (10) = **150 (Severe)** | Xin Yue L8 (80) + elite Sojiruh L5 (30) + 4 × Meokdan L2 (10) + 2 × elite Meokdan L3 (15) = **180** | **SEVERE** | 453 (incl. 48 Xin Yue healed) | 188 HP = **53%** (164 from enemies, 24 from Zhen's own Earth's Bile on Kaelen) | 37 (Mu-Jin 17, Zhen 20) | 3 + 3 |

**Cross-check: the GM's Foundry XP awards are exactly the as-run XP scaled from five players to four (× 4/5):** 70 → 56, 100 → 80, 180 → 144. The awards confirm both the creature mix and the levels priced above.

**Why the verdicts and the threat don't line up:**
- **E1, Trivial, 5% of pool.** It matched its price. The surprise volley (Iryoku's Blazing Wave and Zhen's Earth's Bile) put **69 of the 189 enemy HP down before initiative**, and one Sojiruh died in round 1.
- **E2, Moderate, and a PC died.** The price is right; the threat came from where the damage went. **All of the enemy offence went on one target who never got a turn** (Kaelen, initiative 29, behind a quickened Chewer and two hounds). Three Tier-1 flips went to the *enemies*, because Kaelen was prone and off-guard (see Control). The final hits were also a **narrative choice**: the GM paused to ask whether the hound should keep attacking the downed monk, and the player agreed. Moderate tuning plus focus-fire on one PC kills. That is consistent with the price, not evidence against it.
- **E3, Severe, 53% of pool.** Severe in price and close to Severe in play. **An ally lowered the real difficulty**: Zhi Hui's roots crushed all six Meokdan before they acted in phase 1, so Xin Yue fought alone for three rounds. Pricing the phases separately makes this visible. Phase 1 (Xin Yue alone, 80) is **Low**; phase 2 (reborn elite Sojiruh + 6 Meokdan, 100) is **Moderate**. What made it hurt: two Harm self-heals (+48 effective HP) and Divine Wrath at an elite DC 27.

---

## 1. Per-creature: effective level

Each axis is read as the highest level whose pack median ≤ the as-run value. Effective level = median of the axes. Pack medians used:

| Lvl | HP | AC | Strike | Dmg/hit | Spell DC |
|---|---|---|---|---|---|
| 1 | 20 | 16 | +8 | 5.5 | 17 |
| 2 | 30 | 18 | +10 | 7.5 | 18 |
| 3 | 45 | 19 | +11 | 10 | 20 |
| 4 | 60 | 21 | +13 | 12 | 21 |
| 5 | 75 | 21 | +15 | 13.5 | 22 |
| 6 | 95 | 23 | +17 | 15 | 24 |
| 7 | 115 | 25 | +18 | 17 | 25 |
| 8 | 135 | 26 | +20 | 18 | 26 |
| 9 | 155 | 27 | +21 | 20 | 28 |

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Sojiruh (×2, E1) | 4 | 58 → 3 | 17 → 1 *(21 with Manifest Armor → 5)* | +14 → 4 | 14 → 5 | 21 → 4 | **4 (PL−2)** | 20 → 20 |
| Sojiruh, elite (E1; Xin Yue reborn E3) | 4 (elite by her ability text) | 73 → 4 | 19 → 3 *(23 armored)* | +16 → 5 | 16 → 6 | 23 → 5 | **5 (PL−1)** | 20 → 30 (E1) · 30 → 30 (E3) |
| Hell hound, elite (×3) | 3 | 55 → 3 | 19 → 3 | +15 → 5 | 14 → 5 | 21 → 4 | **4 (PL−2)** | 15 → 20 |
| The Chewer (Monk of Kugaptee) | 6 | 90 → 5 | 24 → 6 | +17 → 6 | 18.5 → 8 | 24 → 6 | **6 (PL+0)** | 40 → 40 |
| Xin Yue, elite | 7 | 110 → 6 *(158 with her Harm heals → 9)* | 27 → 9 | +18 → 7 | 18.5 → 8 | 27 → 8 | **8 (PL+2)** | 60 → 80 |
| Meokdan (×4, E3) | 2 | 32 → 2 | 17 → 1 | +10 → 2 | 9.5 → 2 | — (cast nothing) | **2 (PL−4)** | 10 → 10 |
| Meokdan, elite (×2, E3) | 2 | 47 → 3 | 19 → 3 | +12 → 3 | ~11.5 → 3 ⚠️ | — | **3 (PL−3)** | 10 → 15 |

⚠️ The elite Meokdan's damage is the book bite/club +2 for Elite. The only damage formulas the log shows for clubs are `1d6+6` (the normal value), and the log doesn't identify which Meokdan made which club hit. Reading it as 9.5 gives L2 on that axis; the effective level stays 3 either way.

## 2. Defence and offence, book → as run

**Template verdict for every creature: either book, or a clean Elite.** Nothing tonight was scaled by hand. Every HP figure is the export's `exact (observed at 100%)` value or matches it, and every HP chain sums exactly to that max (E1 189, E2 255, E3 453 including Xin Yue's healing).

**Defence**

| Creature | HP book → run | AC book → run (clean, from CTX) | Saves book → run (F/R/W) | Resist / weak | Template |
|---|---|---|---|---|---|
| Sojiruh | 58 → 58 | 17 → 17 (21 after Manifest Armor) | 8/11/13 → same | resist void 5, sonic 5; weak silver 5 | Book |
| Sojiruh, elite | 58 → 73 | 17 → 19 (23 armored) | → 10/13/15 | same | Elite |
| Hell hound | 40 → 55 | 17 → 19 | 9/10/7 → 11/12/9 | weak cold 5, immune fire | Elite |
| The Chewer | 90 → 90 | 24 → 24 | 12/16/14 → same | void healing, undead immunities | Book |
| Xin Yue | 90 → 110 | 25 → 27 | 11/13/17 → 13/15/19 | void healing, undead immunities | Elite |
| Meokdan | 32 → 32 | 17 → 17 | 5/9/9 → same | resist void 5; weak silver 5 | Book |
| Meokdan, elite | 32 → 47 | 17 → 19 | → 7/11/11 | same | Elite |

**Offence**

| Creature | Strike book → run | Dmg/hit book → run (avg) | DCs book → run |
|---|---|---|---|
| Sojiruh | Broken Shortsword +14 → +14 | 1d6+7 + 1d6 mental (14) → same | Noise Blast 21 → 21 |
| Sojiruh, elite | +14 → +16 | 14 → 16 | Stolen Scream 21 → **23** |
| Hell hound | Jaws +13 → **+15** | 1d8+4 + 1d6 fire (12) → **1d8+6 + 1d6 (14)** | Hellfire Breath DC 19, 4d6 → **DC 21, 4d6+2** |
| The Chewer | Fist +17 → +17 | 2d6+8 + 1d6 void (18.5) → same | Sagebane 24, Steal Breath 22, Stunning Flurry 22, Scarlet Apoxia 24 → same |
| Xin Yue | Shortsword +16 → **+18** | 2d6+6 + 1d6 bleed (16.5) → **2d6+8 + 1d6 bleed (18.5)** | spell DC 25 → **27** (Divine Wrath) |
| Meokdan | Bite +10 / bone club → +10 | 1d4+6 (8.5) / club 1d6+6 (9.5) → same | no spells cast |
| Meokdan, elite | → +12 | → ~+2 | — |

**Payload check:** every ability in the log is on the printed blocks, and no damage die was rebuilt. This GM's dial tonight was **the Elite template, and nothing else**. Per-axis level profiles therefore agree with each other (no creature has an HP level far from its DC level), so no decoupled-axis caveat applies.

**Crit-fail counterfactual, Divine Wrath (the session's biggest area save): elite DC 27 vs book 25.** At DC 27, a critical failure needs a natural ≤3 for Zhen (Fort +14, 15%), ≤6 for Mu-Jin (+11, 30%) and ≤4 for Kaoru (+13, 20%). At DC 25 those become 5%, 20% and 10%. The chance that at least one of the three crit-fails goes from **32% at book to 52% as run.** (Iryoku's Fort modifier isn't in the log, so he's left out.) Nobody crit-failed. Zhen and Mu-Jin failed (21 each and sickened 1) even after hero points.

## 3. Per-fight detail

| Fight | Enemy HP | Damage taken (per PC) | Concentration | Healing in fight | Survival margin (pool + healing − taken) | Hero points spent |
|---|---|---|---|---|---|---|
| E1 | 189 | Kaelen 6 · Zhen, Mu-Jin, Iryoku, Kaoru 3 each (Weaver 3) | even | 0 | 352 − 18 = **334** | 2 (Kaoru, Kaelen) |
| E2 | 255 | **Kaelen 139** · Iryoku 20 · Zhen 6 · Kaoru 6 | **Kaelen 81%**, killed | 53 (Heal 39 + Battle Medicine 14, both Zhen, both on Kaelen) | 405 − 171 = 234 for the party, but **Kaelen died** | 7 (Iryoku 2, Kaoru 2, Kaelen 2, Mu-Jin 1) |
| E3 | 453 | Kaelen 74 (24 of it Zhen's) · Kaoru 40 · Iryoku 32 · Zhen 21 · Mu-Jin 21 (Weaver 28) | Kaelen 39% | 37 (Soothe 17 Mu-Jin, Heal 20 Zhen, both on Kaelen) | 389 − 188 = 201 | 12 (Zhen 4, Mu-Jin 3, Kaoru 2, Iryoku 2, Kaelen 1) + one per PC awarded mid-fight |

*Kaelen's E2 figure is 139 = his 86 max + the 53 healed into him. The raw `hp delta` sum reads 152, which exceeds what he could lose, so one application must have been rolled back without a `REVERTED` marker; 139 is the reconciled number.*

## 4. Per-PC damage contribution (HP actually removed, reconciled to each creature's max)

| PC | E1 | E2 | E3 | Session | Share |
|---|---|---|---|---|---|
| **Iryoku** | 70 | **123** | 122 | **315** | 35.1% |
| **Zhen** | **77** | 33 | **132** | 242 | 27.0% |
| Kaoru | 12 | 52 | 76 | 140 | 15.6% |
| Mu-Jin | 18 | 47 | 57 | 122 | 13.6% |
| Kaelen | 12 | 0 | 66 | 78 | 8.7% |
| **Total** | 189 | 255 | 453 | 897 | |

- **Iryoku's numbers are legitimate.** His **Fire Gate aura junction** gives every enemy in his kinetic aura weakness 3 (half his level) to his own fire impulses, so his fire blasts and fire Thermal Nimbus ticks apply 3 more than they roll. Against the fire-immune hounds he switched Thermal Nimbus to cold and rode their cold weakness 5 instead: **54 of his 123 in E2 were aura ticks.** *(My session report called the +3 a GM addition with no weakness behind it. That was wrong, and the recap now credits the junction.)*
- **Kaelen's column undersells him.** His big hits were finishing blows that were overkill-capped: E1 rolled 48 into two kills that applied 12. He also spent all of E2 unconscious or dead. Kill count tells it better: **5 kills** (2 in E1, 3 in E3 including the reborn Xin Yue), most in the party.
- **Kills**: Kaelen 5 · Kaoru 3 · Mu-Jin 3 (a Sojiruh, the Chewer, Xin Yue) · Iryoku 2 · Zhen 2 (a hound, the last Meokdan).
- **Zhen's 132 in E3**: 72 of it from **Sacred Nimbus**, cast once from the scroll and sustained across both phases.

## 5. What the control package bought

This was a **low-control night**: no frightened, no slowed, no enfeebled from the party, and **no penalised enemy saves at all** (0 of 15). Of 59 PC attack rolls, 22 carried a party-supplied target penalty (off-guard/flanking, clumsy, Balanced Luck).

**Tier 1 (marginal, matches Foundry's `MM :: ESSENTIAL` tags exactly)**

| Flip | Effect | Value (capped at HP remaining) |
|---|---|---|
| Mu-Jin's Needle Darts, miss → hit by exactly 0 (E1) | Weaver's **Familiar of Balanced Luck** −1 AC | **11** |
| Kaoru's hero-pointed Spellstrike, miss → hit by 0 (E2, the Chewer) | **Off-guard from flanking** | **21** |
| Kaelen's Flurry, hit → crit on the reborn Xin Yue (E3) | **Flanking** | **0**: 7 HP left, so a normal hit (~15) kills too |
| Kaelen's Stolen Scream save, fail → success by 0 | **Mountain Shrine** blessing +1 | ~5 HP |
| Kaoru's Divine Wrath save, fail → success by 0 | **Mountain Shrine** blessing +1 | 11 HP **and no sickened 1** |

**Tier 2 (package)**: one more flip, Tempest Surge's **clumsy 2** on Kaelen's second strike in E1, which was crit-miss → miss and worth **0**. Package total: ~32 offensive damage plus ~16 HP saved. **Tier 3**: not meaningful at these counts.

**The flips that went against the party decided E2.** With Kaelen prone and off-guard, three enemy Strikes flipped on that −2: a hound bite (miss → hit, 18), the Chewer's first fist (miss → hit, 22), and the Chewer's second fist (hit → crit). The combined Stunning Flurry applied 54 to a man on 8 HP. Two more bites flipped on **unconscious −4** while he was dying, and those moved him from dying 2 to 3 and forced the stabilize. **Prone and off-guard on the tank is what killed Kaelen**, more than any tuning.

**Dazzled (Zhen's Ignite Fireworks, E3 phase 2)**: 8 flat checks against dazzled Meokdan, **2 failed**, cancelling two enemy attacks.

## 6. In-combat healing (downtime excluded)

| Healer | In combat | Method → recipient |
|---|---|---|
| **Zhen** | **73** | Heal 39 (E2, Kaelen from dying 2) · Battle Medicine critical 14 (E2, Kaelen) · Heal 20 (E3, Kaelen) |
| Mu-Jin | 17 | Soothe (E3 phase 2, Kaelen) |
| Iryoku | 0 applied | Fresh Produce grown at Kaelen's feet (E3), never eaten |

All in-combat healing went to the focus-fire target, which is correct triage. **Out of combat**: Zhen's Garden of Healing twice (62 to open, 81 after E2), and Kaelen's full revival by the ghosts. *(A misclick also applied 6 of the E2 Heal to Kaoru; it's excluded above.)*

## 7. Roll analysis (natural d20; first die on rerolls)

| PC | Attack n / mean / z | Other (skills, saves, init) n / mean / z | All z |
|---|---|---|---|
| Zhen | 5 / 7.0 / −1.36 | 17 / 9.5 / −0.69 | **−1.26** (no nat 20s, no nat 1s) |
| Kaelen | 16 / 9.6 / −0.61 | 18 / 8.1 / **−1.80** | **−1.73** (coldest at the table) |
| Kaoru | 19 / 9.5 / −0.74 | 11 / 10.4 / −0.08 | −0.63 (4 nat 20s) |
| Iryoku | 14 / 9.6 / −0.56 | 19 / 10.4 / −0.10 | −0.44 |
| Mu-Jin | 6 / 11.0 / +0.21 | 16 / 10.3 / −0.13 | 0.00 (4 nat 1s, 4 nat 20s) |

**Enemy attack rolls are fully visible** (grepped: e.g. `Modifier +15 :: 1d20 + 15`). Enemies: n = 48, mean 11.06, **z +0.68**: slightly warm, not hot. The hounds were average (z +0.24). The table ran slightly cold overall; nothing here is outside normal variance.

**Save luck for Zhen's DCs ("our enemies just have good reflexes").** Across 19 enemy saves against his effects (including the GM's manual Sacred Nimbus rolls), the mean natural die is **11.1, z ≈ +0.46**, which is ordinary. Sacred Nimbus alone ran warmer (8 saves, mean 13.0, z ≈ +1.2). The bigger cause is **structural, not luck**: his DC 22 against elite Xin Yue's Reflex +15 needs only a natural 7 to save (70%), and elite Sojiruh/Meokdan at +13/+11 need 9/11. **Replaying the Nimbus saves at a flat 10 gives about the same damage he actually did.** Sacred Nimbus also has no non-Reflex option, so the fix is target selection (normal Meokdan at +9), not dice.

## 8. What didn't fire

- **Xin Yue's Chastise Heretic** (reaction: counteract a divine spell cast within 60 ft, 1d10 persistent mental on success). Zhen cast **Sacred Nimbus (divine) and Earth's Bile (divine) within range repeatedly**, and the reaction never appeared. Her printed **Vampiric Feast, Crisis of Faith, Fly and Spiritual Armament** were also never cast. She spent her actions on Divine Wrath, two Harms and one shortsword crit.
- **Near-Death Experience** never triggered, because she never dropped anyone.
- **Field of Past Regrets**: the aura was live (+1 vs mental on PC saves; weakness 3 to mental), but nobody dealt mental damage.
- **The Chewer's Stunning Flurry stun** (Fort DC 22, incapacitation): both fists hit Kaelen in round 1 and the stun save was never called. It wouldn't have changed much, since Kaelen never acted, but it was a free rider.
- **Meokdan Snack / Quick Snack** (bite heals 1d8+8): never used in phase 2.
- **Six Meokdan in phase 1**: removed by Zhi Hui's roots before acting.

**Headline**: tonight was honest Elite-template tuning (Trivial → Moderate → Severe by the re-priced budget, and Foundry's own XP awards agree to the point). The party's one real danger came from target concentration on a downed, prone monk in a Moderate fight. The table, the GM and the player all saw it coming and chose to let it play out.
