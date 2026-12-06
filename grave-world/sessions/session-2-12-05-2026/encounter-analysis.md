# Encounter Analysis — Session 2 (Grave World, SF2e)

**Party**: 5 PCs, level 1. HP pool **77**: AIGIS-7 18, HuDat 16, Darmacius 15, Kez 15, Vax 13. *(Darmacius's max is 15 in this export; S1's sheet said 16.)*
**5-player thresholds (PL 1)**: Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.
**XP by relative level**: PL−2 = 20 · PL−1 = 30 · PL = 40 · PL+1 = 60 · PL+2 = 80.
**Sources**:
- `rolls.txt`: Foundry export v2 with a single header, so no double paste. The `# max-HP` block marks every creature `exact`.
- Book stat blocks: `sf2e/guilt-of-the-grave-world-bestiary/` (fire extinguisher, scrap rat visionary, *faltering* sapient green orb) and `sf2e/alien-core-bestiary/` (botnib, scrap rat).
- Level medians: the pack-derived table from the S1 analysis (2,893 NPCs across the local PF2e and SF2e packs).
- Per-PC damage: the five per-fight combat reviews, each checked against `hp delta`.

> **Headline**: a step up from S1. **Two Moderate fights** (the visionary and the green orbs), **two Low**, and a starship escape. The as-run XP matched the book XP on every creature fight. Cody's changes were real but cancelled out:
> - **Bigger**: botnibs ran at 12 HP instead of 8, the visionary at 40 instead of 30.
> - **Softer**: the botnibs' Thunderstrike DC was 14 instead of 16, the visionary's Scrap Spray did **2d4 instead of 3d6** and its scrap shot hit at +10 instead of +12, and the extinguishers' foam did 1d4+2 instead of 1d8+2.
>
> The most dangerous fight was the **Low** one. The fire extinguishers took **61% of the party's HP pool**: a natural 20 put Darmacius on 3 HP in round 1, and three foam cones caught four or five PCs each. The **Moderate** green orbs never touched anyone.

---

## 1. THE VERDICT

### Per-creature effective level

Each axis's level is the highest level whose pack median is at or below the as-run value. Below level −1 it's extrapolated, as in S1. **Effective level is the median of the axes.**

| Pack medians | L−1 | L0 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| HP | 8 | 15 | 20 | 30 | 45 |
| AC | 15 | 15 | 16 | 17 | 18 |
| Best Strike | +6 | +7 | +8 | +10 | +11 |
| Damage/hit | 3.5 | 4.5 | 5.5 | 8.5 | 10.5 |
| Spell/ability DC | 15.5 | 16 | 17 | 18 | 20 |

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Animated fire extinguisher | 1 | 20 (+hardness 3) → 1 | 16 → 1 | +6 → −1 | 5.5 → 1 | 15 (foam) → −2 | **1 (PL)** | 40 → **40** |
| Botnib | −1 | 12 → −1 | 14 → −2 | +7 → 0 | 4.5 → 0 | 14 (Thunderstrike) → −2 | **−1 (PL−2)** | 20 → **20** |
| Scrap rat | −1 | 10 → −1 | 14 → −2 | +6 → −1 | 4.5 → 0 | 13 (grenade) → −2 | **−1 (PL−2)** | 20 → **20** |
| Scrap rat visionary | 2 | 40 → 2 | 17 → 2 | +10 → 2 | 6.5 (tail) → 1 | 18 (Scrap Spray) → 2 | **2 (PL+1)** | 60 → **60** |
| Faltering sapient green orb | 1 | 20 → 1 | 16 → 1 | +8 → 1 | 5.5 → 1 | — (Bitter Mist never used) | **1 (PL)** | 40 → **40** |
| *Amaranth* (starship hazard) | 1 | 50 → 3 | 18 → 3 | +9 → 1 | 10 → 2 | — (Scan is a check, Arcana +14) | **2–3 (median 2.5)** | 40 → *see note* |

### Per-fight verdict

