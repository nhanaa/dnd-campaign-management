---
name: encounter-analysis
description: Analyze how balanced a PF2e session's fights actually were by reverse-engineering each creature's REAL HP/AC from the Foundry roll log and transcript, instead of trusting bestiary stat blocks. Also covers per-PC damage contribution, buff/debuff value (counted as flipped rolls), in-combat vs downtime healing, dice-luck and save-luck analysis. Use when the user asks "how balanced were the fights", "encounter analysis", "were they that weak", "how hard was that fight", "how much did my buffs matter", "was I unlucky", or wants damage-contribution / threat / difficulty math for a session.
---

# Encounter Analysis

Judge how hard a session's encounters actually were — from the dice that were rolled, not the stat blocks. This method exists because **bestiary HP is unreliable**: GMs scale AP creatures (especially for 5-player tables), reskin them, and run bosses far tougher than their glossary entry. The only ground truth is what happened at the table.

> ## 🛑 HARD RULE — THE VERDICT IS THE RE-PRICED XP. NO EXCEPTIONS.
>
> **Every fight's difficulty classification (Trivial / Low / Moderate / Severe / Extreme) comes from ONE source: the PF2e XP budget recomputed at each creature's AS-RUN effective level**, using the procedure in *THE VERDICT: re-priced XP* below. It is arithmetic, not judgment.
>
> - **Never classify a fight by % of HP pool taken, by "how it played," or "by feel."** Pool %, grind and healing are *context columns* that explain a gap between the verdict and the table experience. They are never the verdict.
> - **Never write an XP figure without the per-creature math behind it** (effective level → PL delta → XP each → sum → threshold). "~300 XP" with no derivation is a failure.
> - **The first table in the report is the verdict table**, with these exact columns: `Fight | XP at book levels (+tier) | XP at as-run levels (with per-creature breakdown) | VERDICT (tier from as-run XP) | Grind | Threat (% of pool) | In-combat healing | Rounds`.
> - Before publishing, run the **pre-publish checklist** at the bottom of this file. If any box fails, the report is not done.
>
> ⚠️ **Observed failure (RotR-Cody S19, 2026-11-21):** this rule already existed in softer wording ("re-price against the budget using the empirical levels"; "effective level" in the per-creature table). The report skipped it: no creature got an effective level, the XP column said "~300 XP (≫ Extreme)" with no math, and the verdict column was filled from HP-pool % plus "adjusted by feel" — calling a re-priced-**Severe** fight "Moderate" and a re-priced-**Extreme** fight "Moderate–Severe." Pax had to catch it and had already rewritten this skill once for the same failure. Do the arithmetic.

## Foundational principle: measure, don't trust

> **The bestiary is a *reference*, not the answer. Derive each creature's real toughness from the damage it actually took before dying.**

The failure mode this guards against (observed): a "boss" whose glossary entry was a low-level / low-HP block, but who absorbed 3× that HP and cast spells above its listed level — clearly run as a scaled boss. "Mook" creatures listed at ~45 HP that took 100+ damage **from single-target hits while still standing** — i.e. ~110-HP creatures, not 45. And typically only the *imported generic monster* in a fight matches its book HP, while the AP-custom creatures are scaled up. Trusting the glossary in that situation produced a "Trivial" verdict for what was actually a Severe–Extreme fight. Don't repeat that — verify every HP against the rolls.

**The opposite failure mode is just as real (observed, RotR-Cody S5, 2026-08-08): over-distrusting the book.** A mythic boss "cleared ~407 vs book 320" and got called *scaled ×1.27* — but the same JSON's unread fields held `regeneration 25`, which (with Elite) explained the gap: the real HP was book + Elite. *(Correction 2026-11-23: the original write-up also credited its `mythic resistance 14` — wrong. Mythic resistance never applies to a mythic party; see Adjustment 2.)* Four "scaled ×1.2–1.5" mooks were clean Elites whose **targeted floors** (243/188/234/202 vs Elite 260) already said so — the inflated claim came from quoting overkill-padded applied totals instead of the floors this skill itself prescribes. *Measure, don't trust — in either direction.* Before declaring "scaled," name the printed field (resistance, regeneration, Elite math) that fails to explain the gap.

## Inputs

- **Foundry roll log:** the campaign's roll-log dump (in this project, `/home/nhanp/dnd-campaign-management/rolls.txt` — the global dump the user pastes each session; check `git status`). The primary source.
- **Cleaned transcript:** `/tmp/transcript-cleaned-<campaign>-s<N>.txt` (from process-session) — for death timing, who-did-what, initiative, and DM commentary.
- **Bestiary (reference only):** ⚠️ **AP bestiaries are NOT in the pf2e-lookup search index** — `pf2e-search.js "<AP creature>"` returns *No results found* even when the JSON exists. **Glob the AP folder directly** (`pf2e/<adventure-path>-bestiary/book-N-*/*.json`) and read the **FULL JSON**, not a summary: `system.attributes.hp.max` **and `hp.details` (regeneration lives there)**, `ac`, `saves`, **`resistances` (including `type: "mythic"` — flat all-damage resistance)**, `weaknesses`, the `items[]` ability list, and the top prepared/spontaneous spell rank. `pf2e-search.js` works for generic Monster Core creatures only. Use all of this for the *starting* chassis, then verify HP against the rolls.
- **Party HP pool:** sum the PCs' max HP from the campaign's character sheet(s) + `dynamics.md`. This is the yardstick for the threat axis.

## Shortcut first: the export may already have solved HP for you

**Before doing any floor math, read the export's header block.** `foundry-export.js` v2 emits a `# TRUE max HP` section derived from `hp-remaining`/`hp-percent` on each creature's *own* rolls:

```
# max-HP :: Koto Zekora :: 500 :: exact (observed at 100%) :: 9 obs
```

Where a creature is marked **`exact (observed at 100%)`**, that IS its max HP — Foundry's own number, not an inference. **Skip the targeted-floor bracketing for those creatures entirely** and spend the effort on the book diff instead. Fall back to the floor technique below only for creatures the header missed, or on pre-v2 logs.

⚠️ **But do not trust the header's other fields.** The `CREATURE ::` lines carry a base-actor snapshot that can be stale or simply wrong. **Observed (S14):** the header listed the Pale Sun Archery Specialist at **AC 29**, while the pack JSON *and* every attack roll in the log agreed on **AC 35**. HP from the `max-HP` block is reliable; AC from the `CREATURE` block is not — derive AC from the modal printed base on attack rolls, as the flip-parsing section already prescribes.

## The core technique: targeted-hit HP floor

