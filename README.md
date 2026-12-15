# Stratum

Stratum ranks all 65,615 street segments of New York City by 90-day risk of potholes, street flooding / catch-basin blockages, and water main breaks using public municipal records, road geometry, and ERA5 weather reanalysis.

Site: https://gmrmk.github.io/stratum/
Checkpoints & Model Card: https://huggingface.co/whowhatwherewhyhow/stratum

- `index.html`: the landing page with interactive 3D map switcher across all three NYC infrastructure models.
- `nyc_risk_2026-12-07_3d.html` / `nyc_risk_2026-12-07.html`: **Stratum v2 Stacked** pothole forecast (Multi-Task ST-GATv2 + XGBoost v2, 132/160 features, 0.8735 backtest AUC / 0.8619 refit AUC, with 2-year DEP sewer and water blockage overlays).
- `nyc_flooding_2026-12-07_3d.html` / `nyc_flooding_2026-12-07.html`: **Street Flooding & Catch Basin** 90-day forecast (5-seed ST-GAT, 0.8243 AUC, 0.925 P@50).
- `nyc_water_mains_2026-12-07_3d.html` / `nyc_water_mains_2026-12-07.html`: **Water Main Breaks** 90-day forecast (5-seed ST-GAT, 0.7900 AUC).
- `how-it-works/`: the technical deep dive covering target, data, model, backtests, and limits.

The 3D maps and forecast reports are keyed to OpenStreetMap segments and released under ODbL 1.0.

Independent project. Not affiliated with or endorsed by the City of New York or any of its agencies.

Built with Claude Code.
