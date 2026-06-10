# WJP Charts & Data Visualization

Source: WJP Data Visualization Guidelines ("Anatomy of a chart"). Data viz is
the heart of WJP's output, so charts get full brand treatment.

## Palette selection (do this first)

Choose by the kind of data (full hex in `colors.md`):

| Data is… | Use | Starts at |
|----------|-----|-----------|
| Distinct categories (countries, factors) | Categorical, fixed order | `#181878` |
| Exactly two series | A high-contrast pair | `#181878` + one of `#FF4D6A` / `#FFB52B` / `#00A8A5` / `#BF02AF` |
| Opposing directions (improve/decline) | Divergent — ROLI % Changes | `#181878` ↔ `#C41229` |
| Index scores, weaker→stronger | Divergent — ROLI Scores ramp | magenta → green |
| Ordinal/interval values, maps | Sequential ramp (light→dark) | e.g. blue improving ramp |

## Anatomy of a chart

Build charts from these elements, top to bottom. Not all are required in every
medium — figure numbers are reports-only — but the order and roles are fixed.

1. **Figure number** — small uppercase badge (e.g. `FIGURE 3`), navy. **Reports only.**
2. **Title** — Inter Tight Bold, navy/indigo, sentence case, states the finding.
3. **Context** — a short Regular paragraph explaining what the figure shows and the key numbers.
4. **Key / legend** — colored dots or swatches + labels; place near the top, close to the data.
5. **Plot area** — the chart itself.
   - **Y-axis name** — small uppercase label, `#666666`, often rotated.
   - **X-axis name** — small uppercase label, `#666666`.
   - **Data labels** — show values (e.g. percentages) directly on bars/points *if space allows*; this is preferred over making readers trace gridlines.
6. **Notes / data source** — small `#666666` footnotes at the bottom; use `*`, `†` markers for methodology caveats; always credit the source (e.g. "Source: WJP Rule of Law Index 2025").
7. **Brand marker** — on social/standalone cards, the **"WJP | DATA"** badge
   (navy `#181878` background, white Inter Tight Bold) top-left, and/or
   "WORLD JUSTICE PROJECT" wordmark in the footer.

## Styling conventions

- **Typeface:** Inter Tight throughout; sizes per `typography.md`.
- **Direct labeling > legends** where feasible; label the end of a line or bar with its series name/value.
- **Restraint:** one palette per chart, minimal gridlines, no 3D, no drop shadows, no heavy borders. Let whitespace separate elements.
- **Color meaning:** keep a color tied to one meaning across a figure (e.g. improving = navy/blue, declining = red) and reuse it consistently across a report.
- **Accessibility:** pair color with labels/position so the chart reads in grayscale; use the categorical order or a high-contrast pair (see `colors.md`).

## Worked example (line chart, improve vs decline)

- Two series → high-contrast pair: improving `#181878` (navy), declining `#C41229`/`#EB6975` (red).
- Finding-style **title**; one-paragraph **context** with the headline numbers.
- **Key** with two dots near the top. Y-axis "% OF COUNTRIES" (uppercase, gray),
  X-axis "YEARS".
- Percentage **labels** at each data point. **Source** line at the bottom. "WJP | DATA" badge if it's a standalone card.

## Rendering in code

For web charts, set series colors explicitly from the chosen palette rather than
relying on a library's defaults, and pull them from `assets/wjp-tokens.css`
variables (e.g. `--wjp-cat-1` … `--wjp-cat-8`, `--wjp-indigo`, `--wjp-red`).
Use Inter Tight for all chart text.
