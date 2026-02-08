# 🧠 Case Study — Matplotlib Beginner-to-Pro

## Goal
Build a practical reference notebook that teaches **Matplotlib for EDA** from fundamentals to advanced patterns, with examples that can be reused in real projects.

## What’s inside
- **Beginner → intermediate → advanced** plot patterns in a single notebook
- Performance-minded techniques for dense plots (hexbin, rasterized scatter, LineCollection)
- A compact **EDA mini-pipeline (Iris)** showing a complete workflow

## Key decisions
- Use one RNG (`np.random.default_rng(42)`) for stable, reproducible toy data.
- Keep examples **short and modular** (small cells, focused outputs).
- Prefer Matplotlib-native solutions first, then optional helpers when they improve clarity.

## Outputs
- Example exports (e.g., `savefig`) and reusable style helpers (`use_style()`).
- Optional space for your own generated figures under `artifacts/`.

## Next steps
- Add a small gallery index (links to the main sections).
- Expand the mini-pipeline with a time-series example and a layout-heavy dashboard-style figure.
