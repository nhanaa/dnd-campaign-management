# Session Recap Style Guide — Grave World, Swarm & Beyond

Structure matches the other campaigns' recap.html files (same class names). Only the palette and title font differ.

---

## Theme

- **Mood**: Deep-space starfinder log. Dark hull panels, cyan instrument light, the green haze of Eox and the Corpse Fleet at the edges.
- **Color Mode**: Dark
- **Ambient Effect**: Slow starfield glow (two radial gradients pulsing)
- **Ambient Animation**: `shadow-pulse 12s ease-in-out infinite alternate`

## Fonts

| Role | Font | Weight | Size |
|------|------|--------|------|
| **Title (h1 only)** | Orbitron | 700 | clamp(28px, 5.5vw, 46px) |
| **Body text** | Inter | 400 | 16px |
| **Headings (h2-h4, card names)** | Inter | 600 | 15-20px |
| **Mono (tags, timestamps, pills)** | JetBrains Mono | 400 | 10-13px |
| **Google Fonts import** | `https://fonts.googleapis.com/css2?family=Orbitron:wght@700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400&display=swap` | — | — |

## Color Palette

### Base

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg-deep` | `#0b0f17` | Page background |
| `--bg-card` | `#141b27` | Card/panel background |
| `--bg-card-hover` | `#1c2535` | Card hover state |
| `--border` | `#2a3548` | Borders, dividers |
| `--text` | `#e2e8f2` | Body text |
| `--text-dim` | `#9aa8bd` | Secondary text (AA on `--bg-card`) |
| `--text-bright` | `#f6f9ff` | Headings, emphasis |

### Background Gradients

```css
background-image:
  radial-gradient(ellipse at 15% 10%, #38c8e814 0%, transparent 45%),
  radial-gradient(ellipse at 85% 85%, #8c5ce014 0%, transparent 50%);
```

### Accents

| Token | Hex | Usage |
|-------|-----|-------|
| `--red` (`--blood`) | `#e0505c` | Combat, danger, cliffhangers |
| `--blue` (`--azure`) | `#4c8ee8` | Roleplay / story |
| `--green` (`--jade`) | `#4cc08a` | Exploration, healing |
| `--purple` (`--shadow`) | `#8c5ce0` | Quantum / arcane, mystery |
| `--teal` | `#38c8e8` | Tech, lore |
| `--gold` | `#e8b84c` | Loot, primary accent, h3 |
| `--ember` | `#e8803c` | Credits / gear |

### Character Colors

| Character | Color | Hex |
|-----------|-------|-----|
| Darmacius | violet (quantum field) | `#a07cf0` |
| AIGIS-7 | cyan | `#38c8e8` |
| Vax Vinsmoke | green | `#4cc08a` |
| Kez | gold | `#e8b84c` |
| Tin Foil | ember | `#e8803c` |

## Component Notes

| Component | Notes |
|-----------|-------|
| **Combat stats panel** | `#0e1420` inner panel |
| **Magical / tech loot** | 3px gold left border |
| **Cliffhanger** | gold border, gradient to `#1a1a12` |
