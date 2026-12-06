# Session 32 — Encounter Analysis

**Source**: `rolls-backup.txt`, the speaker-attributed Foundry export, one header and no double paste. It covers two fights: Sephone's basement and the skirmish at the ranch, which stopped after Round 1.
**Party**: 5 PCs. **PL 8 for Encounter 1**; the party levelled immediately after, so **PL 9 for Encounter 2**.
**5-PC thresholds**: Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.
**Level medians**: built from 5,632 NPC JSONs in the local packs (`pf2e/*bestiary*` plus Monster Core). For each axis, the level is the highest level whose median is at or below the observed value.

| Lvl | HP | AC | Strike | Dmg/hit | DC |
|---:|---:|---:|---:|---:|---:|
| 3 | 45 | 18 | +11 | 10 | 20 |
| 4 | 60 | 21 | +13 | 12 | 21 |
| 5 | 75 | 21 | +15 | 13.5 | 22 |
| 6 | 95 | 23 | +17 | 15 | 24 |
| 7 | 115 | 25 | +18 | 17 | 25 |
| 8 | 135 | 26 | +20 | 18 | 26 |
| 9 | 155 | 27 | +21 | 20 | 28 |
| 10 | 175 | 29 | +23 | 22 | 29 |
| 13 | 235 | 33 | +27 | 27 | 33 |

---

## 1. THE VERDICT

> **Correction (Pax, 2026-12-06).** The first version ran every creature through the median-of-axes grid. That read the Elite Sephone as **L8**, because two of her axes were a staff she never used, and read the book-exact Kylixes as L3, which priced them at 0 XP. That was wrong. **Where a creature matches its book block, or a standard template applied exactly, its effective level is the book level plus the template.** The grid is for spotting custom scaling, and Kaazz did none: everything ran as printed except Sephone, a clean Elite.

