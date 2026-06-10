---
name: wjp-brand
description: >-
  Apply the World Justice Project (WJP) visual identity to anything you build —
  web pages, React/HTML components, dashboards, slide decks, documents, reports,
  social cards, and especially charts and data visualizations. Use this skill
  WHENEVER the user mentions WJP, the World Justice Project, the Rule of Law
  Index / ROLI, "our brand," or asks for something "on brand" / "in our style"
  in a context connected to WJP. Also use it any time you are about to produce a
  chart, graph, map, or data visualization for WJP, even if the user does not
  say the word "brand." Default to using it rather than inventing generic
  styling — if there is any signal the work is for WJP, reach for this skill.
---

# WJP Brand

This skill makes everything you build look like it belongs to the **World Justice
Project (WJP)** — correct colors, typography, logo usage, and (most importantly)
WJP's specific data-visualization conventions for its Rule of Law Index (ROLI).

WJP is a data-forward organization: a large share of its output is charts, maps,
and data stories. The guidelines are strongest on data visualization, so this
skill treats charts as a first-class case, not an afterthought.

## How to use this skill

1. Read this file fully.
2. Load the reference file(s) relevant to the task:
   - `references/colors.md` — full palettes (brand, divergent, sequential, categorical) and exactly when to use each.
   - `references/typography.md` — Inter Tight type system and the report / social-media size specs.
   - `references/charts.md` — chart anatomy, labeling, and palette selection for data viz.
3. For web/HTML/React output, drop in `assets/wjp-tokens.css` (CSS variables for every color + the type scale) and reference the variables instead of hard-coding hex values.
4. Place the logo from `assets/` when a brand mark is appropriate. Don't recolor or distort it.

Don't dump the whole palette into every artifact. Pick the right tool for the
job (see decision guide below) and keep outputs clean and uncluttered — WJP's
style is restrained and editorial, not busy.

## The essentials (memorize these)

**Two primary blues, two different jobs — don't mix them up:**

| Token | Hex | Use for |
|-------|-----|---------|
| Brand purple | `#400099` | The logo, and primary UI chrome / brand accents on general prototypes (buttons, links, headers, the "WJP \| DATA" badge background). |
| Data indigo | `#181878` | The primary color **inside data visualizations** — first categorical series, divergent endpoint, darkest sequential stop. |

These two are close but not interchangeable. Corporate/UI surfaces lead with
`#400099`; charts lead with `#181878`. When in doubt on a non-chart surface, use
`#400099`; inside a chart, use `#181878`.

**Text & neutrals:** body text `#222221` (near-black), navy body text in dense
reports `#13216e`, secondary text / notes / captions `#666666`, pure black
`#000000` reserved for large social-card headlines, white `#ffffff` for reverse
text and chart fills.

**Typeface:** **Inter Tight** everywhere (Google Fonts). Weights: Light (300),
Regular (400), Bold (700), plus Italic for notes. Fallback stack:
`'Inter Tight', 'Open Sans', system-ui, -apple-system, sans-serif`. Open Sans /
Lato appear in older materials — treat them as fallbacks only, not as choices.

**Feel:** editorial and data-driven. Generous white space, sentence-style chart
titles that state a finding (not just "Figure 1"), restrained use of color,
small uppercase labels for axes and eyebrows. Avoid drop shadows, gradients on
UI chrome, and decorative flourishes.

## Choosing a color palette for data

This is the decision that most affects whether a chart looks like WJP. Pick by
the *kind* of data, not by taste. Full hex lists are in `references/colors.md`.

- **Comparing distinct categories** (countries, factors, organizations) →
  **Categorical** palette, applied in its fixed sequence starting at `#181878`.
  It is curated for color-blind legibility, so don't reorder it.
- **Comparing exactly two things** → use a **high-contrast pair** (e.g. `#181878`
  + `#FF4D6A`), not two arbitrary categorical colors.
- **Opposing concepts** (improve/decline, weaker/stronger) → a **divergent**
  scale. Use *ROLI Percentage Changes* (`#181878 → #C41229`) for change data, or
  the long *ROLI Scores* weaker→stronger ramp for index scores.
- **Ordinal / interval values, or maps** (choropleths, heatmaps) → a
  **sequential** ramp (light → dark), e.g. the blue improving ramp.

## Logo usage

Pick the lockup that matches the background:

| File | What | Background |
|------|------|------------|
| `assets/wjp-logo-full-light.svg` | Full lockup (mark + wordmark), brand purple | Light / white |
| `assets/wjp-logo-full-dark.svg` | Full lockup (mark + wordmark), white | Dark / photo |
| `assets/wjp-logo-dark.svg` | Mark only, white | Dark / photo |
| `assets/favicon.svg` | Mark only, purple on a white square | Favicons, avatars |

- Keep clear space around the logo equal to at least the height of the mark.
  Don't recolor, stretch, rotate, or add effects to the mark — use the supplied
  light/dark variants instead of recoloring.
- In data products, the small **"WJP | DATA"** badge (navy `#181878` background,
  white text, Inter Tight Bold) is the standard marker on social cards.

## Quick reference: applying the brand by output type

- **Web page / dashboard / React** → import `assets/wjp-tokens.css`; use
  `var(--wjp-purple)` for chrome, `var(--wjp-indigo)` inside charts, Inter Tight
  via Google Fonts, generous spacing, logo top-left.
- **Slide deck** → Inter Tight; navy/purple titles; one accent color per slide;
  sentence-style titles that state the takeaway.
- **Document / report** → Inter Tight; `#13216e` body in dense data tables;
  figure number badge + finding-style title + context paragraph + source footer
  on every chart (see `references/charts.md`).
- **Chart / data viz (any medium)** → start from `references/charts.md`; choose
  the palette via the decision guide above; always include a source line.

## Notes

- Source of truth: WJP Data Visualization Guidelines (Sept 2023 colors).
- Logo set covers light and dark backgrounds (full lockups + mark). For a
  mark-only purple version on a light background, the favicon's mark can be
  reused without its white square if needed.
