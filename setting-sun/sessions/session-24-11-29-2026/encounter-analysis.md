# Encounter Analysis — Session 24 (2026-11-29)

**Party.** Level 19 during all three fights; the level-20 level-up came at session end.
- **Fights 1 and 3:** five PCs. Clutch (352 HP), Sattva (293), Ferrok (257), Sovael (255) and Seva (255). **Pool: 1,412.** In Fight 1, Cody ran Clutch.
- **Fight 2:** four PCs, because Clutch sat out. **Pool: 1,060.**

**XP thresholds**
- **Five PCs:** Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.
- **Four PCs (Fight 2):** Trivial 40 · Low 60 · Moderate 80 · Severe 120 · Extreme 160.
- **Creature XP by level relative to party level (PL):**
  - PL−1 = 30, PL = 40, PL+1 = 60, PL+2 = 80, PL+3 = 120, PL+4 = 160.
  - Above PL+4 I continue the doubling pattern (my extension, not the printed table): PL+5 = 240, PL+6 = 320.

**Sources**
- **Roll log:** the Foundry export (`rolls-backup.txt`).
  - It is a single paste (one header) of 911 messages, in three encounter blocks.
  - **Max HP for all seven enemies** comes from the export's `exact (observed at 100%)` block.
- **Transcript:** the cleaned transcript.
- **Book entries:**
  - Orochi, and the four corrupted forms of Tino's Toughest (*Fists of the Ruby Phoenix* Book 3, `book-3-king-of-the-mountain/`)
  - Ravener (*Monster Core 2*)
- **Level benchmarks:** medians from every NPC in the local packs (5,994 creatures).

**How the numbers were built**
- **Damage.** The ledger uses the actual HP change on each application (`DMG :: hp delta`) and skips the 6 reverted applications. After one duplicate 22-point bleed tick on Orochi B was removed, **every creature sums exactly to its export max HP**:
  - Orochi 2 × 500
  - Ravener 600
  - Tino 500
  - Ji-yook 450
  - Yabin 455 (after the elite upgrade)
  - Takatorra 505 (after the elite upgrade)
- **Persistent ticks** are credited to whoever applied the rider. The Ravener's one rollless 24-point hit is **Sovael's Foretell Harm**: rank 7 gives 14 cold, plus its cold weakness of 10.
- **Base AC** is the CTX `dc armor` with the target's active conditions added back. Circumstance and status penalties are counted separately, and status penalties don't stack.
- **Enemy attack modifiers are visible on every Strike**, so enemy dice luck is measured below.
- **Enemy save tokens** were matched to creatures by their modifiers against the book saves:
  - `IzywuE` = Ji-yook
  - `gMkItd` = Takatorra
  - `3a59iJ` = Tino
  - `Efjf2U` = Yabin. This is also the token on his spells' `ORIG` lines.

---

## THE VERDICT