| Fight | XP at book levels (+tier) | XP at as-run levels (per creature) | **VERDICT** | Grind (enemy HP) | Threat (% of 77 pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| 1 · Fire extinguishers | 2 × 40 = **80 (Low)** | 2 × 40 (L1, PL) = **80** | **LOW** | 40 (+15 soaked by hardness) | 47 = **61%** | 21 (Vax) | 3 |
| 2 · Botnibs | 4 × 20 = **80 (Low)** | 4 × 20 (L−1, PL−2) = **80** | **LOW** | 48 | 36 = **47%** | 4 (Vax) | 2 |
| 3 · Scrap rats + visionary | 3 × 20 + 60 = **120 (Moderate)** | 3 × 20 (L−1) + 60 (L2, PL+1) = **120** | **MODERATE** | 70 | 35 = **45%** (+4 to the turret) | 19 (Vax) | 3 |
| 4 · Green orbs | 3 × 40 = **120 (Moderate)** | 3 × 40 (L1, PL) = **120** | **MODERATE** | 60 | 0 = **0%** | 0 | 2 |
| 5 · *Amaranth* chase | 40 (Trivial) | L2 → 80 (Low), L3 → 120 (Moderate) | **LOW–MODERATE (unpriced, see note)** | escape objective | Nova Rush 35 of 65 through shields = **54% of the ship** | 21 (hull patches: Darmacius 13 + 8) | 5 |

**Fight 5 note.** The as-run axes split evenly: HP and AC read level 3, the beam level 1–2. The median is 2.5, so the price is **80 (Low) at L2 or 120 (Moderate) at L3**, and I can't honestly pick one. Those medians are also creature medians applied to a starship hazard against a ship's 65 HP. Treat this as the least reliable number in the report. The fight was scored on escape points, not damage: the *Amaranth* ended at 22 of 50 HP and nobody tried to kill it.

**Gaps between the verdict and the threat:**
- **Fight 1 (Low, 61%)**: the biggest gap of the session. Nearly all the threat came from **area damage**. Three Auto-Fire foam cones each forced three to five saves, and **31 of the 47** damage came from them. On top of that, a **natural-20 hose whip did 12 to Darmacius** in round 1, putting him on 3 of 15 HP. The extinguishers also take three rounds to kill, because hardness 3 soaked 15 points until each dropped below half HP. Cody softened the foam (1d4+2, not the book's 1d8+2). At book damage the cones would have done roughly 10–15 more across the fight.
- **Fight 2 (Low, 47%)**: one botnib turn did most of it. Botnib B **crit AIGIS on a natural 20** (10), and botnib D's Thunderstrike met a **natural 1** from HuDat (12, leaving them on 3 HP). The botnibs' dice ran warm (mean natural 13.1). The fight still lasted only two rounds, because Kez's Get 'Em found their fire weakness and Darmacius's next Area Fire killed two of them.
- **Fight 3 (Moderate, 45%)**: about right for Moderate. The visionary's opening **critical scrap shot did 12 to Kez** (leaving her on 3). Cody ran it **harder in HP and tail, softer in spray and shot**: the Scrap Spray did 2d4 instead of 3d6, about 5 less per target per cone across two cones. That trade kept the fight inside the Moderate band instead of above it.
- **Fight 4 (Moderate, 0%)**: Moderate on paper, nothing in practice. The party won initiative (Kez 21, AIGIS 20, Darmacius 19, HuDat 14 against the orbs' 12, 12 and 8). Orb A was dead before any orb acted, orb C died before its turn, and orb B's two slams (+8 against AC 18) missed. **Bitter Mist, the faltering orb's signature ability, never fired.**
- **Fight 5**: the *Amaranth* beam hit three times out of five for 12, 20 (a natural 20) and 16 (a crit that only critted because its Scan made the ship off-guard; Foundry tagged off-guard ESSENTIAL). Darmacius patched back 21. The ship ended at about 30 of 65 HP after shields.

---

## 2. Per-creature tables — book → as run

### Defence
| Creature | HP | AC | Saves (F/R/W) | Resist / weak / hardness | Template |
|---|---|---|---|---|---|
| Animated fire extinguisher | 20 → 20 | 16 → 16; **12 once below half HP** (construct armor breaks) | 4/7/2 → Reflex +7, Will +2 seen | Hardness 3 → applied (15 points soaked across the fight) | Book |
| Botnib | **8 → 12** | 14 → 14 | 5/8/6 → Reflex +8 | Resist cold/electricity 1, weak fire 2 (cold iron 2) → all applied | **+4 HP** |
| Scrap rat | 8 → 10 | 14 → 14 | 5/8/2 → Will +2 seen (crit fail on Injury Echo) | — | +2 HP (same as S1) |
| Scrap rat visionary | **30 → 40** | 17 → 17 | 7/11/5 → Fortitude +7 seen | — | **+10 HP** |
| Faltering green orb | 20 → 20 | 16 → 16 | 4/7/2 → Reflex +7 | Immune bleed/cold/disease/poison (never tested) | Book |
| *Amaranth* | 50 (not in packs) | 18, 16 off-guard | Fort 12, Ref 6, Will 0 (header) | Shields 5, regaining 5 a round | Not in local packs |

### Offence
| Creature | Strike (book → as run) | Damage per hit (book → as run) | DCs (book → as run) | Abilities seen / unused |
|---|---|---|---|---|
| Animated fire extinguisher | Hose Whip +6 → +6 | 1d6+2 (5.5) → same | Auto-Fire foam DC 15 → 15 | Foam **1d8+2 (6.5) → 1d4+2 (4.5)**. Hose Whip and Auto-Fire both used. |
| Botnib | Bite +7 → +7 | 1d4+2 (4.5) → same | Innate spell DC **16 → 14** | Thunderstrike ×2, Bite. **Unstable Spark, Electric Arc and Glitch Aura never appeared.** |
| Scrap rat | Tail +6 → +6 | 1d4+2 → same | Frag grenade DC 13 | One grenade (in book); tail ×3 |
| Scrap rat visionary | Scrap Shot **+12 → +10**; Scrappy Tail **+7 → +9** | Shot 1d10 → same; tail **1d6+2 → 1d6+3** | Scrap Spray DC 18 → 18 | Scrap Spray **3d6 (10.5) → 2d4 (5)**, used twice with no recharge |
| Faltering green orb | Slam +6 → **+8** | 1d6+2 → same | Bitter Mist (DC not logged) | Slam ×2, both missed. **Bitter Mist never fired.** |
| *Amaranth* | Antimatter Beam +9 | 2d6+3 void (10) | Scan: Arcana +14 against the ship's Will DC 14 | Scan made the ship off-guard 4 times in 5 rounds |

**Creature verdicts**: the extinguishers and orbs ran at book (the orb slam +2 was the only bump). The botnibs had **more HP and a weaker spell DC**. The visionary had **more HP and a better tail, but a weaker gun and a much weaker spray**. None of the changes was large enough to move an effective level.

---

## 3. Per-fight threat detail

| Fight | Damage taken (by PC) | Concentration | Low point | Healing in combat / after |
|---|---|---|---|---|
| 1 | Darmacius **21**, HuDat 10, Vax 9, AIGIS 5, Kez 2 | **Darmacius 45%**, all of it on a 15-HP caster | Darmacius **3/15** (round 1) | 21 in combat (Transfer Vitality 10 + 4, Infusion 7) · ~26 after; Kez's Treat Wounds failed |
| 2 | HuDat **12**, AIGIS 10, Kez 8, Vax 6 | Spread out; the big hits were luck (a natural 20 against AIGIS, a natural 1 by HuDat) | HuDat **3/16** | 4 in combat · ~34 after (Treat 12, Infusion 9, Vitality Network 10, medpatch) |
| 3 | Kez **12**, HuDat 12, Vax 8, AIGIS 4, Darmacius 3 (+ turret 4) | Kez and HuDat | Kez **3/15** (round 1) | 19 in combat (Heal 11, Vitality 8) · ~34 after (Treat 11, Infusion 20, Vitality Network 3) |
| 4 | none | — | — | 0 |
| 5 | Nova Rush 48 rolled, 35 through shields | the ship | ~30/65 at the end | 21 (hull patches) |

**Nobody dropped.** Three different PCs hit 3 HP in round 1 or 2 of a fight. That is the honest danger signal of the session: at level 1, one critical takes a backliner from full to one more hit from down. **Vax's in-combat healing (44 HP across three fights) is what kept those from turning into drops.**

---

## 4. Per-PC damage contribution (HP actually removed, capped at what each enemy had left)

| PC | F1 | F2 | F3 | F4 | Creature total | Share | Kills |
|---|---|---|---|---|---|---|---|
| **AIGIS** | 7 | 15 | 22 | 18 | **62** | 29% | 7 (ext B, botnib B, rats A–C, orbs A and B) |
| **Darmacius** | 16 | 22 | 18 | 9 | **65** | 30% | 2 (botnibs A and D) |
| **HuDat** | 17 | 0 | 6 | 14 | **37** | 17% | 3 (ext A, visionary, orb C) |
| **Kez** | 0 | 6 | 22 | 6 | **34** | 16% | 0 |
| **Vax** | 0 | 5 | 2 | 13 | **20** | 9% | 1 (botnib C) |
| **Total** | 40 | 48 | 70 | 60 | **218** | | |

*(F3 split: Kez 12 on the visionary + 10 on rats; AIGIS 10 visionary + 12 rats; Darmacius 10 Hydraulic Push + 8 Injury Echo on rat A; HuDat 6 effective of a 9-point kill shot.)*

**Darmacius did the most creature damage in the party (65, 30%)**, narrowly ahead of AIGIS. Most of it came in three big casts: the 13-point critically failed Injury Echo on extinguisher A, the Area Fire that killed two botnibs at once (18), and Hydraulic Push for 10. AIGIS converted damage into kills best, because the turret took the last hit on seven enemies. Kez's 34 undercounts her, since her Get 'Em and Aids sit under other people's numbers (see §5).

**Fight 5** isn't comparable: hits scored escape points, not damage. Escape points: **Vax 4** (Tactical Withdrawals), **HuDat 3** (including a 2-point crit), **Kez 2** (including the 10th), **AIGIS 1**. Darmacius scored no points but kept the ship alive (21 HP patched) and set up a point with his Scan (§5).

---

## 5. What the control package bought

The levers were Kez's Get 'Em (+1 status to attack), Aid (+1 or +2 circumstance), off-guard (from Darmacius's and AIGIS's Scans in the chase), Digital Assessment (+1 AC against the visionary) and the turret's cover.

| Tier | Count | Flips |
|---|---|---|
| **1 — Marginal** (one effect removed) | **3** | Get 'Em: Kez's Lead by Example shot on **rat B** (miss → hit, exactly on the number), and Kez's Aid strike on **orb B** (hit → crit, giving AIGIS +2). Off-guard: HuDat's round-3 missile on the *Amaranth* (miss → hit, **by +0**). |
| **2 — Package** (every party buff removed) | **3** | The same three: no roll needed two effects at once to flip. |
| **3 — Participation** | Get 'Em in 2, off-guard in 1 | |

- **Foundry's `MM :: ESSENTIAL` tags agree exactly**: Get 'Em ×2 and off-guard ×1 on party rolls. There's also one ESSENTIAL off-guard on the enemy side: the *Amaranth*'s round-5 crit on the Nova Rush, its own Scan buying it 8 extra hull damage.
- **Annotation coverage**: 25 of 56 party attack rolls carried a party modifier. That's a small, early-level sample, so there's no extrapolation worth publishing.
- **Damage value of the flips**: the rat B flip was worth **9** (it put B on 1 HP for AIGIS's kill). The orb B crit Aid was worth **0**: AIGIS's aided shot still missed and the kill came on his next shot. The off-guard flip was worth **an escape point**, the sixth. The off-guard on that shot most likely came from **Darmacius's round-2 Scan**, the one he rerolled with a hero point (19), which is the last successful Scan before the shot.
- **Get 'Em's flat damage**: Kez's own Lead by Example hits add her +3 (4 creature hits, about 12 damage). Allies add +1 per hit (AIGIS 3 hits, one a crit, about 4). That's about **16 extra damage** that never shows up as a flip.
- **Defensive**: the turret's greater cover and Darmacius's Take Cover raised the AC on 3 enemy attacks, and **none of those attacks would have hit without it**. Digital Assessment's +1 AC was never tested: after it went up, the visionary's only shot was at HuDat, who wasn't under it.
- **Aid on skill checks** (the chase): Kez's natural-20 Aid gave Vax +2 for escape point 7, and Vax's natural-20 Aid gave Darmacius +2 on the critical patch. Foundry doesn't annotate skill-check degrees for piloting, so I can't prove whether either flipped a result.

---

## 6. In-combat healing (downtime excluded)

| Healer | In combat | Method | Recipients |
|---|---|---|---|
| **Vax** | **44** | Transfer Vitality (10, 4, 4, 8), two-action Infusion (7), two-action Heal (11) | Darmacius 14, Kez 15, HuDat 15 |
| Darmacius | 21 (ship) | Patch (13, 8 critical) | Nova Rush |
| Kez | 0 in combat | Treat Wounds ×3 between fights (12, 11, one failure) | HuDat, Darmacius |

**Every in-combat creature heal was Vax's, and it went exactly where the damage concentrated** (Darmacius after the natural 20, Kez after the critical scrap shot, HuDat after the natural-1 Thunderstrike). Downtime healing was about 94 more between fights (Treat Wounds, Infusions, Vitality Network, medpatches, and one Heal spell on himself). The party went into every fight at or near full.

---

## 7. Roll analysis

**Enemy modifiers are visible on this table** (checked: `Modifier +9 :: 1d20 + 9`), so DM luck is measured.

| Enemy | n | Mean natural | z | 20s / 1s |
|---|---|---|---|---|
| Fire extinguishers | 3 | 15.0 | +1.35 | 1 / 0 |
| Botnibs | 7 | 13.1 | +1.21 | 1 / 0 |
| Scrap rat visionary | 4 | 11.3 | +0.26 | 0 / 0 |
| Scrap rats | 3 | 6.7 | −1.15 | 0 / 0 |
| Green orbs | 2 | 8.5 | −0.49 | 0 / 0 |
| *Amaranth* | 10 | 9.7 | −0.44 | 1 / 2 |
| **All enemy rolls** | **29** | **10.9** | **+0.37** | |
| Enemy saves against PC effects | 17 | 11.3 | +0.57 | 0 / 1 |

Overall the DM's dice were average. The two "Low but hurt" fights (extinguishers and botnibs) are where the enemy dice ran warm, with one natural 20 in each.

| PC | Attacks (n, mean, z) | Saves | Skills |
|---|---|---|---|
| AIGIS | 14 · **12.5 · +1.30** (2 nat 20s) | 5 · 12.8 | 12 · 10.8 |
| Kez | 15 · 9.1 · −0.96 (2 nat 1s) | 2 · 13.5 | 9 · 11.0 |
| HuDat | 19 · **8.2 · −1.73** | 5 · **5.6 · −1.90** | 1 · 3 |
| Darmacius | 2 · 16.5 (Hydraulic Push, Electric Arc) | 4 · 9.0 | 15 · 8.8 · −1.14 (2 nat 1s) |
| Vax | 2 · 14.5 | 6 · 9.0 | 9 · **14.0 · +1.82** |

*(First die on rerolls. Darmacius's cantrips are mostly enemy-save spells, so they're in the enemy-save line, not his attacks.)*

- **HuDat had a cold night on both sides**: their attacks averaged 8.2 (the d20 averages 10.5) and their saves 5.6, including the natural-1 Thunderstrike. Every hero point they spent was on a miss.
- **AIGIS ran hot**, which is part of why the turret took seven kills.
- **Vax's skill dice were hot** (mean 14.0), which carried the chase.
- **Saves against Darmacius's effects**: the extinguishers and rats rolled Will at +2 against his DC 17 and failed or critically failed four times out of four. That's where his 13-point and 8-point Injury Echoes came from. Not much luck either way; he was targeting the worst save his free Recall Knowledge had told him about.

---

## 8. What didn't fire

- **Faltering green orbs: Bitter Mist** (their once-a-minute mist, the faltering orb's only special ability). Initiative and two crits meant none of them got to use it.
- **Botnibs: Glitch Aura, Unstable Spark and Electric Arc.** The aura (tech items struggle within 20 ft) would have hit a party with a tech-heavy kit. Either Cody didn't apply it or it never triggered; it never appears in the log.
- **Scrap rats: Scoring** (the tail gains deadly, hampering and razing against tech). It needs a tail hit, and all three tail Strikes missed.
- **Scrap rat visionary**: no grenade from Dangerous Recycling. It used Scrap Spray twice.

---

### Pre-publish checklist
- [x] Per-creature effective-level table, every creature, axes against pack medians, effective level = median.
- [x] The verdict table is first, with book XP and as-run XP per-creature arithmetic. VERDICT comes only from the as-run tier. Fight 5 is explicitly marked unpriced because its median falls between two tiers.
- [x] No verdict word outside the as-run tier. "Most dangerous" and "0%" describe threat, not classification.
- [x] Thresholds for 5 PCs at PL 1 are written out.
- [x] Defence and offence tables for every creature.
- [x] Flips in three tiers, cross-checked against `MM :: ESSENTIAL`, converted to damage, plus Get 'Em's flat damage.
- [x] Healing split into in-combat and downtime.
- [x] Enemy modifier visibility grepped: visible.