The trick that makes this work:

> **A single-target attack only lands on a *living* creature.** You cannot make a Strike / single-target spell-attack land on a corpse. An **area** effect (burst spell, line, emanation) *can* clip a downed token still in the area.

So for each creature, the **highest running damage total reached by a *targeted* hit is a hard floor on its real HP.** If a "45-HP" creature gets hit by a single-target attack while at a running total of 84, it is not a 45-HP creature. Area damage above that floor may be overkill or may be real HP — bracket it: `HP ∈ [last targeted run, final run]`.

- **Targeted** (won't hit a corpse): melee/ranged Strikes, single-target attack-roll spells, touch spells, single-target focus spells, maneuvers that require a living target.
- **Area** (can clip the dead): bursts, lines, emanations, and any save-based AoE.

Classify each ability in the roll log into one of these two buckets for the system you're analyzing.

## Adjustments to apply

1. **Fast Healing / Regeneration** inflates damage-to-kill. `damage_to_kill ≈ base_HP + (FastHealing × rounds_alive)`. Several Fast-Healing creatures over a long fight add a large block of "phantom HP" the party had to re-clear — back it out before estimating base HP / level. Count only the ticks that actually healed (`is healed for N`) — "already at full health" lines are no-ops.
2. **Flat resistance reads as phantom HP — but check who it applies to.** ⚠️ **War of Immortals `mythic resistance N` is NOT resistance-to-all:** it applies only to **Strikes made by non-mythic creatures**, mythic weapons bypass it, and it never touches spells (glossary: `pf2e/bestiary-family-ability-glossary/mythic/mythic-mythic-resistance.json`). **Against a mythic party (RotR-Cody) it does nothing — never back it out.** Observed (S19): the report subtracted ~1,100 points of Xanderghul's mythic resistance 25 and called him 1.25× book; the real figure was ~2.9×. Real resistance-to-all (golem-style physical, mental, etc.) sheds N from *every applicable hit*, and the roll log shows only the post-resistance applied damage on some tables — or the pre-resistance roll on others. Either way, `applied_total ≈ base_HP + (resistance × hits that paid it)`. If the pack JSON lists a flat resistance, back it out **before** comparing to book HP; a ×1.2–1.3 "inflation" on a 10-hit kill is often just resistance math.
3. **Overkill** on the killing blow (and area effects landing past death) inflates the raw total — that's why the *targeted floor* is the trustworthy number, not the raw sum. **Quote the floors in the report, not the applied totals** — big-crit tables (100+ point killing blows) pad applied totals far past the death line, and floors are what falsify or confirm an Elite/scaled hypothesis.
3. **Party debuffs lower the AC you observe.** If a creature was **Frightened** (e.g. a no-save fear aura), **off-guard** (taunt / flanking / blinded / dazzled), or otherwise penalized when it was hit, the attack totals that connected landed against an AC already reduced. So the AC you infer from hit-totals is a *floor* on the creature's true AC — it was tankier on defense than the raw hits suggest. Check the transcript for which buffs/debuffs were active.
4. **Enemy roll visibility — CHECK, don't assume.** Some tables log enemy attacks with the modifier hidden (`1d20 + ??`), and then you cannot measure the DM's luck. **Others show it in full** (`Modifier +34 :: 1d20 + 34 = 43`) — the `foundry-export.js` v2 format on Cody's setting-sun table does. **Grep an enemy Strike line before writing a word about visibility.**

   > ⚠️ **Observed failure (S16):** the report stated *"enemy attack modifiers are hidden, so DM luck is not measurable"* — copied from this very paragraph's old wording, never checked. The log showed every modifier. Once measured, the Clockwork Dragon had rolled **cold** (mean natural 8.83, z −1.23), which *strengthened* the Extreme verdict: the fight took 139% of the party's HP pool **with the boss rolling below average**. The false caveat had hidden the single most useful fact about the fight.

## Step-by-step

### 1. Pull the stat blocks (reference) — FULL JSON, before any ledger work
Identify the creatures from the user's initiative order + the transcript. Glob the **AP bestiary first** (the search index won't find AP creatures — see Inputs), then Monster Core. Per creature, dump a chassis row: level / HP **+ regeneration (in `hp.details`)** / AC / saves / **resistances (flat & mythic!)** / weaknesses / the full ability list / top spell rank / **the printed Strike bonuses and damage dice**. Treat HP as provisional — but carry the resistances and regeneration into step 4's math, and keep the ability list and damage dice for the checks below. Doing this *first* is what stops resistance and regen from being misread as scaled HP later.

**Glob the whole folder for name variants before assuming a roster.** An enemy *team* often has one JSON per member. Check whether they are actually different: in S12 the eight named members of a rival team (`golarions-finest-*.json`) were **byte-identical chassis** — same level, HP, AC and saves — so "seven distinct fighters" was really one statblock ×7. Conversely, Foundry tokens named `X A`–`X G` may hide genuinely different creatures. **Compare the JSONs; don't infer from token names in either direction.**

**Check for Weak as well as Elite.** Analysts reflexively look for the Elite template (+2 attack/AC/DCs/saves, +HP by level) and forget the **Weak** template (−2 across the board, −HP). Both are common, and a GM may apply *both in the same fight*:

> **Observed (S12):** one Ki Adept chassis (AC 33, saves +23, Perception +23, Fist +27) was run as **seven Weak copies** (AC 31, saves +21, Perception +21, Fist +25) plus **one Elite boss** (AC 35, saves +25, Perception +25, Fist +29). The boss's targeted HP floor came in at **exactly** the Elite value. What looked like "a boss +4 above his mooks" was simply **−2 and +2 from the same block** — a clean, legible build, not a custom one. Compute the delta from *book*, not from the other creatures in the fight.

**Glob EVERY book folder, not just the one being played.** GMs pull opponents forward. **Observed (S14):** all four members of a rival team that appeared during Book 1's qualifier (`yarrika-mulandez`, `lantondo`, `artus-rodrivan`, `grandfather-mantis`) live in the **book-2** folder — a level-15 team fielded against a level-14 party. Searching only `book-1-*` would have returned nothing and produced a "no pack entry, can't compare" verdict on the one fight the party lost.

**Check the payload separately from the chassis.** A GM can leave the defensive chassis honest (or even weaken it) while rebuilding the offense. Diff the **printed Strike damage dice and `items[]` ability list** against what actually appeared in the log:

