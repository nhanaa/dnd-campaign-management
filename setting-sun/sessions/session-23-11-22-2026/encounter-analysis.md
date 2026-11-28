# Encounter Analysis — Session 23 (2026-11-22)

**Party.** Five PCs at level 19: Clutch (352 HP), Sattva (293), Ferrok (257), Sovael (255) and Seva (255). **Party HP pool: 1,412.**

**XP thresholds** for 5 PCs: Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200. Creature XP by level relative to party level (PL): PL−4 = 10, PL−3 = 15, PL−2 = 20, PL−1 = 30, PL = 40, PL+1 = 60, PL+2 = 80, PL+3 = 120, PL+4 = 160. Above PL+4 I continue the doubling pattern (my extension, not the printed table): PL+5 = 240, PL+6 = 320.

**Sources**
- The Foundry export (`rolls-backup.txt`). It is a single paste (one header), 986 messages. Max HP comes from the export's own `exact (observed at 100%)` block for every creature.
- The cleaned transcript.
- Book entries:
  - Sanzuwu, Laruhao and Dancing Night Parade (*Fists of the Ruby Phoenix* Book 3)
  - Aolaz (*Monster Core*)
  - Radiant Warden (*Monster Core 2*)
- Level benchmarks: medians from every NPC in the local packs, levels 10–25 (1,990 creatures; only 5 at level 25).

**How the numbers were built**
- **Damage.** The damage ledger uses the actual HP change per application and skips the 18 reverted applications. Every creature's ledger sums to exactly its export max HP:
  - Sanzuwu 5 × 400 (one duplicate 12-point hazard tick was healed back by Cody)
  - Aolaz 3 × 375
  - Wardens 3 × 400
  - Laruhao 475
- **Base AC** is the CTX `dc armor` with the target's active conditions added back.
- **Enemy attack modifiers are visible on every Strike** (`Modifier +34`), so enemy dice luck is measured below.

---

## THE VERDICT

