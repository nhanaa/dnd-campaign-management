# SF2e data packs

Foundry VTT Starfinder 2e system compendium source (JSON), copied from
`packs/sf2e/` of https://github.com/foundryvtt/pf2e at tag **sf2e-1.7.1** (2026-11-17).
SF2e is built from the same repo as PF2e; `pf2e/` here is that repo's `packs/pf2e/`.

Update: sparse-clone a newer `sf2e-X.Y.Z` tag and replace this folder.

## PF2e reprints (`*/pf2e-reprints/`)

SF2e's build copies a curated list of PF2e entries into its compendium (`build/duplicates.json` in the
repo: 271 spells, 119 feats, 85 actions, 43 conditions, etc. — mostly tagged *Starfinder Player Core*).
Those are materialized here under each pack's `pf2e-reprints/` subfolder, taken from `packs/pf2e/` at the
same tag, with `system.publication` relabeled the way the build does. Without them the pack is missing
e.g. Sure Strike, Assurance, and the shared conditions (stupefied, clumsy, frightened…).
