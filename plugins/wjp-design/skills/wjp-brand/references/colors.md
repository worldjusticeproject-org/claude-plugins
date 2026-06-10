# WJP Colors

Source: WJP Data Visualization Guidelines (colors updated Sept 2023). HEX is
preferred over RGB. For print, use the CMYK values from the original guide.

## Contents
- Brand & neutrals
- Categorical palette (distinct categories)
- High-contrast pairs (two variables)
- Divergent: ROLI Percentage Changes (change data)
- Divergent: ROLI Scores (weaker → stronger index scores)
- Sequential ramps (ordinal / interval / maps)
- Accessibility notes

---

## Brand & neutrals

| Role | Hex | Notes |
|------|-----|-------|
| Brand purple | `#400099` | Logo + corporate/UI chrome on general prototypes. |
| Data indigo | `#181878` | Primary color **inside** data viz; first categorical series. |
| Report navy | `#13216e` | Body text in dense data reports/tables. |
| Chart navy fill | `#2e2e8f` | Solid fills (bars, blocks) in report charts. |
| Near-black text | `#222221` | Default body/label text. |
| Secondary / notes | `#666666` | Captions, axis labels, sources, footnotes. |
| Headline black | `#000000` | Large social-card headlines only. |
| White | `#ffffff` | Reverse text, chart fills, card backgrounds. |

Light neutral backgrounds used in the guide: a near-white cream for editorial
canvases and a pale cool gray (`~#ededf0`) behind chart panels. Keep backgrounds
quiet so the data carries the color.

---

## Categorical palette

For comparing **distinct categories** (countries, factors, organizations).
**Apply strictly in this order** — the sequence is curated to maximize contrast
between neighbors and to stay legible for color-blind viewers. Do not reorder.

1. `#181878`
2. `#BF02AF`
3. `#3366FF`
4. `#FF4D6A`
5. `#9C89ED`
6. `#226640`
7. `#FFB52B`
8. `#00A8A5`

## High-contrast pairs (two variables)

When comparing exactly two series, pick one of these pairs for maximum
separation rather than two arbitrary categorical colors:

- `#181878` + `#FF4D6A`
- `#181878` + `#FFB52B`
- `#181878` + `#00A8A5`
- `#181878` + `#BF02AF`

---

## Divergent — ROLI Percentage Changes

For **change over time / opposing directions** (improving vs declining). Six
steps, improving → declining, mapped to these bins in the guide:

| Bin | Hex |
|-----|-----|
| ≥ 4.1% (most improving) | `#181878` |
| 2.1% – 4.0% | `#7272BC` |
| 0% – 2.0% | `#CCCCFF` |
| -2.0% – 0% | `#FEBECC` |
| -4.0% – -2.1% | `#EB6975` |
| ≤ -4.1% (most declining) | `#C41229` |

## Divergent — ROLI Scores (weaker → stronger)

A long gradient for index **scores** spanning a wide range of intermediate
values (magenta → red → orange → yellow → green). Representative stops,
weaker → stronger:

`#D40276` → `#E10F3C` → `#EB5934` → `#EF863C` → `#F2A241` → `#E8AB46` →
`#DFB44B` → `#CCC555` → `#90A96A` → `#578E7F` → `#28594F`

Interpolate between stops for finer scales. Magenta/red = weaker, green = stronger.

---

## Sequential ramps

For **ordinal/interval values** and **choropleth maps / heatmaps** (no
opposing concept). Light → dark.

**Improving (blue ramp):**
`#CCCCFF` → `#AEAEFF` → `#8F8FFF` → `#7373E5` → `#5E5ECC` → `#181878`

**Declining (red/pink ramp):**
`#F7E7E9` → `#FBD3DB` → `#FEBECC` → `#F493A1` → `#EB6975` → `#C41229`

---

## Accessibility

The categorical palette is curated for color-blind legibility (tested across
deuteranopia, protanopia, tritanopia). Following the fixed order preserves that.
Still pair color with another channel — direct labels, patterns, or position —
so meaning never depends on color alone. For two-series charts, prefer the
high-contrast pairs above.