| Fight | XP at book levels (+tier) | XP at as-run levels (per-creature) | **VERDICT** | Grind (HP cleared) | Threat (% of pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| **1 · five Sanzuwu** | 5 × L15 (PL−4, 10) = **50 · Trivial** | 5 × L17 (PL−2, 20) = **100** | **MODERATE** | 2,000 | 849 · **60%** | 248 | 5 |
| **2 · three Aolaz** | 3 × L18 (PL−1, 30) = **90 · Low** | 3 × L19 (PL, 40) = **120** | **MODERATE** | 1,125 | 564 · **40%** | 117 | 4 + one shot |
| **3 · three Radiant Wardens** | 3 × L17 (PL−2, 20) = **60 · Trivial** | 3 × L20 (PL+1, 60) = **180** | **SEVERE** | 1,200 | 650 · **46%** | 117 | 4 + one turn |
| **4 · Laruhao + Dancing Night Parade** | L19 (40) + L19 (40) = **80 · Low** | Laruhao L20 (PL+1, 60) + Parade L25 (PL+6, 320*) = **380** | **EXTREME** | 590 (troop needed only 115) | 648 · **46%** | 69 | 3 |

\* PL+6 = 320 uses the extension of the printed table. The troop sits off the benchmark scale; the effective-level table below gives a book-relative cross-check (L23, 160 XP → **220**). That reading is also **Extreme**.

**Why threat and verdict differ:**
- **Fight 1 (Moderate, 60% of the pool):** this was the session's biggest hit, and it was front-loaded. All five crows opened with Radiant Blast at **DC 39 (book 33)** for **8d8 + 5d10 (book 7d8 + 4d10)**. That came to 63.5 average to a 30-ft burst, five times before the party acted. Seva started the fight at 225/255, and Ferrok ended it on 38. Five bodies acting means the action economy hit harder than the per-creature level suggests.
- **Fight 2 (Moderate, 40%):** the verdict and threat agree.
- **Fight 3 (Severe, 46%):** the Wardens started more than 120 ft away and spent their first rounds closing. Warden B was dead at the end of Round 2, which removed a third of the enemy action economy for the second half.
- **Fight 4 (Extreme, 46%):** the troop's 700 HP and Call Dancers (healing 150, book 30) were never ground through. **Killing Laruhao collapsed the troop after 3 rounds**, with the troop on full HP. Clutch's Bear Hug pinned Laruhao in Sovael's Fire Ray ground. What the fight could have done shows in Laruhao's three attacks: two natural 20s, a 77-point crit that left Seva on 5 HP, and 51 through Clutch's Perfect Protection.

---

## 1. Opponents: book vs as run

### Defence

| Creature | Book L | HP book → run | AC book → run | Saves book → run (as observed) | Resistances / weaknesses |
|---|---|---|---|---|---|
| Sanzuwu | 15 | 295 → **400** (×1.36) | 36 → **39** | Fort 26 → 28 · Will 23 → **28** | Weak cold 15, immune fire (as printed) |
| Aolaz | 18 | 255 → **375** (×1.47) | 42 → **43** (rolling 44 → 45) | Fort 35 → 35 · Ref 27 → **30** · Will 31 → 32 | Physical 15 except adamantine (printed; applied totals are post-resistance) |
| Radiant Warden | 17 | 300 → **400** (×1.33) | 40 → **42** | Fort 32 → **35** | Physical and mental 15 |
| Laruhao | 19 | 360 → **475** (×1.32) | 43 → **44** | Fort 32 → 34 · Ref 29 → 31 · Will 35 → 37 | none |
| Dancing Night Parade (troop) | 19 | 450 → **700** (×1.56) | 40 → **43** | Ref 26 → **30** | Weak area **20 → 15**, splash **10 → 15**; **bludgeoning 15 dropped** |

No creature had regeneration, fast healing or mythic resistance in its book entry. Elite would add about +30 to +40 HP at these levels, and every HP gap is larger than that.

### Offence

| Creature | Strike book → run | Damage per hit book → run (avg) | DCs book → run | Abilities |
|---|---|---|---|---|
| Sanzuwu | Beak/Talon +30 → **+34** | Beak 3d6+14 + 3d6 fire (35) → **4d6+17 + 3d6 (41.5)** | Radiant Blast / Sunbeam **33 → 39** | Radiant Blast **7d8+4d10 (53.5) → 8d8+5d10 (63.5)** |
| Aolaz | Trunk +35 → **+37**; Foot +33 → **+37** | Trunk 5d10+17 (44.5) → 4d10+23 (45); Foot 5d8+15 (37.5) → **4d8+23 + 1d10 sonic (46.5)** | Trample 40 → **42**; Ultrasonic 40 → 39–40 | Grapple +38 |
| Radiant Warden | Hammer +32 → **+37**; Beam +31 → **+36** | Hammer 3d12+15 (34.5) → **4d12+22 (48)**; Beam 4d10+6 (28) → **4d10+20 (42)** | Radiant Blast **38 → 42** (10d12, unchanged) | Radiant Blow fired |
| Laruhao | Fan / Piercing Note +35 → **+38** | Note 4d10+17 (39) → **5d10+17 (44.5)**; Fan 6d4+14 (29) → 6d4+22 (37) | spell DC 41 (no save-based spell was used) | **Call Dancers 30 → 150** |
| Dancing Night Parade | — | Wasshoi! 6d10+14 (47) → **6d10+24 (57)**; Seiya! 3d10 + 4d6 (30.5) → **5d10 + 8d6 (55.5)** | Wasshoi! **41 → 44**; Seiya! 41 → **44**; Riotous Parade 39 → **41** | — |

### Template verdict per creature

- **Sanzuwu:** scaled on every axis. HP ×1.36, AC +3, Strike +4, DCs **+6**, more damage dice. It is a level 15 statblock run as a level 17 to 19 creature.
- **Aolaz:** HP ×1.47, everything else about Elite (+1 to +4). It was the weakest of the four book creatures for its level (255 HP at level 18), and as run it reads as a straight level 19.
- **Radiant Warden:** this is threat inflation. Its HP went up by a third, but its **Hammer went from 34.5 to 48 average per hit (×1.39)** and Strike from +32 to +37, and its Blast DC rose by 4. Damage reads as level 22.
- **Laruhao:** HP ×1.32, Strikes +3, Note damage +1d10. **Call Dancers healed 150 instead of the book's 30.** That healing was what made the troop unkillable as a grind target.
- **Dancing Night Parade:** HP ×1.56, AC +3, DCs +3, Seiya! damage ×1.8. Its area weakness was cut from 20 to 15, and the bludgeoning weakness was dropped entirely.

## 2. Effective levels (pack medians)

Each axis reads as "the highest level whose median is at or below the observed value", stopping at the first level whose median exceeds it.

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Sanzuwu | 15 | 400 → 21 | 39 → 16 | +34 → 17 | 41.5 → 19 | 39 → 17 | **17 (PL−2)** | 10 → **20** |
| Aolaz | 18 | 375 → 19 | 43 → 19 | +37 → 19 | 46.5 → 21 | 42 → 20 | **19 (PL±0)** | 30 → **40** |
| Radiant Warden | 17 | 400 → 21 | 42 → 18 | +37 → 19 | 48 → 22 | 42 → 20 | **20 (PL+1)** | 20 → **60** |
| Laruhao | 19 | 475 → 22 | 44 → 19 | +38 → 20 | 44.5 → 20 | — (no save DC observed) | **20 (PL+1)** | 40 → **60** |
| Dancing Night Parade | 19 | 700 → 29 (extrapolated) | 43 → 19 | — (troop, no Strikes) | 57 → off-scale | 44 → 21 | **25 (PL+6)** | 40 → **320** |

**Night Parade cross-check (book-relative).** A troop's HP and per-target area damage don't compare cleanly with single-creature medians, so this check scales each axis from the troop's own book row instead:
- HP ×1.56 → L25
- AC +3 → L22
- DC +3 → L22
- damage ×1.21 → L23–24

The median is **L23 (PL+4, 160 XP)**, which puts the fight at 220, still **Extreme**.

**Profile by axis.**
- Grind inflation (HP) shows on every creature, as at this table every session.
- Threat inflation (damage and DCs) is real on the **Wardens** (damage at L22) and the **Sanzuwu** (DC +6).
- The **Parade** is inflated on everything.

**Effect of the DC changes.**
- **Sanzuwu Radiant Blast, DC 39 vs book 33.** Seva and Sovael (Reflex +31) fail on 1–7 instead of only a natural 1, which is 35% vs 5% each. Ferrok (+30) fails 40% of the time instead of 10%. Sattva and Clutch succeed either way.
- **Crit-fail counterfactual.** At either DC, only a natural 1 crit-fails. The +6 moved the failure line, not the crit-fail line: damage went from half to full on about a third of saves, five blasts in a row.
- **Night Parade Wasshoi!, DC 44 vs book 41.** Seva fails 60% instead of 45%, and crit-fails 10% instead of 5%.

## 3. Per-fight threat

| Fight | Taken | Who ate it | Lowest point | In-combat healing (healer → recipient) |
|---|---|---|---|---|
| 1 Sanzuwu | 849 (60%) | Ferrok 265 · Seva 207 · Sovael 174 · Clutch 105 · Sattva 98 | **Ferrok ended on 38/257** | Sattva's Battle Medicine → Seva 85 · Sovael's Heal → himself 77 · potions (Seva 46, Ferrok 40) |
| 2 Aolaz | 564 (40%) | Ferrok 199 · Sovael 148 · Sattva 99 · Clutch 91 · Seva 27 | Ferrok, crit and restrained for 100 | Sattva's Heal scroll → Ferrok 82 · Healer's Gloves → Sovael 35 |
| 3 Wardens | 650 (46%) | Ferrok 169 · Seva 168 · Sattva 166 · Clutch 96 · Sovael 51 | Ferrok 78 | Sattva's Harmonize Self → himself 72 · Seva's potion 45 |
| 4 Night Parade | 648 (46%) | Seva 209 · Clutch 200 · Ferrok 182 · Sattva 29 · Sovael 28 | **Seva on 5** | Clutch's Battle Medicine → himself 69 |

Clutch's totals include damage he intercepted for others.

**Concentration.**
- Ferrok was the focus target in three of the four fights. That makes him the aggro magnet again, at 815 damage for the session.
- Fight 4's damage landed on the two PCs who went up on the yagura (Seva and Ferrok) and on Clutch. Sattva and Sovael, out in the crowd, took under 30 each.
- **Nobody dropped in combat.** Seva's only drop was after the fight (a Risky Surgery cut at 5 HP).

**Downtime healing (separate):** Sattva's Treat Wounds 1,658 and Sovael's Healing Nexus 326 (Foundry applied some of it to others, but RAW it is self-only).

## 4. Damage dealt

| PC | F1 | F2 | F3 | F4 | **Session** | Share |
|---|---|---|---|---|---|---|
| Sattva | 579 | 280 | 454 | 50 | **1,363** | 27.7% |
| Ferrok | 506 | 256 | 421 | 66 | **1,249** | 25.4% |
| **Sovael** | 259 | **346** | 145 | **300** | **1,050** | 21.4% |
| Seva | 327 | 62 | 123 | 140 | **652** | 13.3% |
| Clutch | 329 | 181 | 57 | 34 | **601** | 12.2% |
| Total | 2,000 | 1,125 | 1,200 | 590 | **4,915** | |

**How the table counts:**
- Persistent ticks go to whoever applied them: Ferrok's flaming rune finished Warden B, and Sovael's Foretell Harm put 20 on Laruhao.
- Sovael's Fight 4 total is 185 to Laruhao plus 115 to the troop (the Aether Beam crit-fail). Call Dancers undid the 115.
- Seva's Fight 4 figure includes 14 from Sattva's shared Hunt Prey on her Spellstrike.

**Sovael led in two fights.** In Fight 2 that was 346, from Living Thunderbolt's three fly-throughs, Chain Lightning crit-failing Aolaz C for 122, and an Aether Beam. In Fight 4 it was 300. Fight 3 was his low (145): three Fortissimo attempts all failed, and each one cost a turn's anthem actions.

**Kills (from HP deltas):**
- Sanzuwu: E Sovael · A Clutch · C Sattva · D Seva · B Sattva
- Aolaz: B Sovael · C Seva · A Sattva
- Wardens: B Ferrok (persistent fire) · A Clutch · C Sattva
- **Laruhao: Sovael**

## 5. What the control package bought

**Coverage.** There were 106 PC attack rolls against enemies, and Courageous Anthem was annotated on **63** of them (59%).

**Parser validation.** My Tier 1 counts match Foundry's `MM :: ESSENTIAL` tags: Anthem 8 vs 8, Off-Guard 13 vs 14.

| Tier | Offensive (PC attacks) |
|---|---|
| **1 · Marginal** | Off-Guard **13** · Courageous Anthem **8** · Frightened 1 · Clumsy 1 |
| **2 · Package** (every party buff and enemy penalty removed) | **27**: 9 miss → hit, 6 hit → crit, **12 crit-miss → miss (worth nothing)** |
| **3 · Participation** in the 27 | Off-Guard 23 · Anthem 21 · Clumsy 5 · Frightened 3 |

**Damage value** (capped at the target's remaining HP, where `hp delta` was used):
- **The 15 flips that changed outcomes added about 627 HP of damage.** Of that, 9 miss→hit flips were worth about 377 and 6 hit→crit flips about 250. Most of it went to Sattva (≈390), then Ferrok (≈120) and Clutch (≈100).
- Off-guard took part in nearly all of them: Clutch's grabs and taunts, and flanking.
- **Courageous Anthem on its own (Tier 1):** 8 flips. Four were hit→crit: Ferrok on Sanzuwu C (+42), Sattva on Sanzuwu D (+56), Clutch on Aolaz C (+30) and Ferrok on Warden B (+41). That is **≈169**. The other four were crit-miss→miss and worth 0.
- **Anthem's flat +1 damage** (+2 or +3 under Fortissimo; ×2 on crits): **≈60** across the party (Ferrok 21, Sattva 18, Clutch 10, Seva 7, Sovael 4).
- **Anthem total: ≈229 from 7 one-action casts, ≈33 per action.** That is lower than usual. Fortissimo landed once in five attempts, and Sovael skipped the anthem for the round in the Wardens' Round 2.

**Defensive flips (enemy attacks).** There was only one: a Frightened or Clumsy penalty turned one enemy hit into a miss. Nearly all the party's defence this session came from Clutch intercepting rather than from debuffs.

**Not counted:**
- **Haste** (two scrolls, two fights). It added actions rather than modifiers, so no roll flipped. Sattva's four-shot round that left Warden B on 9 was hasted, and so were three of Clutch's turns.

## 6. Roll analysis

**PC natural d20s, attack vs everything else:**

| PC | Attacks n · mean · z · 20s/1s | Skills + saves n · mean · z |
|---|---|---|
| Sovael | 10 · 8.70 · **−0.99** · 0/1 | 20 · 11.30 · +0.62 |
| Sattva | 41 · 11.15 · +0.72 · 3/2 | 27 · 11.04 · +0.48 |
| Clutch | 22 · 12.41 · **+1.55** · 1/1 | 38 · 10.71 · +0.23 |
| Seva | 22 · 8.73 · **−1.44** · 0/3 | 19 · 10.79 · +0.22 |
| Ferrok | 26 · 9.42 · −0.95 · 1/3 | 14 · 11.36 · +0.56 |
| Party (239) | | mean 10.67 · z +0.44 |

**Enemy attack luck** (modifiers visible on every Strike): 52 attacks, mean natural 10.65, z +0.19, so average overall. The exception is **Laruhao, 3 attacks for natural 20, 20 and 15 (z +2.35)**. Cut that, and Fight 4 is probably a long way from Seva on 5.

**Enemy saves against Sovael** (9 saves: Living Thunderbolt, Chain Lightning, Aether Beam): mean natural 11.0, z +0.26, average. The outcomes were 5 successes, 2 failures and 2 critical failures. Rerunning with every enemy rolling a flat 10 changes his damage by about **+12** in total (three Thunderbolt successes become failures; Chain Lightning's crit-fail on Aolaz C becomes a failure). **Sovael wasn't unlucky this session.**

**His Fortissimo checks were the one place he was genuinely unlucky.** At Performance +37 against his own Will DC of 43, he succeeds on a natural 6 or better (75%) and crits on 16 or better. He rolled **4, 19, 2, 1 (a hero point rerolled it to another 1) and 4**: four failures in five tries. At 75% per try, that is about a **1.6% result**. Expected value over five tries is roughly 3–4 successes, and he got one.

## 7. What didn't fire

- **Sanzuwu:** **Fiery Transformation** (book: its 6d8 burst and fiery form) never appears in the log, yet one crow used Transfixing Sunbeam, which requires the fiery form. Cody either skipped the transformation's burst or it wasn't logged. **Scorch Earth** (a Wall of Fire trail) and **Scorching Gaze** (a reaction against weapon attacks) never fired; Scorching Gaze should have had dozens of triggers from Sattva's and the magi's Strikes. **Golden Sun** never mattered, since every spell cast at them was rank 4 or higher.
- **Radiant Warden:** **Gatekeeper Aura** (Will save or sickened on teleporting into it) never came up; nobody teleported in that fight.
- **Laruhao:** none of his printed compositions (**Inspire Heroics, Inspire Defense, Inspire Courage**) appeared. His house of imaginary walls was pre-placed and showed up only as Sattva's arrow hitting it. The troop's **Attack of Opportunity** never fired; Riotous Parade forced a dance but the troop made no reaction strikes.
- **The troop's 700 HP** was never touched past 115. The party went around it, and Seva's Blink Charge, Ferrok's "Instant Transmission" and Clutch's climb put three PCs on Laruhao by Round 2.

## 8. Sovael across five axes

| Axis | S23 |
|---|---|
| Direct damage | **1,050 (21.4%, 3rd)**; top in Fights 2 and 4; **3 kills including Laruhao** |
| Damage owed to luck | ≈ 0 on enemy saves (z +0.26); **Fortissimo went 1 for 5 at 75% odds (≈1.6%)**, costing the +2 or +3 on four anthem rounds |
| Control | Anthem ≈229 (8 Tier 1 flips; 21 of 27 package flips) · two mass Hastes · Whispers of Weakness ×3 (found the troop's area weakness, and Reflex as the worst save every time) |
| In-combat healing | 77 (self-Heal, Fight 1); Healing Nexus out of combat |
| Damage taken | 401, the second-least, from flying and range |

**Bottom line.**
- Cody ran **every creature above its book block on HP, Strikes, damage and DCs**. All four fights priced one or more tiers above their book XP once that was read in (Aolaz Low → Moderate as well as these): Sanzuwu Trivial → Moderate, Wardens Trivial → **Severe**, Night Parade Low → **Extreme**.
- **The party took about 40–60% of its pool in each fight, never dropped anyone in combat, and won every fight.**
- Fight 4 was the dangerous one by design. It was won by ignoring the troop and killing the piper.
