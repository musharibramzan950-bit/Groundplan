# Groundplan — AI Garden & Landscape Planner

Groundplan is the garden/landscape sibling to Planline — same rule-based
design-engine pattern, applied to yards instead of houses. Single HTML
file, no backend, no build step. Open `groundplan-ai-garden-designer.html`
in any modern browser.

## What it does

- **Blueprint view** — a scaled, dimensioned top-down garden plan: an
  "existing house" reference block, a path from the back door, and every
  requested feature laid out and labeled, with a north arrow and 5 ft
  grid.
- **3D Model view** — an isometric massing model: house volume + roof,
  a low patio/deck, a pergola with corner posts and a translucent lattice
  roof, a fire pit, a recessed pond, lollipop-style trees along the fence
  line, and a low perimeter fence — all plain SVG, no 3D library.
- **Color-coded zones** — hardscape, lawn, flower beds, kitchen garden,
  and water feature each get their own color, with a legend.
- **Two ready-made presets** — "Cozy Courtyard" and "Resort Backyard".
- **Feature breakdown table**, green-coverage %, tree count, and a rough
  landscaping cost range.

## How the layout is generated

Same as Planline: a transparent, deterministic **rule-based
space-allocation engine**, not a trained ML model — there's no dataset of
real garden designs to train on here.

1. **Site placement** — a house reference block sits at the front of the
   yard; a path connects the back door to the garden; hardscape, planting,
   and water zones fill the rest of the plot, sized from the yard's real
   width and depth.
2. **Zone weighting** — Entertaining (patio/fire pit/pergola), Green &
   Growing (lawn/flower beds/kitchen garden), and Water (pond) are each
   given a share of the yard depth, then split by weight within that row
   — the same wall-gap/corridor-gap packing approach used in Planline,
   reused for a different feature set. Toggling a feature off removes it
   from the layout and its neighbors' share grows to fill the space.
3. **Style** changes real geometry — "Cottage" grows the flower beds at
   the lawn's expense; "Formal" keeps the lawn dominant; "Modern" gives
   the patio more room.
4. **Trees** are spaced evenly along the side and back fence lines using
   a perimeter-parametrization function, not placed at random.

The engine flags itself when a yard is genuinely too small for what's
been requested, and the footprint math is bounded so features can never
be drawn outside the actual plot — verified with automated edge-case
tests (tiny yards, every feature enabled at once, zero trees, no fence).

## Tech

Plain HTML/CSS/JS, one file, no dependencies. Fonts (Space Grotesk, Inter,
JetBrains Mono) load from Google Fonts; everything else is inline.

## Disclaimer

This is a planning/visualization aid, not a construction or irrigation
drawing, and the cost figures are generic per-square-foot ballpark
estimates — not a quote. Get a local landscaper before building anything.

## Contact

Built by Musharib Ramzan

- GitHub: https://github.com/musharibramzan950-bit
- LinkedIn: https://www.linkedin.com/in/musharib-ramzan-6609a739b
- Linktree: https://linktr.ee/Musharib_
