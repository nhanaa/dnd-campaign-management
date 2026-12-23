# Encounter Analysis — Session 25 (2026-12-20), the finale

**Party.** Five PCs at level 20, four fights on one long rest (ten minutes between Fights 1 and 2; no gap between 2, 3 and 4).
- Max HP: Clutch 370 (350 at the start), Sattva 308, Ferrok 290, Sovael 288, Seva 268. **Pool: 1,524.**

**XP thresholds (five PCs):** Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.
**Creature XP by level relative to party level (PL 20):** PL = 40, PL+1 = 60, PL+2 = 80, PL+3 = 120, PL+4 = 160. Above PL+4 I continue the doubling pattern (my extension, not the printed table): PL+5 = 240.

**Sources**
- **Roll log:** the Foundry export, **de-duplicated** — the repo's `rolls.txt` holds the same export pasted three times; only the first copy (lines 1–3735) is used. Max HP for every enemy comes from the export's `exact (observed at 100%)` block.
- **Transcript:** the cleaned transcript of `2026-12-20 13-05-57.wav` (roll-log clock − 13:05:57 ≈ transcript time).
- **Book:** *Fists of the Ruby Phoenix* Book 3, *King of the Mountain* (the PDF) and the Foundry pack entries in `pf2e/fists-of-the-ruby-phoenix-bestiary/book-3-king-of-the-mountain/`. Where they differ (the pack is remastered), both are noted.
- **Level benchmarks:** medians from every NPC in the local packs (5,632 creatures).

**How the numbers were built**
- **Damage** is the actual HP change on each application (`DMG :: hp delta`), skipping the 12 reverted applications. Every fight closes against the export's max HP: Fight 1 2,163 vs 2,155 (+8 fast healing); Fight 2 1,265 vs 1,100 + Syndara's fast-healing and Soothing Tonic ticks; Fight 3 973 + Sattva's unlogged killing crit into the last 27 = 1,000; Fight 4 567 vs 530 + 40 fast healing.
- **Base AC** is the CTX `dc armor` with the target's active conditions (off-guard, frightened, clumsy) added back, taken as the mode across the session.
- **Enemy attack modifiers are visible** on every Strike (`Modifier +43`), so enemy luck is measured below.
- **Save tokens:** `wcO3c7HB` = Syu, `hCbOXv6k` = Shino (both by Will modifier against the book), `N2KGXri4` = Syndara B, `P9ODSJBL` = the Spinel Leviathan, `AgXnMSfs` = the One True Syndara. `PNLHgavQ` / `b0Pr5rM9` are Ran-to and Blue Viper in some order.

---

## THE VERDICT