> **Observed (S12):** the same Weak adepts hit with `3d6+13 + 1d6 spirit` where the book says `2d6+11`, and used `Qi Rush`, `Inner Upheaval` (+2d6) and `Harmonize Self` (36 HP) — **none of which are in the printed ability list**. Book average ~18 per punch became ~34, or ~45 with a prone rider. So: *easier to hit than the book, hitting ~2× the book.* This is the signature that produces "the XP said Severe but it felt Extreme," and it is invisible if you only compare HP and AC.

> ⚠️ **Observed failure (S16): a defence-only analysis.** The first report diffed HP and AC and stopped — no attack bonuses, damage dice, save modifiers or ability DCs — and attributed a 139%-of-pool fight entirely to HP. The payload diff, done after the player asked *"why did you check enemies for defenses only?"*, showed the boss was scaled on **every** axis (attack +3, strikes ×1.3, breath weapon DC 37→40 and 16d6→20d6), and the crit-fail counterfactual put **~370 points** of the fight's damage on the breath payload alone. **It also inverted a creature verdict:** the Butterfly Blades looked like a light AC bump and were in fact +5 to hit and ×1.8 damage with Fort −2 — *easier to damage than to survive.* **Every creature gets two tables — defence and offence — every time.**

### 2. Build the per-creature damage ledger (the heart of it)
Parse the roll log for every `<target> takes <N> damage`, in order, attributing each to a source ability (scan backward for the nearest ability keyword / weapon-dice fingerprint) and tagging targeted vs area. **Build the ability→PC map and the target-name normalizer from the actual party roster and the session's enemies — do not hardcode names.** Skeleton:

```python
import re
L=[l.rstrip() for l in open('<roll-log-path>',encoding='utf-8',errors='replace')]

# ABIL: map ability/weapon keywords -> "<source>·<PC>", tag area abilities with [AREA].
# BUILD THIS from this campaign's roster (character sheets / dynamics.md) + the system's ability names.
ABIL = [
    # ('<single-target ability keyword>', '<Ability>·<PC>'),
    # ('<area ability keyword>',          '<Ability>·<PC>[AREA]'),
    # ... one entry per signature ability/weapon in the party ...
]
def src(idx):
    trad=None
    for j in range(idx, max(idx-55,-1), -1):
        s=L[j].lower()
        if s.strip() in ('divine','arcane','occult','primal') and trad is None: trad=s.strip()
        for pat,who in ABIL:
            if pat in s: return who
        # weapon-dice fingerprints disambiguate plain Strikes between PCs, e.g.:
        # if '<damage dice of PC A weapon>' in s: return 'Weapon·<PC A>'
    return '??'

# norm(target_name) -> canonical enemy name. CHECK THE MOST SPECIFIC NAMES FIRST
# (e.g. a name containing "sentry a" can collide with "clockwork sentry a" — match the
# longer/more-specific string first or you'll merge two different creatures).
```
Emit, per creature: ordered `(line, dmg, source, running_total, [AREA?], [DESTROYED?])`. Then read off the **targeted floor** = max running total reached by a non-`[AREA]` hit.

**Two parsing traps in the v2 export, both observed on S14:**

