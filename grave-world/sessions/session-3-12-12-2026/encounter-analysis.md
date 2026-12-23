# Session 3 — Encounter Analysis

Party: 5 PCs, level 2 (AIGIS-7 28 HP, Darmacius 26, HuDat 26, Kez 24, Vax 20; **pool 124**, turret excluded).
5-player thresholds at PL 2: **Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.**
XP per creature: PL−3 15 · PL−2 20 · PL−1 30 · PL 40 · PL+1 60 · PL+2 80.
Sources: `rolls.txt` (foundry-export v2, single paste; max HP from the header's `exact (observed at 100%)` block), the cleaned transcript, and book stats from Archives of Nethys SF2e (rigor mortic, zombie shambler, juvenile glass serpent). The wasteland ghost is not in *Guilt of the Grave World*; its Rejuvenation text in the log is the PF2e **ghost commoner**'s (Monster Core, L4), so I priced that as its book block. Benchmarks are medians from 3,900+ NPCs in the local PF2e packs (SF2e uses the same creature math).

## THE VERDICT

| Fight | XP at book levels (tier) | XP at as-run levels | **VERDICT** | Grind (HP cleared) | Threat (% of pool) | In-combat healing | Rounds |
|---|---|---|---|---|---|---|---|
| F1 Rigor mortics (shuttle) | 5 × L1 (PL−1, 30) = **150, Severe** | 5 × **L2** (PL, 40) = 200 | **EXTREME** (at the line) | 125 | 55 (44%) | 33 (Vax) | 4 + landing |
| F2 Juvenile glass serpents | 2 × L3 (PL+1, 60) = **120, Moderate** | 2 × **L3** (60) = 120 | **MODERATE** | 90 | 19 (15%) | 9 | 1 |
| F3 Zombie shamblers | 6 × L−1 (PL−3, 15) = **90, Low** | 6 × **L1** (PL−1, 30) = 180 | **SEVERE** | 240 | 5 (4%) | 5 | 2 |
| F4 Wasteland ghosts | 3 × L4 (PL+2, 80) = **240, Extreme** | 3 × **L2** (PL, 40) = 120 | **MODERATE** | 75 | **157 (127%)** | 75 (61 Vax + 14 medpatches) | 9 |

**Why the verdict and the table disagree, fight by fight**

- **F1 Extreme, 44% of pool.** The rigor mortics' median axis sits at L1.5, which rounds up to L2. One level lower is 150 (Severe), so the tier is right on the line. E only arrived in round 3, and the party never lost tempo.
- **F3 Severe, 4% of pool.** The XP grid can't see **slowed 1** (one action fewer every turn) or AC 12, which turned HuDat's fatal-d12 carbine into a crit machine. The zombies landed exactly one attack all fight.
- **F4 Moderate, 127% of pool: a near-TPK.** Two blind spots in the grid, plus dice:
  - **Resistance isn't an axis.** Roughly 200 points of party damage were rolled at the ghosts to remove 75 HP.
  - **The party's main damage source was nearly shut off.** Tech guns take double resistance, and ghosts are immune to precision damage.
  - **Dice:** two natural-20 crits in round 2 (22 and 22) dropped two PCs before the party had done anything.
  - Cody actually ran the ghosts **below** the ghost-commoner book on every axis (see the creature tables). The danger came from resistance, crits and the party's damage types, not from scaling.

## Per-creature effective level

The four creatures were each individually adjusted, so all of them go through the grid. None of them is a clean book, Elite or Weak version.

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|
| Rigor mortic | 1 | 25 → L1 | 17 → L1 | +11 → L3 | 7.5 → L2 | — | median 1.5 → **L2 (PL+0)** | 30 → 40 |
| Juvenile glass serpent | 3 | 45 → L3 | 17 → L1 | +11 → L3 | 9.5 → L2 | — | median 2.5 → **L3 (PL+1)** | 60 → 60 |
| Zombie shambler | −1 | 40 → L2 | 12 → below L−1 | +7 → L0 | 5.5 → L1 | — | median 0.5 → **L1 (PL−1)** | 15 → 30 |
| Wasteland ghost | 4 (ghost commoner) | 25 → L1 | 18 → L3 | +10 → L2 | 9.5 → L2 | — | median 2 → **L2 (PL+0)** | 80 → 40 |

Medians per level, built from the packs: L1 HP 20 / AC 16 / +8 / 5.5 dmg · L2 30 / 18 / +10 / 7.5 · L3 45 / 18 / +11 / 10 · L4 60 / 21 / +13 / 12. Rounding is half up; for the rigor mortics and shamblers that rounding decides the tier, as noted above. Foundry's own encounter rating had the ghost actors at L3 (it tagged the trio "severe"). At L3 they would be 180, Severe.

### Defence (book → as run)

| Creature | HP | AC | Saves seen | Resist / weak |
|---|---|---|---|---|
| Rigor mortic | 24 → **25** | 16 → **17** (19 with shield, 13 broken) | Ref +7 → **+8**, Will +4 → **+6** | hardness 3 (same); **fire weakness 2 added** |
| Glass serpent (juvenile) | 50 → **45** | 18 → **17** | Will +4 → **+6** | — |
| Zombie shambler | **8 → 40** (×5) | 12 → 12 | Ref +2 → **+0**, Will +0 → **+2** | slashing 4 (same), vitality 4 |
| Wasteland ghost (vs ghost commoner) | 30 → **25** | 20 → **18** | Fort +8, Ref +11 (same) | all 5 → **~3 vs spells, 6 vs tech guns**; precision immune |

### Offence (book → as run)

| Creature | Best Strike | Damage | Other |
|---|---|---|---|
| Rigor mortic | slam +9 → **+11**; minigun +7 → **+10** | slam 1d8+3 (same); minigun 1d8+3 → **1d8+1** | Breaching Charge didn't appear |
| Glass serpent (juvenile) | +12 → **+11** | jaws 1d12+4 → **1d10+4**; tail 2d6+5 → **1d8+4** | no Grab or swallow attempted |
| Zombie shambler | +6 → **+7** | 1d4+3 (same) | speed 20 → 35 (Cody); one attack all fight |
| Wasteland ghost | +13 → **+10** | 2d6+2 (9) → **1d6+6 (9.5)** | Frightful Moan never used |

**Template verdicts:**
- **Rigor mortics:** offence pushed up (+2/+3 to hit), defence about the same.
- **Serpents:** toned down slightly on every axis.
- **Shamblers:** a pure HP inflation (×5), honest otherwise.
- **Ghosts:** toned *down* from the ghost commoner, with lower resistance and lower accuracy.

None of the enemies used a save DC against the party.

## Per-PC damage applied (verified HP lost)

| PC | F1 | F2 | F3 | F4 | **Total** | Share | Damage attempts | Per attempt | Kills |
|---|---|---|---|---|---|---|---|---|---|
| HuDat | 57 | 69 | 127 | 10 | **263** | 50% | 22 Strikes (+ free Kill Steals) | 12.0 | 9 |
| Vax | 18 | 3 | 44 | 19 | **84** | 16% | ~12 (Ricochets, pistol, 3 Heals) | 7.0 | 1 |
| AIGIS / turret | 24 | 0 | 34 | 16 | **74** | 14% | 15 turret Strikes | 4.9 | 1 |
| Kez | 9 | 18 | 17 | 14* | **58** | 11% | 17 Strikes | 3.4 | 2 |
| **Darmacius** | 17 | 0 | 18 | 12 | **47** | 9% | 13 (Area Fire ×3, Injury Echo ×2, Telekinetic Projectile ×4, Hydraulic Push ×3, Thunderstrike, plasma Strike) | 3.6 | 3 |

*Kez's F4 includes the last 11 HP of Ghost C, on Cody's ruling. About 4 of Ghost A's HP never appear in the log.

## What the control package bought (attack rolls)

All 66 party attack rolls carry CTX/MOD/COND data, so coverage is 100%.

| Tier | Result |
|---|---|
| **1 — Marginal** | Broken construct armour 3 · Aid 1 · **Fear 1** · Get 'Em 0 (on 19 rolls; expected about 2) |
| **2 — Package** | **7 flips**: 4 hit→crit, 3 miss→hit |
| **3 — Participation** | broken armour 4 · Get 'Em 2 · **Fear 2** · Aid 1 |

**Fear (Darmacius, F2).** Serpent B failed its Will save (natural 4), so it was frightened 2.
- **Tier 1, the flip Fear did alone:** Kez's hero-point reroll hit for 26, a crit against the frightened AC 15 but only a hit against AC 17. Worth **+6 damage** (12 instead of 6) plus the crit's free Recall Knowledge.
- **Tier 3, the flip it shared:** her Get 'Em follow-up (margin +2) needed Fear and Get 'Em together to hit. Worth another 6.
- **What it didn't do:** Kill Steal would have triggered without Fear, because two hits also satisfy its trigger. So Fear's honest value is **6 to 12 damage**, not the 24-point Kill Steal.

**Debris Zone (F2).** Serpent A spent its whole first turn on three Strides through the field and died before it acted. That's two attacks at +11 denied, about **10 expected damage prevented**. It doesn't show up as a flip.

**Recall Knowledge.** Darmacius read four enemy types, including the ghosts' full resistance list.

## In-combat healing (downtime Treat Wounds excluded)

| Healer | F1 | F2 | F3 | F4 | Method |
|---|---|---|---|---|---|
| Vax | 33 | 9 | 5 | **61** | Transfer Vitality / Infusion; three 3-action Heals (3, 3, 6) |
| Kez | — | — | — | 5 | medpatch → HuDat |
| HuDat | — | — | — | 9 | medpatches → Vax (his own, then Vax's) |

In F4, Vax's Heals also did **19 damage to the ghosts, the most of anyone**, because vitality ignores their resistance.

## Rolls

Each cell is the mean natural d20 (number of rolls, z-score).

| PC | Attack rolls | Skills and saves | Nat 20s / 1s |
|---|---|---|---|
| HuDat | 11.92 (n24, z +1.20) | 10.25 (n12, z −0.15) | 0 / 0 |
| Kez | 11.35 (n17, +0.61) | 11.18 (n17, +0.48) | 3 / 1 |
| Darmacius | 12.25 (n8, +0.86) | 8.82 (n11, −0.97) | 0 / 1 |
| Vax | 10.00 (n4) | 12.23 (n13, +1.08) | 1 / 0 |
| AIGIS / turret | 9.00 (n15, −1.01) | 10.15 (n13, −0.22) | 3 / 3 |

**Enemy attack modifiers are visible** (grepped: `Modifier +10` etc.):

| Enemy | Attacks | Mean natural | z | Hit rate | Nat 20s |
|---|---|---|---|---|---|
| Rigor mortics | 16 | 8.94 | −1.08 | 56% | 0 |
| Wasteland ghosts | 31 | 11.16 | +0.64 | 58% | **2, back to back in round 2** |

The ghosts' critical damage averaged 21 (22, 18, 22, 22).

**Saves against Darmacius's effects.**
- **The dice:** 7 saves averaged **13.29 (z +1.28)**. All three Area Fire Reflex saves succeeded or critically succeeded.
- **Counterfactual:** with every save on a flat 10, his spells and Area Fire would have done about **13 more damage** (47 → ~60). That's a real but small gap at level-2 damage values.

## What didn't fire

These printed abilities never appeared in the log, consistent with fast kills and a party that lost few actions:
- **Rigor mortics:** Breaching Charge, and its stun-on-crit.
- **Glass serpents:** Grab and Swallow Whole.
- **Wasteland ghosts:** Frightful Moan.

## The caster question

Darmacius finished last in damage (9%), at about **3.6 per two-action attempt against HuDat's 12 per Strike**. That gap is mostly structural at level 2:

- **Accuracy:**
  - Darmacius's spell attack is **+8** (INT +4, trained +4).
  - HuDat's carbine is **+11** (DEX +4, expert +6, tracking +1), before Aim, Get 'Em or Aid.
  - That 3-point gap is 15% on both the hit and crit boundaries.
- **Dice:**
  - A level-2 caster's damage is a 1d8 cantrip or a rank-1 slot (Hydraulic Push 3d6, Thunderstrike 1d12+1d4), from a small daily pool.
  - The fatal-d12 carbine's crits (45, 42, 37, 53) each did more than Darmacius's whole session.
- **Saves:** enemies also rolled hot against his DCs.

Where the caster pulled ahead was the one dangerous fight:
- **Spells beat guns against the ghosts.** Their resistance was about 3 against spells and 6 against tech guns, so Darmacius out-applied HuDat 12 to 10 there until the final plasma crit.
- **His last slot killed Ghost B outright**, exactly its remaining 5 HP.
- **Healing was the decisive resource.** Vax's 61 points of in-combat healing, plus 19 damage, is what turned a TPK into "skin of our teeth."
