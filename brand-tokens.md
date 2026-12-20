# Contruil Brand Tokens

Design token specification for two palettes: **cyan** for Contruil LLC, and **gold** for Control Your World (CYW) and *Get Rich or Get Free*. Which one applies depends on the brand a page or element belongs to. See [Which palette to use](#which-palette-to-use).

---

## Contruil palette (cyan)

For contruil.com, Contruil services and Contruil editorial.

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-primary` | `#00e5c8` | Primary accent — cyan signal color |
| `--color-background` | `#0a0c0f` | Base background — near-black |
| `--color-surface` | `#111418` | Card / panel surface |
| `--color-text-primary` | `#f0f4f8` | Body text |
| `--color-text-muted` | `#6b7a8d` | Secondary / muted text |
| `--color-border` | `#1e2530` | Borders and dividers |

---

## CYW and book palette (gold)

For Control Your World and *Get Rich or Get Free*. The two share one accent, gold `#c9a84c`; the rest of each palette is tuned to its medium.

### Control Your World (controlyourworld.ltd, antigravity.controlyourworld.ltd)

| Token | Hex | Usage |
|-------|-----|-------|
| `--cyw-gold` | `#c9a84c` | Primary accent — links, highlights, calls to action |
| `--cyw-gold-dim` | `#8a6f2e` | Labels, tags, small caps |
| `--cyw-navy` | `#0f1117` | Base background |
| `--cyw-panel` | `#1a1d27` | Card / panel surface |
| `--cyw-mid` | `#8b8fa8` | Secondary / muted text |
| `--cyw-light` | `#e8e9f0` | Body text |

### *Get Rich or Get Free* (getrichorgetfree.com, book collateral)

| Token | Hex | Usage |
|-------|-----|-------|
| `--book-gold` | `#c9a84c` | Primary accent (same gold as CYW) |
| `--book-navy` | `#1a1a2e` | Base background |
| `--book-mid` | `#4a4a6a` | Secondary surfaces and text |
| `--book-light` | `#f5f4f0` | Light background / text on navy |

Book body type is Georgia (serif).

---

## Which palette to use

**Gold is for what readers learn and own. Cyan is for what Contruil builds and sells.**

| Gold | Cyan |
|------|------|
| controlyourworld.ltd | contruil.com |
| getrichorgetfree.com and book collateral | Contruil services (for example the AI Governance Sprint) |
| Antigravity Resource Hub (CYW community resource) | Awareness In Action essay and newsletter graphics |

**Colour by destination.** On a page in one palette, an element that leads to the other brand takes that brand's colour. Example: on controlyourworld.ltd (gold), the AI Governance Sprint card and its links are cyan because they lead to contruil.com. The change of colour tells the reader they're moving from the framework to the company.

**Awareness In Action is cyan.** The essays close with "This is how you Control Your World", but the series is published by Contruil, carries the CONTRUIL™ mark, and uses the Contruil palette. This is intentional, not a mismatch.

**Don't mix accents within one element.** A card, button or graphic uses one accent. Labels and tags keep their own palette's dim tone (for example `--cyw-gold-dim` on a cyan CYW card).

---

## Typography

| Token | Value | Usage |
|-------|-------|-------|
| `--font-display` | `Barlow Condensed` | Headings, hero text, labels |
| `--font-mono` | `Space Mono` | Code, terminal output, identifiers |
| `--font-body` | `Inter` | Body copy, UI text |

### Scale

| Level | Size | Weight |
|-------|------|--------|
| H1 | 48px / 3rem | 700 |
| H2 | 32px / 2rem | 600 |
| H3 | 24px / 1.5rem | 600 |
| Body | 16px / 1rem | 400 |
| Small | 14px / 0.875rem | 400 |
| Mono | 13px / 0.8125rem | 400 |

---

## Spacing

Base unit: `8px`. All spacing is a multiple of the base unit.

```
4px   — xs (0.5×)
8px   — sm (1×)
16px  — md (2×)
24px  — lg (3×)
32px  — xl (4×)
48px  — 2xl (6×)
64px  — 3xl (8×)
```

---

## Logo Usage

- Primary logo: cyan `#00e5c8` on dark `#0a0c0f` background
- Minimum clear space: 16px on all sides
- Do not recolor, stretch, or place on competing dark backgrounds without sufficient contrast

Logo files will be published to this repository as they are cleared for public release.

---

**© 2026 Contruil LLC. All rights reserved.**