| Fight | XP at book levels (+tier) | XP at as-run levels (per creature) | **VERDICT** | Grind | Threat (% of pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| **1. Sephone's basement** (PL 8) | Sephone L9 60 + Instillo L8 40 + Kylix L4 10 ×2 = **120, Moderate** | Sephone **Elite L10 (PL+2) 80** + Instillo L8 40 + Kylix L4 10 ×2 = **140** *(155 if the summoned Flame Drake, L5, is priced at 15; Foundry awarded 157)* | **MODERATE** (high; 10 short of Severe, or Severe if the drake counts) | 476 HP cleared (incl. 15 absorbed) | **108 / 486 = 22%**, 57% of it on Bai Feng | 86 HP | 5 |
| **2. Ranch skirmish** (PL 9, **unfinished**) | Knight L7 20 ×3 + Brigade L8 30 ×3 = **150, Severe** | All six ran as printed: **150** | **SEVERE** (provisional) | 471 of 735 dealt in Round 1 (64%) | **17 / 560 = 3%** to PCs, but **121 to the party's troops** | ~16 (fast healing to Cy) | 1 so far |

**Why the verdicts differ from the threat column:**
- **Encounter 1 rates Moderate-to-Severe, but the party took only 22% of its pool.** The gap is action denial. The Instillo died in Round 2, before Containment or Paralyze came out. **Both of Sephone's Round 5 casts were denied**, one by Bai Feng's Reactive Strike crit and one by a failed flat check while grabbed. Then Alpha's crit ended the fight that turn.
- **Encounter 2 is Severe on paper but has barely touched the PCs.** All the damage went to troops. Four League troops fight for the party, and allied creatures aren't priced, so they lower the real difficulty.

---

## 2. Per-creature levels

| Creature | Book L | As run | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|
| **Sephone Haugini** | 9 | **Elite**: AC 28, DC 27, saves +2, 137 HP, +4 spell damage | **10 (PL+2)** | 60 → **80** |
| **Instillo** | 8 | as printed | **8 (PL+0)** | 40 → 40 |
| **Kylix** ×2 | 4 | as printed | **4 (PL−4)** | 10 → 10 each |
| Flame Drake | 5 | as printed (summoned by her spell) | 5 (PL−3) | 15, only if summons are priced |
| **Chelaxian Knight** ×3 | 7 | as printed | **7 (PL−2)** | 20 → 20 each |
| **Hellknight Cavalry Brigade** ×3 | 8 | as printed | **8 (PL−1)** | 30 → 30 each |

**Template verdicts:**
- **Sephone: clean Elite.** AC 26 → 28, DC 25 → 27, Fort/Ref +16/+19, HP 117 → 137 (+20 for her level band), Thunderstrike 5d12**+4**. She had her own spells; the payload was not rebuilt.
- **Everything else matched its book block** on HP, AC, saves, attacks, damage and DCs. Kaazz did no custom scaling this session.

---

## 3. Defence and offence, book → as run

**Defence**

| Creature | HP (source) | AC (from CTX) | Saves F/R/W |
|---|---|---|---|
| Sephone | 117 → **137** (export header, exact) | 26 → **28** | 14/17/15 → **16/19/17** (elite; Mystic Armor added +1 item on top) |
| Instillo | 135 → 135 (exact) | 26 → 26 | 14/15/18 → same |
| Kylix | 57 → 57 (exact) | 20 → 20 | 9/12/10 → same |
| Flame Drake | 75 → 75 (exact) | 22 → 22 (logged at 20 while Frightened 2) | — |
| Chelaxian Knight | 110 → 110 (exact) | 25 → 25 | 14/14/13 → same |
| Cavalry Brigade | 135 → 135 (exact) | 27 → 27 | 18/13/16 → same |

**Offence**

| Creature | Attack | Damage | DCs / payload as used |
|---|---|---|---|
| Sephone | staff +19 (unused) | — | **Thunderstrike 5d12+4 elec + 5d4 sonic (51 on Bai Feng)**, Breathe Fire 4d6+4 + Channel Hellfire 2d8+4 spirit, **Wall of Fire 4d6+4**, DC 27; Energy Absorption +15 |
| Instillo | mace +19 (unused) | — | Laughing Fit DC 26 (Cyrathul failed and was Slowed) |
| Kylix | Fist +12 (one miss) | — | Courteous Causerie (fascinated Alpha), Bane DC 21, Charm |
| Flame Drake | Fangs +12 while frightened (book +14) | — | one critical miss |
| Chelaxian Knight | **+18** ×4 (1 crit, 2 hits, 1 miss on Bai Feng) | 1d8+10: 36 crit, 14, 16 | Intimidating Strike missed |
| Cavalry Brigade | — | Lance Charge 3d8+14 (34), Stab 3d6+14 (28) | DC 26 / DC 23 |

**Enemy modifiers are visible in the log** (I checked by grepping the Strike lines: `Modifier +18`, `+12`). Enemy dice are below.

---

## 4. Per-PC damage

Damage is capped at each target's remaining HP using `hp delta`. Reverted applications are excluded.

### Encounter 1 — 476 total, which matches the enemy pool exactly (75 + 135 + 57 + 57 + 137 + 15 absorbed)

| PC | Damage | Share | Kills |
|---|---:|---:|---|
| **Bai Feng** | **192** | 40% | — |
| **Alpha** | **140** | 29% | **Flame Drake, charmer Kylix, Sephone** |
| Cyrathul (GM-run for all of it) | 72 | 15% | — (left the Bane Kylix on 14) |
| Zanthar | 46 (31 net of Energy Absorption) | 10% | — |
| Panacea | 26 capped (70 rolled) | 5% | **Instillo, Bane Kylix** |

- **Bai Feng**: 42 (drake crit), 33 (Reactive Strike on the Instillo), 52 (Flowing Spirit Strike, after the weakness was added back once), 22, and 43 (the disrupting crit on Sephone).
- **Panacea's** low capped share is the overkill rule at work. Both of her kills were finishing blows, landing 34 on 6 HP and 30 on 14 HP.

### Encounter 2 (Round 1 only, no kills yet) — 471 dealt

| PC | Damage | Share |
|---|---:|---:|
| **Zanthar** | **152** (Lightning Bolt 32 + 64 + 40, hammer 16) | 32% |
| **Alpha** | **124** (Lightning Bolt 35 + 54 + 35) | 26% |
| Panacea | 70 (Bolt Salvo 54 + Trade Death 16) | 15% |
| Cyrathul | 65 (Twisting Tail crit 42, jaws 23) | 14% |
| Bai Feng | 60 (Ringing Challenge 30 + 14, falcata 16) | 13% |

- **Lightning Bolts against troops are the play.** Troops are weak to area damage (8), and the two Bolts did 276 between them.

### Session totals (capped): Bai Feng 252 · Alpha 264 · Zanthar 198 · Cyrathul 137 · Panacea 96

---

## 5. What the control package bought

The tags come from Foundry's modifier-matters export (`MM :: ESSENTIAL`). The Tier-2 package flips are my own recomputation from `Result: … by M` margins, removing Inspiring Marshal Stance (+1), target Frightened, and target off-guard. The two methods agree.

| Tier | Count | Detail |
|---|---|---|
| **1 — Marginal** (Foundry ESSENTIAL) | **4 that mattered** | Inspiring Marshal Stance: Cy's jaws on the Instillo (**miss → hit, 29**) and Panacea's Lance (hit → crit, worth **0**, a kill either way). **The disrupting Reactive Strike crit on Sephone was ESSENTIAL three times over**: Frightened −1 (Cy's Demoralize), off-guard −2 (Bai Feng's grab) and Inspiring Marshal Stance +1. Removing any one of them turns it into a plain hit. |
| **2 — Package** | **5 outcome flips** (+3 critmiss → miss, worth 0) | the above, plus **Alpha's killing crit on Sephone** (hit → crit; the same three sources) |
| **3 — Participation** | Inspiring Marshal Stance in **4 of 5**, Grab off-guard in 2, Frightened in 2 | |

**Converted to damage, overkill-capped:**

- **Disrupting crit, about 22 HP plus one Sephone spell denied.** That is the most valuable roll of the fight, and it took all three party effects at once: Cy's Demoralize, Bai Feng's grab and his Stance.
- **Alpha's kill crit, about 31 HP, and it ended the fight that turn.** On a hit, rapier plus Gouging Claw would have done about 34 of her remaining 65, leaving her free (the re-grapple had failed) with a turn to act.
- **Cy's jaws, 29 HP.**
- **Panacea's Lance crit, 0** (a kill either way).
- **Total: about 82 HP and one boss spell, from roughly 3 actions of setup.**

**Coverage**: Inspiring Marshal Stance was up only in Encounter 1. **Bai Feng posted it in the skirmish but never entered the stance**, so there were no party buffs in Round 1 of Encounter 2.

**Enemy-side flips against you**: Sephone's **Mystic Armor +1 item to saves** was ESSENTIAL twice. Zanthar's Fireball became a success (12 instead of 24), and Panacea's Trade Death for Life a success (6 instead of 13). That cost **19 HP**.

**Flat damage**: Cyrathul's **Regalia +2 status to damage** was applied to allied spell damage only; Foundry ignored it on weapon Strikes. That's about +12 in total, almost all of it on overkill or on kills.

---

## 6. In-combat healing

All of this is inside the fight windows; no downtime healing was logged (the long rest isn't counted).

| Healer | Method | Recipient | HP (effective) |
|---|---|---|---:|
| Panacea | Battle Medicine | Bai Feng | 27 |
| Bai Feng | No Scar but This | himself | 23 |
| Bai Feng | Radiant (after Spark Transcendence) | Cyrathul 15, Alpha 9 | 24 |
| Panacea | Trade Death for Life fast healing | Bai Feng ×3 | 12 |
| **Total, Encounter 1** | | | **86**, against 108 taken (80%) |
| Panacea | Trade Death for Life fast healing (Enc 2) | Cyrathul | ticks pending |

- **The healing went where the damage did.** Bai Feng took 57% of the incoming damage and received 62 of the 86 points healed.
- **Bai Feng was the party's second healer** (47 HP), through his Exemplar transcendences.

---

## 7. Roll analysis

| PC | Attack n / mean / z | Non-attack n / mean / z | Notes |
|---|---|---|---|
| Bai Feng | 9 / 10.56 / +0.03 | 11 / 10.36 / −0.08 | Dead average. One nat 20, on initiative 39. Two crits on the drake and Sephone, both helped by buffs. |
| Alpha | 9 / 10.78 / +0.14 | 6 / 10.50 / 0.00 | Average d20s. Her **crits came from margins**: Sure Strike, flanking, and the package. |
| Cyrathul | 9 / 11.11 / +0.32 | 19 / 9.53 / −0.74 | Includes the GM-run rolls. He threw **two nat 20s exactly when it mattered** (Jordis, Diplomacy 41 and Intimidation 43). The Tumble Throughs and an Exploit nat 1 were cold. |
| Panacea | — | 9 / **14.56 / +2.11** | **Hot**: a nat-20 Reflex crit against Breathe Fire, good Seeks and Diplomacy. |
| Zanthar | 3 / 9.0 / −0.45 | 3 / 8.0 / −0.75 | Small sample. The hero point turned a 4 into a 15. |

**Enemy dice** (modifiers visible):
- Sephone's saves and checks: 6 rolls, mean **7.0**, z = −1.49.
- Brigades: mean 9.1.
- The knights' four attacks: mean 12.5.
- Phalanx and Kylix: cold.

**Save-luck counterfactual (enemy saves against PC effects)**: 20 saves, mean natural **8.5, z = −1.55**, so **the enemies rolled cold against you.** Re-running every one at a flat 10 gives these differences:

| Save | Actual | At a flat 10 | Difference |
|---|---:|---:|---:|
| Zanthar's knight crit-fail | 64 | 32 | −32 |
| Alpha's knight crit-fail | 54 | 27 | −27 |
| Bolt Salvo brigade crit-fail | 30 | 8 | −22 |
| Ringing Challenge brigade fail | 30 | 15 | −15 |
| Sephone's Lightning Bolt fail | 26 | 13 | −13 |
| Trade Death brigade fail | 16 | 8 | −8 |
| Bolt Salvo knight | 11 | 5 | −6 |
| Sephone's Trade Death success | 6 | 13 | +7 |
| Javelin saves (two nat 20s) | 0 | ~14 | +14 |

- **The net is about +100 damage the party got from enemy save luck**, mostly in the skirmish, where the knights all ended Round 1 under half HP.

---

## 8. What didn't fire

- **Sephone** cast in Rounds 2–4. **Both casting attempts in Round 5 were denied**: one by the Reactive Strike crit, one by a failed flat check while grabbed.
  - She never cast Paralyze, Force Barrage, Grim Tendrils, Fear, Enfeeble or a second Summon Dragon.
  - She never used Counterspell or Widen Spell.
  - The Thunderstrike and the Wall of Fire were her only real damage.
- **The Instillo** died in Round 2 having cast only Laughing Fit. **Containment** (which sealed Cy in S31), **Paralyze**, **Suggestion**, **Dull Ambition** and its **Sneak Attack** never came out. This is the clearest receipt of kill speed in the fight: Panacea's Lance went off on its second turn.
- **The Kylixes**: Silence and Invisibility were never cast. One Charm was cast, and Cy saved on a nat 2.
- **The Flame Drake**: Fireball Breath and Draconic Frenzy never came out, because it died before its second turn.
- **The brigades**: no **Arrow Volley** yet. **Both javelin saves came up nat 20s** against Cy's troop.

---

## Book check (Hellbreakers adventure PDF, Chapter 8)

| Fight | Book encounter | Book roster & rating | As run | What Kaazz changed |
|---|---|---|---|---|
| Sephone's basement | **O15. Fiendish Records** | Sephone (L9, 117 HP, DC 25) + Instillo + **Kylixes (2)** · **SEVERE 8**, for 4 PCs: 60 + 40 + 10 + 10 = 120. Her tactics tell her to summon a flame drake and to pre-cast Fly and Mystic Armor. | The same roster and the same tactics (drake summoned, Fly and Mystic Armor up, Channel Hellfire). **Sephone was Elite.** | **+1 Elite on the boss for the 5th player**: 120 → 140 XP, or 155 counting the summon (5-PC Severe is 150). That's a light, clean scale-up. |
| Ranch skirmish | **Skirmish at the Ranch** | **2** Hellknight Cavalry Brigades + **2** Chelaxian Knights (Knight, NPC Core) against 4 PC troops (2 line infantry, 2 phalanx). Book rating **LOW 9**. | **3 brigades + 3 knights**; the PCs had 4 troops (Alpha declined one). | **+1 brigade and +1 knight** for the 5th player: 100 → 150 XP by the creature budget. The book's "Low" assumes four allied troops soaking damage, which is exactly what happened. |

- The O14 Instillo (LOW 8 on its own) was **S31's devil**. Tonight's Instillo is the second one, written into O15.
- **Jordis's DC 25 talk-down ran as written.** The book wants two successes at DC 25, and a critical success makes Jordis warn the party about the Hellknights. Cyrathul crit both checks, and the warning was delivered.
- **The book has Sephone surrender rather than fight to the death**: she orders a retreat below 60 HP and surrenders below 30. Alpha took her from 65 to dead in one turn, so neither threshold ever came up.

## Headline

**Encounter 1 prices MODERATE (140; Severe at 155 if the summoned drake counts) with an Elite Sephone.** At the table it was a 22%-of-pool fight, decided by **action denial**: the Instillo died before its good spells came out, and both of Sephone’s Round 5 casts were stopped by Bai Feng’s grab and Reactive Strike crit, which needed Cy's Demoralize and Bai Feng's Stance to land. Then Alpha's package-boosted crit ended it.

**Encounter 2 prices SEVERE (150) and is unfinished.** So far the PCs have taken almost nothing. The troops are absorbing it: Bai Feng's Phalanx is at 8 HP. Two Lightning Bolts against area-weak troops, plus cold enemy saves, put every knight under half HP in one round.

## Pre-publish checklist
- [x] Every creature has an effective level: its book level plus template where it matches the book, and the median grid only where it doesn't (none this session).
- [x] The verdict table comes first, with book XP, the as-run per-creature math, and the verdict taken from the as-run tier.
- [x] The verdict words are the as-run tiers, and the gaps are explained as context.
- [x] Thresholds are for 5 PCs at PL 8 and PL 9.
- [x] Defence and offence tables are given for every creature.
- [x] Flips are reported in three tiers, converted to capped damage, with flat damage counted.
- [x] Healing is split by combat window.
- [x] Enemy modifier visibility was grepped.
