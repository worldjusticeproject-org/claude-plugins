# WJP Typography

Source: WJP Data Visualization Guidelines.

## Typeface

**Inter Tight** is the single WJP typeface, used everywhere (designed by Steve
Matteson; foundry Ascender). Load it from Google Fonts:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter+Tight:ital,wght@0,300;0,400;0,700;1,400&display=swap" rel="stylesheet">
```

CSS stack (fallbacks only — never design *for* the fallbacks):

```css
font-family: 'Inter Tight', 'Open Sans', system-ui, -apple-system, sans-serif;
```

Weights in use: **Light 300**, **Regular 400**, **Bold 700**, plus *Italic*
(for notes). Open Sans and Lato appear in older WJP materials; treat them as
legacy fallbacks, not active choices.

## Voice in headings

Titles state a finding, not a label. Write
"Rule of law declined in more countries than it improved" rather than
"Figure 1: Rule of law trends." Keep them sentence case, Bold, in navy/indigo.

## Type specs — social media cards

From the guidelines (point sizes are for large social canvases; scale
proportionally for screen):

| Element | Font | Size | Color | Length guide |
|---------|------|------|-------|--------------|
| Header | Inter Tight Bold | 68–72 pt | `#000000` | ~15 words / 87 chars |
| Context (optional) | Inter Tight Light | 42–46 pt | `#000000` | ~20 words / 136 chars |
| Notes (optional) | Inter Tight *Italic* | 24 pt | `#666666` | ~21 words |
| Min. graph detail | Inter Tight Regular | 18–19 pt | `#666666` | — |
| Source | Inter Tight Light | 21 pt | `#666666` | — |

## Type specs — reports / dense data (DAU)

| Element | Font | Size | Color |
|---------|------|------|-------|
| Body / labels | Inter Tight Regular | 9 pt | `#13216e` |
| Emphasis | Inter Tight Bold | 9 pt | `#222221` |

Chart fills in this context: `#2e2e8f` (solid) and `#ffffff`.

## Web type scale (suggested mapping)

When building screens rather than print/social, map the intent above to a web
scale (adjust to context):

- Display / hero headline → Inter Tight Bold, ~clamp(2rem, 4vw, 3.5rem), `#181878`/`#400099`
- Section heading → Inter Tight Bold, ~1.5rem, `#181878`
- Subhead / lede → Inter Tight Light, ~1.25rem, `#222221`
- Body → Inter Tight Regular, 1rem, `#222221`, line-height ~1.6
- Caption / axis / source → Inter Tight Regular, ~0.8rem, `#666666`
- Eyebrow / axis name → Inter Tight Bold, ~0.7rem, uppercase, letter-spacing ~0.06em, `#666666`
