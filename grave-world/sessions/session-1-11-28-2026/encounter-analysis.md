# Encounter Analysis — Session 1 (Grave World, SF2e)

**Party**: 5 PCs, level 1. HP pool **78**: AIGIS-7 18, Darmacius 16, HuDat 16, Kez 15, Vax 13.
**5-player thresholds (PL 1)**: Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.
**XP by relative level**: PL−2 = 20 · PL−1 = 30 · PL = 40 · PL+1 = 60.
**Sources**: `rolls-backup.txt` (Foundry export v2, single header, no double paste). Exact max HP comes from the export's own `# max-HP` block, and attack and save margins from CTX lines. Book stat blocks are in `sf2e/alien-core-bestiary/`. Level medians were computed from **2,893 NPCs** across the local PF2e and SF2e packs; SF2e uses the same creature-building math.

> **Headline**: it's early, but the picture is clear. **All three fights were Low or Trivial as run.** The party took **32%, 28% and 4%** of its HP pool, and nobody went below half HP. Cody ran the fights **slightly easier than the book** (zombies at AC 12 instead of 15, scamps without their physical resistance) and the rats **slightly tougher** (10 HP, not 8). The scamps were the fight that the as-run numbers moved: book **Moderate**, as run **Low**.

---

## 1. THE VERDICT

### Per-creature effective level

Each axis's level is the highest level whose pack median is at or below the as-run value. Below level −1, it's extrapolated at about −1 AC or DC per level. Effective level is the median of the axes.

| Pack medians | L−1 | L0 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| HP | 8 | 15 | 20 | 30 | 45 |
| AC | 15 | 15 | 16 | 17 | 18 |
| Best Strike | +6 | +7 | +8 | +10 | +11 |
| Damage/hit | 3.5 | 4.5 | 5.5 | 8.5 | 10.5 |
| Spell/ability DC | 15.5 | 16 | 17 | 18 | 20 |

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Scrap rat | −1 | 10 → −1 | 14 → −2 | +6 → −1 | 4.5 → 0 | 13 (grenade) → −2 | **−1 (PL−2)** | 20 → **20** |
| Hardlight scamp | 1 | 16 → 0 | 15 → 0 | +9 → 1 | 4.5 → 0 | 17 → 1 | **0 (PL−1)** | 40 → **30** |
| Cybernetic zombie | −1 | 40 → 2 | 12 → −4 | +6 → −1 | 5.5 → 1 | 15 (Self-Destruct) → −2 | **−1 (PL−2)** | 20 → **20** |

### Per-fight verdict