1. **The `DMG ::` extractor is sparse — do not build the ledger on it.** It covered only ~2 of 6 fights in the S14 log (the header's `DMG=318` count is far short of the applied-damage lines). Parse the plain `<target> takes <N> damage` text lines as the primary source, and use `DMG ::` only for its **`** REVERTED — do not count **`** marker, which is the authoritative signal that an application was undone (an intercept, a mis-click, a re-target). Reverted lines are the single biggest source of inflated per-PC totals.
2. **`takes N damage. Persistent Damage <X>` is a *rider*, not a persistent tick.** A hit that applies persistent damage prints the rider on the same line as the hit. If your backward scan for a source starts at the application line itself and tests for the string `Persistent Damage`, it will classify the hit as a persistent tick and strip it from the attacker. On S14 this misfiled **41% of all damage** and showed one PC at 0.9% share when her real share was 22%. Start the scan at `i-1`, and only match persistent ticks anchored at the start of the text (`^Persistent Damage \(`).

### 3. Cross-reference the transcript for death timing
Confirm when each creature actually dropped ("it's down", "destroyed", "double kill"). This disambiguates `HP ∈ [floor, final]` and catches reused token names.

### 4. Estimate real HP → effective level
`real_HP ≈ targeted_floor − regen_ticks_healed − (flat_resistance × hits_that_paid_it)` (single-target kill), or the same on `[floor, final]` brackets (area kill). Map to level via the GMG moderate-HP bands:

| Lvl | HP band | | Lvl | HP band |
|----:|---|---|----:|---|
| 1 | 15–25 | | 9 | 110–155 |
| 3 | 40–55 | | 10 | 125–175 |
| 5 | 60–85 | | 11 | 140–195 |
| 6 | 70–100 | | 12 | 155–215 |
| 7 | 85–120 | | 14 | 180–250 |
| 8 | 95–140 | | 16 | 220–300 |

Flag any creature whose real HP is >1.4× its book HP as **scaled** — but only after ruling out, in order: overkill (use floors), regeneration ticks, flat resistance that actually applies to these attackers (mythic resistance doesn't, against a mythic party), and the **Elite template** (+2 attacks/AC/DCs, +10–30 HP by level; observed attack = book+2 is the Elite fingerprint). "Scaled" is the residual claim once every printed field has failed to explain the gap. Separately, compare the *spell ranks cast* (from the log) against the block's top rank — **upgraded spell payload on an honest chassis is a distinct, common GM signature** (Cody's, specifically) and explains "Severe frame, Extreme bruises" without any HP inflation.

### 5. The incoming / threat side
Parse the roll log for `<PC> takes <N>` and `<PC> is healed for <N>`, bucketed into fights by line-range (find fight boundaries from each fight's creatures' first/last appearance). Per fight compute: **damage party took**, **healing burned**, **per-PC damage taken** (the tank should dominate — that's the taunt/intercept umbrella working), and **survival margin = (party HP pool + healing) − damage taken**.

### 6. (Optional) Player luck
For every `1d20 + <known N>`, compute the natural die and tally the distribution + nat-20 rate + crit-damage (`2 *`) count. **Do this for enemies too whenever their modifiers are visible** (see Adjustment 4) — enemy luck is often the missing context for a threat verdict.

## The two-axis difficulty verdict

Score each fight on both — they are not the same thing:

- **GRIND (size)** = total enemy effective HP cleared (+ Fast-Healing overhead). How long/big.
- **THREAT (danger)** = damage the party absorbed as a % of its HP pool, *plus concentration* (damage spread across the party is survivable; the same total dumped onto one low-HP PC is near-death) *plus* healing burned. How dangerous.

A fight can be high-grind / low-threat (a big bag of HP that never hurt anyone) or low-grind / high-threat (few bodies, but Fast Healing + focus-fire + crits). Report both as **context columns** — then the verdict comes from the re-priced XP below.

### THE VERDICT: re-priced XP (mandatory procedure — every fight, every creature)

> 🛑 **STEP 0: CLASSIFY EACH CREATURE BEFORE TOUCHING THE MEDIAN GRID (Pax, 2026-12-06).**
> Compare the as-run numbers with the book block:
> - **Clean: it matches the book, or the book plus a standard Elite or Weak template applied exactly** (±2 to AC, attacks, DCs and saves; the template's HP change for its level band; ±2 Strike damage or ±4 limited-use damage). **Its effective level is book level +1 (Elite) or −1 (Weak). Do not run it through the median grid.** Record "book" / "Elite" / "Weak" and price it at that level.
> - **Individually adjusted: the GM moved stats one by one** (HP raised without the AC/DC changes, a DC bumped on its own, new damage dice, numbers that fit neither the book nor a template). **Only these creatures go through steps 1–3 below.** Even then, read only the axes the creature actually used. An unused Strike says nothing about a caster.
>
> ⚠️ **Observed failure (Hellbreakers S32):** Sephone Haugini was a clean Elite of her L9 block, so she should have been L10. The grid read her as **L8**, because two of her five axes were a staff she never swung (+19 → L7, 11 damage → L3). The same grid read book-exact L4 Kylixes as L3 (0 XP). The fight was reported **Low** when it was **Moderate–Severe**. The grid exists to detect custom scaling. It is not a substitute for a level the book and the template already give.

1. **Build level medians from the local packs** (every `type: "npc"` JSON in `pf2e/*bestiary*/**` + `pf2e/pathfinder-monster-core/`), per level: median **HP**, **AC**, **best Strike bonus**, **best Strike average damage per hit**, **spell DC**. Do not quote a table from memory.
2. **Read each as-run axis of each creature as a level**: the highest level whose median ≤ the observed value. Above the top of the sample, extrapolate at the slope of the top five levels. Axes: HP (export-header exact or targeted floor), AC (CTX-derived clean base), best Strike bonus as logged, average damage per hit from the logged formula, DC as logged on PC saves. Skip an axis only if the creature genuinely has none (no spells → no DC).
3. **Effective level = the median of those per-axis levels, rounded.** The median is deliberate: one extreme axis (a boss with 2× HP) can't drag the whole creature, and a lopsided build lands where most of its numbers sit.
4. **XP per creature** from `effective level − party level` using the table in *PF2e XP budget* (extended past PL+4). Allied creatures/hazards fighting *for* the party are not priced — note them as lowering real difficulty.
5. **Sum per fight → tier** against the thresholds for the **actual number of PCs**. **That tier is the VERDICT.**
6. **Also compute the book-level XP and tier** the same way, so the report shows book → as-run side by side.
7. **Then explain any gap** between the verdict and the threat column (e.g. "re-priced Extreme, took 43% of pool — two enemies died before their second turn; the GM omitted aura X"). The explanation is context; it never changes the verdict.

Publish the per-creature table:

| Creature | Book L | HP → L | AC → L | Strike → L | Dmg/hit → L | DC → L | **Effective L (PL±)** | XP book → as run |
|---|---|---|---|---|---|---|---|---|

> **Worked example (S19, 5 PCs, PL 20):** Astradaemon (book L16) read HP L21 / AC L17 / Strike L19 / damage L25 / DC L18 → median **L19** (PL−1, 30 XP). Lesser Death → **L21** (60). Fight: 4×30 + 60 = **180 → SEVERE** (book: 5×10 = 50, Trivial). It took 41% of the pool — the gap is the party's blinds, stun and kill speed, reported as context.

### When the axes are decoupled, a single XP verdict is structurally wrong

The XP budget takes exactly one input — **creature level** — and assumes HP, AC, save DCs and damage all sit on that level's benchmark row. A GM who moves them independently breaks that assumption, and the budget then prices only whichever axis still matches the nominal level.

> **Observed (S14):** a book-level-17 boss was run with **AC 40 (level-17 median), spell DC 42 (level-20 median), and 500 HP (level-24 median — above the maximum HP of *any* level-17 creature in a 4,871-NPC sample).** The budget saw PL+3 and said *Moderate*. The fight took **91.6% of the party's HP pool** and had an **82% chance of opening with a 128-point critical failure** before anyone acted. Meanwhile a PL+4 creature in the same session priced *Severe* and played as Moderate.

**Build the level benchmarks empirically rather than quoting a remembered table** — the local packs have thousands of NPCs and the medians are one pass away:

```python
# median HP / AC / spell DC per level across every npc JSON in pf2e/*bestiary*/
# then: "HP 500 → closest median level" etc.
```

**Then report a per-axis level profile instead of one verdict:**

| Fight | AC reads as | DC reads as | HP reads as | XP says | Actually was |
|---|---|---|---|---|---|
| the boss | L17 (PL+3) | **L20 (PL+6)** | **L24 (PL+10)** | Moderate | **Extreme** |

This is the single most useful table in the report when a GM tunes by hand, because it separates *grind* inflation (HP up, everything else honest — normal, defensible five-player accommodation) from *threat* inflation (DCs or damage up — the thing that actually endangers a party). On S14 every boss was the former; exactly one was also the latter, and that one nearly ended the party.

**Also run the crit-fail counterfactual on any big area save.** Failing a basic save by 10+ doubles the damage, so a DC bump moves the *critical*-failure threshold far more than it moves the failure rate. Compute, per PC, the natural die that crit-fails, and the probability at least one does — then recompute at the creature's **book** DC. On S14 that comparison was **82% vs 23%**, which is the difference between "a nat 1 punishes someone" and "somebody eats 128 before the fight starts."

### PF2e XP budget — N-player, party level L
Per-creature XP by relative level: PL−4 = 10, PL−3 = 15, PL−2 = 20, PL−1 = 30, PL = 40, PL+1 = 60, PL+2 = 80, PL+3 = 120, PL+4 = 160. **Past the printed table, continue the doubling-every-two-levels pattern: PL+5 = 240, PL+6 = 320, PL+7 = 480** — and say in the report that this is an extension. Below PL−4 = 0 (but see the horde caveat).
Standard 4-player thresholds: Trivial 40 · Low 60 · Moderate 80 · Severe 120 · Extreme 160.
Per *extra* player beyond 4, raise each threshold: Trivial +10 · Low +20 · Moderate +20 · Severe +30 · Extreme +40. (So a 5-player table: Trivial 50 · Low 80 · Moderate 100 · Severe 150 · Extreme 200.)

> **The budget prices LEVEL, so it fails precisely where the GM scaled HP.** **Observed (S14):** a level-17 boss against a level-14 party of five prices at PL+3 = 120 XP = *Moderate* — and took **91.6% of the party's entire HP pool**, because the GM had rebuilt her from 295 to 500 hit points without touching her level. The XP number could not see that. Conversely a PL+4 creature priced *Severe* played as Moderate because a single Slow cost it a third of its actions. **That is exactly why the verdict is the XP re-priced at AS-RUN levels, not book levels** — once the GM's HP/AC/attack/DC changes are read into the effective level, the budget *can* see them. Publish book XP, as-run XP and the threat column side by side; **the as-run XP tier is the verdict**, and threat explains any gap.
>
> **Caveat the budget loudly:** it floors creatures >4 levels under the party and ignores them, so it badly *under*-rates hordes of low-level bodies (action economy + aggregate HP are the real threat there). When a fight is many-on-few, lead with HP + action economy and treat the XP number as secondary.

## Crediting the control package — count FLIPS, not vibes

Difficulty isn't just tuning; it's how much the party's buffs/debuffs bent the math. Don't estimate this with percentages — **count the rolls the modifiers actually flipped.** A "flip" is a roll whose *degree of success changed* because of a party-supplied modifier.

### Report three tiers, not one number

A single flip count is always misleading, because on most decisive rolls **several effects were live at once and no one of them is individually "the cause."** Removing any single point flips it back; so does removing any other. Always report:

| Tier | Definition | S12 value |
|---|---|---|
| **1 — Marginal** | Remove *only* the effect being judged, hold everything else. Strictest, lowest number. | Anthem alone: **6** |
| **2 — Package** | Remove *every* party buff and *every* party-caused enemy penalty. What the control package as a whole bought. | **26** (13 miss→hit, 9 hit→crit, 4 critmiss→miss) |
| **3 — Participation** | Package flips the effect contributed points toward. | Anthem in **20** of the 26 |

Also report **the average winning margin and the effect's share of it** — S12's decisive flips were won by 2.77 points on average, of which the +1 accuracy aura supplied 28%. That one line prevents both errors below.

> ⚠️ **Both failure modes are real and both happened on S12.** Reporting only Tier 1 ("your anthem flipped 3 rolls") reads as *your buff was worthless* and is what made Pax hand-count the log. Reporting only Tier 2, or letting the player's eyeball count of "rolls that landed exactly on the printed AC" stand unqualified, credits one +1 for flips that a −2 off-guard did most of the work on. **Neither number is wrong; publishing either one alone is.**

### Foundry may have already counted Tier 1 for you — use it to validate your parser

Tables running the **modifier-matters** module emit tags the export preserves:

```
    MM :: ESSENTIAL :: Heroism +2 :: roll
    MM :: HELPFUL :: Off-Guard -2 :: dc
```

**`ESSENTIAL` means removing that one modifier changes the outcome tier — i.e. it is exactly a Tier-1 marginal flip**, computed by Foundry against the numbers it actually used. Tally them (`grep 'MM :: ESSENTIAL'`) and **compare against your own margin-recomputation before publishing**. On S14 the two agreed almost exactly (off-guard 10/10, Heroism 4/4, Anthem 3 vs 5), which is what gives confidence in both. **A large disagreement means your parser is broken** — same rule as the player's hand-count. Note the tag also distinguishes `:: roll` (roller-side) from `:: dc` (target-side), which resolves the roller/target split for free.

### The boundary rule (get this right or the whole count is wrong)

Foundry reports `Result: <Degree> by <margin>`, where **margin is measured against the effective target number, and a critical is margin ≥ +10**. The margin is authoritative — it is already computed against the AC Foundry actually used, so never recompute it from the printed AC. Test a flip by re-deriving the degree at `margin − <points removed>`:

```python
def deg(m): return 3 if m>=10 else 2 if m>=0 else 1 if m>-10 else 0   # critH, hit, miss, critMiss
flip = deg(margin) > deg(margin - points_removed)
```

> ⚠️ **Observed failure (S12):** testing for the *string* `Critical Hit by +0` to find crit flips. Crit margins start at +10, so that value can never occur and the crit-flip count came back a structural zero. Never pattern-match margin strings — always compare `deg()` before and after.

### Parsing the Foundry export — four traps, all observed in one session

**1. Value-conditions render as `Name <value> <penalty>`, not `Name <penalty>`.**
`Sickened 1 -1` and `Frightened 2 -2` carry the condition's *value* between the name and the modifier. A regex like `([A-Z][A-Za-z ]+) ([+-]\d+)` matches `Off-Guard -2` and `Courageous Anthem +1` fine but **silently drops nearly every frightened and sickened instance** — S12's first pass found 7 Frightened and 2 Sickened where the true counts were **24 and 24**, which is why the report wrongly said sickened never flipped anything. Make the value optional:

```python
MOD = re.compile(r"\b([A-Z][A-Za-z'\-]*(?:\s*\([A-Za-z ]+\))?(?:\s+[A-Za-z'\-]+)*?)(?:\s+\d+)?\s+([+-]\d+)\b")
```

**2. The printed "base" AC is not the creature's clean AC — Foundry bakes some conditions into it.**
On S12, `Golarion's Finest A` printed `AC 30` on every single roll while its six mechanically identical siblings printed `AC 31`: a sickened −1 had been folded into the base and was invisible to AC-pair math. **Derive each creature's clean AC as the modal printed base across the whole session**, and for a group of identical creatures use the group's mode. Any printing *below* the mode is a hidden status penalty (count it); any printing *above* is a target buff like Raise Shield (don't).

```python
clean_AC[creature] = mode(printed_base_AC across session)   # group-mode for identical chassis
target_side_drop   = max(clean_AC - effective_AC, 0)        # effective = 2nd number, else the 1st
```

⚠️ **The modal rule breaks when a debuff is live for most of the creature's rolls — the mode then IS the debuffed number.** **Observed (S14):** a boss printed `AC 37` on 8 of 11 attacks and the mode returned 37, so the report concluded the GM had *lowered* her AC by 2 from book 39 and read that as a "make her hittable" concession. In fact Clumsy 3 was up for all eight rolls and her real base was **40 — one point above book.** The whole narrative was inverted.

**Do this instead: back the active conditions out of the AC Foundry actually used.** `CTX :: attack-roll :: dc armor N` states the effective AC unambiguously; the `COND :: … target:` list on the same roll states what was on the creature. Add them back:

```python
base_est = ctx_dc_armor + sum(penalty_value(c) for c in cond_target)   # clumsy:N→N, off-guard→2, frightened:N→N
clean_AC = mode(base_est across all rolls)     # now stable even when a debuff dominates
```

On S14 this returned a clean base for all three bosses (40 / 40 / 37 at 9-of-11, 23-of-25 and 8-of-10) and flipped two of the three AC verdicts. **Never publish an "AC was lowered/raised" claim off the printed value alone** — and note the two-number `(AC X Y)` rendering is not reliably (base, effective): S14 printed both `39 40` and `40 38` for the same creature. The CTX field is the only trustworthy source.

**3. `Target has:` is unreliable in both directions — never sum it.**
On S12 it disagreed with the actual AC delta on **127 of 159** rolls. It lists conditions already baked into the printed base (double-counting), it double-counts overlapping conditions that don't stack (`Unconscious -4, Off-Guard -2` produced an actual delta of only −2), and **79 rolls showed a −2 drop with nothing itemized at all.** Use it to *name* the sources for the writeup; use the delta against clean AC for the *math*.

**4. Roller-side and target-side modifiers are separated by the word `Result:`.**
Everything between `Target has:` and `Result:` describes the **target's** condition; everything after `Result:` is the **roller's own** modifier stack. Split on `Result:` before parsing or you will credit an enemy's frightened penalty to the PC attacking it.

### Flat checks render as TEXT, not as CTX entries

Concealment / dazzled / blinded flat checks are emitted by Foundry as a **prose line**, not as a `CTX :: flat-check` block:

```
[15:43:57] Koto Zekora :: Koto Zekora is Dazzled . Ferrok is Concealed to attacker. Flat Check DC is 5 . Failure
```

**Observed (S14):** grepping only `CTX :: flat-check` returned nothing but persistent-damage recovery checks, and produced the flatly wrong verdict *"Dazzled never generated a single flat check."* The player knew better. **Always grep the literal string `Flat Check` as well**, and read the trailing `Success`/`Failure`. Then check *what the failure landed on* — a failed concealment check cancels an **attack**, but on an **area** spell (no attack roll) it prevents nothing: the S14 failure hit a rank-9 area spell that resolved anyway for 465 damage.

### Never say one penalty "replaced" another — check the enabler instead

Penalties of **different types stack** (off-guard is a circumstance −2; clumsy is a status −3; together −5). If the printed AC shows only one of them, the other was **not applied** — find out why, and say *that*.

> ⚠️ **Observed failure (S14):** an AC that went 38 (off-guard) → 37 (clumsy) → 35 (both) was explained as "clumsy displaced off-guard." That is mechanically impossible and the player rightly called it out. The real cause was that **the party lost flanking for six consecutive attacks**, so off-guard simply wasn't on the target during the window the new debuff covered — and the boss's 10-ft reach plus Reactive Strikes was what had priced flanking out. **Walk the `COND ::` line's `flanking:` field and the `target:` condition list roll by roll** before attributing an underperforming debuff to the debuff itself. The answer is usually that the *other* lever went offline.

### Cover ALL four roll types, not just Strikes

A caster's debuffs mostly pay off somewhere other than enemy attack rolls. Check:

| Roll type | Where the party's modifiers show up |
|---|---|
| **Party attack rolls** | enemy AC lowered (off-guard, frightened, sickened) + party accuracy buff |
| **Enemy attack rolls** | enemy frightened/sickened/taunt + PC AC buffs |
| **Enemy saves vs PC spells** | frightened/sickened apply to enemy saves — **this is the caster's main payoff and is the easiest to forget** |
| **Enemy skill checks** (Trip/Grapple/Escape/Athletics) | same penalties; these decide whether a PC gets tripped, grabbed or swallowed |

> ⚠️ **Observed failure (S12):** only Strikes were scanned, so enemy saves and enemy Athletics checks were never examined — and **off-guard, the party's single largest lever, was missed entirely** because it lives in the AC pair rather than in a named modifier. Off-guard/flanking turned out to be present on the majority of the 26 package flips.

### A critical miss is worth the same as a miss

Do **not** report "N enemy critical failures" as if it were value. In PF2e a critical miss on an attack has the same outcome as a plain miss. Attacks at high MAP crit-fail constantly whether or not the party debuffed them. **Only degree changes that alter the outcome count** (hit→miss, crit→hit, fail→crit-fail on a *save* where the spell has a crit-fail rider). Tier-2 counts should list `critmiss→miss` separately and explicitly discount it — 4 of S12's 26 were this and bought nothing.

### Annotation coverage — always state it

Foundry only annotates a modifier when the effect is actually applied to the token, so a buff that was narratively "up all fight" may appear on only some rolls. **Report `provable flips` and `annotated coverage` together**, then extrapolate: `estimated true flips ≈ provable × (total rolls / annotated rolls)`. In S12 the accuracy aura was annotated on 79 of 137 party attack rolls (58%).

### Sanity-check against the statistical expectation
A `+1` should flip about **5% of rolls at the hit boundary and 5% at the crit boundary (~10% total)**. Tier 1 for a +1 over 79 annotated rolls should land near 8; S12 measured 6, which is plausible. **A Tier-1 result far below expectation is a parsing bug until proven otherwise** — that is exactly what the "3" was.

### Cross-check against the player's own count before publishing
Players notice their buffs working and will hand-count. If their number and yours differ by more than the sanity-check band, **assume your parser is broken and find the bug**, then explain which tier each number corresponds to. On S12 the player's 11 hand-counted swings were *all* genuine Tier-2 flips; the analysis had reported 3.

### Converting flips into damage — cap every flip at the target's remaining HP

A flip count says *how often* a modifier mattered. Players then ask *how much*, and the naive answer is badly inflated. **A flip is only worth the HP it actually removed that would not otherwise have come off.**

| Flip | Value |
|---|---|
| miss → hit | `min(applied, HP_remaining)` |
| hit → crit | `min(crit_applied, HP_remaining) − min(normal_applied, HP_remaining)`, with `normal ≈ crit ÷ 2` |
| crit-miss → miss | **0** — same outcome |

**Use `DMG :: … :: damage hp delta -N` for the "with" case, not `takes N damage`.** `takes` is the pre-cap number; `hp delta` is what actually came off. The gap between them *is* the overkill, and it is where the flip value disappears.

> **Observed (S16), Courageous Anthem: 12 flips. Naive value ~327. Real value ~224.** The two most dramatic flips were both worth **zero**:
> - An allied NPC's Anthem-flipped crit applied **122** — `hp delta -48`. The target had 48 HP. A normal hit (~61) kills it too.
> - Sattva's Anthem-flipped crit applied **87** — `hp delta -46`. See the combined-roll trap below.
>
> The value lived almost entirely in **miss→hit** (7 flips, ~172). Hit→crit flips look spectacular and are disproportionately overkill, because big crits tend to land on already-damaged targets.

**Trap — combined damage rolls.** Some abilities roll several Strikes as **one** damage roll: Hunted Shot, Flurry-style combines, Double Slice on some tables. When the flip is on *one* of those Strikes, the counterfactual is not "this crit becomes a hit" — it is **"hit+crit becomes hit+hit"**, and the applied total is the combination.

> **Observed (S16):** Sattva fired two arrows at 16:31:14 (hit) and 16:31:16 (Anthem-flipped crit); Hunted Shot rolled them as **one** 105-point roll, applied 87 into a Chopper on 46 HP. Treating the 87 as a single crit gave "a normal hit (~43) would leave it on 3 HP — the flip was a kill." Wrong. Hit+hit ≈ 55 applied — **dead either way**. **Before valuing any flip, list every Strike by the same attacker against the same target in that damage window.**

**Trap — `HP ::` snapshots are stale.** They are emitted only on the creature's *own* rolls, so the latest one can predate several hits. Use it as a ceiling, not as current HP. For overkill detection, the capped `hp delta` on the application line is the authoritative number.

### Status buffs add damage too — count the flat component

Most accuracy buffs also add **flat damage** — Courageous Anthem is +1 status to attack **and** damage. That component never produces a flip and never shows up in an `MM :: ESSENTIAL` tag, so a flip-only analysis silently drops it.

Count it separately: **+1 per damage roll carrying the buff, ×2 on crits, and one per target hit for area spells.**

> **Observed (S16): Anthem's flat +1 was worth ~107** — roughly half as much as its flips (~224), invisible to every other method. All-in, **~330 damage across five one-action casts, ~66 per action**, spread nearly evenly across the four martials. Report both components and the per-action rate; for a support caster that per-action figure is usually the number that matters.

## Healing: separate IN-COMBAT from downtime

**Never report a single healing total.** Out-of-combat healing (Treat Wounds, Medicine-based rest healing, regeneration ticks between fights) is a 10-minute exploration activity and measures a completely different thing from healing delivered under fire.

- Define each fight's window as **first initiative roll → last damage application**, and count only `is healed for N` lines inside it.
- Exclude Treat Wounds by name (it can never be in-combat), plus between-fight regeneration ticks.
- Report **healer → HP**, **method** (Battle Medicine / Heal spell / potions / item), and **recipient** (it should concentrate on the tank and the focus-fire target — if it doesn't, that's a triage finding).

> **Observed (S12):** the party's apparent top healer had 1,438 HP for the session but **1,166 of it was Treat Wounds between fights**. Filtering to combat windows moved the ranking completely and made the *support caster* the party's #1 in-combat healer. The unfiltered number was actively misleading.

## Was the caster unlucky? — the save-luck counterfactual

When a player says "they saved everything" (they are usually right, and it is always checkable):

1. Attribute every `SAVE ::` block to the PC whose effect preceded it.
2. For each save pull **DC, the enemy's save modifier, and the natural die**. The die the enemy *needed* is `DC − modifier`; their true save chance is `(21 − needed) × 5%`.
3. Compare the observed natural rolls to 10.5 and compute a z-score: `z = (mean − 10.5) / (5.766 / √n)`. Report the one-tailed p.
4. **Re-run the damage with every enemy rolling a flat 10** and diff it against what actually applied. Basic saves: crit success 0, success ½, failure full, crit failure ×2.

This converts "I felt unlucky" into a number, and separates two very different claims: *the player's own dice were cold* vs *the enemies rolled hot against that player's DCs specifically*. In S12 the caster's own d20s sat at z = −0.07 (dead average) while enemy saves against his spells ran **z = +3.10, p ≈ 0.001**, costing ~249 damage — a real, defensible grievance that the raw damage column completely hid.

## Roll analysis — split by category, with z-scores

Bucket every PC d20 into **attack/offensive** vs **non-attack (skills + saves)** and report per PC: `n`, mean natural, nat-20 count, nat-1 count, and `z`. Notes:
- PC saves are usually in the indented `SAVE ::` lines with a different format (`nat 13 = 37`) than inline checks (`1d20 + 12 = 28`) — **parse both** or the save column comes back empty.
- On a reroll line (two d20 blocks), take the **first** die for luck purposes.
- **Check whether enemy attack modifiers are visible before claiming they aren't.** If they are, add an enemy-luck table (per creature: n, mean natural, z). If they genuinely aren't, say so explicitly.
- Watch for split personalities: a PC can be hot on attacks and freezing on everything else. That's worth reporting; it explains both their damage and their failed checks in one line.

## Judging a support character fairly

Damage share is the wrong yardstick for a buffer/healer/controller, and leading with it produces a false verdict. Report their contribution on **five** axes:

| Axis | How to measure |
|---|---|
| Direct damage | applied-damage ledger |
| **Damage owed to luck** | the save-luck counterfactual above |
| **Control** | flips converted (offensive + defensive), with coverage caveat |
| **In-combat healing** | combat-window filter |
| **Actions spent** | count their attack rolls / damage rolls — damage *per action* often ranks them first even when volume ranks them last |

In S12 the caster was 4th of 5 on raw damage (12.9%) and, once the other four axes were measured, was the party's **#1 in-combat healer, #2 control engine, and highest damage-per-action** — with ~1,760 points of effective contribution against 668 in the damage column.

## Output

A report covering, in this order:

1. **Per-creature tables — TWO of them, both mandatory.**
   - **Defence:** HP (targeted floor or export-header exact), AC (from CTX), saves — book → as run.
   - **Offence:** attack bonus, damage per hit (with averages), ability/spell DCs and dice — book → as run.
   Then a one-line template verdict per creature (Elite / Weak / book / scaled-on-which-axes) and the per-axis level profile (AC / **DC** / HP). A report with only the defence table is incomplete.
2. **Per-fight table** — grind / threat / healing / margin / rounds, with damage *concentration* called out (who ate it).
3. **THE VERDICT (lead with it — this table goes at the top of the report):** per-creature effective-level table (*THE VERDICT: re-priced XP*), then the per-fight verdict table with book XP, as-run XP (per-creature math shown), **VERDICT = as-run tier**, grind, threat, healing, rounds — and one line per fight explaining any gap between verdict and threat.
4. **Per-PC damage contribution** — per fight and session total, with shares.
5. **What the control package bought** — flips converted, split offensive/defensive, credited by source, with annotation coverage stated. **Then convert the headline buffs' flips into damage, overkill-capped, and add their flat damage component** (see *Converting flips into damage*). Enumerate the individual flips for any buff the player asks about.
6. **In-combat healing** (downtime excluded) — by healer, by method, by recipient.
7. **Roll analysis** — attack vs non-attack, per PC, with z-scores; plus the **save-luck counterfactual** for any save-based caster.
8. **What didn't fire** — printed abilities that never appeared in the log (panic buttons, signature actions, reaction abilities). Unused signature abilities are analysis gold: they usually mean the party's action-denial or kill speed censored the enemy's best material, and naming them is the concrete receipt.

Lead with the honest headline, and flag every estimate's uncertainty (enemy-modifier visibility — *checked, not assumed* — regen/resistance back-out, overkill brackets, annotation coverage).

**Tone.** Players often ask for this expecting bad news about themselves ("I didn't do as much as I hoped"). Give them the real number, then give them the *other four axes* — a support PC's damage share is genuinely not the measure of their night, and saying so with receipts is the point of the exercise. Equally: if a call they are proud of didn't actually pay off, say so plainly. Don't flatter and don't manufacture consolation — just measure everything that counted, not only the column that's easy to count.

## Guardrails

- **🛑 The verdict is the XP budget re-priced at as-run effective levels — computed, per creature, every time.** Never a pool-% call, never "in practice," never "by feel." See the HARD RULE at the top.
- **Never state bestiary HP as fact.** Always verify against damage-taken; say "book says X, rolls say Y." (But check the export header's `# max-HP :: … :: exact` block first — it may already be Foundry's own number.)
- **Glob every AP book folder, not just the one being played** — GMs pull opponents forward from later books.
- **Build the damage ledger on `takes N damage` text lines, not `DMG ::`** (sparse), and honour `** REVERTED **`.
- **Cross-check your Tier-1 flip count against Foundry's `MM :: ESSENTIAL` tags** — a big disagreement is a parser bug.
- **Grep the literal string `Flat Check` too** — concealment checks are prose lines, not `CTX :: flat-check` entries.
- **Different penalty types stack.** If only one shows in the AC, ask which enabler (flanking, a stance, a condition) dropped — never write that one penalty "replaced" another.
- **Derive base AC from `CTX :: dc armor` + the roll's active conditions, never from the modal printed AC** — the mode is the debuffed value whenever a debuff was up for most of the fight.
- **Publish the XP verdict and the empirical threat together** — the budget cannot see HP scaling.
- **When HP/AC/DC disagree about a creature's level, report a per-axis profile, not one verdict** — and separate grind inflation (HP) from threat inflation (DCs/damage).
- **Derive level benchmarks from the local packs, not from memory** — and run the crit-fail counterfactual (table DC vs book DC) on every large area save.
- **Targeted floor > raw sum** for HP. Don't let area overkill inflate a creature.
- **Never assert that enemy modifiers are hidden without grepping a Strike line first.** On some tables they are; on the v2 export they usually are not. If visible, measure DM luck — it is often the context that makes a threat verdict make sense. (Enemy *saves* against PC spells are always logged with modifiers.)
- **Back out Fast Healing, regeneration, AND flat resistance that applies to this party** (mythic resistance only counts vs non-mythic Strikes — zero against a mythic party) before calling a creature "scaled" — read those fields from the full pack JSON *first* (step 1), don't discover them after publishing a verdict.
- **Compute template deltas from the book, not from the other creatures in the fight** — and check **Weak** as well as Elite.
- **Diff the payload (damage dice + ability list) separately from the chassis (HP/AC/saves).** A GM can leave one honest and rebuild the other.
- When the math contradicts a stat block (a low-level creature casting high-rank spells, or eating multiples of its book HP), trust the math and say the block was scaled/reskinned.
- Build name maps from the campaign roster each run — never assume a fixed cast.
- **Get the crit boundary right before counting any flips**: margin is measured against AC/DC and a crit is margin ≥ +10. Testing for `by +0` finds crit flips that can never exist.
- **Never report a single healing number.** Split in-combat from downtime; Treat Wounds is never in-combat.
- **Never report enemy critical-failure counts as party value** — a crit miss and a miss are the same outcome.
- **Never judge a support PC on damage share alone.** Run all five axes in *Judging a support character fairly*; leading with the damage column produces a verdict that is both wrong and demoralising.
- **State annotation coverage whenever you quote a flip count**, and extrapolate rather than pretending the provable number is the true one.
- **Cap every flip's damage value at the target's remaining HP**, using `DMG :: hp delta`, not `takes N`. Crit flips on dying targets are routinely worth zero.
- **Check for combined damage rolls (Hunted Shot et al.) before valuing a flip** — the counterfactual is hit+hit vs hit+crit, not crit vs hit.
- **Count a buff's flat damage bonus separately from its flips** — it never produces a flip tag and is easy to drop entirely.
- **Every creature gets a defence table AND an offence table.** Stopping at HP/AC is the single most common way this analysis goes wrong.

## Pre-publish checklist — every box must pass before the report goes to Pax

Write the report, then walk this list against the actual file. Any "no" means the report is not done.

- [ ] **Per-creature effective-level table exists**, every creature in every fight. Each creature is first classified clean (book / Elite / Weak → book level ±1) or individually adjusted. **Only individually adjusted creatures** are read against the pack-derived medians, using only the axes they actually used, with effective level = median of those axes.
- [ ] **Per-fight verdict table is the FIRST table in the report**, with book XP + tier, as-run XP **with the per-creature arithmetic shown**, and a VERDICT column filled **only** from the as-run XP tier.
- [ ] **No verdict word appears anywhere that isn't the as-run XP tier.** Grep the report for "in practice", "played as", "felt", "by feel", "Moderate–Severe" and similar hedges — each one must be context explaining a gap, never the classification.
- [ ] Thresholds used match the **actual PC count** and party level, written out in the report.
- [ ] Every creature has a **defence table AND an offence table** (book → as run).
- [ ] Flips are reported in three tiers, **converted to overkill-capped damage**, with buffs' **flat damage** counted.
- [ ] Healing split in-combat vs downtime.
- [ ] Enemy modifier visibility was **grepped**, not assumed.
