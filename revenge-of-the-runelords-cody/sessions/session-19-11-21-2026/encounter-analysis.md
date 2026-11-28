# Encounter Analysis — Session 19 (Finale), 2026-11-21

**Party**: 5 PCs, level 20. HP pool **1,380** (Sevek 328 · Paya 308 · Aureys 248 · Mithtirith 248 · Kreebnock 248).
**Sources**: `rolls.txt` (Foundry export v2, one session header, no double paste); the cleaned transcript; full pack JSONs (Monster Core for the Astradaemon, Lesser Death and Vrolikai; `revenge-of-the-runelords-bestiary/book-3-*` for Areelu Vorlesh, Xanderghul and Queen Sorshen's Aid). Every creature's max HP came from the export's `# max-HP … exact (observed at 100%)` block. AC was derived from `CTX dc armor` plus the conditions active on each roll. Enemy attack modifiers **are visible** in this log (checked: `Modifier +37`, etc.).

## Headline

**Every creature was scaled, and the scaling went into offense and HP far more than into defense.** **Re-priced at as-run levels: Androffa SEVERE (book Trivial), Iz EXTREME (book Moderate), Xanderghul EXTREME+.** The party took only about 40% of the HP pool in each of the first two, because its action denial and kill speed beat what Cody put on the table. **Xanderghul is the outlier: 1,200 HP plus two revives (2,430 effective) against a book 560 + one revive.** He took **99% of the party's HP pool as logged**, ~110% once the hand-adjusted Cataclysm damage is added. About **1,060 points of in-combat healing**, ~700 of it Mithtirith's, is why nobody dropped.

| Fight | XP at book levels | **XP at as-run levels** | **Verdict** | Grind (enemy HP) | Threat (% of 1,380 pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| **Androffa** | 4 × L16 + L16 (PL−4, 10 each) = **50, Trivial** | 4 × L19 (30) + L21 (60) = **180** | **SEVERE** | 2,120 | 41% (65% of it on Paya) | 294 | 4 |
| **Iz** | L20 + 2 × L20 (40 each) = **120, Moderate** | L23 (120) + 2 × L21 (60) = **240** | **EXTREME** | 1,825 | 43% (42% on Sevek) | 213 | 4 |
| **Xanderghul** | L25 (PL+5) = **240, past Extreme** | L26 (PL+6) = **320** | **EXTREME+** | 2,430 (three lives) | 99% logged, ~110% adjusted | 1,061 | 6 |

Five-player thresholds at party level 20: Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200. PL+5 and PL+6 extend the table's doubling (240, 320). Queen Sorshen's Aid fought on the party's side and isn't priced; she lowers the Xanderghul fight's real difficulty.

**How the as-run levels were set** (§1b): each creature's HP, AC, best Strike bonus, damage per hit and DC were each read against level medians built from ~1,250 local NPC stat blocks. The **effective level is the median of those readings**, so one extreme axis (Xanderghul's 1,200 HP) can't drag it.

**The verdict is the re-priced XP.** Threat (pool %) and grind are context for it. They aren't the classification. Androffa and Iz both priced well above how they played (41–43% of the pool). The gap is the party's action denial and kill speed: Glory on High blinded three daemons, the Daze stun, Debilitating Strike, two Vrolikai dead before their second turn. Cody also omitted Bent Light and Death-Stealing Gaze (§8). The budget prices what was put on the table, not how well the party answered it.

---

## 1. Per-creature tables

Level benchmarks were built empirically from ~1,250 local NPC stat blocks (medians by level):

| Lvl | HP | AC | Best Strike | Spell DC |
|---|---|---|---|---|
| 16 | 295 | 39 | +32 | 37 |
| 18 | 338 | 42 | +35 | 40 |
| 20 | 380 | 45 | +38 | 42 |
| 21 | 400 | 46 | +39 | 44 |
| 22 | 447 | 48 | +41 | 45 |
| 23 | 480 | 49 | +42 | 46 |
| 25 | 550 | 52 | +45 | 49 |

The highest HP of any creature in the sample is **680** (level 25).

### Defence (book → as run)

| Creature | HP | AC | Saves | Notes |
|---|---|---|---|---|
| **Astradaemon** (L16) | 240 → **425** (×1.77) | 39 → **41** | F +27 / W +26 → **+31 / +29** (+1 vs magic incl.) | Essence Drain healing never applied; **Bent Light** (DC 11 flat check to target) **never applied** |
| **Lesser Death** (L16) | 255 → **420** (×1.65) | 39 → **44** | — | Aura of Misfortune live |
| **Vrolikai** (L20) | 440 → **500** (×1.14) | 45 → **45** | — | Closest to book of anything |
| **Areelu Vorlesh** (L20) | 400 → **550** (×1.38) | 44 → **48** | F +36 / W +34 → **+39 / +37** | Mythic resistance 10 on the block (doesn't apply to a mythic party); Undying Myth book heals 200, **ran at 275** (half) |
| **Xanderghul** (L25) | 560 → **1,200** (×2.14) | 52 → **52** (54 after Elite) | Fort +41, Will +45 (Mythic Resilience on both) — book | Mental resistance 25 not applied (every hit applied what it rolled). His mythic resistance 25 doesn't apply to a mythic party anyway |

### Offence (book → as run)

| Creature | Attack | Damage per hit (avg) | DCs |
|---|---|---|---|
| **Astradaemon** | Jaws/Claw **+32 → +37** | Claw 2d6+8 + 2d10 (**26**) → 3d6+21 + 3d10 (**48**, ×1.85); Jaws ×1.7 | Essence Drain Fort **37 → 40/41**; Execute rank 8 (book) for 94 |
| **Lesser Death** | Scythe **+32 → +39** | 3d10+14 + 1d12 (**37**) → 4d10+24 + 2d12 (**59**, ×1.6); deadly 3d10 crit for **138** | — |
| **Vrolikai** | Knife **+40 → +40** | 3d4+18 + 2d6 (**32.5**) → 4d4+25 + 3d6 (**45.5**, ×1.4); Focused Flames extra 12d6 | Vampiric Exsanguination **DC 44 → 42** (rank 10, book) |
| **Areelu Vorlesh** | Dagger **+39 → +43** | 4d4+12 + 1d6 + 1d4 (**28**) → 4d4+30 + 4d6 + 1d4 (**55**, ×2.0); **Kiss of Locusts 5d6 → 15d6** bleed (×3) | Spell DC **42 → 46**; Divine Wrath **rank 8 → 10** |
| **Xanderghul** | Bec de Corbin **+45 → +47** (+49 Elite); Waking Dreams +47 (book) | Bec 5d8+22 + 1d6 (**48**) → 5d8+27 + 3d10+2 (**68**, ×1.4); **Waking Dreams 7d6+15 (40) → 10d6+40 (75)**, ×1.9 | Spell DC **51** (book), 52 after Elite; Air of Delusion 46 and Vision of Loss 49 (book). **Cast Cataclysm (10), Pierce the Sky (9), Metallic Meteorite Glyph (8) and Rend Magic — none of them on his printed spell list.** |

### 1b. Effective level per creature (median of per-axis readings)

| Creature | Book | HP | AC | Strike | Dmg/hit | DC | **Effective** | XP (book → as run) |
|---|---|---|---|---|---|---|---|---|
| Astradaemon | L16 | 425 → L21 | 41 → L17 | +37 → L19 | 48 → L25 | 40–41 → L18 | **L19 (PL−1)** | 10 → **30** |
| Lesser Death | L16 | 420 → L21 | 44 → L19 | +39 → L21 | 59 → L25+ | — | **L21 (PL+1)** | 10 → **60** |
| Vrolikai | L20 | 500 → L23 | 45 → L20 | +40 → L21 | 45.5 → L21 | 42 → L20 | **L21 (PL+1)** | 40 → **60** |
| Areelu Vorlesh | L20 | 550 → L25 | 48 → L22 | +43 → L23 | 55 → L25+ | 46 → L23 | **L23 (PL+3)** | 40 → **120** |
| Xanderghul | L25 | 1,200 → far past L25 | 52 → L25 | +47 → L26 | 68 → L25+ | 51 → L26 | **L26 (PL+6)** | 240 → **320** |

Level medians used (HP / AC / Strike / dmg per hit / DC): L19 360/43/+36/41/41 · L20 380/45/+38/42/42 · L21 400/46/+39/45/44 · L23 480/49/+42/49/46 · L25 550/52/+45/48/49. The L24–25 sample is small (8 and 5 creatures), so readings above L23 are ±1–2.

### Template verdicts

| Creature | Effective level (§1b) | Verdict |
|---|---|---|
| Astradaemon (book L16) | L19 | Scaled on HP (L21) and damage (×1.8); AC near book (L17) |
| Lesser Death (book L16) | L21 | Scaled on every axis |
| Vrolikai (book L20) | L21 | Mostly book; HP +60, damage ×1.4, DC −2 |
| Areelu (book L20) | L23 | Scaled on every axis: threat inflation, not just grind |
| Xanderghul (book L25) | L26 | **Grind inflation**: HP ×2.14 plus a second revive, upgraded spell list, Waking Dreams ×1.9. AC and DCs on book |

**What the scaling means.** In Androffa and Iz, Cody inflated **threat**: attack bonuses +5 to +7, damage ×1.6–2.0 and DCs +3 to +4, on creatures that started 0–4 levels below the party. At Xanderghul he inflated **grind**: honest AC and DCs (a PL+5 boss has no need for more), with twice the HP and twice the lives. A finale boss built to last six rounds is a defensible choice.

**Two homebrew changes on Xanderghul, both announced at the table:**
- **Undying Myth was split into two revives.** The book version spends **all** remaining Mythic Points for **one** return at 50%. As run, it cost 3 points for the first return, and the last 2 points bought a second return **with the Elite adjustment and every daily ability recharged** (*"As he burns through the last of his mythic power, he also gains the elite adjustment"*).
- **Resistances were dropped — and only one of them mattered.** His **mythic resistance 25 never applies to this party**: it only covers Strikes by non-mythic creatures, and every PC is mythic. **Mental resistance 25** was also not applied, but almost none of the party's damage was mental. **Book effective toughness: 560 + 280 (one revive) = 840. As run: 1,200 + 600 + 630 = 2,430, about 2.9× book.** By the book he dies in about two rounds of this party's damage.

> ⚠️ **On the Cody conduct record** (setting-sun S18: an unannounced mid-fight Elite after the party took the lead): this session is the **announced** version of the same move. It fired on a stated trigger (his last Mythic Point), it was narrated in the moment, and it came on the campaign's final boss. Recording it here so it can be compared; it isn't classified as a new mark.

---

## 2. Per-fight detail

| Fight | Enemy effective HP cleared | Who ate it | Lowest point |
|---|---|---|---|
| **Androffa** | 4 × 425 + 420 = **2,120** | **Paya 370 (65%)**, Kreebnock 86, Aureys 78, Mithtirith 36, **Sevek 0** | Paya ~123 after the Lesser Death's 128 crit and two Lurking Death hits |
| **Iz** | 500 + 500 + 550 + 275 = **1,825** | **Sevek 247 (42%)**, Kreebnock 144, Aureys 104, Mithtirith 95, **Paya 0** | Aureys ~124 (Wails, then Kiss of Locusts bleed) |
| **Xanderghul** | 1,200 + 600 + 630 = **2,430** | Mithtirith ~374, Sevek ~298 (~330 adjusted), Paya 270, Aureys 238, Kreebnock 181 | **Mithtirith "near death"** after the 146 crit; **Aureys at 31** after the point-blank Cataclysm |

**Concentration.** Androffa's damage landed on Paya; Iz's landed on Sevek (Taunt, the Kiss of Locusts grab, a Focused Flames crit). At Xanderghul it spread across all five, with the most on the healer he deliberately targeted. **Survival margin** in that fight: 1,380 + 1,061 healing − ~1,500 ≈ **940**. That's comfortable as a total, but it was never comfortable for Mithtirith or Aureys individually.

**Crit-fail counterfactual: Areelu's raised DCs.** Her Fort spells ran at **DC 46** against a book 42. Against the party's Fort modifiers (+32 to +37), that roughly **doubled the failure rate** (Sevek, Paya and Aureys: 20% → 40%; Kreebnock 30% → 50%; Mithtirith 45% → 65%). Mithtirith's **critical-failure** chance went from 5% to 20%. Xanderghul's DCs were book, so there is no counterfactual for him.

## 3. Per-PC damage contribution (HP removed, from the combat reviews)

| | Androffa | Iz | Xanderghul | **Total** | Share | Kills |
|---|---|---|---|---|---|---|
| **Paya** | 445 | 800 | ~765 | **~2,010** | 33% | Vrolikai B, **Xanderghul** |
| **Sevek** | 652 | 449 | ~740 | **~1,840** | 30% | Astradaemon A |
| **Aureys** | 621 | 471 | ~515 | **~1,610** | 26% | Astradaemons B and C, Lesser Death, Vrolikai A, Areelu; Xanderghul's first life |
| **Kreebnock** | 376 | 52 | ~90 | **~520** | 8% | Astradaemon D |
| **Mithtirith** | 26 | 53 | ~60 | **~140** | 2% | — |

*Queen Sorshen's Aid did ~170 to Xanderghul and dropped his second life; his own Cataclysm did 97 to him.*

## 4. What the control package bought

The party made **118 attack rolls on enemies, and 111 of them (94%) carried at least one party-supplied modifier**: off-guard or flanking, frightened or clumsy, Heroism, Courageous Anthem, or Queen Sorshen's Aid.

| Tier | Result |
|---|---|
| **1 — Marginal** (Foundry `MM :: ESSENTIAL`) | **62 single-modifier flips on party attacks**: Off-Guard 16 + Flanked 7, **Clumsy 12**, Frightened 9, **Heroism 9**, Anthem 5, Sorshen's Aid 2, circumstance 2, Blinded 1 |
| **2 — Package** (all party points removed) | **57 flips**: 28 miss→hit, **8 hit→crit**, 1 crit-miss→hit. A further **20 crit-miss→miss** flips bought nothing and are discounted: **37 real** |
| **3 — Participation** | Frightened or clumsy in 53, off-guard/flanking in 50, Heroism 23, Anthem 17, Sorshen's Aid 7 |

Flips by roller: Aureys 21, Paya 18, Sevek 16, Kreebnock 2. The decisive flips were won by an average of **2.56 points**. That's why the cheap, always-on levers (off-guard from Taunt and flanking, Sevek's Greater Crushing clumsy, Aureys's and Sevek's frightened) did most of the work. **Clumsy 12** is almost entirely Sevek's Greater Crushing crits and Aureys's Earth to Heavens Strike. **Heroism 9** is Sevek's pre-fight scrolls on himself and Paya.

**Defensive control isn't in the tags.** Foundry's tag module only annotates the party's own rolls. On the defensive side:
- **Glory on High** blinded three Astradaemons. Blinded D then failed **two DC 11 flat checks against Mithtirith** and missed Kreebnock and Aureys.
- **Instinctive Obfuscation** (Kreebnock) cancelled two natural-20 crits, 102 and Xanderghul's Pierce the Sky, and cost Xanderghul a Mythic Point.
- **Foresight** turned one Xanderghul hit on Sevek into a natural-2 miss (55 reverted).
- **Prevailing Position** got Sevek through the final Cataclysm for 5.

## 5. In-combat healing (downtime excluded)

| Healer | Androffa | Iz | Xanderghul | **In-combat total** | Method |
|---|---|---|---|---|---|
| **Mithtirith** | 125 | 153 | **707** | **~985** | Rank-8/10 Heal, Fast Channel three-action Heals |
| **Sevek** | — | 60 (Golden Body) | 170 + 100 Golden Body | **~330** | Two rank-7 Heals (Mithtirith 85, himself 85); fast healing |
| **Kreebnock** | 126 | — | 84 | **~210** | Restore the Mind |
| **Paya** | 43 | — | — | **43** | Ocean's Balm (on himself) |

Downtime healing (Paya's group heal, Dash of Herbs, Treat Wounds; Sevek's Golden Body ticks between fights) added ~900 more. **Mithtirith was the finale's healer by a wide margin**, two-thirds of in-combat healing against Xanderghul, while taking the most damage himself.

## 6. Roll analysis

**PC attack rolls**

| PC | n | Mean natural | z | Nat 20 | Nat 1 |
|---|---|---|---|---|---|
| Sevek | 28 | 11.14 | +0.59 | 2 | 1 |
| Paya | 32 | 10.62 | +0.12 | 1 | 1 |
| Aureys | 53 | 10.08 | −0.54 | 2 | 3 |
| Kreebnock | 6 | 11.67 | +0.50 | 1 | 0 |

Attack dice were dead average. Paya's *"twos and twenties"* is real at the extremes, but his mean was 10.6.

**PC saves: hot.** 39 saves, mean natural **13.21, z = +2.93 (p ≈ 0.002)**. Kreebnock (15.6) and Paya (14.0) were the luckiest. That luck is part of why ~1,500 incoming in the final fight wasn't worse: Paya and Aureys critically succeeded on several of Xanderghul's area spells.

**Enemy saves against the party's effects: slightly cold.** 29 saves, mean 9.17, z −1.24. Against Xanderghul alone: 12 saves, mean 8.75, z −1.05.

**Enemy attack rolls** (modifiers visible):

| Creature | n | Mean | z | Note |
|---|---|---|---|---|
| Xanderghul | 14 | 11.5 | +0.65 | **7 crits in 14.** At +47 against ACs 43–46, an average roll crits |
| Lesser Death | 11 | 10.3 | −0.13 | |
| Astradaemon D | 9 | 7.3 | −1.65 | Cold, and blinded |
| Others | small n | — | — | |

**Xanderghul's save problem was structural, not bad luck.**
- **Celestial Armaments, Fort DC 41 (43 corrected):** his Fort was +41 with Mythic Resilience, so even DC 43 needs a natural 1 to fail. All three of Sevek's blind attempts were critical successes.
- **Kreebnock's Will spells, DC 47–49:** against Will +46 with Mythic Resilience, everything Kreebnock aimed at his Will was a critical success. The **Weight of the World stun** came from a Fortitude save on a natural 4 (a failure, upgraded to a success by Mythic Resilience), which still carries stunned 1.

This is what a PL+5 boss looks like on the book chassis. The only saves that worked were Reflex (no Mythic Resilience), which Sevek pointed out at the table: *"It seems like Reflex… He doesn't have Mythic Resilience on those."*

## 7. Judging the support PCs

- **Mithtirith**: 2% of damage, but **~985 in-combat healing**, the most damage taken in the final fight (~374) as Xanderghul's chosen target, Death Ward and Foresight before the fight, and Energy Aegis all day. Without his ~700 in the final fight the party's totals still clear the ~1,500 incoming (1,380 + ~350 other healing), but only on paper: the damage landed on him and Aureys first, and both bottomed out (*"near death"*, 31 HP). His healing is what kept the two most-targeted PCs up.
- **Kreebnock**: 8% of damage, but the **only hard control the boss didn't save against** (the stun), **one of his 7 Mythic Points**, a **Nullified escape**, two cancelled crits, ~210 healing, Haste for everyone, and Anthem in 17 flips (5 of them Tier-1 marginal).

## 8. What didn't fire

- **Astradaemons**: **Bent Light** (every attack on them needs a DC 11 flat check) never applied. That's roughly a 50% miss rate the party never paid on ~22 attacks. **Essence Drain's self-healing** never applied either. Grab and Devour Soul unused; Execute cast once (a Mythic Point reroll made it a critical success).
- **Vrolikai**: **Death-Stealing Gaze** (Fort DC 38 aura at the end of every turn) never rolled. Massacre, Execute and Paralyze (rank 10) never cast; both died before their second turn.
- **Areelu**: Dominate (rank 10), Warp Mind, Execute and Overwhelming Presence never cast; she spent her turns on Embrace and Kiss of Locusts.
- **Xanderghul**: **Freeze Time (rank 10)**, Duplicate Foe, Sin Counterspell, Disappearance and Mislead never cast. His mental resistance was never applied (mythic resistance doesn't apply to a mythic party), and his Translocate escape was Nullified. Rend Magic was retracted when Kreebnock noted it's touch range.

The unused Bent Light and Death-Stealing Gaze are the two biggest omissions. Applied, they would have made Androffa and Iz noticeably harder. They weren't, which partly offsets Cody's +5 to +7 attack bonuses in those fights.

---

### Uncertainty
- Xanderghul fight damage figures are approximate (± ~50 per PC). Players added the first Cataclysm's resistance reduction to their sheets by hand.
- HP `HP ::` snapshots are taken only on each creature's own rolls, so the "lowest point" figures are ceilings.
- The party DCs used for Sevek's effects are Foundry's 41; he states 43 (see the recap).
- The Tier-2 flip count treats Heroism, Anthem, Sorshen's Aid, off-guard, flanking and status debuffs as party-supplied. It doesn't include enfeebled on enemy attacks or the Taunt −1 (enemy rolls carry no tags).
