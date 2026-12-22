# Codex Evidence Pack — Earth in Color

Workshop: GeeksforGeeks × OpenAI Build with Codex, 22 Dec 2026 (attended live).
Participant email: zhongyang180@gmail.com

> Honesty note: this pack records only real usage. Items marked
> **[yang to fill]** must come from yang's own Codex sessions — screenshots,
> model names and timestamps are not invented here.

## Eight lifecycle stages

| Stage | What was done | Evidence |
|---|---|---|
| 1 Understand | Problem framed: mineral/soil data locked in specialist grids; same colour ≠ same cause ("two reds, two reasons") | README §The annoying problem |
| 2 Plan | Static single-page architecture, per-pixel compositing, on-demand hi-res windows, honesty labelling rules | AGENTS.md |
| 3 Build | Interactive map: peel/collect/trace/paint, 2D/3D globe, bilingual UI | index.html, live URL |
| 4 Data | Ito & Wagai 2016 (CC BY 3.0), NASA EMIT L3, ETOPO 2022, Copernicus GLO-90, FINEPRINT deposits (CC BY 4.0) fully coordinate-validated | README data list, assets/mines.json (306 pts, no 0,0) |
| 5 Test | Load-failure retry/truncation handling, first-screen slimming 17.02MB→8.22MB preload, mobile viewport checks | commit history **[yang to fill: Codex test runs]** |
| 6 Debug | Fixed MultiPoint parsing bug (109/306 deposits at 0,0 → all repaired & revalidated); known open issue: deep-zoom hi-res overlay scope bug, disclosed not hidden | **[yang to fill: Codex debug session]** |
| 7 Deploy | Two Alibaba Cloud hosts (Hangzhou primary, US mirror), nginx, gzip, immutable asset caching | Live URLs in README |
| 8 Automate | **[yang to fill]** e.g. Codex activation prompt run + screenshot (required by workshop), any scripted data-validation runs | activation screenshot submitted via workshop form |

## Models / reasoning discipline
- **[yang to fill]** List each Codex session: date, model, reasoning effort,
  task, and why that effort level (cheap model for routine edits, higher
  effort for data-validation/architecture decisions).
- Workshop activation: **[yang to fill]** screenshot of activation prompt
  output, run with the registered email on yang's own machine.

## Links
- Live: http://120.55.79.41/ · EN http://120.55.79.41/?lang=en
- Mirror: http://43.112.65.191/
- Repo: https://github.com/zhongyang180-lab/earth-in-color