| Fight | XP at book levels (+tier) | XP at as-run levels (per-creature) | **VERDICT** | Grind (HP cleared) | Threat (% of pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| **1 · the Lightkeepers** | 4 × L20 (PL, 40) = **160 · Severe** | Syu L22 (PL+2, 80) + Shino L21 (PL+1, 60) + Ran-to L23 (PL+3, 120) + Blue Viper L21 (PL+1, 60) = **320** | **EXTREME** | 2,163 | 1,439 · **94%** | 805 | 7 |
| **2 · Syndara A + B** | 2 × L22 (PL+2, 80) = **160 · Severe** | 2 × L23 (PL+3, 120) = **240** | **EXTREME** | 1,265 | 1,052 · **69%** | 628 | 5 |
| **3 · the Spinel Leviathan** | L24 (PL+4, 160) = **160 · Severe** | L25 (PL+5, 240 — extension) = **240** | **EXTREME** | 1,000 | 1,654 · **109%** | 1,229 | 5 |
| **4 · the One True Syndara** | not in the book (a 1-HP, AC-15 coda) = **0 · Trivial** | L24 (PL+4, 160) = **160** | **SEVERE** | 570 | 564 · **37%** | 542 | ~3 |

**Session: 960 XP at as-run levels against 480 at book levels — double.** The book's own labels (Extreme 20 / Severe 20 / Extreme 20) are four-player figures; for five players the printed encounters price Severe, Severe, Severe and nothing.

**Fights 2, 3 and 4 ran with no break.** Cody said so going into the Leviathan (*"no time has passed between these"*), and the last phase joined the Leviathan's initiative order. Together: 240 + 240 + 160 = **640 XP, more than three times the Extreme line, on resources already spent on the Lightkeepers.**

**Why threat and verdict differ:**
- **Fight 1 (Extreme, 94%).** The verdict and threat agree. Some of the 1,439 was self-inflicted: Phantasmagoria's confusion put **Clutch's jaws on Sovael (113)** and **Sattva's crit on Seva (114)**, and Sovael's Nullify and Dichotomy cost him 78 of his own HP.
- **Fight 2 (Extreme, 69%).** Lower threat for an Extreme fight because **Clutch absorbed 610 of the 1,052** through nine Intercepts, Roaring Applause stripped both bodies' reactions (no more Portal Redirection after one 78-point redirected crit), and Synesthesia's concealment flat check erased a knifehand crit. **Sovael took 0.**
- **Fight 3 (Extreme, 109%).** The verdict and threat agree. Two Mover of Worlds (30d6 against the printed 20d6) rolled close to **1,000 into the party on their own**, before temporary HP and overkill. Sovael's Moment of Renewal (718) put about half the party's pool back between them.
- **Fight 4 (Severe, 37%).** Low threat because it lasted two of Syndara's turns. But it landed on a party with no ninth-rank slots, no tenth-rank heals and one hero point left among the two healers — Seva went to 1 HP and Ferrok to 0 inside those two turns.

---

## 1. Opponents: book vs as run

### Defence

| Creature | Book L | HP book → run | AC book → run (clean base) | Saves book → run (as observed) | Resist / weak |
|---|---|---|---|---|---|
| Syu Tak-nwa | 20 | 360 → **525** (×1.46) | 42 → **48** | Will 36 → **41** | — |
| Shino Hakusa | 20 | 360 → **475** (×1.32) | 45 → **47** | Will 30 → **37** | — |
| Ran-to | 20 | 460 → **625 → 655** (×1.36 → ×1.42) | 44 → **48** | Will 30 → 33 or 35–37* | — |
| Blue Viper | 20 | 366 → **500** (×1.37) | 44 → **46** | Will 33 → 33 or 35–37* | immune poison |
| Syndara A / B | 22 | 380 → **550 each** (×1.45); fast healing 20 → 20 (A) / **30** (B, mid-fight) | 48 → 48 | Fort 39 → 39 · Will 36 → 36 | — |
| Spinel Leviathan | 24 | 550 → **1,000** (×1.82) | 51 → 51 | Ref 38 → 38 | **weakness spirit 25 (PDF: chaotic 25) → removed by Cody** · resist electricity/mental 25 |
| The One True Syndara | — | (1 HP, AC 15 in the book) → **530** | → **49** | Fort 41 · Ref 41 · Will 38 | fast healing 20 |

\* The two unnamed save tokens are Ran-to and Blue Viper; I can't tell which is which, so both readings are given.

- **Ran-to's +30.** His max HP went 625 → 655 between 13:30 and 13:40 before he took any damage, so he is priced at 655. Too small to matter.
- **The Leviathan's weakness.** The pack's spirit 25 would have added 25 to each of the seven Theogeny riders that landed on it (~175). Cody took it out, which is a design choice; it is listed here only because it is one of the ways the fight differed from print.

### Offence

| Creature | Best Strike book → run | Damage per hit book → run (avg) | Ability / spell DCs book → run | Payload changes |
|---|---|---|---|---|
| Syu Tak-nwa | Hair/braid +35 → **+41** | Braid 6d6+20 (41) → **6d6+25 (46)** | Spells DC 45 → **45–47** | Rebuilt spell list (Phantasmagoria, Wails of the Damned, Spirit Song, Tear the Veil at rank 10); a second reaction (used for Nullify) |
| Shino Hakusa | Palm +37 → **+40** | 6d6+14 (35) → **6d6+22 (43)** | Pressure Point DC 43 — never used | — |
| Ran-to | Gauntlet +40 → **+43** | 4d4+21 (31) → **4d6+27 + 1d6 cold + 1d6 sonic (48)** | Athletics +41 → **+44/45** | — |
| Blue Viper | +38 → **+40** | Shortsword 4d6+11 (25) → **4d6+21 + 1d6 + 1d6 (42)** | Poison DC 47 → **46–48** | — |
| Syndara A / B | +41 → **+43** | Knifehand 7d8+18 (49.5) → **7d8+25 (56.5)** | Vicious Impact DC 46 → **43–44** | Planar Restructuring never used |
| Spinel Leviathan | +43 → **+45** | Pincers 7d10+18 (56.5) → **7d10+21 (59.5)**; tentacle 7d8+20 → 7d8+23 | Mover of Worlds DC 48 → **47–48**; Dimensional Flurry DC 46 → 46 | **Mover of Worlds 20d6 → 30d6** |
| One True Syndara | — | Knifehand **7d10+27 (65.5)**, crits 136–175 | — | wholly homebrew |

### Template verdict per creature
- **No creature is a clean Elite or Weak.** Every one is individually adjusted, so every one goes through the median grid.
- **The Lightkeepers:** HP ×1.3–1.5 (close to the five-player correction of ×1.25, plus a bit) with **+2 to +6 AC, +2 to +6 to hit and +5 to +10 damage per hit.** Syu got the largest package (+6 AC, +6 to hit, +5 Will) — she was built as the fight's boss.
- **Syndara A/B:** HP ×1.45 and +7 damage, but **AC unchanged and Vicious Impact 2–3 DC lower** than printed. Fast healing raised on B mid-fight.
- **The Leviathan:** HP ×1.82 and the area payload +50%; AC, saves and DCs as printed; printed weakness removed.
- **The One True Syndara:** a full homebrew boss where the book has a one-hit ending.

---

## 2. Effective levels (pack medians)

| Level | HP | AC | Strike | Damage/hit | DC |
|---|---|---|---|---|---|
| 20 | 380 | 45 | +38 | 42 | 42 |
| 21 | 400 | 46 | +39 | 45 | 44 |
| 22 | 447.5 | 48 | +41 | 48 | 45 |
| 23 | 480 | 49 | +42 | 49 | 46 |
| 24 | 512.5 | 51 | +44 | 51 | 48 |
| 25 | 550 | 52 | +45 | 48 (n=5) | 49 |

Each axis reads as the highest level whose median is at or below the observed value. Above L25 (sample of 5) I extrapolate HP at the top-five slope (+37.5/level); damage above ~51 is simply "above the sample".

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Syu Tak-nwa | 20 | 525 → 24 | 48 → 22 | +41 → 22 | 46 → 21 | 47 → 23 | **22 (PL+2)** | 40 → **80** |
| Shino Hakusa | 20 | 475 → 22 | 47 → 21 | +40 → 21 | 43 → 20 | — (none used) | **21 (PL+1)** | 40 → **60** |
| Ran-to | 20 | 655 → 27 | 48 → 22 | +43 → 23 | 48 → 22 | — (none used) | **23 (PL+3)** (22.5, rounded up) | 40 → **120** |
| Blue Viper | 20 | 500 → 23 | 46 → 21 | +40 → 21 | 42 → 20 | 47 → 23 | **21 (PL+1)** | 40 → **60** |
| Syndara A / B | 22 | 550 → 25 | 48 → 22 | +43 → 23 | 56.5 → ≥26 | 44 → 21 | **23 (PL+3)** each | 80 → **120** each |
| Spinel Leviathan | 24 | 1,000 → ≥30 | 51 → 24 | +45 → 25 | 59.5 → ≥26 | 48 → 24 | **25 (PL+5)** | 160 → **240** |
| One True Syndara | — | 530 → 24 | 49 → 23 | +44 → 24 | 65.5 → ≥26 | — | **24 (PL+4)** | 0 → **160** |

- **Grind inflation (HP) was everywhere; threat inflation (to-hit and damage) was on the Lightkeepers and the last phase.** Syndara A/B and the Leviathan kept honest AC, saves and DCs and got their weight from HP and damage dice. The Lightkeepers moved on every axis.
- **Mover of Worlds counterfactual.** At 30d6 (avg 105) a failed save is ~105 and a critical failure ~210; at the book's 20d6 it's ~70 / ~140. Over the two casts (six failures, one halved by Sattva's Reflex feat, and one critical failure) the party took ~990; at the book's 20d6 the same saves come to ~660, so **the extra 10d6 cost about 330 HP**.

---

## 3. Per-fight threat

| Fight | Damage taken | Who ate it | In-combat healing | Survival margin (pool + healing − taken) |
|---|---|---|---|---|
| 1 · Lightkeepers | 1,439 | **Clutch 559**, **Sovael 529**, Seva 156, Sattva 101, Ferrok 94 | 805 | +890 |
| 2 · Syndara ×2 | 1,052 | **Clutch 610**, Ferrok 243, Sattva 102, Seva 97, **Sovael 0** | 628 | +1,100 |
| 3 · Leviathan | 1,654 | **Ferrok 446**, Clutch 404, Sovael 302, Seva 290, Sattva 212 | 1,229 | +1,099 |
| 4 · One True Syndara | 564 | Clutch 235, Ferrok 163, Seva 160, Sovael 6 | 542 | +1,502 |
| **Session** | **4,709 (3.1 pools)** | Clutch 1,808 (38%), Ferrok 946 (20%) | **3,204** | — |

- **Concentration:** Clutch took 38% of everything, more than half of it through Intercepts, mostly on hits aimed at Sovael. In Fight 1 Sovael was the focus-fire target before the Intercepts started (*"you guys can't do Roaring Applause and not be surprised when everyone goes after Sovael"*).
- **Drops:** Sovael once (Ran-to, Fight 1 — Sacred Covenant), Ferrok twice (Mover of Worlds critical failure — Sacred Covenant; 223-point Temporal Flurry — It's Not Over). Seva bottomed at 1 HP. **Sacred Covenant stood two PCs back up; neither drop would otherwise have been free.**
- **Ten minutes between Fights 1 and 2** bought 585 HP of Treat Wounds, potions and Heals — but no slots, focus beyond a refocus, or hero points.

---

## 4. Damage dealt

| PC | Fight 1 | Fight 2 | Fight 3 | Fight 4 | **Session** | Share |
|---|---|---|---|---|---|---|
| Seva | 714 | 167 | 367 | 122 | **1,370** | 27% |
| Ferrok | 283 | 355 | 110 | 361 | **1,109** | 22% |
| Sattva | 491 | 278 | 327 | — | **1,096** | 22% |
| Clutch | 411 | 270 | 50 | 38 | **769** | 15% |
| Sovael | 103 | 99 | 121 | 46 | **369** | 7% |
| persistent (bleed, fire runes) | 161 | 96 | 25 | — | 282 | 6% |

- Sattva's shared Hunt Prey 3d8 riders are counted under whoever struck (Seva, Ferrok, Clutch); Theogeny's spirit riders are counted under Sovael (134 across Fights 3–4).
- **Kills:** Sattva 4 (Blue Viper, Syu, Syndara B, the Leviathan), Ferrok 3 (Shino, Syndara A, the One True Syndara), Clutch 1 (Ran-to).
- Sovael's 369 is Conquering Soldiers (56 + 39), Dichotomy (47), Fire Ray (60), Fireball (33) and Theogeny (134). Damage was never his job in this session — see §5 and §8.

---

## 5. What the control package bought

**Tier 1 — Foundry's own count** (`MM :: ESSENTIAL` on PC rolls; `MM :: HARMFUL` on enemy rolls = the modifier alone changed the degree):

| Source | Offensive (party rolls) | Defensive (enemy rolls) |
|---|---|---|
| Off-guard (Clutch's Taunt/grapples, flanking, prone) | **25** | — |
| **Sovael — Heroism** (+3 on Sattva and Ferrok, +2 on Seva) | **20** | 1 |
| **Sovael — Conquering Soldiers' Depart +2** | 7 (one on his own Evangelize, crit-fail → fail, worth 0) | **5** |
| **Sovael — Frightened** (Conquering Soldiers' Arrive, Dirge of Doom, Talent Envy) | 3 | **5** |
| **Sovael — Synesthesia Clumsy 3** | 4 (one on a stale effect — see below) | — |
| **Sovael — Courageous Anthem** (+3 Fortissimo / +1) | 1 that mattered (4 more were crit-miss → miss, worth 0) | — |
| Rooting-rune Clumsy 1 | 5 | — |
| Clutch — Taunt / Reflexive Shield; Ferrok — Metallic Skin; Clutch's Scare to Death (frightened) | 1 | 4 |

**Tier 2 — the whole package** (remove every tagged party modifier from each roll): **42 offensive flips** (27 miss → hit, 15 hit → crit) and **19 defensive flips** (10 enemy hits → misses, 9 enemy crits → hits). Crit-miss → miss excluded.
**Tier 3 — participation in those 42:** off-guard 32, **Heroism 23**, **Depart 15**, Clumsy 14 (Synesthesia and rooting), **Frightened 10**, Anthem 2.

**Converted to damage (overkill-capped), Sovael's sources:**
- **Heroism — miss → hit (8 flips): ~452.** Sattva 68 (Viper, Hunted Shot) and 55 (Shino); Seva 27 (Shino) and 77 (Ran-to); Ferrok 38 and 41 (Syu), 83 (Ran-to), 63 (the One True Syndara). One more (Ferrok's horn hit on Syu) was voided by her trip.
- **Heroism — hit → crit: ~220.** Sattva's opening crit on Viper (~+56), Seva's 172 on Shino (~+86, with frightened), Seva's crit on Syu (~+80). Sattva's crit that killed Syu was worth 0 — a hit would have killed her too.
- **Heroism on Medicine:** Sattva's Battle Medicine on Clutch succeeded by exactly 0 (80 HP instead of nothing); Seva's two Battle Medicine crits added ~70.
- **The final blow.** Ferrok's crit on the One True Syndara (57 vs AC 44) was tagged HELPFUL, not ESSENTIAL: take away only Clumsy and it's still a crit; take away only Heroism and it's still a crit; **take away both and it's a hit for ~94 instead of 188, and Syndara lives into another round.** Package value: **~94 and a round of a 65-damage-per-hit boss.**
- **Depart +2:** Clutch 43 (Ran-to), Ferrok 61 and 52 (Syndara B and A), and Sattva's two crits on Syndara B. Defensively: a Blue Viper bomb missed, Shino's palm on Sovael missed (~55 saved), and three enemy crits became hits (Viper on Sovael; Ran-to twice on Sovael, both intercepted). The +2 to DCs includes AC, which is where these defensive flips come from.
- **Synesthesia (Fight 2):** Seva's crit on B (~+44) and Ferrok's 61 were live Clumsy 3. **The crit that killed Syndara B (15:59:06) was on a Clumsy that should have expired** when Sovael's next turn began (15:58:14; B had saved, so 1 round). With only Depart and off-guard it's a hit by 7 for ~55, and B was on 56.
- **Fortissimo +3:** Clutch's counter-bite on the Leviathan hit by exactly 0 (50).
- **Flat damage.** Courageous Anthem's +1/+3 to damage was on most Strikes in Fight 3 — roughly 40–60 more, invisible to flip counts.
- **Uncounted, because nothing tags it:** Roaring Applause's reaction denial (Portal Redirection, which had already turned one arrow into a 78-point crit, never fired again; Ran-to, Shino and Blue Viper had no reactions while it was sustained — Syu, who wasn't targeted, kept tripping people); Syu fleeing for her whole first turn on the Conquering Soldiers critical failure; the Contingency teleport out of Ran-to's grab; Nullify on Spirit Song (a rank-8 60-ft cone on the party); Moment of Renewal (718); Sacred Covenant (two drops).

**Coverage.** Foundry only tags modifiers actually applied to tokens. The tags for Heroism, Depart and Clumsy agree with my own margin checks; frightened from Dirge of Doom and Talent Envy is attributed by timing (Fight 1's frightened all traces to Sovael's effects).

---

## 6. In-combat healing (downtime excluded)

| Fight | Total | By healer | Main methods |
|---|---|---|---|
| 1 | 805 | Sattva 313 · Seva 262 · Clutch 170 · Sovael 60 | Battle Medicine (Seva 222, Clutch 170, Sattva 160), Sattva's tenth-rank Heal (126) |
| 2 | 628 | Sattva 333 · Sovael 99 · Clutch 84 · Seva 65 · Ferrok 47 | Sattva's tenth-rank Heals (236), Sovael's Heal scroll (99), Harmonize Self (72) |
| 3 | 1,229 | **Sovael 718** · Sattva 258 · Clutch 189 · Seva 64 | **Moment of Renewal (718)**, Sattva's Heal scrolls (218) |
| 4 | 542 | Sattva 271 · **Sovael 192** · Seva 59 · Clutch 20 | Sovael's eighth-rank Heals (192), Sattva's Heal scroll and Battle Medicine (179) |
| **Session** | **3,204** | **Sattva 1,175 · Sovael 1,069** · Seva 450 · Clutch 463 · Ferrok 47 | |

- Between Fights 1 and 2: another 585 (Sattva's critical Treat Wounds 356, Sovael's Heals 116, potions 113).
- **Recipients:** Clutch 1,306 and Ferrok 613 — the tank and the focus target, as it should be.
- **Sacred Covenant** isn't healing in this table, but it is the reason two drops cost nothing.

---

## 7. Roll analysis

**PC natural d20s**

| PC | Attacks: n / mean / z | Saves & skills: n / mean / z |
|---|---|---|
| Seva | 38 / 11.84 / **+1.43** | 19 / 11.95 / +1.09 |
| Sattva | 31 / 11.97 / **+1.42** (five natural 20s) | 18 / 11.00 / +0.37 |
| Clutch | 38 / 9.89 / −0.65 | 51 / 11.69 / +1.47 |
| Ferrok | 26 / 9.54 / −0.85 | 13 / 14.31 / **+2.38** |
| Sovael | 1 / 15 / — | 19 / 11.32 / +0.62 |

**Enemy natural d20s on attacks** (visible modifiers — grepped): 92 attacks, **mean 9.61, z −1.48**, four natural 20s. Cold on the whole: Blue Viper (6.86), Syu (6.83) and Shino (7.20) were very cold; Ran-to (13.1) and Syndara B (12.7) ran hot. **The finale's threat numbers came with the enemies rolling below average** — at average dice the pool percentages would have been higher.

**Enemy saves against Sovael's effects:** 16 saves, **mean natural 11.56, z +0.74** — about average. The swings were individual: Syu's natural 1 on Conquering Soldiers and Ran-to's/Viper's natural 1 on Roaring Applause on one side; the Leviathan's natural 19 on the ninth-rank Fireball (a critical success that blanked it) and Shino's natural 19 on Dichotomy on the other.

---

## 8. What didn't fire

- **Certain Kill Arts.** Only one of the four Lightkeepers' signature techniques was used: **Blue Viper's Plum Rain Deluge**, which every PC saved against. **Syu's Silkworm's Basket**, **Shino's Swallows in Flight** and **Ran-to's Plummeting Fall / Whirlwind Toss / Body Slam** never appeared. Syu spent her opening turn fleeing (Conquering Soldiers), and Ran-to's grabs were spent on a Sovael who teleported away, on Clutch, or were stopped by Swift Choreography.
- **Shino's Pressure Point Attack** (DC 43 enfeeble/disrupt) — never used.
- **Syndara's Planar Restructuring** (haste/slow, disjunction, reverse gravity, resilient sphere, self-heal) — never used. **Gateway Onslaught** once.
- **The Leviathan's Center of the World and Rend** — not seen.
- **Portal Redirection** fired once in Fight 2 (round 1, before Roaring Applause) and once in Fight 3, and never again on a Syndara under the Applause.

---

## 9. Sovael across five axes

| Axis | Measure |
|---|---|
| Direct damage | **369 (7%)** — fifth of five, as expected for this kit and these opponents (emotion-immune Leviathan, Syndaras with tied Fort/Ref). |
| Damage owed to luck | Enemy saves against his effects were about average (z +0.74); no grievance in either direction. |
| Control | **Heroism in 20 Tier-1 flips (~670 damage + ~150 healing)**, Depart +2 in 12 (7 offensive, 5 defensive), Sovael-sourced frightened in 8, Synesthesia in 4, Fortissimo in 1; **Heroism + Clumsy made the killing crit.** Untagged: Roaring Applause shutting off Portal Redirection, Syu's lost first turn, Contingency, Nullify. |
| In-combat healing | **1,069 — second only to Sattva (1,175)**, including the session's largest single heal (Moment of Renewal, 718), plus **Sacred Covenant: two drops reversed**. |
| Actions | Mostly one- and two-action buffs and debuffs cast before anyone else moved (initiative 57, 52, 48); two tenth-rank effects came from scrolls bought for exactly this day. |

**The honest headline:** four fights that each priced Extreme or Severe at the numbers Cody ran, on one set of slots, with the enemies rolling cold. Sovael's damage column is the smallest at the table, and it isn't the measure of his night — the measure is ~670 points of ally damage his Heroisms decided, the biggest heal of the session, two Sacred Covenant saves, and the Clumsy that, with his Heroism, turned the last swing of the campaign into the kill.
