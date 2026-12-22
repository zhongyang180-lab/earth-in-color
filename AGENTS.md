# AGENTS.md — Earth in Color

Guidance for AI coding agents (Codex etc.) working in this repo.

## Project shape
- Single-page static site: `index.html` + `assets/` (binary data tiles,
  WebP rasters, `mines.json`, `places.json`). No build step, no framework,
  no backend. Deploy = copy files behind any static server / nginx.
- Rendering: Canvas/WebGL + Web Workers, per-pixel compositing client-side.
  4096×1994 global raster; hi-res terrain windows load on demand.

## Non-negotiable rules
1. **Data truth first.** Every value on the map must trace to a cited,
   openly licensed source (see README). Never fabricate, interpolate or
   "beautify" data. Missing data is shown as missing (bare relief/hatching),
   never filled in silently.
2. **Validate before shipping data.** New datasets: check coordinates,
   geometry types (watch MultiPoint → 0,0 parsing traps), source, licence,
   and completeness across the full dataset, not samples.
3. **Label estimates as estimates.** Modelled clay-mineral shares and EMIT
   relative tones must keep their caveats in the UI. Artistic effects
   (crystal facets, grain, lighting, relief exaggeration) must stay
   labelled; 1× relief = true scale.
4. **Clarity over smoothness.** Do not trade resolution/sharpness for FPS.
   Use the visitor's device resources (Workers, GPU, DPR) instead.
5. **Clean interface.** Few verbs (peel, collect, trace, paint), fixed
   controls, bilingual CN/EN strings kept in sync. No feature pile-up.
6. **Verify on a real phone viewport** before calling a change done;
   check first-screen load size and retry behaviour on flaky networks.

## Workflow
- Small, reviewable commits; describe data changes with source + licence.
- After editing `index.html`, sanity-check: page loads, mines layer has
  306 points and no 0,0 coordinates, English entry `?lang=en` works.
