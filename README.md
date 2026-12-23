# Earth in Color

**大地有色**

核心问题：如果从矿物组成的视角重新观察地球，我们会发现一个怎样的世界？

作品目标：通过科学数据、矿物岩彩与交互式地图，揭示全球矿物组成的空间差异，帮助公众认识隐藏在熟悉地表景观之下的矿物世界。

**Seeing Earth Through Its Minerals** — an interactive mineral-pigment atlas of the Earth.

Live: https://earthincolor.us.ci/ (English: https://earthincolor.us.ci/?lang=en) · Mirror: http://120.55.79.41/

## The annoying problem

Soil and mineral data live in specialist grids and papers. A general reader
cannot answer a simple question: *why is the land the colour it is — and is
the same colour always the same cause?* Australia's red and Amazonia's red
look alike but come from different minerals and different evidence. This map
lets anyone interrogate every colour back to its data source.

## What it does

- Blends 8 topsoil clay-mineral groups (Ito & Wagai 2016, PANGAEA, CC BY 3.0)
  pixel-by-pixel into a mineral-pigment painting in Equal Earth projection.
- Weaves in 10 surface minerals from NASA/JPL EMIT L3 (relative tones, each
  mineral on its own scale — comparable only within a mineral).
- Real terrain: ETOPO 2022 globally; six Copernicus GLO-90 hi-res windows
  (~92 m: Everest, Tian Shan, Mont Blanc, Grand Canyon, Cordillera Blanca,
  Gabon ~247 m) stream in on deep zoom — detail is measured data, never
  stretched pixels.
- 306 representative mineral deposits (FINEPRINT, Jasansky et al. 2023,
  CC BY 4.0, doi:10.5281/zenodo.7369478), coordinates fully validated.
- Three guided themes plus free exploration: (1) Two continents, one red?
  — Amazon vs Australia side-by-side with composition bars, same-ruler
  reveal, and pick-any-two-points comparison; (2) Equator to high latitudes
  — preset transects across Africa, South America, Eurasia and Australia
  with stacked composition / single-mineral curves; (3) The world beneath
  — topsoil vs subsoil with a schematic profile, eight-group paired bars,
  representative-contrast sites and a global difference map.
- Interactions: peel topsoil vs subsoil, collect pigment chips, trace a
  transect, paint local pigments, 2D/3D globe with true-elevation relief
  (exaggeration slider, 1× = true scale, labelled), bilingual CN/EN.
- Honesty by design: missing data shown as bare relief/hatching; crystal
  facets, grain and lighting are labelled artistic effects; colours show
  where minerals are estimated to be, not a chemical assay.

## Run it

Static site, no build step, no account:

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Author

Yingzhong Yang （杨应忠）, China University of Geosciences (Wuhan),
Electronic Information, master's student (class of 2028).

Built for GeeksforGeeks × OpenAI Build with Codex (workshop 22 Dec 2026)
and CaGIS Map Design Competition, student digital map.
