# Art Studio Template SVGs

Drop one `.svg` file per template tier into this folder. The filename (without
`.svg`) **must match** the template `id` in
`src/data/businessTypes/artStudio/templates.js`.

## Required filenames (10 tiers)

| File | Template ID | Tier (unlock level) | Auction floor |
|---|---|---|---|
| `cat.svg` | `cat` | 1 | $500 |
| `mandala.svg` | `mandala` | 2 | $800 |
| `mountain_sunset.svg` | `mountain_sunset` | 3 | $1,400 |
| `still_life.svg` | `still_life` | 4 | $2,200 |
| `wave_composition.svg` | `wave_composition` | 5 | $3,500 |
| `lotus_pond.svg` | `lotus_pond` | 6 | $5,500 |
| `tree_moonlight.svg` | `tree_moonlight` | 7 | $8,500 |
| `sailboat.svg` | `sailboat` | 8 | $13,000 |
| `cyber_geometric.svg` | `cyber_geometric` | 9 | $20,000 |
| `portrait.svg` | `portrait` | 10 | $30,000 |

## SVG requirements

- Single `<svg>` root with a `viewBox` attribute (e.g. `viewBox="0 0 250 250"`).
- Use only `<path>` elements for traceable lines (the coverage sampler walks
  these via `getPointAtLength`).
- `<g>` transforms are fine — the canvas applies CTM correctly.
- Set `fill="none"` and a `stroke` color on each path. Stroke width and color
  will be visually muted by `.art-studio-template-layer` opacity at render time.
- Avoid `<image>`, `<text>`, or raster fills — they won't be traceable.
- Total path length should be reasonable for a mobile-first trace target — a
  long winding path is fine, but very dense scribbles will be hard to trace
  fully (player can still submit at the auto-95% threshold).

## Adding a new SVG

1. Drop the `.svg` file into this folder using the exact filename above.
2. Make sure each `<path>` has `fill="none"` and a visible `stroke`.
3. The dev server picks it up immediately — no rebuild needed.
4. You can swap out a template later by overwriting its `.svg` file.

The current placeholders in `templates.js` (inline `innerSvg` strings) act as a
fallback when a file is missing or fails to load, so the game stays playable
even if you only drop one or two SVGs.