| Fight | XP at book levels (+tier) | XP at as-run levels (per-creature) | **VERDICT** | Grind (HP cleared) | Threat (% of pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| **1 · two Orochi** (5 PCs) | 2 × L18 (PL−1, 30) = **60 · Trivial** | 2 × L20 (PL+1, 60) = **120** | **MODERATE** | 1,000 | 924 · **65%** | 357 | 4 |
| **2 · the Ravener** (4 PCs) | L21 (PL+2, 80) = **80 · Moderate** | L21 (PL+2, 80) = **80** | **MODERATE** | 600 | 899 · **85%** | 309 | 3 |
| **3 · Tino's Toughest** (5 PCs) | 4 × L18 (PL−1, 30) = **120 · Moderate** | Tino L22 (PL+3, 120) + Ji-yook L20 (PL+1, 60) + Yabin L20 (PL+1, 60) + Takatorra L21 (PL+2, 80) = **320** | **EXTREME** | 1,910 | 1,618 · **115%** | 1,194 | 8 |

**Fight 3 after the elite upgrade.** When Ji-yook died, Yabin re-prices to L21 (80) and Takatorra to L23 (160). The fight's peak is **120 + 60 + 80 + 160 = 420**, more than double the Extreme line. Takatorra's post-elite median is 22.5, which I rounded up; at L22 the peak would be 380, and still Extreme.

**Why threat and verdict differ:**
- **Fight 1 (Moderate, 65% of the pool).** The Orochi bodies price as only PL+1, but **Orochi Flurry** makes one jaws Strike against every creature in its 40-ft reach, and multiple attack penalty doesn't apply until all the jaws have attacked.
  - Two Orochi made **28 jaws attacks at +38 in four rounds**. That is the gap between Moderate and the HP that came off the party.
  - **Sovael took 277**, from four bites, and Clutch took 273.
- **Fight 2 (Moderate for four, 85% of the pool).** This is the session's biggest gap.
  - Without Clutch, there was **no Taunt, no intercept and no grapple-sourced off-guard**.
  - The Ravener **critted 3 of its 6 Strikes**, including a natural 20 on Sovael for 108.
  - It also breathed twice and cast **Arctic Rift**, which is not in its book entry.
  - **Ferrok took 454 in three rounds**, about 1.8 times his max HP, and finished on 5 HP.
  - A solo boss with three actions and a breath recharge does more than its single-creature XP suggests.
- **Fight 3 (Extreme, 115% of the pool).** The verdict and the threat agree.
  - The fight had the session's highest threat even though the party killed Tino in round 3.
  - It was the only fight where someone dropped. Takatorra's Blade Barrage critted Ferrok four times in a row, to dying 4.

---

## 1. Opponents: book vs as run

### Defence

| Creature | Book L | HP book → run | AC book → run (clean base) | Saves book → run (as observed) | Resist / weak |
|---|---|---|---|---|---|
| Orochi (each) | 18 | 400 → **500** (×1.25) | 42 → **44** | Ref 30 → **33** · Will 27 → **30** | Poison 15 (printed, never tested) |
| Ravener | 21 | 500 → **600** (×1.20) | 47 → **45** (−2) | Ref 34 → 34 | **Cold weakness 20 → 10** (Frigid Flurry: half of 64 = 32, +10 = 42 applied; Foretell Harm: 14 + 10 = 24) |
| Tino | 18 | 320 → **500** (×1.56) | 41 → **44** | Will 28 → **34** | none |
| Ji-yook | 18 | 331 → **450** (×1.36) | 42 → **44** | Ref 34 → **37** · Will 29 → **32** | immune emotion (printed) |
| Yabin | 18 | 256 → **425 → 455 elite** (×1.66 → ×1.78) | 39 → **43 → ~45 elite** | Will 33 → **36 → 38** · Ref 28 → **33** (elite) | immune poison |
| Takatorra | 18 | 331 → **475 → 505 elite** (×1.44 → ×1.53) | 42 → **44 → 46 elite** | Will 29 → **32 → 34** · Ref 29 → **34** (elite) | none |

- **Elite HP.** The +30 on Yabin and Takatorra is the Elite template's HP increase. The AC and attack each went up +2 at the same moment, and Cody said at the table that he was making them elite.
- **Yabin's post-elite AC.** CTX shows 44 with off-guard on the condition list, which backs out to 46. But the `(AC 45 44)` pair implies 45, and +2 from 43 is also 45. I treat it as **~45**.
- **Nothing in the book entries explains the HP gaps**: no regeneration, no fast healing, no flat resistance the party paid. Every gap is larger than Elite alone.

### Offence

| Creature | Best Strike book → run | Damage per hit book → run (avg) | Ability / spell DCs book → run | Payload changes |
|---|---|---|---|---|
| Orochi | Jaws +35 → **+38** | 3d12+18 (37.5) → **4d10+22 (44)** | Frightful Presence DC 37, never rolled | Swallow Whole 2d12+18 → **3d12+18** |
| Ravener | Jaws +39 → **+40** · Tail +37 → **+39** | Jaws 4d12+13 + 2d6 fire + 2d6 void (53) → **4d12+24 + 2d6 void + 2d6 persistent fire (64)** | Void Breath DC 44 → 44 (20d6, as printed) | **Arctic Rift added**: a 14d8 cold 120-ft line at Fort DC 44. It isn't in the book entry. |
| Tino | Kanabo +33 → **+39** · Fist +35 → **+39** | Kanabo 5d10+15 (42.5) → **5d10+22 (49.5)**; *A Kanabo to an Oni* **8d10+22 (66)** · Fist 5d6+17 → **5d6+22** | none | — |
| Ji-yook | Claw +34 → **+39** | 6d4+10 (25) → **6d4+25 (40)**; Foxfire Blast +8d6 | none | — |
| Yabin | Fangs +33 → **+38 → +40** | 4d10+11 (33) → **4d10+22 (44)** | Spell DC 40 → **43–44 → 45 elite** · White Serpent Venom DC 36 → **43** | **Rebuilt spell list.** He cast Cataclysm (rank 10, above the book's top rank of 9), Phantasmagoria, Phantasmal Calamity, Falling Stars, Metallic Meteorite Glyph, Telekinetic Bombardment and Haste. Only Haste is on the printed list. |
| Takatorra | Tengu Gale Blade +35 → **+40 → +42** | 4d6+14 (28) → **4d6+25 + 1d6 elec + 1d6 cold (46) → 4d6+27 (48)** | none | — |

### Template verdict per creature
- **Orochi:** **scaled about +2 levels on every axis**: HP +100, AC +2, attack +3, saves +3 and a bigger damage die. It is not Elite (Elite adds +2 and +20 HP).
- **Ravener:** **mixed**:
  - **Up:** HP +100 and jaws flat damage +11, and Arctic Rift was added.
  - **Down:** AC −2 and its cold weakness halved.
  - **Unchanged:** the breath weapon, as printed.
- **Tino's Toughest:** **scaled about +3 to +4 levels on every axis**, before the mid-fight Elite.
  - HP ×1.36 to ×1.66, AC +2 to +4, Strikes +4 to +6.
  - Flat damage **+5 to +15 per hit**, the biggest single change: Ji-yook 25 → 40 and Takatorra 28 → 46.
  - Yabin's whole spell payload was replaced with tenth- and ninth-rank area spells.
  - **This was threat inflation, not just grind.** Damage and DCs rose along with HP.

---

## 2. Effective levels (pack medians)

Each axis is read as the highest level whose pack median is at or below the observed value.

| Level | HP | AC | Strike | Damage/hit | DC |
|---|---|---|---|---|---|
| 18 | 335 | 42 | +35 | 36.5 | 40 |
| 19 | 360 | 43 | +36 | 41 | 41 |
| 20 | 380 | 45 | +38 | 44 | 42 |
| 21 | 400 | 46 | +39 | 45 | 44 |
| 22 | 450 | 48 | +41 | 48 | 45 |
| 23 | 480 | 49 | +42 | 49 | 46 |
| 24 | 525 | 51 | +44 | 50 | 48 |

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Orochi (each) | 18 | 500 → 23 | 44 → 19 | +38 → 20 | 44 → 20 | — (never rolled) | **L20 (PL+1)** | 30 → **60** |
| Ravener | 21 | 600 → 26* | 45 → 20 | +40 → 21 | 64 → 24+* | 44 → 21 | **L21 (PL+2)** | 80 → **80** |
| Tino | 18 | 500 → 23 | 44 → 19 | +39 → 21 | 49.5 → 23 | — | **L22 (PL+3)** | 30 → **120** |
| Ji-yook | 18 | 450 → 22 | 44 → 19 | +39 → 21 | 40 → 18 | — | **L20 (PL+1)** | 30 → **60** |
| Yabin (start) | 18 | 425 → 21 | 43 → 19 | +38 → 20 | 44 → 20 | 43 → 20 | **L20 (PL+1)** | 30 → **60** |
| Yabin (elite) | 18 | 455 → 22 | 45 → 20 | +40 → 21 | 46 → 21 | 45 → 22 | **L21 (PL+2)** | → **80** |
| Takatorra (start) | 18 | 475 → 22 | 44 → 19 | +40 → 21 | 46 → 21 | — | **L21 (PL+2)** | 30 → **80** |
| Takatorra (elite) | 18 | 505 → 23 | 46 → 21 | +42 → 23 | 48 → 22 | — | **L23 (PL+4)** (median 22.5, rounded up) | → **160** |

\* These are off the sample's top and extrapolated. The damage median flattens above L22, so 64 reads as an artifact (L32); I list it as 24+. Either way, the Ravener's median is set by its other axes.

**The common pattern is AC as the soft spot.** AC is the lowest axis on all six creatures, reading L19–21 against effective levels of L20–23. The things that endanger a party (HP, attack, damage per hit) are what got scaled. The party could reliably land hits, and the fight still took 115% of the pool.

**Crit-fail counterfactual on the big saves (table DC vs book DC):**

| Effect | Table DC (book) | P(≥1 PC crit-fails) table → book | Expected failures table → book | Actual |
|---|---|---|---|---|
| Yabin · Falling Stars (5 PCs, Reflex) | 45 (40) | **42% → 23%** | 2.6 → 1.3 | Ferrok **crit-failed**; Seva and Sattva failed |
| Yabin · Phantasmal Calamity (5, Will) | 44 (40) | 48% → 23% | 2.7 → 1.7 | Ferrok failed; the other four crit-succeeded |
| Yabin · Metallic Meteorite Glyph (3, Reflex) | 44 (40) | 28% → 10% | 1.3 → 0.8 | Ferrok **crit-failed** |
| Ravener · Void Breath (×2, Reflex) | 44 (44) | 65% (unchanged) | 3.9 | 4 failures, no crit-fails |
| Ravener · Arctic Rift (3, Fort) | 44 (not in book) | 49% | 1.9 | all 3 failed (slowed 1) |

**Yabin's +4 to +5 DC bump roughly doubled the chance of a PC crit-failing.** Ferrok, whose Reflex is the party's lowest, is the one who paid it, twice.

---

## 3. Per-fight threat

Each fight's window runs from its first initiative roll to the last damage applied to an enemy.

| Fight | Pool | Damage taken | % pool | Healing | Margin (pool + heal − taken) | Who ate it |
|---|---|---|---|---|---|---|
| 1 · Orochi | 1,412 | 924 | 65% | 357 | 845 | Sovael 277 · Clutch 273 · Sattva 209 · Ferrok 165 · **Seva 0** (everything at her missed or was intercepted) |
| 2 · Ravener | 1,060 | 899 | **85%** | 309 | 470 | **Ferrok 454** · Sattva 214 · Seva 123 · Sovael 108 |
| 3 · Tino's Toughest | 1,412 | 1,618 | **115%** | 1,194 | 988 | **Ferrok 705** · Clutch 385 · Seva 202 · Sovael 170 · Sattva 156 |

**Who dealt Fight 3's damage:**
- **Yabin: 742**, the most of the four. Phantasmagoria, Calamity, Glyph, Falling Stars and Bombardment all hit the whole party, at raised DCs.
- **Takatorra: 352**, mostly the Blade Barrage on Ferrok.
- **Tino: 335.**
- **Ji-yook: 189.** He made only four attacks all fight (see §7).

**Ferrok absorbed 1,324 across the session, 5.2 times his max HP.** Fight 2 is the instructive one. With Clutch out, the damage that usually spreads across the party's two tanks went to Ferrok alone.

---

## 4. Damage dealt

HP actually removed from enemies:

| PC | F1 Orochi | F2 Ravener | F3 Toughest | **Session** | Share |
|---|---|---|---|---|---|
| Sattva | 352 (35%) | 365 (61%) | 588 (31%) | **1,305** | **38.8%** |
| Seva | 230 (23%) | 29 (5%) | 447 (23%) | **706** | 21.0% |
| Ferrok | 235 (24%) | 140 (23%) | 274 (14%) | **649** | 19.3% |
| Clutch | 183 (18%)† | — | 347 (18%) | **530** | 15.7% |
| Sovael | 0 | 66 (11%) | 110 (6%) | **176** | 5.2% |
| *Enemy self-damage* | — | — | 144 (Yabin's own Falling Stars hit himself for 90 and Takatorra for 45; Tino's kanabo hit Ji-yook for 9) | 144 | — |

† Cody ran Clutch in Fight 1.

**Kills:**

| Creature | Killed by | With |
|---|---|---|
| Orochi B | Sattva | bow |
| Orochi A | Seva | Ignition |
| Ravener | Seva | Storm Flash |
| Tino | Sattva | Greater Shock rider |
| Ji-yook | Ferrok | crit |
| Yabin | Sovael | Fire Ray, the last 9 HP |
| Takatorra | Clutch | jaws |

**Sattva's night:** his attack d20s ran hot (mean 11.9, 4 natural 20s in 28 rolls; see §6). In the Ravener fight he did 61% of the damage.

---

## 5. What the control package bought

**Coverage.** 86 party attack rolls and maneuvers against enemies, and 64 enemy attacks against PCs.

**Offence: PC rolls against enemies**

| Tier | Result |
|---|---|
| **1 · Marginal** (remove only that effect) | **Synesthesia Clumsy 12** · off-guard 10 · Conquering Soldiers +2: 4 · Courageous Anthem 3 · Frightened 2 |
| **2 · Package** (remove every party buff and every party-caused enemy penalty) | **29 flips: 18 miss→hit, 7 hit→crit, 4 critmiss→miss.** The 4 critmiss→miss are worth nothing. |
| **3 · Participation** | Clumsy in 21 of the 29 (18 of them Synesthesia's Clumsy 3) · off-guard 20 · Conquering Soldiers 9 · Anthem 5 · Frightened 2 · Heroism 1 |

**Foundry's own Tier-1 count (`MM :: ESSENTIAL`) agrees** with mine:

| Modifier | MM ESSENTIAL | My parse |
|---|---|---|
| Clumsy | 12 | 12 |
| Off-guard | 8 | 10 |
| Conquering Soldiers | 4 | 4 |
| Courageous Anthem | 2 | 3 |
| Frightened | 1 | 2 |

**The average winning margin on a package flip was 2.66 points.**

**Flips converted to damage (overkill-capped, `hp delta`):** the 29 package flips are worth **~705 HP**.
- **Synesthesia's Clumsy 3** took part in 18 flips worth **~387**. All of them were in Fight 3; the Fight 1 Clumsy 1 came from another source.
  - Most of it was on Takatorra after the second Synesthesia (a single-target crit-fail that also **Stunned him 2**).
  - Clutch's and Seva's hits on the prone, grabbed Takatorra were won by 1 to 4 points with −5 on his AC.
- **Conquering Soldiers' Depart +2** took part in 9 flips worth **~110**.
- **Courageous Anthem:** its 5 flips are worth **~198**. Its flat +1 also landed on 15 damage instances (crits count double), so **about 15 more**.
- **Clumsy on saves.** It also flipped **Impaling Spike** on Takatorra from failure to *critical* failure. Without the −3 he'd have been at 36 against DC 44, a plain failure.

**Defence: enemy attacks against PCs**

| Tier | Result |
|---|---|
| **2 · Package** | **11 flips: 5 hit→miss, 6 crit→hit** |
| **3 · Participation** | Clutch's Taunt 7 · Conquering Soldiers' +2 to AC 6 · Synesthesia Clumsy (on Ji-yook's and Tino's finesse Strikes) 4 · Frightened 4 |
| **1 · Foundry `HARMFUL` tags** | Taunt 3 · Clumsy 3 · Frightened 3 · Conquering Soldiers 2 |

At each creature's average damage, those 11 flips **prevented roughly 500 HP**. That is an estimate, not a ledger figure.

**AC was a DC, so Conquering Soldiers protected AC too.** Six of the eleven defensive flips had its +2 on the PC's AC.

---

## 6. Roll analysis

**PC d20s** (first die on rerolls):

| PC | Attack n · mean · z · 20s/1s | Other (skills + saves) n · mean · z |
|---|---|---|
| Sattva | 28 · **11.93** · **+1.31** · 4 / 2 | 18 · 10.39 · −0.08 |
| Seva | 17 · 10.35 · −0.11 · 2 / 0 | 9 · 10.22 · −0.14 |
| Clutch | 21 · 10.43 · −0.06 · 1 / 1 | 7 · 11.71 · +0.56 |
| Ferrok | 16 · 10.00 · −0.35 · 2 / 0 | 12 · **8.50** · **−1.20** · two natural 1s |
| Sovael | 1 · 13 | 11 · 13.0 · +1.44 |

**Enemy attack d20s** (modifiers visible):

| Creature | n | Mean natural | z | Outcomes |
|---|---|---|---|---|
| Orochi A | 15 | 10.27 | −0.16 | 4 crits · 7 hits |
| Orochi B | 13 | 10.15 | −0.22 | 2 crits · 7 hits |
| Ravener | 6 | 10.83 | +0.14 | **3 crits** · 3 hits (hit every time) |
| Tino | 9 | **13.22** | **+1.42** | 7 hits |
| Takatorra | 15 | 11.60 | +0.74 | **7 crits** · 4 hits |
| Ji-yook | 4 | 11.50 | +0.35 | 1 crit · 1 hit |
| Yabin | 2 | 9.50 | — | — |
| **All enemies** | 64 | 11.08 | +0.80 | 17 crits (27%) |

The enemies ran slightly warm. **Takatorra's 7 crits in 15 were mostly modifier, not luck.** At +40/+42 against PC ACs of 43–48, he crits on a natural 11–15.

**Sovael's save luck.** I matched 13 enemy saves against his spells:
- **Overall: mean natural 9.0, z −0.94.** The enemies rolled slightly *below* average, so there's no overall grievance.
- **The opener is the exception.** Conquering Soldiers' Arrive needed natural 12 / 13 / 13 / 9 to save:

  | Creature | Rolled | Result |
  |---|---|---|
  | Tino | 7 | failed |
  | Ji-yook | 15 | succeeded |
  | Takatorra | **20** | crit-succeeded |
  | Yabin | 11 | succeeded |

  If everyone had rolled a flat 10, **three would have failed instead of one**. That is about **+78 damage** (6d12 each), and Frightened 3 instead of 2 on Ji-yook and Takatorra.
- **The dice paid it back later:**
  - Takatorra **crit-failed** the second Synesthesia (natural 2 → Stunned 2) and the Impaling Spike (natural 2).
  - Yabin **failed Roaring Applause on a natural 2** when he needed a 7.

---

## 7. What didn't fire

- **Orochi:**
  - **Frightful Presence** (DC 37) never produced a save in the log.
  - Tail was used once; Rock and Improved Knockdown were never used.
  - Swallow Whole fired once (35).
- **Ravener:**
  - No Consume Soul, Cowering Fear, Discorporate, All Becomes Flame or Manipulate Flames.
  - It spent its turns on Strikes, two Void Breaths and the added Arctic Rift.
- **Tino:**
  - Never used Earth-Shattering Strike, Wall of Iron, or Toughest Teamwork: Catapult Ally.
  - Retributive Strike fired twice and Ferocity once.
- **Ji-yook: four attacks in five rounds.**
  - No Disquieting Change Shape, Pinning Shot or Unsettling Murmur.
  - Clutch's combat grab plus Synesthesia's Clumsy 3, concealment and its concentrate flat check had him spending actions on Escape and Feint.
- **Yabin:**
  - **Cataclysm** (rank 10) was broken by Ferrok's crit Reactive Strike in round 1.
  - No Quickened Casting appears.
- **Takatorra:**
  - **Blade Barrage fired once.** That was the four-crit run on Ferrok.
  - No Disarming Whirl, Wind Shell or Kip Up. He spent the back half **prone, grabbed, Clumsy 3 and slowed 1**, and Blade Barrage can't be used while slowed.
- **No Toughest Teamwork reaction** from any of the four appears in the log.

---

## 8. Sovael across five axes

| Axis | Measure |
|---|---|
| Direct damage | **176** (5.2%), including the Yabin kill and Foretell Harm on the Ravener |
| Owed to luck | Overall none (the enemies rolled cold against him, z −0.94); Arrive alone cost about 78 |
| **Control** | **The party's #1 flip source.** Synesthesia's Clumsy: **12 Tier-1 flips**, 18 participations worth ~387 capped, the Stunned 2 on Takatorra, and the Impaling Spike crit-fail. Conquering Soldiers: Frightened 2–3 on three of four, then Depart's +2 for 4 Tier-1 flips plus 6 defensive participations. Roaring Applause slowed both elite survivors. |
| **In-combat healing** | **623, #2 in the party** (Sattva 701). Heal ×3 and Healing Nexus in Fight 1, and the **Reach Spell Moment of Renewal for 454** in Fight 3. Downtime healing (Treat Wounds, Restoration) is excluded. |
| Damage per action | Low. His damage share isn't the measure of his night. |

**Is "most impactful as a caster" accurate for Fight 3? Yes, and the log shows it.** In one fight he:
- opened with a tenth-rank emanation that frightened three of the four;
- landed two Synesthesias that produced more decisive flips than any other single effect in the session;
- healed 454 in one turn;
- slowed both elite survivors;
- took the last 9 off Yabin.

The fight priced as Extreme, took 115% of the pool, and was won with nobody dead. The control package is a large part of why.
