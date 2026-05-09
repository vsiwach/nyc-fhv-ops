# NYC FHV Operations Console

A morning-workflow ops dashboard for an Uber NYC General Manager. Three reading zones top-to-bottom — **Today**, **Diagnose**, **Act** — covering daily volume, geographic deltas, pricing-vs-supply tension, incentive ROI, and a 48-hour weather/event playbook.

**🔗 Live demo:** https://nyc-fhv-ops.vercel.app

![Dashboard hero](docs/hero.png)

Built on the FiveThirtyEight Uber TLC FOIL release (2014, ~4.5M trips), joined to real Open-Meteo historical weather, with a per-zone OLS rain-elasticity regression as the headline analytic.

---

## Quick start

Just open `index.html` in a browser. Everything loads from local JSON in `data/`.

If your browser blocks `fetch()` from `file://` URLs (some Chrome versions do), serve over HTTP:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Rebuild the data

```bash
pip install pandas numpy
python3 build_data.py
```

The first run downloads ~240 MB of monthly Uber CSVs (cached in `.cache/`) and one Open-Meteo JSON. Subsequent rebuilds take seconds. The script writes everything under `data/`.

| File | Source | Notes |
|---|---|---|
| `timeseries.json`     | real | 90d daily NYC ride counts (Jul 3 – Sep 30 2014) + 14d forecast |
| `boroughs.json`       | real | WoW rollups for the 5 boroughs |
| `zones.json`          | real | 30 zones, growth % vs prior 7d, lat/lon centroids |
| `heatmap.json`        | real | hour × day-of-week deltas, last 30d vs prior 30d |
| `weather.json`        | real | Open-Meteo daily NYC weather for the data window |
| `rain_elasticity.json`| real | per-zone OLS coefficient (% rides per +10mm rain), 6mo regression |
| `events.json`         | real | 10 curated, dated NYC events from the window |
| `summary.json`        | derived from real | KPI bundle (today projection, WoW, etc.) |

---

## What's real vs. illustrative, panel by panel

| Panel | Data | Notes |
|---|---|---|
| **KPI strip** (5 cards) | real | "Today projection" is the next-day seasonal-naive forecast. "Yesterday vs forecast" is the actual residual. Avg trip price is anchored to the published TLC 2014–15 average (~$22.84) — the FOIL release has no fares. |
| **Time-series · 90d + 14d forecast** | real | Daily ride counts from the FOIL trip-level CSVs. Forecast = 7-day seasonal naive + linear trend; 80% prediction band = ±1.282 σ from in-sample residuals. Anomaly markers fire at 1.96 σ. |
| **Borough leaderboard** | real | Lat/lon bbox classifier. Manhattan dominates ~80% — the actual 2014 Uber NYC mix. |
| **NYC zones map** | real | 30 zones, each trip assigned by haversine distance to nearest centroid. Two coloring modes: WoW growth (real) and rain elasticity (real). |
| **Hour × DOW heatmap** | real | Last 30 days of trip-level data averaged per (DOW, hour) cell. |
| **Pricing × supply tension grid** | illustrative | The 2014 FOIL release has **no surge or driver-pay data**. Synthesized deterministically from each zone's real growth %, internally coherent. Labeled inline. |
| **Incentive ROI scoreboard** | illustrative | No quest ledger exists in the source data. Names/costs/incremental-rides anchored to plausible 2014 NYC ops. |
| **Weather & events · next 48h** | real (forecast) + curated (events) | Open-Meteo pulls `data_end + 1` and `+2`, pinned as "tomorrow morning's forecast". Curated events overlay if they fall in the window. |
| **Rain elasticity by zone** | **real** | OLS regression on 6 months of daily zone ride counts vs Open-Meteo daily precipitation, with day-of-week dummies. Coefficient = % change in own-zone share per +10mm rain. Buckets at ±1.5%. |

---

## Sources

- **Uber FOIL 2014** — https://github.com/fivethirtyeight/uber-tlc-foil-response/tree/master/uber-trip-data
  Files: `uber-raw-data-{apr,may,jun,jul,aug,sep}14.csv` (~4.5M trip rows). Schema: `Date/Time, Lat, Lon, Base`.
- **Open-Meteo historical** — https://archive-api.open-meteo.com/v1/archive (NYC at lat 40.78 / lon -73.97; daily mean temp + precipitation).
- **NYC events** — hand-curated 10-row list in `build_data.py` (Belmont Stakes, NYC Pride, US Open, Fashion Week, People's Climate March, etc., all real 2014).

---

## Implementation

- **Single-file dashboard, no build step.** `index.html` loads React 18 (production UMD) + [`htm`](https://github.com/developit/htm) (Hyperscript Tagged Markup) from unpkg. JSX-like syntax via tagged template literals — Babel is *not* in the page.
- **All data** comes from `data/*.json` via `fetch()`.
- **Cross-filtering** is shared `borough` state at the App level. Leaderboard / map / tension grid / incentive ROI / rain elasticity all read it. The active-borough chip in the top bar has a 200ms ease so the demo reads cleanly on video.
- **Tooltips** are a single shared component anchored to the cursor.
- **Apply** buttons in the weather playbook flip locally to "queued ✓" — no backend.

```
.
├── index.html              ← single-file dashboard
├── build_data.py           ← end-to-end data builder
├── data/                   ← 8 JSON files consumed by the dashboard
├── docs/
│   ├── hero.png            ← README hero
│   └── full.png            ← full-page reference
├── VIDEO_SCRIPT.md         ← 3-minute walkthrough script
├── vercel.json             ← static-site config (cleanUrls + JSON cache headers)
└── README.md
```

---

## Deploying

This repo is set up for one-command Vercel deploys (live URL above):

```bash
vercel deploy --prod --yes
```

Or any static host: drop the contents of the repo at the web root.

---

## Context

Built for MIT 15.819 (Marketing & Product Analytics) Assignment 5. The brief was a 3-minute screen-recorded walkthrough of an analytics dashboard — see [`VIDEO_SCRIPT.md`](VIDEO_SCRIPT.md) for the exact narration.
