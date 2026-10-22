# Figures

PNGs of each TikZ figure used in the writeup. Drop them straight into Substack or any other Markdown-based publishing tool.

| File | Used in | What it shows |
|---|---|---|
| `architecture.png` | post.pdf p.1 | Proposed Islo architecture (not executed by the simulation): harness → snapshot → eval → runs → future LLM proposer. |
| `bar-chart.png` | post.pdf p.3 | Deterministic simulation pass rate per iteration (y-axis "simulation tasks passing"). Goes 0/5 → 2/5 → 3/5 → 4/5 → 5/5 in 4 proposer steps; a "✓ simulation converged" callout points at the final (v4) bar. |
| `heatmap.png` | post.pdf p.3 | Task × iteration grid headed "Deterministic simulation", showing which simulated task passed at which step (✓ pass, × fail). No cell regresses from pass to fail. |
| `dashboard-sketch.png` | post.pdf p.4 | Layout sketch of the live HTML dashboard at `viz/index.html`. Three panels: pass-rate timeline, task×iter heatmap, trace inspector. |

## Rebuilding

From repo root:

```bash
make figures
```

This compiles `docs/figures.tex` (one TikZ figure per page, via the `article` document class with thin-margin `\newpage` separation), rasterizes each page to PNG with `pdftoppm` at 250 DPI, then auto-trims white margins via `docs/_trim.py` (PIL).

The same TikZ source lives in `docs/post.tex` and is kept in lockstep with this file.
