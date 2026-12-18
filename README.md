# Stratum v3

Stratum v3 is a strictly causal, multi-city, multi-hazard municipal street infrastructure forecasting platform covering **65,615 New York City street segments** and **60,875 Chicago street segments** using public agency records, 3-level edge-attributed OpenStreetMap road graphs, ERA5 weather reanalysis, and localized **Google TimesFM 2.5** (`google/timesfm-2.5-200m-pytorch`) supernode forecasts.

- Live Site: https://gmrmk.github.io/stratum/
- NYC Unified Checkpoint & Model Card: https://huggingface.co/whowhatwherewhyhow/stratum (`stratum_nyc_v3_unified.pt`)
- Chicago Unified Checkpoint & Model Card: https://huggingface.co/whowhatwherewhyhow/stratum-chicago (`stratum_chicago_v3_unified.pt`)

## Published Pages & Interactive 3D Maps

- `index.html`: landing page with interactive 3D map switcher across NYC Potholes v3, Chicago Potholes v3, NYC Street Flooding, and NYC Water Main Breaks.
- `nyc_risk_2026-12-07_3d.html`: **Stratum v3 NYC** 3D map (4-family ensemble + localized Google TimesFM 2.5; **0.8763** 2025-2026 AUC, **5-for-5** rolling origin wins 2017-2025 vs v2, paired DeLong `p < 1e-42`; 4,950 expected work orders vs 6,911 debiased physical failures; equity layer toggles, 30d/90d/365d survival curves, Split Conformal 80% intervals, and exact TreeSHAP physical drivers).
- `chicago/`: dedicated Chicago landing page (`https://gmrmk.github.io/stratum/chicago/`) styled in Atkinson Hyperlegible with street-sign blades for all 9 Chicago Sides.
- `chicago_potholes_v3_2026-12-07_3d.html`: **Stratum v3 Chicago** 3D map across 60,875 segments and 77 Community Areas (**0.9028** 2025-2026 test AUC, +0.0629 over 2-year history, +3.82% surge level error; equity toggles, survival curves, conformal bounds, and TreeSHAP drivers).
- `nyc_flooding_2026-12-07_3d.html` / `nyc_flooding_2026-12-07.html`: **NYC Street Flooding & Catch Basin** 90-day forecast (5-seed ST-GAT, 0.8243 AUC, 0.925 P@50).
- `nyc_water_mains_2026-12-07_3d.html` / `nyc_water_mains_2026-12-07.html`: **NYC Water Main Breaks** 90-day forecast (5-seed ST-GAT, 0.7900 AUC).
- `how-it-works/`: technical deep dive covering target, data joins, v1/v2/v3 evolution, 5-origin rolling DeLong benchmarks, why v3 uses four model families instead of one, Pearlian causal resurfacing audit, Chicago generalization, and limits.

## Why a Multi-Model Stack (and Not One Model)

Stratum v3 separates four distinct statistical jobs across specialized layers (detailed with the 5-origin family table at `how-it-works/#why-stack`):

1. **XGBoost + LightGBM + CatBoost:** Sharp nonlinear tabular thresholds, top per-street ranking, variance reduction across winter regimes, and exact per-block `TreeSHAP` audit drivers.
2. **`StratumNetV3` (5-seed edge-attributed ST-GATv2):** 6-D street-edge message passing, strictly input-masked two-tower reporting-bias isolation (`max |dP_phys / dx_rep| == 0.0`), guaranteed monotonic `[30/60/90/180/365]`-day survival curves + ZINB counts, multi-task hazard sharing, and NYC-to-Chicago cold-start weight transfer (`+0.0074` AUC).
3. **Google TimesFM 2.5 (`google/timesfm-2.5-200m-pytorch`):** Pure temporal wave amplitude across neighborhoods and corridors ("how many") plus an 80% macro surge guardrail.
4. **Validation-only Level-2 Meta-Stacker + Split Conformal:** Out-of-sample logit blending and finite-sample 80% uncertainty bounds — beating every individual family across the 5-origin NYC rolling mean (`0.8643` AUC, `84.5%` P@50, `617.4` MAE, `12.9%` peak error).

## Attribution & License

- 3D maps and forecast reports are keyed to OpenStreetMap segments and released under ODbL 1.0.
- Localized supernode time-series forecasts and macro surge guardrails use **Google TimesFM 2.5** (`google/timesfm-2.5-200m-pytorch`).
- Independent project. Not affiliated with or endorsed by the City of New York, the City of Chicago, or any of their agencies.

Built with Claude Code.