| Fight | XP at book levels (+tier) | XP at as-run levels | **VERDICT** | Grind (enemy HP) | Threat (% of 78 pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| 1 · Scrap rats | 4 × 20 = **80 (Low)** | 4 × 20 (L−1, PL−2) = **80** | **LOW** | 40 | 25 = **32%** | 6 | 2 |
| 2 · Hardlight scamps | 3 × 40 = **120 (Moderate)** | 3 × 30 (L0, PL−1) = **90** | **LOW** | 48 | 22 = **28%** | 6 | 2 |
| 3 · Cybernetic zombies | 3 × 20 = **60 (Trivial)** | 3 × 20 (L−1, PL−2) = **60** | **TRIVIAL** | 120 (30 of it from weaknesses) | 3 = **4%** | 3 | 3 |

**Gaps between the verdict and the threat:**
- **Fight 1 (Low, 32%)**: about what Low should feel like. The threat came from round 1. Three of the four rats tried to Tumble Through and two failed twice each, but the rats landed a natural-20 Tumble and a critical on Kez. Then the frag grenade hit four PCs, the one area attack of the session.
- **Fight 2 (Low, 28%)**: the as-run drop from Moderate is a one-level slide. Without physical resistance 2 the scamps are effectively 16 HP, with AC 15 and damage at level 0. The 28% was nearly all one scamp (B) beaming Darmacius twice for 6. That concentrated **12 of 16 HP on the party's caster**: real danger to one PC, not the party.
- **Fight 3 (Trivial, 4%)**: the most HP of the night (120) but no teeth. The zombies hit at +5 and +6 against AC 18, and **three of their ten attacks were natural 1s**. Once Darmacius's Recall Knowledge found the weaknesses, three of the last five damage applications each carried +10.

---

## 2. Per-creature tables — defence and offence (book → as run)

### Defence
| Creature | HP | AC | Saves (F/R/W) | Resist / weak | Template |
|---|---|---|---|---|---|
| Scrap rat | 8 → **10** | 14 → 14 | 5/8/2 → as book | — | +2 HP, otherwise book |
| Hardlight scamp | 16 → 16 | 15 → 15 | 2/7/5 → as book | **Physical 2 → not applied**; weak electricity/force 2 (never triggered) | Book, minus resistance |
| Cybernetic zombie | 40 → 40 | **15 → 12** | 5/6/2 → as book (Will +2 on Darmacius's Injury Echo save) | Weak slashing/electricity 10, applied ✓ | **AC −3** |

### Offence
| Creature | Strike (book → as run) | Damage | DCs | Abilities seen |
|---|---|---|---|---|
| Scrap rat | Tail +6 → +6 | 1d4+2 (4.5) → same | Frag grenade Area Fire DC 13 | Tumble Through ×6; grenade ×1 |
| Hardlight scamp | Beam +9 → +9 | 1d4+2 force (4.5) → same | Ricochet DC 17 | Ricochet ×2; Freeze and Holospark never used |
| Cybernetic zombie | Fist **+4 → +5**, laser +6 → +6 | 1d6+2 (5.5) / 1d6 fire (3.5) → same | Self-Destruct DC 15 | Self-Destruct posted ×2 and caught no one |

**Template verdicts**:
- **Rats**: book with +2 HP.
- **Scamps**: book with the physical resistance dropped. With it, Needle Darts would have left scamp B on 1 HP, and Vax's two 2-damage Ricochets would have done 0.
- **Zombies**: book except AC 12, which is 3 lower. At AC 15 one hit would have missed (AIGIS's 10 on zombie B, which hit by exactly +1); every other hit still lands.

Nothing here is a scaled boss. It's AP-opener tuning, nudged both ways.

---

## 3. Per-fight detail

| Fight | Damage taken (who) | In-combat heal | Margin (pool + heal − taken) | Concentration |
|---|---|---|---|---|
| 1 | HuDat 10 · Kez 6 · AIGIS 3 · Vax 3 · Darmacius 3 | Vax → Kez 6 | 78 + 6 − 25 = **59** | Spread out. HuDat took the tail and the grenade. |
| 2 | **Darmacius 12** · Vax 4 · Kez 2 · AIGIS 2 · HuDat 2 | Vax → Darmacius 6 | 78 + 6 − 22 = **62** | **Darmacius took 55%**, from one scamp. |
| 3 | HuDat 3 | Vax → HuDat 3 | 78 + 3 − 3 = **78** | — |

---

## 4. Per-PC damage contribution (applied, overkill-capped)

| PC | Rats | Scamps | Zombies | **Session** | Share |
|---|---|---|---|---|---|
| **Darmacius** | 7 | 21 | 29 | **57** | **27.4%** |
| HuDat | 10 | 8 | 31 | 49 | 23.6% |
| AIGIS-7 | 10 | 7 | 26 | 43 | 20.7% |
| Kez | 10 | 8 | 12 | 30 | 14.4% |
| Vax | 3 | 4 | 22 | 29 | 13.9% |
| **Total** | 40 | 48 | 120 | **208** | |

- **Darmacius leads the party**, helped by cold enemy saves (see §7). Plasma-cannon Area Fire hit 2 targets twice (14 + 10). Then the slashing Injury Echo critical failure: 5 doubled plus the weakness made 20, capped to 19, for the kill.
- **Kills**: HuDat 3, AIGIS 3, Darmacius 2, Kez 1, Vax 1.
- **Weakness damage**: Darmacius +10, Vax +10 and AIGIS +10 (capped to 8). **28 of the 120 zombie HP came from weaknesses** that Darmacius's Recall Knowledge revealed.
- Kez's +1 from Get 'Em is credited to Kez (2 points), not to HuDat.

---

## 5. What the control package bought

| Tier | Count | Detail |
|---|---|---|
| **1 — Marginal** (Foundry `MM :: ESSENTIAL`) | **1** | Get 'Em +1 turned Kez's shot on rat D from a hit into a critical (margin +10 → +9 without it). |
| **2 — Package** | **1** | No other party-supplied modifier changed an outcome. AIGIS's greater cover (AC 22) saw two scamp attacks at −9 and −14, which still miss at AC 18. Digital Assessment's +1 AC against scamp C was never tested, because C only cast Ricochet. |
| **3 — Participation** | 1 | — |

- **Damage value of the flip**: the critical applied 16 to a 10-HP rat. A normal hit would have done about 8, leaving rat D on 2. The flip is worth 2 HP, plus killing the rat a turn early.
- **Flat damage, which never shows as a flip**:
  - Kez's Lead by Example **+3 status damage** on her own Strikes added 9 HP that actually came off (scamp C, zombie C, zombie B). It added 0 on the rat, which died either way.
  - The allies' **+1** landed twice, and **both were killing blows**: scamp C and zombie C, each left on exactly 1 HP by HuDat.
  - About **11 HP** in total, roughly 5% of party damage, with two kills that otherwise don't happen that turn.
- **Annotation coverage**: Foundry annotated Get 'Em only on Kez's own rolls. The allies' +1 attack bonus appears on 0 of HuDat's 2 attacks against her targets. Those attacks hit by +2 and +3, so no flips were hidden.
- **Debris Zone** doesn't show up in any roll. Its value was positional: it stopped rat C from Stepping out (Darmacius's ruling), and that rat was the one with the grenade. It also slowed zombie A to 10 feet a turn.

---

## 6. Healing — in combat vs downtime

| | Healer → HP | Method | Recipient |
|---|---|---|---|
| **In combat** | Vax **15** | Transfer Vitality 6 + 6 + 3 | Kez, Darmacius, HuDat |
| **Downtime** | Vax **31** | Infusion 7 + 4 × 1; Vitality Network 6 + 2 + 2 + 6; Treat Wounds 4 (rolled 14, crit) | Everyone |

Vax was the only healer, and in-combat healing went to whoever had just been hit hardest. Everyone ended both damaging fights at full HP.

---

## 7. Roll analysis (natural d20)

| PC | Attacks n / mean / z | Skills n / mean / z | Saves n / mean |
|---|---|---|---|
| AIGIS-7 | 7 / 11.4 / +0.43 | 8 / **13.5 / +1.47** (natural 20 on the station) | 2 / 7.0 |
| Darmacius | 1 / 12.0 (spell attack) | 2 / 10.5 | 1 / 17 |
| **HuDat** | **12 / 6.6 / −2.35** (p ≈ 0.01) | 1 / 7 | 2 / 9.5 |
| Kez | 6 / 11.3 / +0.35 | 11 / 9.0 / −0.86 | 1 / 12 |
| Vax | — (all spells) | 5 / **14.4 / +1.51** | 2 / 11.0 |

- **HuDat was the coldest attacker at the table and still came second in damage.** Twelve attack naturals averaged 6.6, with one natural 1 rerolled into a 19. Expert +9 against AC 12–15 meant 5s and 6s still hit. With average dice, HuDat probably leads the damage table.
- **Enemy saves against Darmacius**: 6 saves, mean natural **7.3, z −1.35**, including the natural 1 on Injury Echo. Enemies rolled low against his DC 17, and that helped both Area Fire volleys and the 20-point kill.
  - **Flat-10 counterfactual**: about **−12 damage** for Darmacius.
    - Both scamps save against Area Fire: 7 + 7 becomes 3 + 3, so −8.
    - The zombie fails Injury Echo instead of critically failing: 5 + 10 = 15, not 20, so −4, and B survives on 4.
    - So luck gave him roughly a fifth of his 57. Without it he's at about 45, behind HuDat's 49, whose own dice ran cold. **The damage lead is partly dice on both sides.**
- **Enemy saves against Vax**: 7 saves, mean **12.9, z +1.08**, slightly hot against his Ricochet.
- **Enemy attacks** (modifiers visible in this export; I grepped to check): rats 11.3, scamps **7.8**, zombies 9.5 with three natural 1s. The GM's dice were average to cold.

---

## 8. What didn't fire

- **Hardlight scamps**: Holospark (Fortitude DC 17 rider), Blur, Figment, and Freeze as an action (its card was posted as information only). They also left their electricity and force weakness untested; AIGIS's volt thrower only came out against the zombies.
- **Cybernetic zombies**: Self-Destruct posted twice and caught no one. By the rules, the electricity damage that killed zombie A disables its cybernetics, so that explosion arguably shouldn't have happened. The DC 15 Disable a System on their cybernetics was never tried.
- **Scrap rats**: Scoring (extra effect against tech targets) never visibly applied. Only one rat ever used a grenade.

---

### Pre-publish checklist
- [x] Per-creature effective-level table, every creature, read against pack medians.
- [x] Verdict table first, with book XP, as-run XP (per-creature math) and VERDICT = as-run tier.
- [x] No verdict wording other than the as-run tier.
- [x] Thresholds for 5 PCs at PL 1 written out.
- [x] Defence and offence tables for every creature.
- [x] Flips in three tiers, damage-capped, flat damage counted.
- [x] Healing split in combat vs downtime.
- [x] Enemy modifier visibility grepped: visible.
